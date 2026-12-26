---
title: kuberc (v1)
content_type: tool-reference
package: kubectl.config.k8s.io/v1
auto_generated: false
---

## Типи ресурсів {#resource-types}

- [Preference](#kubectl-config-k8s-io-v1-Preference)

## `Preference` {#kubectl-config-k8s-io-v1-Preference}

<p>Preference зберігає елементи конфігураційного файла KubeRC.</p>

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>

<tr><td><code>apiVersion</code><br/>string</td><td><code>kubectl.config.k8s.io/v1</code></td></tr>
<tr><td><code>kind</code><br/>string</td><td><code>Preference</code></td></tr>

<tr><td><code>defaults</code> <B>[Обовʼязкове]</B><br/>
<a href="#kubectl-config-k8s-io-v1-CommandDefaults"><code>[]CommandDefaults</code></a>
</td>
<td>
   <p>defaults дозволяють змінювати типові значення параметрів команд. Це особливо корисно, коли користувач не хоче щоразу явно задавати параметри.</p>
</td>
</tr>
<tr><td><code>aliases</code> <B>[Обовʼязкове]</B><br/>
<a href="#kubectl-config-k8s-io-v1-AliasOverride"><code>[]AliasOverride</code></a>
</td>
<td>
   <p>aliases дозволяє визначати псевдоніми наявних команд kubectl із необовʼязковими типовими значеннями параметрів. Якщо імʼя псевдоніма збігається з вбудованою командою, вбудована команда завжди має пріоритет. Перевизначення параметрів у розділі defaults НЕ застосовуються до псевдонімів тієї самої команди. kubectl [ALIAS NAME] [USER_OPTIONS] [USER_EXPLICIT_ARGS] розгортається у:</p>
<pre><code>kubectl [COMMAND] # вбудована команда, на яку вказує псевдонім
[KUBERC_PREPEND_ARGS]
[USER_OPTIONS]
[KUBERC_OPTIONS] # решта опцій, не переданих користувачем у [USER_OPTIONS]
[USER_EXPLICIT_ARGS]
[KUBERC_APPEND_ARGS]</code></pre>
<p>Наприклад:</p>
<pre><code>- name: runx
  command: run
  options:
    - name: image
      default: nginx
  appendArgs:
    - --
    - custom-arg1
- name: getn
  command: get
  options:
    - name: output
      default: wide
  prependArgs:
    - node</code></pre>
<p>Команда &quot;kubectl runx test-pod&quot; розгортається у &quot;kubectl run --image=nginx test-pod -- custom-arg1&quot;.</p>
<p>&quot;kubectl getn control-plane-1&quot; розгортається у &quot;kubectl get node control-plane-1 --output=wide&quot;. &quot;kubectl getn control-plane-1 --output=json&quot; розгортається у &quot;kubectl get node --output=json control-plane-1&quot;.</p>
</td>
</tr>
<tr><td><code>credentialPluginPolicy</code><br/>
<a href="#kubectl-config-k8s-io-v1-CredentialPluginPolicy"><code>CredentialPluginPolicy</code></a>
</td>
<td>
   <p>credentialPluginPolicy визначає політику виконання втулків облікових даних client-go, якщо такі втулки взагалі використовуються. Значенням ПОВИННО бути одне з { &quot;&quot;, &quot;AllowAll&quot;, &quot;DenyAll&quot;, &quot;Allowlist&quot; }. Якщо політика має значення &quot;&quot;, застосовується &quot;AllowAll&quot; (для збереження зворотної сумісності). Для &quot;DenyAll&quot; жоден втулок облікових даних не запускається. Для &quot;Allowlist&quot; запускаються лише втулки, які відповідають критеріям із поля <code>credentialPluginAllowlist</code>.</p>
</td>
</tr>
<tr><td><code>credentialPluginAllowlist</code><br/>
<a href="#kubectl-config-k8s-io-v1-AllowlistEntry"><code>[]AllowlistEntry</code></a>
</td>
<td>
   <p>Allowlist — це список записів дозволених втулків. Якщо певний запис збігається, відповідний виконуваний файл може запускатися. Тобто результат є логічним АБО всіх записів allowlist. Цей список НЕ СЛІД задавати, якщо політика не має значення &quot;Allowlist&quot;.</p>
<p>Наприклад:</p>
<pre><code>credentialPluginAllowlist:
  - command: cloud-provider-plugin
  - command: /usr/local/bin/my-plugin</code></pre>
<p>У наведеному прикладі користувач дозволяє втулок облікових даних <code>cloud-provider-plugin</code> (знайдений у PATH) та втулок за точним шляхом <code>/usr/local/bin/my-plugin</code>.</p>
</td>
</tr>
</tbody>
</table>

## `AliasOverride` {#kubectl-config-k8s-io-v1-AliasOverride}

**Зʼявляється в:**

- [Preference](#kubectl-config-k8s-io-v1-Preference)

<p>AliasOverride зберігає визначення псевдонімів.</p>

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>

<tr><td><code>name</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>name — це імʼя псевдоніма, яке може містити лише літери алфавіту. Якщо імʼя псевдоніма збігається з вбудованою командою, буде використано вбудовану команду.</p>
</td>
</tr>
<tr><td><code>command</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>command — це окрема команда або набір команд для виконання, наприклад &quot;set env&quot; або &quot;create&quot;.</p>
</td>
</tr>
<tr><td><code>prependArgs</code> <B>[Обовʼязкове]</B><br/>
<code>[]string</code>
</td>
<td>
   <p>prependArgs зберігає аргументи, наприклад імена ресурсів. Ці аргументи вставляються після імені псевдоніма.</p>
</td>
</tr>
<tr><td><code>appendArgs</code> <B>[Обовʼязкове]</B><br/>
<code>[]string</code>
</td>
<td>
   <p>appendArgs зберігає аргументи, наприклад імена ресурсів. Ці аргументи додаються до USER_ARGS.</p>
</td>
</tr>
<tr><td><code>options</code> <B>[Обовʼязкове]</B><br/>
<a href="#kubectl-config-k8s-io-v1-CommandOptionDefault"><code>[]CommandOptionDefault</code></a>
</td>
<td>
   <p>options призначено для зберігання визначень параметрів псевдоніма. options змінює лише типові значення параметрів; якщо користувач явно передає значення, використовується явно задане значення.</p>
</td>
</tr>
</tbody>
</table>

## `AllowlistEntry` {#kubectl-config-k8s-io-v1-AllowlistEntry}

**Зʼявляється в:**

- [Preference](#kubectl-config-k8s-io-v1-Preference)

<p>AllowlistEntry — це запис у allowlist. Для кожного елемента allowlist принаймні одне поле має бути непорожнім. Структура з усіма порожніми полями вважається помилкою конфігурації. Кожне поле є критерієм виконання. Якщо вказано кілька полів, мають бути виконані критерії всіх цих полів. Тобто результат окремого запису є логічним ТА всіх перевірок, що відповідають указаним полям цього запису.</p>

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>
<tr><td><code>command</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>Зіставлення команд відбувається так: абсолютний шлях до втулка й до імені у записі списку дозволених спочатку визначаються за допомогою <code>exec.LookPath</code>. Цю функцію викликають для обох значень, а отримані рядки мають збігатися. Якщо виклик <code>exec.LookPath</code> повертає помилку, перевірка <code>Command</code> вважається невдалою.</p>
</td>
</tr>
</tbody>
</table>

## `CommandDefaults` {#kubectl-config-k8s-io-v1-CommandDefaults}

**Зʼявляється в:**

- [Preference](#kubectl-config-k8s-io-v1-Preference)

<p>CommandDefaults зберігає команди та повʼязані з ними типові значення параметрів.</p>

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>

<tr><td><code>command</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>command відноситься до команди, для параметра якої змінено типове значення.</p>
</td>
</tr>
<tr><td><code>options</code> <B>[Обовʼязкове]</B><br/>
<a href="#kubectl-config-k8s-io-v1-CommandOptionDefault"><code>[]CommandOptionDefault</code></a>
</td>
<td>
   <p>options — це список параметрів із різними типовими значеннями.</p>
</td>
</tr>
</tbody>
</table>

## `CommandOptionDefault` {#kubectl-config-k8s-io-v1-CommandOptionDefault}

**Зʼявляється в:**

- [AliasOverride](#kubectl-config-k8s-io-v1-AliasOverride)

- [CommandDefaults](#kubectl-config-k8s-io-v1-CommandDefaults)

<p>CommandOptionDefault зберігає імʼя та вказане типове значення параметра.</p>

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>

<tr><td><code>name</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>Назва параметра (повна форма, без дефісів).</p>
</td>
</tr>
<tr><td><code>default</code> <B>[Обовʼязкове]</B><br/>
<code>string</code>
</td>
<td>
   <p>Типове значення у форматі рядка. kubectl розбере його і перетворить на сумісне значення параметра.</p>
</td>
</tr>
</tbody>
</table>

## `CredentialPluginPolicy` {#kubectl-config-k8s-io-v1-CredentialPluginPolicy}

(Аліас `string`)

**Зʼявляється в:**

- [Preference](#kubectl-config-k8s-io-v1-Preference)

<p>CredentialPluginPolicy визначає політику виконання втулків облікових даних client-go, якщо такі втулки взагалі використовуються. Значенням ПОВИННО бути одне з { &quot;&quot;, &quot;AllowAll&quot;, &quot;DenyAll&quot;, &quot;Allowlist&quot; }. Якщо політика має значення &quot;&quot;, застосовується &quot;AllowAll&quot; (для збереження зворотної сумісності). Для &quot;DenyAll&quot; жоден втулок облікових даних не запускається. Для &quot;Allowlist&quot; запускаються лише втулки, які відповідають критеріям із поля <code>credentialPluginAllowlist</code>. Якщо політика не має значення <code>Allowlist</code>, але <code>credentialPluginAllowlist</code> надано, це вважається помилкою конфігурації.</p>
