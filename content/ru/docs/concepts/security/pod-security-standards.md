---
title: Стандарты безопасности подов
description: >
  Подробный обзор уровней политик, определённых в стандартах безопасности подов.
content_type: concept
weight: 15
---

<!-- overview -->

Стандарты безопасности подов (Pod Security Standards) определяют три _политики_, которые в целом охватывают весь
спектр безопасности. Эти политики _накопительные_: они варьируются от очень разрешительной до очень строгой.
В этом руководстве описаны требования каждой политики.

| Профиль | Описание |
| ------ | ----------- |
| <strong style="white-space: nowrap">Privileged</strong> | Политика без ограничений, которая даёт максимально широкий уровень прав. Эта политика допускает известные способы повышения привилегий. |
| <strong style="white-space: nowrap">Baseline</strong> | Минимально ограничивающая политика, которая предотвращает известные способы повышения привилегий. Разрешает конфигурацию пода по умолчанию (с минимумом заданных параметров). |
| <strong style="white-space: nowrap">Restricted</strong> | Строго ограничивающая политика, которая следует актуальным рекомендациям по усилению защиты подов. |

<!-- body -->

## Описание профилей {#profile-details}

### Privileged {#privileged}

**Политика _Privileged_ намеренно открыта и полностью лишена ограничений.** Такая политика обычно
предназначена для системных и инфраструктурных рабочих нагрузок, которыми управляют привилегированные доверенные пользователи.

Политика Privileged определяется отсутствием ограничений. Под, к которому применяется политика
безопасности Privileged, может обходить обычные механизмы изоляции контейнеров.
Например, можно создать под с доступом к сети хоста узла.

### Baseline {#baseline}

**Политика _Baseline_ нацелена на простоту внедрения для типичных контейнеризированных рабочих нагрузок
и при этом предотвращает известные способы повышения привилегий.** Эта политика предназначена для операторов приложений и
разработчиков некритичных приложений. Следующие меры контроля должны
применяться или запрещаться:

{{< note >}}
В этой таблице подстановочный знак (`*`) обозначает все элементы списка. Например,
`spec.containers[*].securityContext` обозначает объект Security Context для _всех заданных
контейнеров_. Если хотя бы один из перечисленных контейнеров не соответствует требованиям, весь под
не пройдёт проверку.
{{< /note >}}

