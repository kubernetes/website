---
title: kube-proxy
content_type: tool-reference
weight: 30
auto_generated: false
description: >-

---

## {{% heading "synopsis" %}}

Мережевий проксі Kubernetes працює на кожному вузлі. Він відображає обʼєкти Service, визначені в API Kubernetes, на кожному вузлі й може пересилати потоки TCP, UDP та SCTP напряму або циклічно пересилати TCP-, UDP- і SCTP-трафік між набором бекендів. Наразі кластерні IP-адреси й порти Service можна знайти за допомогою змінних середовища, сумісних із Docker links, у яких вказано порти, відкриті проксі для Service. Необовʼязкова надбудова забезпечує DNS кластера для цих кластерних IP-адрес. Щоб налаштувати проксі, користувач має створити Service через API-сервер.

```shell
kube-proxy [flags]
```

## {{% heading "options" %}}

<table style="width: 100%; table-layout: fixed;">
   <colgroup>
      <col span="1" style="width: 10px;" />
      <col span="1" />
   </colgroup>
   <tbody>
      <tr>
         <td colspan="2">--add_dir_header</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, додає теку файлу до заголовка повідомлень логу</p></td>
      </tr>
      <tr>
         <td colspan="2">--alsologtostderr</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Записувати логи до stderr, а також у файли (не має ефекту, якщо -logtostderr=true).</p></td>
      </tr>
      <tr>
         <td colspan="2">--alsologtostderrthreshold int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Логи з рівнем важливості, що дорівнює або перевищує цей поріг, виводяться до stderr, якщо -alsologtostderr=true (не має ефекту, якщо -logtostderr=true).</p></td>
      </tr>
      <tr>
         <td colspan="2">--bind-address string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 0.0.0.0</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Перевизначає основну IP-адресу вузла, яку використовує kube-proxy. Назва прапорця є історичною: kube-proxy насправді не привʼязує до цієї IP-адреси жодних сокетів. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--bind-address-hard-fail</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, kube-proxy вважатиме помилку привʼязування до порту фатальною та завершить роботу.</p></td>
      </tr>
      <tr>
         <td colspan="2">--cleanup</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено значення true, kube-proxy очистить правила iptables та IPVS і завершить роботу.</p></td>
      </tr>
      <tr>
         <td colspan="2">--cluster-cidr string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Діапазон CIDR для Podʼів у кластері. (Для двостекових кластерів це може бути пара діапазонів CIDR, розділених комами). Коли --detect-local-mode має значення ClusterCIDR, kube-proxy вважатиме трафік локальним, якщо IP-адреса його джерела знаходиться в цьому діапазоні. (В іншому випадку він не використовується.) Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу конфігурації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--config-sync-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 15m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал оновлення конфігурації з API-сервера. Має бути більшим за 0.</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-max-per-core int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 32768</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість NAT-зʼєднань для відстеження на одне ядро процесора (0 — залишити ліміт як є і ігнорувати conntrack-min).</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-min int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 131072</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальна кількість записів conntrack для розподілу, незалежно від conntrack-max-per-core (встановіть conntrack-max-per-core=0, щоб залишити обмеження без змін).</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-tcp-be-liberal</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Увімкніть ліберальний режим відстеження TCP-пакетів, встановивши nf_conntrack_tcp_be_liberal у 1</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-tcp-timeout-close-wait duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1h0m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Таймаут NAT для TCP-зʼєднань у стані CLOSE_WAIT</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-tcp-timeout-established duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 24h0m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут простою для встановлених TCP-зʼєднань (0 — залишити як є)</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-udp-timeout duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут очікування для UDP-зʼєднань без відповіді (0 — залишити як є)</p></td>
      </tr>
      <tr>
         <td colspan="2">--conntrack-udp-timeout-stream duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут простою для ASSURED UDP-зʼєднань (0 — залишити як є)</p></td>
      </tr>
      <tr>
         <td colspan="2">--detect-local-mode LocalMode</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Режим для виявлення локального трафіку. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--feature-gates &lt;розділені комами пари 'key=True|False'&gt;</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Набір пар key=value, що керують функціональними можливостями альфа- та експериментального рівнів. Можливі варіанти:<br/>
         APIResponseCompression=true|false (BETA - default=true)<br/>
         APIServerIdentity=true|false (BETA - default=true)<br/>
         APIServerWebhookAuthenticationToken=true|false (ALPHA - default=false)<br/>
         APIServingWithRoutine=true|false (ALPHA - default=false)<br/>
         AllAlpha=true|false (ALPHA - default=false)<br/>
         AllBeta=true|false (BETA - default=false)<br/>
         AllocatorPoolBufferCap=true|false (BETA - default=true)<br/>
         AllowParsingUserUIDFromCertAuth=true|false (BETA - default=true)<br/>
         AllowUnsafeMalformedObjectDeletion=true|false (BETA - default=true)<br/>
         AtomicFIFO=true|false (BETA - default=true)<br/>
         AtomicWriteVolumeUserFields=true|false (BETA - default=true)<br/>
         CBORServingAndStorage=true|false (ALPHA - default=false)<br/>
         CPUManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         CPUManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         CRDObservedGenerationTracking=true|false (BETA - default=true)<br/>
         CRIListStreaming=true|false (BETA - default=true)<br/>
         CSIControllerGetNodeInfo=true|false (ALPHA - default=false)<br/>
         CSIGlobalMountReconstruction=true|false (ALPHA - default=false)<br/>
         CSIVolumeHealth=true|false (ALPHA - default=false)<br/>
         CertificateSigningRequestMLDSA=true|false (BETA - default=false), or CertificateSigningRequestMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         CgroupNamespacesSupport=true|false (ALPHA - default=false)<br/>
         CgroupOptions=true|false (ALPHA - default=false)<br/>
         ClearingNominatedNodeNameAfterBinding=true|false (BETA - default=true)<br/>
         ClientsAllowCARotation=true|false (BETA - default=true)<br/>
         ClientsAllowCBOR=true|false (ALPHA - default=false)<br/>
         ClientsAllowConnectionPool=true|false (BETA - default=true)<br/>
         ClientsAllowConnectionPoolFailureAvoidance=true|false (BETA - default=true)<br/>
         ClientsAllowTLSCacheGC=true|false (BETA - default=true)<br/>
         ClientsPreferCBOR=true|false (ALPHA - default=false)<br/>
         CloudControllerManagerWatchBasedRoutesReconciliation=true|false (BETA - default=false)<br/>
         CloudControllerManagerWebhook=true|false (ALPHA - default=false)<br/>
         CloudNodeAdditionalLabelsReconciliation=true|false (ALPHA - default=false)<br/>
         ComponentFlagz=true|false (BETA - default=true)<br/>
         ComponentStatusz=true|false (BETA - default=true)<br/>
         CompositePodGroup=true|false (BETA - default=false)<br/>
         ConcurrentWatchObjectDecode=true|false (BETA - default=true)<br/>
         ConditionalAuthorization=true|false (ALPHA - default=false)<br/>
         ConsistentGetFromCache=true|false (BETA - default=true)<br/>
         ConsistentListFromCacheSkipTimeoutFallback=true|false (ALPHA - default=false)<br/>
         ConstrainedImpersonation=true|false (BETA - default=true)<br/>
         ContainerCheckpoint=true|false (BETA - default=true)<br/>
         ContainerRestartRules=true|false (BETA - default=true)<br/>
         ContainerScopedProbes=true|false (ALPHA - default=false)<br/>
         ContainerStopSignals=true|false (BETA - default=true)<br/>
         ContextualLogging=true|false (BETA - default=true)<br/>
         CoordinatedLeaderElection=true|false (BETA - default=false)<br/>
         CrossNamespaceVolumeDataSource=true|false (ALPHA - default=false)<br/>
         DRADerivedAttributes=true|false (ALPHA - default=false)<br/>
         DRADeviceCompatibilityGroups=true|false (ALPHA - default=false)<br/>
         DRAExtendedResourceCapacity=true|false (ALPHA - default=false)<br/>
         DRAListTypeAttributes=true|false (BETA - default=true)<br/>
         DRANodeAllocatableResources=true|false (BETA - default=false), or DRANodeAllocatableResources=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         DRAOptionalNodeOperations=true|false (BETA - default=true)<br/>
         DRAPartitionableDevicesType=true|false (ALPHA - default=false)<br/>
         DRAPreemption=true|false (ALPHA - default=false)<br/>
         DRAResourceClaimGranularStatusAuthorization=true|false (BETA - default=true)<br/>
         DRAResourcePoolStatus=true|false (ALPHA - default=false)<br/>
         DRASchedulerFilterTimeout=true|false (BETA - default=true)<br/>
         DRASharedConsumableCapacity=true|false (ALPHA - default=false)<br/>
         DRAWorkloadResourceClaims=true|false (BETA - default=false)<br/>
         DeclarativeValidationBeta=true|false (BETA - default=true)<br/>
         DefaultPodSysctls=true|false (BETA - default=true)<br/>
         DeploymentReplicaSetTerminatingReplicas=true|false (BETA - default=true)<br/>
         DetectCacheInconsistency=true|false (BETA - default=true)<br/>
         DynamicContainers=true|false (ALPHA - default=false)<br/>
         DynamicNodeLocalEphemeralVolumes=true|false (ALPHA - default=false)<br/>
         EmptyDirVolumeMode=true|false (BETA - default=true)<br/>
         EnvFiles=true|false (BETA - default=true)<br/>
         EtcdRangeStream=true|false (BETA - default=true)<br/>
         EventedPLEG=true|false (ALPHA - default=false)<br/>
         EvictionRequestAPI=true|false (ALPHA - default=false)<br/>
         ExcludeAdmissionWebhookVirtualResources=true|false (BETA - default=true)<br/>
         GRPCContainerProbeTLS=true|false (BETA - default=true)<br/>
         GenericWorkload=true|false (BETA - default=false)<br/>
         GracefulNodeShutdown=true|false (BETA - default=true)<br/>
         GracefulNodeShutdownBasedOnPodPriority=true|false (BETA - default=true)<br/>
         H2CContainerProbe=true|false (BETA - default=true)<br/>
         HPAOptimizedSelectorStore=true|false (BETA - default=true)<br/>
         HPAScaleToZero=true|false (BETA - default=true)<br/>
         HugepageAwareEviction=true|false (BETA - default=true)<br/>
         ImageVolumeWithDigest=true|false (ALPHA - default=false)<br/>
         InOrderInformersBatchProcess=true|false (BETA - default=true)<br/>
         InPlaceNodeResourceResize=true|false (ALPHA - default=false)<br/>
         InPlacePodVerticalScalingExclusiveCPUs=true|false (ALPHA - default=false)<br/>
         InPlacePodVerticalScalingExclusiveMemory=true|false (ALPHA - default=false)<br/>
         InPlacePodVerticalScalingMemoryBackedVolumes=true|false (BETA - default=true)<br/>
         InPlacePodVerticalScalingSchedulerPreemption=true|false (BETA - default=true)<br/>
         InterPodAffinityHostnameFastPath=true|false (ALPHA - default=false)<br/>
         KubeAPIServerWorkloadsTrust=true|false (ALPHA - default=false)<br/>
         KubeProxyNFTablesLocalhostNodePorts=true|false (BETA - default=true)<br/>
         KubeServingCertificatesSigner=true|false (ALPHA - default=false)<br/>
         KubeletAllocatedPodsEndpoint=true|false (ALPHA - default=false)<br/>
         KubeletCrashLoopBackOffMax=true|false (BETA - default=true)<br/>
         KubeletEnsureSecretPulledImages=true|false (BETA - default=true)<br/>
         KubeletInUserNamespace=true|false (BETA - default=true)<br/>
         KubeletSeparateDiskGC=true|false (BETA - default=true)<br/>
         KubeletServiceAccountTokenForCredentialProviders=true|false (BETA - default=true)<br/>
         ListFromCacheSnapshot=true|false (BETA - default=true)<br/>
         LocalStorageCapacityIsolationFSQuotaMonitoring=true|false (BETA - default=false)<br/>
         LoggingAlphaOptions=true|false (ALPHA - default=false)<br/>
         LoggingBetaOptions=true|false (BETA - default=true)<br/>
         ManagedFieldsOptOut=true|false (ALPHA - default=false)<br/>
         ManagedFieldsOptOutClient=true|false (ALPHA - default=false)<br/>
         ManifestBasedAdmissionControlConfig=true|false (BETA - default=true)<br/>
         MatchLabelKeysInPodTopologySpread=true|false (BETA - default=true)<br/>
         MatchLabelKeysInPodTopologySpreadSelectorMerge=true|false (BETA - default=true)<br/>
         MaxUnavailableStatefulSet=true|false (BETA - default=true)<br/>
         MemoryQoS=true|false (BETA - default=true)<br/>
         MutablePVNodeAffinity=true|false (ALPHA - default=false)<br/>
         MutablePodResourcesForSuspendedJobs=true|false (BETA - default=true)<br/>
         MutableSchedulingDirectivesForSuspendedJobs=true|false (BETA - default=true)<br/>
         NFTablesNetlink=true|false (BETA - default=true)<br/>
         NativeHistograms=true|false (BETA - default=true)<br/>
         NetworkIsolatedPods=true|false (ALPHA - default=false)<br/>
         NodeControllerLeaseCircuitBreaker=true|false (BETA - default=true)<br/>
         NodeLifecycleConditions=true|false (ALPHA - default=false)<br/>
         NodeMemoryReservationPolicy=true|false (ALPHA - default=false)<br/>
         NominatedNodeNameForExpectation=true|false (BETA - default=true)<br/>
         OpenAPIEnums=true|false (BETA - default=true)<br/>
         OpenAPIV2LazyBuild=true|false (BETA - default=true)<br/>
         OpportunisticBatching=true|false (BETA - default=true)<br/>
         PerPodPIDLimit=true|false (ALPHA - default=false)<br/>
         PersistentVolumeClaimUnusedSinceTime=true|false (BETA - default=true)<br/>
         PodAndContainerStatsFromCRI=true|false (BETA - default=false)<br/>
         PodCertificateMLDSA=true|false (BETA - default=false), or PodCertificateMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         PodDeletionCost=true|false (BETA - default=true)<br/>
         PodFailurePolicyName=true|false (ALPHA - default=false)<br/>
         PodLevelResourceManagers=true|false (BETA - default=false)<br/>
         PodLevelResourcesFixInitContainerLimits=true|false (BETA - default=true)<br/>
         PodLogsQuerySplitStreams=true|false (ALPHA - default=false)<br/>
         PodTopologyLabelsAdmission=true|false (BETA - default=true)<br/>
         PodsAPI=true|false (BETA - default=true)<br/>
         QOSReserved=true|false (ALPHA - default=false)<br/>
         ReduceDefaultCrashLoopBackOffDecay=true|false (ALPHA - default=false)<br/>
         ReloadKubeletClientCAFile=true|false (BETA - default=true)<br/>
         ReloadKubeletServerCertificateFile=true|false (BETA - default=true)<br/>
         RemoteRequestHeaderUID=true|false (BETA - default=true)<br/>
         RequestCostAggregation=true|false (ALPHA - default=false)<br/>
         ResourceHealthStatus=true|false (BETA - default=true)<br/>
         ResourceHealthStatusMessage=true|false (BETA - default=true)<br/>
         RestartAllContainersOnContainerExits=true|false (BETA - default=true)<br/>
         RotateKubeletServerCertificate=true|false (BETA - default=true)<br/>
         RuntimeClassInImageCriApi=true|false (ALPHA - default=false)<br/>
         SchedulerAsyncAPICalls=true|false (BETA - default=false)<br/>
         SchedulerAsyncPreemption=true|false (BETA - default=true)<br/>
         SchedulerPopFromBackoffQ=true|false (BETA - default=true)<br/>
         SchedulerPreQueueingHints=true|false (BETA - default=true)<br/>
         SecurityProfileOCI=true|false (ALPHA - default=false)<br/>
         ServiceAccountNodeAudienceRestriction=true|false (BETA - default=true)<br/>
         ServiceAccountTokenMLDSA=true|false (BETA - default=false), or ServiceAccountTokenMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         ShardedListAndWatch=true|false (BETA - default=true)<br/>
         SizeBasedListCostEstimate=true|false (BETA - default=true)<br/>
         StaleControllerConsistencyDaemonSet=true|false (BETA - default=true)<br/>
         StaleControllerConsistencyHPA=true|false (BETA - default=true)<br/>
         StaleControllerConsistencyJob=true|false (BETA - default=true)<br/>
         StaleControllerConsistencyReplicaSet=true|false (BETA - default=true)<br/>
         StaleControllerConsistencyStatefulSet=true|false (BETA - default=true)<br/>
         StatefulSetRecreateStrategy=true|false (BETA - default=true)<br/>
         StatefulSetSemanticRevisionComparison=true|false (BETA - default=true)<br/>
         StorageCapacityScoring=true|false (BETA - default=true)<br/>
         StorageVersionAPI=true|false (ALPHA - default=false)<br/>
         StorageVersionHash=true|false (BETA - default=true)<br/>
         StructuredAuthenticationConfigurationEgressSelector=true|false (BETA - default=true)<br/>
         StructuredAuthenticationConfigurationJWKSMetrics=true|false (BETA - default=true)<br/>
         TaintTolerationComparisonOperators=true|false (ALPHA - default=false)<br/>
         TokenRequestServiceAccountUIDValidation=true|false (BETA - default=true)<br/>
         TopologyAwareWorkloadScheduling=true|false (BETA - default=false)<br/>
         TopologyManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         TopologyManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         UnauthenticatedHTTP2DOSMitigation=true|false (BETA - default=true)<br/>
         UnknownVersionInteroperabilityProxy=true|false (BETA - default=true)<br/>
         UnlockWhileProcessingFIFO=true|false (BETA - default=true)<br/>
         UserNamespacesHostNetworkSupport=true|false (ALPHA - default=false)<br/>
         VolumeBindMountOptions=true|false (ALPHA - default=false)<br/>
         VolumeLimitScaling=true|false (BETA - default=true)<br/>
         WatchCacheStallResume=true|false (BETA - default=true)<br/>
         WatchFromStorageWithoutPrevKV=true|false (BETA - default=true)<br/>
         WatchListClientConcurrentDecoding=true|false (BETA - default=true)<br/>
         WatchListCompression=true|false (BETA - default=true)<br/>
         WebhookRoundTripLoadBalancing=true|false (BETA - default=true)<br/>
         WindowsCPUAndMemoryAffinity=true|false (BETA - default=true)<br/>
         WindowsGracefulNodeShutdown=true|false (BETA - default=true)<br/>
         WorkloadControlledSwap=true|false (ALPHA - default=false)<br/>
         WorkloadWithDeployment=true|false (ALPHA - default=false)<br/>
         WorkloadWithJob=true|false (BETA - default=false)<br/>
         Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--healthz-bind-address ipport&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 0.0.0.0:10256</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>IP-адреса та порт для сервера перевірки справності, типово &quot;0.0.0.0:10256&quot;. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">-h, --help</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Довідка kube-proxy</p></td>
      </tr>
      <tr>
         <td colspan="2">--hostname-override string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо не порожнє, буде використано як імʼя вузла, на якому запущено kube-proxy. Якщо не задано, імʼя вузла вважається таким самим, як і імʼя хоста вузла.</p></td>
      </tr>
      <tr>
         <td colspan="2">--init-only</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, виконайте всі кроки ініціалізації, які необхідно виконати з повними привілеями root, а потім вийдіть. Після цього ви можете запустити kube-proxy знову, але тільки з параметром CAP_NET_ADMIN.</p></td>
      </tr>
      <tr>
         <td colspan="2">--iptables-localhost-nodeports&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення false, kube-proxy вимкне застарілу поведінку, яка дозволяла доступ до сервісів NodePort через localhost. (Стосується лише режиму iptables та IPv4; NodePort через localhost ніколи не буде дозволено в інших режимах проксі або з IPv6).</p></td>
      </tr>
      <tr>
         <td colspan="2">--iptables-masquerade-bit int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 14</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо використовується режим проксі iptables або ipvs, біт простору fwmark, яким слід позначати пакети, що вимагають SNAT.  Повинен знаходитися в діапазоні [0, 31].</p></td>
      </tr>
      <tr>
         <td colspan="2">--iptables-min-sync-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальний період між пересинхронізаціями правил iptables (наприклад, '5s', '1m', '2h22m'). Значення 0 означає, що кожна зміна Service або EndpointSlice призведе до негайної пересинхронізації правил iptables.</p></td>
      </tr>
      <tr>
         <td colspan="2">--iptables-sync-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал (наприклад, '5s', '1m', '2h22m'), який вказує, як часто виконуються різні операції ресинхронізації та очищення. Має бути більше 0.</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-exclude-cidrs strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список CIDR, розділених комами, які ipvs-проксі-сервер не повинен торкатися під час очищення правил IPVS.</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-min-sync-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальний період між ресинхронізаціями правил IPVS (наприклад, '5s', '1m', '2h22m'). Значення 0 означає, що кожна зміна Service або EndpointSlice призведе до негайної пересинхронізації IPVS.</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-scheduler string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тип планувальника ipvs, якщо режим проксі — ipvs</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-strict-arp</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Увімкніть строгий ARP, встановивши arp_ignore на 1 і arp_announce на 2</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-sync-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 30s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал (наприклад, '5s', '1m', '2h22m'), який вказує, як часто виконуються різні операції ресинхронізації та очищення. Має бути більше 0.</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-tcp-timeout duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут для неактивних TCP-зʼєднань IPVS, 0 — залишити як є. (наприклад, '5s', '1m', '2h22m').</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-tcpfin-timeout duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тайм-аут для IPVS TCP-зʼєднань після отримання FIN-пакету, 0 — залишити як є. (наприклад, '5s', '1m', '2h22m').</p></td>
      </tr>
      <tr>
         <td colspan="2">--ipvs-udp-timeout duration</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Таймаут для IPVS UDP-пакетів, 0 — залишити як є. (наприклад, '5s', '1m', '2h22m').</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-burst int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість запитів у сплеску під час взаємодії з API-сервером Kubernetes.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-content-type string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "application/vnd.kubernetes.protobuf"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тип вмісту запитів, які надсилаються до API-сервера Kubernetes.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-qps float&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Кількість запитів за секунду під час взаємодії з API-сервером Kubernetes.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubeconfig string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файла kubeconfig з даними авторизації (адресу API-сервера можна перевизначити прапорцем --master).</p></td>
      </tr>
      <tr>
         <td colspan="2">--legacy_stderr_threshold_behavior&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td><td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, stderrthreshold ігнорується, коли logtostderr=true (спадкова поведінка). Якщо false, stderrthreshold враховується навіть коли logtostderr=true</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-flush-frequency duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Максимальна кількість секунд між очищеннями логів</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-text-info-buffer-size quantity</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі з розділеними потоками виводу інформаційні повідомлення можуть буферизуватися на деякий час для підвищення продуктивності. Стандартне значення, рівне нулю байт, вимикає буферизацію. Розмір можна вказати як кількість байт (512), кратну 1000 (1K), кратну 1024 (2Ki) або степінь (3M, 4G, 5Mi, 6Gi). Увімкніть функціональну можливість LoggingAlphaOptions, щоб скористатися нею.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-text-split-stream</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі записувати повідомлення про помилки до stderr та інформаційні повідомлення до stdout. Стандартно до stdout записується один потік. Увімкніть функціональну можливість LoggingAlphaOptions, щоб скористатися нею.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log_backtrace_at &lt;рядок у вигляді 'file:N'&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: :0</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Коли під час логування буде досягнуто рядка file:N у вихідному коді, вивести трасування стека.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log_dir string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо тека не порожня, записати лог-файли у цю теку (не діє, якщо -logtostderr=true).</p></td>
      </tr>
      <tr>
         <td colspan="2">--log_file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо файл не порожній, використовуйте цей файл логу (не діє, якщо -logtostderr=true)</p></td>
      </tr>
      <tr>
         <td colspan="2">--log_file_max_size uint&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 1800</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Визначає максимальний розмір, до якого може зрости файл логу (не впливає, якщо -logtostderr=true). Одиниця виміру — мегабайти. Якщо значення дорівнює 0, максимальний розмір файлу необмежений.</p></td>
      </tr>
      <tr>
         <td colspan="2">--logging-format string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "text"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Задає формат логу. Дозволені формати: &quot;text&quot;.</p></td>
      </tr>
      <tr>
         <td colspan="2">--logtostderr&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Записувати логи до стандартного потоку помилок (stderr), а не до файлу.</p></td>
      </tr>
      <tr>
         <td colspan="2">--masquerade-all</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Застосовувати SNAT до всього трафіку через кластерні IP-адреси Service. Це може бути необхідно для деяких втулків CNI. Підтримується лише в Linux.</p></td>
      </tr>
      <tr>
         <td colspan="2">--master string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Адреса API-сервера Kubernetes (перевизначає будь-яке значення у файлі kubeconfig).</p></td>
      </tr>
      <tr>
         <td colspan="2">--metrics-bind-address ipport&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 127.0.0.1:10249</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>IP-адреса та порт для сервера метрик, типове значення: &quot;127.0.0.1:10249&quot;. (Встановіть значення &quot;0.0.0.0:10249&quot; / &quot;[::]:10249&quot; для привʼязки на всіх інтерфейсах). Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--nodeport-addresses strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список діапазонів CIDR та/або ключових слів, які перетворюються на діапазони CIDR. Сервіси NodePort доступні лише через IP-адреси вузлів, що входять до списку. Підтримувані ключові слова: 'primary' (основні IPv4- та/або IPv6-адреси обʼєкта Node), 'localhost' (127.0.0.0/8 та ::1/128) та 'all' (0.0.0.0/0 та ::/0). До списку можна включити будь-яку комбінацію допустимих ключових слів і CIDR. Публікація NodePort на loopback IP-адресах підтримується лише в режимі iptables (лише IPv4, див. --iptables-localhost-nodeports), а також лише для TCP у режимі nftables, коли ввімкнено функціональну можливість KubeProxyNFTablesLocalhostNodePorts і список явно містить loopback (наприклад, 'localhost'). Якщо параметр не задано, у режимах iptables та ipvs типово використовується 'all', а в режимі nftables — 'primary'. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--one_output</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, записувати логи лише до їхнього власного рівня важливості (замість запису до кожного нижчого рівня важливості; немає ефекту, якщо -logtostderr=true).</p></td>
      </tr>
      <tr>
         <td colspan="2">--oom-score-adj int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: -999</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Значення oom-score-adj для процесу kube-proxy. Значення має бути в діапазоні [-1000, 1000]. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--pod-bridge-interface string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Імʼя інтерфейсу мережевого мосту. Коли --detect-local-mode має значення BridgeInterface, kube-proxy вважатиме трафік локальним, якщо він походить із цього мосту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--pod-interface-name-prefix string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Префікс імені інтерфейсу. Коли --detect-local-mode має значення InterfaceNamePrefix, kube-proxy вважатиме трафік локальним, якщо він походить з будь-якого інтерфейсу, назва якого починається з цього префікса.</p></td>
      </tr>
      <tr>
         <td colspan="2">--profiling</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, вмикає профілювання через вебінтерфейс обробника /debug/pprof. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--proxy-mode ProxyMode</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Режим проксі-сервера: у Linux це може бути 'iptables' (типово), 'ipvs' або 'nftables'. У Windows єдиним підтримуваним значенням є 'kernelspace'. Цей параметр ігнорується, якщо у конфігураційному файлі вказано --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--show-hidden-metrics-for-version string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Попередня версія, для якої ви хочете показати приховані метрики. Значення має лише попередня мінорна версія, інші значення не будуть дозволені. Формат: &lt;major&gt;.&lt;minor&gt;, наприклад: '1.16'. Мета цього формату — переконатися, що ви маєте можливість помітити, що наступний реліз приховує додаткові метрики, а не дивуватися, коли вони назавжди вилучаються в наступному релізі. Цей параметр ігнорується, якщо конфігураційний файл вказано за допомогою --config.</p></td>
      </tr>
      <tr>
         <td colspan="2">--skip_headers</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо true, уникати префіксів заголовків у повідомленнях логу</p></td>
      </tr>
      <tr>
         <td colspan="2">--skip_log_headers</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, уникати заголовків при відкритті файлів логу (не впливає, якщо -logtostderr=true)</p></td>
      </tr>
      <tr>
         <td colspan="2">--stderrthreshold int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 2</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>логи на рівні або вище цього порогу потрапляють до stderr під час запису до файлів та stderr (не впливає, якщо -logtostderr=true або -alsologtostderr=true, якщо -legacy_stderr_threshold_behavior=false)</p></td>
      </tr>
      <tr>
         <td colspan="2">-v, --v int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>число рівня деталізації логу</p></td>
      </tr>
      <tr>
         <td colspan="2">--version version[=true]</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>--version, --version=raw виводить інформацію про версію та виходить; --version=vX.Y.Z... встановлює вказану версію</p></td>
      </tr>
      <tr>
         <td colspan="2">--vmodule pattern=N,...</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>список параметрів pattern=N, розділених комами, для файлового фільтрування логу (працює лише для текстового формату логу).</p></td>
      </tr>
      <tr>
         <td colspan="2">--write-config-to string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, записати значення типової конфігурації до цього файлу і вийти.</p></td>
      </tr>
   </tbody>
</table>
