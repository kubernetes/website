---
title: Режим Webhook
content_type: concept
weight: 36
---

<!-- overview -->

Вебхук (Webhook) — це HTTP-зворотний виклик: POST-запит, який надсилається у відповідь на подію. Вебзастосунок, що реалізує вебхуки, надсилає повідомлення POST на URL-адресу, коли відбуваються визначені події.

<!-- body -->

У режимі `Webhook` Kubernetes надсилає запит до зовнішньої REST-служби, щоб визначити права користувача.

## Формат файлу конфігурації {#configuration-file-format}

Для режиму `Webhook` потрібен файл конфігурації HTTP, шлях до якого задається прапорцем `--authorization-webhook-config-file=SOME_FILENAME`.

Файл конфігурації має формат [kubeconfig](/docs/tasks/access-application-cluster/configure-access-multiple-clusters/). У ньому `users` відповідає конфігурації вебхука API-сервера, а `clusters` — віддаленій службі.

Приклад конфігурації, що використовує клієнтську автентифікацію HTTPS:

```yaml
# Версія Kubernetes API
apiVersion: v1
# тип API обʼєкта
kind: Config
# кластери відповідають віддаленій службі
clusters:
  - name: name-of-remote-authz-service
    cluster:
      # CA для перевірки віддаленої служби
      certificate-authority: /path/to/ca.pem
      # URL віддаленої служби для запитів. Має використовувати 'https'. Не може містити параметри.
      server: https://authz.example.com/authorize

# користувачі відповідають конфігурації вебхука API-сервера
users:
  - name: name-of-api-server
    user:
      client-certificate: /path/to/cert.pem # сертифікат, який використовує втулок вебхука
      client-key: /path/to/key.pem          # ключ, що відповідає сертифікату

# файли kubeconfig потребують контексту. Вкажіть його для API-сервера.
current-context: webhook
contexts:
- context:
    cluster: name-of-remote-authz-service
    user: name-of-api-server
  name: webhook
```

### Kubeconfig для умовної авторизації {#kubeconfig-conditional-authorization}

{{< feature-state feature_gate_name="ConditionalAuthorization" >}}

Якщо у файлі формату [AuthorizationConfiguration](/docs/reference/access-authn-authz/authorization/#using-configuration-file-for-authorization) увімкнено функціональну можливість `ConditionalAuthorization`, вебхук можна налаштувати для підтримки умовної авторизації за допомогою поля `.conditionsReview.kubeConfigContextName`. Це поле вказує API-серверу, куди надсилати запити `AuthorizationConditionsReview` для обчислення умов:

```yaml
# У тому самому файлі kubeconfig, на який посилається AuthorizationConfiguration
clusters:
  - name: name-of-remote-authz-service
    cluster:
      certificate-authority: /path/to/ca.pem
      server: https://authz.example.com/authorize
  - name: name-of-remote-authz-conditions
    cluster:
      certificate-authority: /path/to/ca.pem
      # Точка доступу для обчислення умов авторизації
      server: https://authz.example.com/evaluate-conditions
users:
  - name: name-of-api-server
    user:
      client-certificate: /path/to/cert.pem
      client-key: /path/to/key.pem
current-context: webhook
contexts:
- context:
    cluster: name-of-remote-authz-service
    user: name-of-api-server
  name: webhook
- context:
    cluster: name-of-remote-authz-conditions
    user: name-of-api-server
  name: authorization-conditions
```

## Запити корисного навантаження {#request-payloads}

Коли потрібно ухвалити рішення про авторизацію, API-сервер надсилає серіалізований у форматі JSON обʼєкт `SubjectAccessReview` версії `authorization.k8s.io/v1beta1`, який описує дію. Він містить відомості про користувача, що виконує запит, а також дані про ресурс, до якого звертаються, або атрибути запиту.

Зверніть увагу, що обʼєкти API вебхуків підпадають під ті самі [правила сумісності версій](/docs/concepts/overview/kubernetes-api/), що й інші обʼєкти API Kubernetes. Розробникам вебхуків слід враховувати менш суворі гарантії сумісності для бета-версій API та перевіряти поле `apiVersion` запиту, щоб правильно його десеріалізувати. Крім того, в API-сервері потрібно ввімкнути групу розширень API `authorization.k8s.io/v1beta1` (`--runtime-config=authorization.k8s.io/v1beta1=true`).

### Базові запити авторизації {#basic-authorization-requests}

Для стандартної (безумовної) авторизації запит `SubjectAccessReview` містить лише основні атрибути авторизації (користувача, дієслово, ресурс і простір імен). Поле `authorizationOptions` або не вказується, або в `handledDecisionTypes` зазначаються лише безумовні типи рішень (`Allow`, `Deny`, `NoOpinion`). Вебхук має повернути безумовне рішення: `Allow`, `Deny` або `NoOpinion`.

Приклад тіла запиту:

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "resourceAttributes": {
      "namespace": "kittensandponies",
      "verb": "get",
      "group": "unicorn.example.org",
      "resource": "pods"
    },
    "user": "jane",
    "groups": [
      "group1",
      "group2"
    ]
  }
}
```

Віддалений сервіс має заповнити поле `status` запиту й указати, дозволити чи заборонити доступ. Поле `spec` у відповіді ігнорується, його можна пропустити. Відповідь, що дозволяє доступ, матиме такий вигляд:

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": true
  }
}
```