<table>
	<caption style="display:none">Спецификация политики Baseline</caption>
	<tbody>
		<tr>
			<th>Мера контроля</th>
			<th>Политика</th>
		</tr>
		<tr>
			<td style="white-space: nowrap">HostProcess</td>
			<td>
				<p>Поды Windows позволяют запускать <a href="/docs/tasks/configure-pod-container/create-hostprocess-pod">контейнеры HostProcess</a>, которые дают привилегированный доступ к хост-машине Windows. В политике Baseline привилегированный доступ к хосту запрещён. {{< feature-state for_k8s_version="v1.26" state="stable" >}}</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.windowsOptions.hostProcess</code></li>
					<li><code>spec.containers[*].securityContext.windowsOptions.hostProcess</code></li>
					<li><code>spec.initContainers[*].securityContext.windowsOptions.hostProcess</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.windowsOptions.hostProcess</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>false</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Пространства имён хоста</td>
			<td>
				<p>Совместное использование пространств имён хоста должно быть запрещено.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.hostNetwork</code></li>
					<li><code>spec.hostPID</code></li>
					<li><code>spec.hostIPC</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>false</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Привилегированные контейнеры</td>
			<td>
				<p>Привилегированные поды отключают большинство механизмов безопасности и должны быть запрещены.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.privileged</code></li>
					<li><code>spec.initContainers[*].securityContext.privileged</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.privileged</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>false</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Capabilities</td>
			<td>
				<p>Добавление capabilities помимо перечисленных ниже должно быть запрещено.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.capabilities.add</code></li>
					<li><code>spec.initContainers[*].securityContext.capabilities.add</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.capabilities.add</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>AUDIT_WRITE</code></li>
					<li><code>CHOWN</code></li>
					<li><code>DAC_OVERRIDE</code></li>
					<li><code>FOWNER</code></li>
					<li><code>FSETID</code></li>
					<li><code>KILL</code></li>
					<li><code>MKNOD</code></li>
					<li><code>NET_BIND_SERVICE</code></li>
					<li><code>SETFCAP</code></li>
					<li><code>SETGID</code></li>
					<li><code>SETPCAP</code></li>
					<li><code>SETUID</code></li>
					<li><code>SYS_CHROOT</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Тома HostPath</td>
			<td>
				<p>Тома HostPath должны быть запрещены.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.volumes[*].hostPath</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Порты хоста</td>
			<td>
				<p>HostPort следует полностью запретить (рекомендуется) или ограничить известным списком</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].ports[*].hostPort</code></li>
					<li><code>spec.initContainers[*].ports[*].hostPort</code></li>
					<li><code>spec.ephemeralContainers[*].ports[*].hostPort</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li>Известный список (не поддерживается встроенным <a href="/docs/concepts/security/pod-security-admission/">контроллером Pod Security Admission</a>)</li>
					<li><code>0</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td>Проверки и хуки жизненного цикла с полем Host (v1.34+)</td>
			<td>
				<p>Поле Host в проверках (probes) и хуках жизненного цикла должно быть запрещено.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].livenessProbe.httpGet.host</code></li>
					<li><code>spec.containers[*].readinessProbe.httpGet.host</code></li>
					<li><code>spec.containers[*].startupProbe.httpGet.host</code></li>
					<li><code>spec.containers[*].livenessProbe.tcpSocket.host</code></li>
					<li><code>spec.containers[*].readinessProbe.tcpSocket.host</code></li>
					<li><code>spec.containers[*].startupProbe.tcpSocket.host</code></li>
					<li><code>spec.containers[*].lifecycle.postStart.tcpSocket.host</code>
					<li><code>spec.containers[*].lifecycle.preStop.tcpSocket.host</code>
					<li><code>spec.containers[*].lifecycle.postStart.httpGet.host</code></li>
					<li><code>spec.containers[*].lifecycle.preStop.httpGet.host</code></li>
					<li><code>spec.initContainers[*].livenessProbe.httpGet.host</code></li>
					<li><code>spec.initContainers[*].readinessProbe.httpGet.host</code></li>
					<li><code>spec.initContainers[*].startupProbe.httpGet.host</code></li>
					<li><code>spec.initContainers[*].livenessProbe.tcpSocket.host</code></li>
					<li><code>spec.initContainers[*].readinessProbe.tcpSocket.host</code></li>
					<li><code>spec.initContainers[*].startupProbe.tcpSocket.host</code></li>
					<li><code>spec.initContainers[*].lifecycle.postStart.tcpSocket.host</code>
					<li><code>spec.initContainers[*].lifecycle.preStop.tcpSocket.host</code>
					<li><code>spec.initContainers[*].lifecycle.postStart.httpGet.host</code></li>
					<li><code>spec.initContainers[*].lifecycle.preStop.httpGet.host</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li>""</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">AppArmor</td>
			<td>
				<p>На поддерживаемых хостах по умолчанию применяется профиль AppArmor <code>RuntimeDefault</code>. Политика Baseline должна запрещать переопределение или отключение профиля AppArmor по умолчанию либо ограничивать переопределения допустимым набором профилей.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.appArmorProfile.type</code></li>
					<li><code>spec.containers[*].securityContext.appArmorProfile.type</code></li>
					<li><code>spec.initContainers[*].securityContext.appArmorProfile.type</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.appArmorProfile.type</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>RuntimeDefault</code></li>
					<li><code>Localhost</code></li>
				</ul>
				<hr />
				<ul>
					<li><code>metadata.annotations["container.apparmor.security.beta.kubernetes.io/*"]</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>runtime/default</code></li>
					<li><code>localhost/*</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">SELinux</td>
			<td>
				<p>Установка типа SELinux ограничена, а задание собственного пользователя или роли SELinux запрещено.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.seLinuxOptions.type</code></li>
					<li><code>spec.containers[*].securityContext.seLinuxOptions.type</code></li>
					<li><code>spec.initContainers[*].securityContext.seLinuxOptions.type</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.seLinuxOptions.type</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/""</li>
					<li><code>container_t</code></li>
					<li><code>container_init_t</code></li>
					<li><code>container_kvm_t</code></li>
					<li><code>container_engine_t</code> (since Kubernetes 1.31)</li>
				</ul>
				<hr />
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.seLinuxOptions.user</code></li>
					<li><code>spec.containers[*].securityContext.seLinuxOptions.user</code></li>
					<li><code>spec.initContainers[*].securityContext.seLinuxOptions.user</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.seLinuxOptions.user</code></li>
					<li><code>spec.securityContext.seLinuxOptions.role</code></li>
					<li><code>spec.containers[*].securityContext.seLinuxOptions.role</code></li>
					<li><code>spec.initContainers[*].securityContext.seLinuxOptions.role</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.seLinuxOptions.role</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/""</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Тип монтирования <code>/proc</code></td>
			<td>
				<p>Маски <code>/proc</code> по умолчанию настроены так, чтобы уменьшить поверхность атаки, и их использование должно быть обязательным.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.procMount</code></li>
					<li><code>spec.initContainers[*].securityContext.procMount</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.procMount</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>Default</code></li>
				</ul>
			</td>
		</tr>
		<tr>
  			<td>Seccomp</td>
  			<td>
  				<p>Профиль seccomp не должен явно иметь значение <code>Unconfined</code>.</p>
  				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.seccompProfile.type</code></li>
					<li><code>spec.containers[*].securityContext.seccompProfile.type</code></li>
					<li><code>spec.initContainers[*].securityContext.seccompProfile.type</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.seccompProfile.type</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>RuntimeDefault</code></li>
					<li><code>Localhost</code></li>
				</ul>
  			</td>
  		</tr>
		<tr>
			<td style="white-space: nowrap">Sysctls</td>
			<td>
				<p>Sysctl могут отключать механизмы безопасности или влиять на все контейнеры на хосте, поэтому их следует запретить, кроме разрешённого «безопасного» подмножества. Sysctl считается безопасным, если он ограничен пространством имён контейнера или пода и изолирован от других подов или процессов на том же узле.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.sysctls[*].name</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>kernel.shm_rmid_forced</code></li>
					<li><code>net.ipv4.ip_local_port_range</code></li>
					<li><code>net.ipv4.ip_unprivileged_port_start</code></li>
					<li><code>net.ipv4.tcp_syncookies</code></li>
					<li><code>net.ipv4.ping_group_range</code></li>
					<li><code>net.ipv4.ip_local_reserved_ports</code> (since Kubernetes 1.27)</li>
					<li><code>net.ipv4.tcp_keepalive_time</code> (since Kubernetes 1.29)</li>
					<li><code>net.ipv4.tcp_fin_timeout</code> (since Kubernetes 1.29)</li>
					<li><code>net.ipv4.tcp_keepalive_intvl</code> (since Kubernetes 1.29)</li>
					<li><code>net.ipv4.tcp_keepalive_probes</code> (since Kubernetes 1.29)</li>
					<li><code>net.ipv4.tcp_rmem</code> (since Kubernetes 1.32)</li>
					<li><code>net.ipv4.tcp_wmem</code> (since Kubernetes 1.32)</li>
					<li><code>net.ipv4.tcp_slow_start_after_idle</code> (since Kubernetes 1.37)</li>
					<li><code>net.ipv4.tcp_notsent_lowat</code> (since Kubernetes 1.37)</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>

### Restricted {#restricted}

**Политика _Restricted_ нацелена на применение актуальных рекомендаций по усилению защиты подов
ценой некоторой потери совместимости.** Она предназначена для операторов и разработчиков приложений,
критичных с точки зрения безопасности, а также для пользователей с низким уровнем доверия. Следующие меры контроля должны
применяться или запрещаться:

{{< note >}}
В этой таблице подстановочный знак (`*`) обозначает все элементы списка. Например,
`spec.containers[*].securityContext` обозначает объект Security Context для _всех заданных
контейнеров_. Если хотя бы один из перечисленных контейнеров не соответствует требованиям, весь под
не пройдёт проверку.
{{< /note >}}

<table>
	<caption style="display:none">Спецификация политики Restricted</caption>
	<tbody>
		<tr>
			<td><strong>Мера контроля</strong></td>
			<td><strong>Политика</strong></td>
		</tr>
		<tr>
			<td colspan="2"><em>Всё из политики Baseline</em></td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Типы томов</td>
			<td>
				<p>Политика Restricted разрешает только следующие типы томов.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.volumes[*]</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				Каждый элемент списка <code>spec.volumes[*]</code> должен задавать одно из следующих полей с ненулевым значением:
				<ul>
					<li><code>spec.volumes[*].configMap</code></li>
					<li><code>spec.volumes[*].csi</code></li>
					<li><code>spec.volumes[*].downwardAPI</code></li>
					<li><code>spec.volumes[*].emptyDir</code></li>
					<li><code>spec.volumes[*].ephemeral</code></li>
					<li><code>spec.volumes[*].persistentVolumeClaim</code></li>
					<li><code>spec.volumes[*].projected</code></li>
					<li><code>spec.volumes[*].secret</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Повышение привилегий (v1.8+)</td>
			<td>
				<p>Повышение привилегий (например, через режим файла set-user-ID или set-group-ID) должно быть запрещено. <em>Начиная с v1.25 <a href="#os-specific-policy-controls">это политика только для Linux</a> <code>(spec.os.name != windows)</code></em></p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.allowPrivilegeEscalation</code></li>
					<li><code>spec.initContainers[*].securityContext.allowPrivilegeEscalation</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.allowPrivilegeEscalation</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li><code>false</code></li>
				</ul>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Запуск не от root</td>
			<td>
				<p>Контейнеры обязательно должны запускаться от имени пользователей, отличных от root.</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.runAsNonRoot</code></li>
					<li><code>spec.containers[*].securityContext.runAsNonRoot</code></li>
					<li><code>spec.initContainers[*].securityContext.runAsNonRoot</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.runAsNonRoot</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li><code>true</code></li>
				</ul>
				<small>
					Поля контейнера могут быть не заданы/<code>nil</code>, если на уровне пода
					поле <code>spec.securityContext.runAsNonRoot</code> имеет значение <code>true</code>.
				</small>
			</td>
		</tr>
		<tr>
			<td style="white-space: nowrap">Запуск от пользователя, отличного от root (v1.23+)</td>
			<td>
				<p>Контейнеры не должны задавать <tt>runAsUser</tt> равным 0</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.runAsUser</code></li>
				    <li><code>spec.containers[*].securityContext.runAsUser</code></li>
					<li><code>spec.initContainers[*].securityContext.runAsUser</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.runAsUser</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>любое ненулевое значение</li>
					<li><code>undefined/null</code></li>
				</ul>
			</td>
		</tr>
		<tr>
  			<td style="white-space: nowrap">Seccomp (v1.19+)</td>
  			<td>
  				<p>Профиль seccomp должен быть явно задан одним из допустимых значений. Запрещены и профиль <code>Unconfined</code>, и <em>отсутствие</em> профиля. <em>Начиная с v1.25 <a href="#os-specific-policy-controls">это политика только для Linux</a> <code>(spec.os.name != windows)</code></em></p>
  				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.securityContext.seccompProfile.type</code></li>
					<li><code>spec.containers[*].securityContext.seccompProfile.type</code></li>
					<li><code>spec.initContainers[*].securityContext.seccompProfile.type</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.seccompProfile.type</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li><code>RuntimeDefault</code></li>
					<li><code>Localhost</code></li>
				</ul>
				<small>
					Поля контейнера могут быть не заданы/<code>nil</code>, если на уровне пода
					поле <code>spec.securityContext.seccompProfile.type</code> задано соответствующим образом.
					И наоборот, поле на уровне пода может быть не задано/<code>nil</code>, если заданы поля
					на уровне _всех_ контейнеров.
				</small>
  			</td>
  		</tr>
		  <tr>
			<td style="white-space: nowrap">Capabilities (v1.22+)</td>
			<td>
				<p>
					Контейнеры должны сбрасывать <code>ALL</code> capabilities, и им разрешено добавлять обратно только
 					capability <code>NET_BIND_SERVICE</code>. <em>Начиная с v1.25 <a href="#os-specific-policy-controls">это политика только для Linux</a> <code>(.spec.os.name != "windows")</code></em>
				</p>
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.capabilities.drop</code></li>
					<li><code>spec.initContainers[*].securityContext.capabilities.drop</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.capabilities.drop</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Любой список capabilities, который включает <code>ALL</code></li>
				</ul>
				<hr />
				<p><strong>Ограничиваемые поля</strong></p>
				<ul>
					<li><code>spec.containers[*].securityContext.capabilities.add</code></li>
					<li><code>spec.initContainers[*].securityContext.capabilities.add</code></li>
					<li><code>spec.ephemeralContainers[*].securityContext.capabilities.add</code></li>
				</ul>
				<p><strong>Допустимые значения</strong></p>
				<ul>
					<li>Не задано/nil</li>
					<li><code>NET_BIND_SERVICE</code></li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>

## Реализация политик {#policy-instantiation}

Отделение определения политики от её реализации позволяет иметь общее понимание и
единый язык описания политик во всех кластерах независимо от механизма их
применения.

По мере развития механизмов они будут описаны ниже для каждой политики. Способы применения
отдельных политик здесь не определяются.

[**Контроллер Pod Security Admission**](/docs/concepts/security/pod-security-admission/)

- {{< example file="security/podsecurity-privileged.yaml" >}}Пространство имён Privileged{{< /example >}}
- {{< example file="security/podsecurity-baseline.yaml" >}}Пространство имён Baseline{{< /example >}}
- {{< example file="security/podsecurity-restricted.yaml" >}}Пространство имён Restricted{{< /example >}}

### Альтернативы {#alternatives}

{{% thirdparty-content %}}

В экосистеме Kubernetes разрабатываются и другие способы применения политик, например:

- [Kubewarden](https://github.com/kubewarden)
- [Kyverno](https://kyverno.io/policies)
- [OPA Gatekeeper](https://github.com/open-policy-agent/gatekeeper)

## Поле операционной системы пода {#pod-os-field}

Kubernetes позволяет использовать узлы под управлением Linux или Windows. В одном кластере можно
сочетать узлы обоих типов.
Windows в Kubernetes имеет ряд ограничений и отличий от рабочих нагрузок
на основе Linux. В частности, многие поля `securityContext` пода
[не действуют в Windows](/docs/concepts/windows/intro/#compatibility-v1-pod-spec-containers-securitycontext).

{{< note >}}
Kubelet версий до v1.24 не учитывает поле операционной системы пода, поэтому если в кластере есть узлы версий ниже v1.24, политики Restricted следует закрепить на версии до v1.25.
{{< /note >}}

### Изменения стандарта безопасности подов Restricted {#restricted-pod-security-standard-changes}
Ещё одно важное изменение в Kubernetes v1.25: политика _Restricted_
теперь использует поле `pod.spec.os.name`. В зависимости от имени ОС некоторые политики, специфичные
для определённой ОС, могут быть ослаблены для другой ОС.

#### Меры контроля политик, зависящие от ОС {#os-specific-policy-controls}
Ограничения следующих мер контроля обязательны, только если `.spec.os.name` не равно `windows`:
- Повышение привилегий
- Seccomp
- Linux capabilities

## Пространства имён пользователей {#user-namespaces}

Пространства имён пользователей (user namespaces) — это функциональность только для Linux, позволяющая запускать рабочие нагрузки с
повышенной изоляцией. Их взаимодействие со стандартами безопасности подов описано в
[документации](/docs/concepts/workloads/pods/user-namespaces#integration-with-pod-security-admission-checks) для подов, использующих пространства имён пользователей.

## Часто задаваемые вопросы {#faq}

### Почему нет профиля между Privileged и Baseline? {#why-isn-t-there-a-profile-between-privileged-and-baseline}

Три описанных здесь профиля образуют чёткую линейную последовательность от наиболее безопасного (Restricted) до наименее
безопасного (Privileged) и охватывают широкий набор рабочих нагрузок. Привилегии сверх политики Baseline
обычно сильно зависят от приложения, поэтому стандартного профиля для этой
ниши нет. Это не значит, что в таком случае всегда следует использовать профиль Privileged: политики
в этой области нужно определять для каждого случая отдельно.

SIG Auth может пересмотреть эту позицию в будущем, если появится явная потребность в других профилях.

### Чем профиль безопасности отличается от контекста безопасности? {#what-s-the-difference-between-a-security-profile-and-a-security-context}

[Контексты безопасности](/docs/tasks/configure-pod-container/security-context/) (Security Context) настраивают поды и
контейнеры во время выполнения. Контексты безопасности задаются в спецификациях пода и контейнеров
в манифесте пода и представляют собой параметры для среды выполнения контейнеров.

Профили безопасности — это механизмы управляющего слоя для применения определённых настроек в Security Context,
а также других связанных параметров вне Security Context. С июля 2021 года
[политики безопасности подов (Pod Security Policies)](/docs/concepts/security/pod-security-policy/) объявлены устаревшими в пользу
встроенного [контроллера Pod Security Admission](/docs/concepts/security/pod-security-admission/).


### Как насчёт изолированных (sandboxed) подов? {#what-about-sandboxed-pods}

Сейчас нет стандарта API, который определял бы, считается ли под изолированным (sandboxed)
или нет. Изолированные поды можно распознать по использованию изолированной среды выполнения (например, gVisor или Kata
Containers), но стандартного определения изолированной среды выполнения нет.

Изолированным рабочим нагрузкам может требоваться иная защита, чем остальным. Например, необходимость
ограничивать привилегированные права снижается, когда рабочая нагрузка изолирована от ядра
хоста. Это позволяет изолировать даже рабочие нагрузки, которым нужны повышенные права.

Кроме того, защита изолированных рабочих нагрузок сильно зависит от способа
изоляции. Поэтому единого рекомендуемого профиля для всех изолированных рабочих нагрузок нет.
