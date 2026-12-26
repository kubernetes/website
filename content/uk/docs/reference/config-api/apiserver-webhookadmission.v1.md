---
title: WebhookAdmission Configuration (v1)
content_type: tool-reference
package: apiserver.config.k8s.io/v1
auto_generated: false
---

Пакунок v1 — це версія v1 API.

## Типи ресурсів {#resource-types}

- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)

## `WebhookAdmission` {#apiserver-config-k8s-io-v1-WebhookAdmission}

WebhookAdmission надає конфігурацію для контролера допуску на основі вебхуків.

<table class="table">
<thead><tr><th width="30%">Поле</th><th>Опис</th></tr></thead>
<tbody>
<tr><td><code>apiVersion</code><br/>string</td><td><code>apiserver.config.k8s.io/v1</code></td></tr>
<tr><td><code>kind</code><br/>string</td><td><code>WebhookAdmission</code></td></tr>
<tr><td><code>kubeConfigFile</code> <b>[Обовʼязкове]</b><br/>
<code>string</code>
</td>
<td>
   <p>KubeConfigFile — це шлях до файлу kubeconfig.</p>
</td>
</tr>
<tr><td><code>staticManifestsDir</code><br/>
<code>string</code>
</td>
<td>
   <p>StaticManifestsDir — це шлях до теки зі статичними конфігураціями вебхуків, які завантажуються під час запуску. Читаються файли з розширеннями .yaml, .yml і .json. Підтримуються лише ресурси ValidatingWebhookConfiguration та MutatingWebhookConfiguration версії API admissionregistration.k8s.io/v1. Для використання цього поля потрібно ввімкнути функціональну можливість ManifestBasedAdmissionControlConfig.</p>
</td>
</tr>
<tr><td><code>staticOrder</code><br/>
<a href="#apiserver-config-k8s-io-v1-StaticOrder"><code>StaticOrder</code></a>
</td>
<td>
   <p>StaticOrder визначає, де розміщуються вебхуки, завантажені з staticManifestsDir, відносно вебхуків, отриманих з API. Мутаційні вебхуки викликаються послідовно, тому це поле визначає порядок, у якому вони спостерігають за обʼєктом і змінюють його.</p>
   <p>Допустимі значення:</p>
   <ul>
     <li>&quot;StaticFirst&quot; — вебхуки з маніфестів виконуються перед усіма вебхуками, зареєстрованими через API;</li>
     <li>&quot;StaticLast&quot; — після всіх вебхуків, зареєстрованих через API;</li>
     <li>&quot;ByName&quot; — вебхуки з маніфестів і API чергуються та стабільно сортуються разом за назвою конфігурації, до якої вони належать; саме так вебхуки, зареєстровані через API, уже впорядковуються між собою.</li>
   </ul>
   <p>Порожнє значення означає &quot;StaticFirst&quot; і зберігає попередню поведінку. Значення &quot;StaticFirst&quot; гарантує, що вебхуки з маніфестів побачать обʼєкт раніше за всі вебхуки, зареєстровані через API. Значення &quot;StaticLast&quot; і &quot;ByName&quot; не гарантують цього: вебхук, зареєстрований будь-яким користувачем із правом запису до <code>mutatingwebhookconfigurations</code>, може змінити обʼєкт першим. Поле можна задати лише разом із staticManifestsDir. Це поле враховується лише втулком <code>MutatingAdmissionWebhook</code>. Для втулка <code>ValidatingAdmissionWebhook</code> будь-яке значення, крім &quot;StaticFirst&quot;, є помилкою конфігурації, оскільки перевірні вебхуки обробляються паралельно для того самого обʼєкта й не можуть залежати від порядку. Для використання цього поля потрібно ввімкнути функціональну можливість <code>ManifestBasedAdmissionControlConfig</code>.</p>
</td>
</tr>
</tbody>
</table>

## `StaticOrder` {#apiserver-config-k8s-io-v1-StaticOrder}

(Аліас `string`)

**Зʼявляється в:**

- [WebhookAdmission](#apiserver-config-k8s-io-v1-WebhookAdmission)

<p>StaticOrder визначає розташування вебхуків із маніфестів відносно вебхуків, отриманих з API.</p>