Для заборони доступу є два методи.

Перший спосіб зазвичай є кращим: вебхук авторизації не дозволяє доступ або не ухвалює рішення щодо запиту. Якщо налаштовано інші авторизатори, вони отримують змогу дозволити запит. Якщо інших авторизаторів немає або жоден із них не дозволяє запит, запит відхиляється. Вебхук поверне:

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "reason": "user does not have read access to the namespace"
  }
}
```

Другий спосіб негайно відхиляє запит, перериваючи оцінювання іншими налаштованими авторизаторами. Його слід використовувати лише вебхукам, які детально знають повну конфігурацію авторизатора кластера. Вебхук поверне:

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "denied": true,
    "reason": "user does not have read access to the namespace"
  }
}
```

### Запити до нересурсних шляхів {#non-resource-requests}

Запит на доступ до нересурсного шляху передається так:

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "nonResourceAttributes": {
      "path": "/debug",
      "verb": "get"
    },
    "user": "jane",
    "groups": [
      "group1",
      "group2"
    ]
  }
}
```

{{< feature-state feature_gate_name="AuthorizeWithSelectors" >}}

Під час виклику вебхука авторизації Kubernetes передає йому селектори міток і полів із запиту. Вебхук авторизації може враховувати ці селектори під час ухвалення рішень про авторизацію.

[Документація API SubjectAccessReview](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/) пояснює, як вебхуки авторизації мають інтерпретувати й обробляти ці поля. Зокрема, потрібно використовувати розібрані вимоги замість вихідних рядків селекторів і безпечно обробляти невідомі оператори.

```json
{
  "apiVersion": "authorization.k8s.io/v1beta1",
  "kind": "SubjectAccessReview",
  "spec": {
    "resourceAttributes": {
      "verb": "list",
      "group": "",
      "resource": "pods",
      "fieldSelector": {
        "requirements": [
          {"key":"spec.nodeName", "operator":"In", "values":["mynode"]}
        ]
      },
      "labelSelector": {
        "requirements": [
          {"key":"example.com/mykey", "operator":"In", "values":["myvalue"]}
        ]
      }
    },
    "user": "jane",
    "groups": [
      "group1",
      "group2"
    ]
  }
}
```

До нересурсних шляхів належать `/api`, `/apis`, `/metrics`, `/logs`, `/debug`, `/healthz`, `/livez`, `/openapi/v2`, `/readyz` і `/version`. Клієнтам потрібен доступ до `/api`, `/api/*`, `/apis`, `/apis/*` і `/version`, щоб визначати доступні на сервері ресурси та їхні версії. Доступ до інших нересурсних шляхів можна заборонити, не обмежуючи доступ до REST API.

## Умовна авторизація {#conditional-authorization}

{{< feature-state feature_gate_name="ConditionalAuthorization" >}}

Розділи нижче описують формат обміну даними, який вебхук використовує для умовної авторизації. Поняття й правила обчислення умов див. у розділі [Умовна авторизація](/docs/reference/access-authn-authz/authorization/#conditional-authorization).

### Запит умовного рішення {#conditional-authorization-requests}

Коли ввімкнено функціональну можливість `ConditionalAuthorization`, запит `SubjectAccessReview` може містити в полі `spec` поле `authorizationOptions`, яке вказує, які типи умовних відповідей може отримати клієнт:

```json
{
  "apiVersion": "authorization.k8s.io/v1",
  "kind": "SubjectAccessReview",
  "spec": {
    "authorizationOptions": {
      "handledDecisionTypes": ["Allow", "Deny", "NoOpinion", "ConditionsMap", "Union"]
    },
    "resourceAttributes": {
      "namespace": "team-a",
      "verb": "create",
      "group": "",
      "resource": "persistentvolumeclaims"
    },
    "user": "alice",
    "groups": ["developers"]
  }
}
```

{{< note >}}
Поля `authorizationOptions` і `conditionalDecision` існують лише в `SubjectAccessReview` версії `authorization.k8s.io/v1`. Вебхук, налаштований із `subjectAccessReviewVersion: v1beta1`, ніколи не отримує ці поля й не може брати участь в умовній авторизації.
{{< /note >}}

Поле `authorizationOptions` визначає, чи підтримуються умовні відповіді. Клієнт оголошує типи рішень, які він може обробляти, через набір `authorizationOptions.handledDecisionTypes`. Підтримка умовної авторизації визначається наявністю в цьому наборі умовних типів:

- Якщо поле **не вказано** (null або відсутнє), клієнт типово обробляє лише безумовні типи рішень `{Allow, Deny, NoOpinion}`, тож авторизатори мають повертати лише безумовні рішення.
- Якщо поле **вказано**, але `handledDecisionTypes` не містить обох типів `ConditionsMap` і `Union` (наприклад, містить лише `[Allow, Deny, NoOpinion]`), клієнт не підтримує умовну авторизацію для цього запиту, тож авторизатори мають повертати лише безумовні рішення.
- Якщо поле **вказано**, а `handledDecisionTypes` є надмножиною `{Allow, Deny, NoOpinion, ConditionsMap, Union}`, клієнт підтримує умовну авторизацію, і авторизатори можуть повертати умовні (`ConditionsMap`, `Union`) або безумовні відповіді.

Якщо авторизатор мав би повернути умовне рішення, але клієнт не погодився на умовну авторизацію, він має повернути безпечне безумовне рішення: `Deny`, якщо були умови `Deny`, або `NoOpinion` в іншому разі.

### Повернення умовної відповіді {#conditional-responses}

Коли ввімкнено функціональну можливість `ConditionalAuthorization` і клієнт повідомив у запиті про підтримку умов, вебхуки можуть повертати умовні відповіді. Умовна відповідь означає, що остаточне рішення про авторизацію залежить від вмісту запиту або збереженого обʼєкта.

Щоб повернути умовну відповідь, вебхук залишає `allowed` і `denied` зі значенням `false` та надає `conditionalDecision` з умовами для обчислення:

```json
{
  "apiVersion": "authorization.k8s.io/v1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "denied": false,
    "conditionalDecision": {
      "type": "ConditionsMap",
      "conditionsMap": {
        "allowConditions": [
          {
            "id": "storage-class-dev",
            "condition": "object.spec.storageClassName == 'dev'",
            "description": "Дозволяти створення PersistentVolumeClaims лише зі значенням storageClassName 'dev'"
          }
        ]
      }
    }
  }
}
```

Кожна умова має такі поля:

- `id`: унікальний ідентифікатор умови в межах авторизатора (перевіряється як ключ мітки Kubernetes).
- `condition`: вираз умови для обчислення. Необовʼязковий, якщо авторизатор може визначити умову для обчислення лише за її `id`.
- `type`: описує тип, формат або мову умови (форматується як ключ мітки Kubernetes). Необовʼязковий. Поширені типи:
  - `authorizer.kubernetes.io/cel`: вирази Common Expression Language (CEL);
  - власні типи, визначені авторизатором (наприклад, `mycompany.com/policy-engine`).
- `description`: необовʼязковий зрозумілий людині опис, який показується як повідомлення про помилку або для налагодження.

У прикладі вище поле `type` не вказано, і це допустимо, оскільки воно необовʼязкове. Рекомендуємо явно вказувати `type` (наприклад, `authorizer.kubernetes.io/cel`), якщо потрібно оголосити мову умови, як у прикладі запиту [`AuthorizationConditionsReview`](#authorization-conditions-review) нижче.

_Ефект_ умови визначається типом списку, у якому вона міститься: `allowConditions`, `denyConditions` або `noOpinionConditions`. Пояснення ефектів і правил зведення `conditionsMap` до одного вердикту див. у розділі [Обчислення умови](/docs/reference/access-authn-authz/authorization/#condition-evaluation).

Умови обчислюються на етапі допуску для фактичного запиту та збережених обʼєктів. API-сервер обчислює відомі типи умов усередині процесу, коли це можливо, а в інших випадках викликає вебхук через [API AuthorizationConditionsReview](#authorization-conditions-review). Докладніше про умови, для яких потрібен зворотний виклик, див. у розділі [Вбудоване обчислення CEL](/docs/reference/access-authn-authz/authorization/#built-in-cel-evaluation).

#### Обʼєднання відповідей {#union-responses}

Коли налаштовано ланцюжок із кількох авторизаторів (наприклад, за допомогою файлу [AuthorizationConfiguration](/docs/reference/access-authn-authz/authorization/#using-configuration-file-for-authorization)) і принаймні один із них повертає умовне рішення, обʼєднана відповідь використовує `type: Union`, щоб представити дерево рішень усіх авторизаторів:

```json
{
  "apiVersion": "authorization.k8s.io/v1",
  "kind": "SubjectAccessReview",
  "status": {
    "allowed": false,
    "denied": false,
    "conditionalDecision": {
      "type": "Union",
      "union": [
        {
          "authorizerName": "privileged-check.authorizer.kubernetes.io",
          "decision": {
            "type": "NoOpinion",
            "noOpinion": {
              "reason": "користувач не є привілейованим"
            }
          }
        },
        {
          "authorizerName": "allow.example.authorizer.kubernetes.io",
          "decision": {
            "type": "ConditionsMap",
            "conditionsMap": {
              "allowConditions": [
                {
                  "id": "allow-safe-prefix",
                  "condition": "object.metadata.name.startsWith('safe-')",
                  "type": "authorizer.kubernetes.io/cel",
                  "description": "дозволяти лише ConfigMap із префіксом safe-"
                }
              ]
            }
          }
        },
        {
          "authorizerName": "rbac.authorizer.kubernetes.io",
          "decision": {
            "type": "NoOpinion",
            "noOpinion": {
              "reason": "немає відповідних правил RBAC"
            }
          }
        }
      ]
    }
  }
}
```

Масив `union` містить рішення кожного авторизатора в порядку їх налаштування в ланцюжку, що забезпечує повну прозорість процесу ухвалення рішення про авторизацію. Елементи оцінюються в цьому порядку, і перше остаточне рішення визначає результат. Повні правила наведено в розділі [Обʼєднання рішень різних авторизаторів](/docs/reference/access-authn-authz/authorization/#combining-decisions).

## API AuthorizationConditionsReview {#authorization-conditions-review}

{{< feature-state feature_gate_name="ConditionalAuthorization" >}}

Коли вебхук-авторизатор повертає умовні відповіді, Kubernetes має обчислити ці умови на етапі допуску. API-сервер Kubernetes робить це або всередині процесу, або викликаючи вебхук через API `AuthorizationConditionsReview`, як описано в розділі [Вбудоване обчислення CEL](/docs/reference/access-authn-authz/authorization/#built-in-cel-evaluation). Оскільки API-сервер може викликати вебхук для будь-якої умови, зокрема відомого типу, вебхук має вміти обчислювати кожну умову, яку він створює.

Вебхуки, що підтримують умовну авторизацію, мають реалізувати відповіді API `AuthorizationConditionsReview`. Це може бути окрема точка доступу або та сама точка доступу, що обслуговує відповіді API `SubjectAccessReview`. Користувач має налаштувати `.conditionsReview`, щоб указати правильну точку доступу.

### Формат запиту {#request-format}

API-сервер Kubernetes надсилає POST-запит `AuthorizationConditionsReview` у форматі JSON:

```json
{
  "apiVersion": "authorization.k8s.io/v1alpha1",
  "kind": "AuthorizationConditionsReview",
  "request": {
    "decision": {
      "type": "ConditionsMap",
      "conditionsMap": {
        "allowConditions": [
          {
            "id": "storage-class-restriction",
            "condition": "object.spec.storageClassName == 'dev'",
            "type": "authorizer.kubernetes.io/cel",
            "description": "Користувач може створювати PVC лише зі значенням storageClassName 'dev'"
          }
        ]
      }
    },
    "admissionRequest": {
      "uid": "705ab4f5-6393-11e8-b7cc-42010a800002",
      "requestKind": {
        "group": "",
        "version": "v1",
        "kind": "PersistentVolumeClaim"
      },
      "requestResource": {
        "group": "",
        "version": "v1",
        "resource": "persistentvolumeclaims"
      },
      "name": "my-pvc",
      "namespace": "team-a",
      "operation": "CREATE",
      "userInfo": {
        "username": "alice",
        "uid": "alice-uid-123",
        "groups": ["system:authenticated"]
      },
      "object": {
        "apiVersion": "v1",
        "kind": "PersistentVolumeClaim",
        "metadata": { "name": "my-pvc", "namespace": "team-a" },
        "spec": { "storageClassName": "dev" }
      },
      "oldObject": null,
      "options": null
    }
  }
}
```

Запит містить:

- `decision`: умовне рішення, яке потрібно обчислити:
  - `type`: тип рішення (наприклад, `ConditionsMap` або `Union`);
  - `conditionsMap`: мапа умов для обчислення, якщо тип — `ConditionsMap`.
- `admissionRequest`: поля, подібні до полів [AdmissionReview](/docs/reference/access-authn-authz/extensible-admission-controllers/#request), зокрема:
  - `uid`: унікальний ідентифікатор цього виклику. Вебхук має скопіювати його до `response.uid`, щоб API-сервер міг зіставити відповідь із запитом;
  - `requestKind`: повний тип початкового запиту до API (group, version, kind);
  - `requestResource`: повний ресурс початкового запиту до API (group, version, resource);
  - `name`: назва обʼєкта, до якого звертаються;
  - `namespace`: простір імен запиту (порожній для ресурсів рівня кластера);
  - `operation`: операція (`CREATE`, `UPDATE`, `DELETE`, `CONNECT`);
  - `userInfo`: відомості про користувача, який виконує запит (username, uid, groups);
  - `object`: обʼєкт запиту для операцій `CREATE`, `UPDATE` і `CONNECT`;
  - `oldObject`: збережений обʼєкт для операцій `UPDATE` і `DELETE`;
  - `options`: параметри, залежні від операції;
  - `dryRun`: необовʼязкове поле, яке вказує, що зміни не зберігатимуться (типово `false`).

### Формат відповіді {#response-format}

Вебхук обчислює умови та повертає остаточне рішення:

```json
{
  "apiVersion": "authorization.k8s.io/v1alpha1",
  "kind": "AuthorizationConditionsReview",
  "response": {
    "decision": {
      "type": "Allow",
      "allow": {
        "reason": "Умова 'storage-class-restriction' обчислилася як true"
      }
    },
    "uid": "705ab4f5-6393-11e8-b7cc-42010a800002"
  }
}
```

Відповідь має містити:

- `response`: результат обчислення:
  - `decision`: остаточне рішення про авторизацію після обчислення умов:
    - `type`: одне зі значень `Allow`, `Deny` або `NoOpinion`;
    - `allow`, `deny` або `noOpinion`: член рішення, що відповідає `type`; кожен із них може містити:
      - `reason`: необовʼязкове пояснення рішення;
      - `evaluationError`: необовʼязкове повідомлення про помилку обчислення;
  - `uid`: має бути скопійований із `request.admissionRequest.uid`.

Якщо під час обчислення умов сталася помилка, вебхук може повернути рішення з `evaluationError`:

```json
{
  "apiVersion": "authorization.k8s.io/v1alpha1",
  "kind": "AuthorizationConditionsReview",
  "response": {
    "decision": {
      "type": "NoOpinion",
      "noOpinion": {
        "reason": "Не вдалося обчислити умову",
        "evaluationError": "не вдалося отримати доступ до зовнішньої бази політик: тайм-аут зʼєднання"
      }
    },
    "uid": "705ab4f5-6393-11e8-b7cc-42010a800002"
  }
}
```

Поле `evaluationError` дає змогу вебхуку повідомити про некритичні помилки, що сталися під час обчислення. API-сервер усе ще може дозволити запит, якщо доступ надає інший авторизатор у ланцюжку.

Докладніше див. документацію API [SubjectAccessReview](/docs/reference/kubernetes-api/definitions/subject-access-review-v1-authorization/) і [реалізацію webhook.go](https://github.com/kubernetes/kubernetes/blob/master/staging/src/k8s.io/apiserver/plugin/pkg/authorizer/webhook/webhook.go).
