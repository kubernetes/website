---
title: kube-scheduler
content_type: tool-reference
weight: 30
auto_generated: false
description: >-

---


## {{% heading "synopsis" %}} {#synopsis}

Планувальник Kubernetes — це процес панелі управління, який призначає Podʼи вузлам. Планувальник визначає, які вузли підходять для розміщення кожного Podʼа в черзі планування з огляду на обмеження та доступні ресурси. Потім він ранжує придатні вузли й привʼязує Pod до відповідного вузла. У кластері можуть працювати кілька різних планувальників; kube-scheduler є еталонною реалізацією. Докладніше про планування та компонент kube-scheduler див. у статті [планування](/docs/concepts/scheduling-eviction/).

```shell
kube-scheduler [flags]
```

## {{% heading "options" %}} {#options}

<table style="width: 100%; table-layout: fixed;">
   <colgroup>
      <col span="1" style="width: 10px;" />
      <col span="1" />
   </colgroup>
   <tbody>
      <tr>
         <td colspan="2">--allow-metric-labels stringToString&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: []</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Зіставляє метрику-мітку зі списком дозволених значень цієї мітки. Формат ключа — &lt;MetricName&gt;,&lt;LabelName&gt;. Формат значення — &lt; allowed_value&gt;, &lt;allowed_value&gt;...наприклад, metric1,label1='v1,v2,v3', metric1,label2='v1,v2,v3' metric2,label1='v1,v2,v3'.</p></td>
      </tr>
      <tr>
         <td colspan="2">--allow-metric-labels-manifest string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу маніфесту, який містить зіставлення allow-list. Формат файлу такий самий, як і у прапорця --allow-metric-labels, напр.,<br/>allowListMapping:<br/>&quot;metric1,label1&quot;: &quot;value11,value12&quot;<br/>&quot;metric2,label2&quot;: &quot;&quot;<br/> Зауважте, що прапорець --allow-metric-labels замінить файл маніфесту.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-kubeconfig string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл kubeconfig із адресою основного API-сервера Kubernetes і достатніми правами для створення tokenreviews.authentication.k8s.io. Параметр необовʼязковий. Якщо його не задано, усі запити токенів вважаються анонімними, а в кластері не шукається центр сертифікації клієнта.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-skip-lookup</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення false, authentication-kubeconfig буде використано для пошуку відсутньої конфігурації автентифікації в кластері.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-token-webhook-cache-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування відповідей від автентифікатора токенів вебхуків.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authentication-tolerate-lookup-failure&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо це значення встановлено, невдачі у пошуку відсутньої конфігурації автентифікації в кластері не вважатимуться фатальними. Зауважте, що це може призвести до автентифікації, яка розглядає всі запити як анонімні.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-always-allow-paths strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "/healthz,/readyz,/livez"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список HTTP-шляхів, які пропускаються під час авторизації, тобто авторизуються без звернення до основного API-сервера Kubernetes.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-kubeconfig string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл kubeconfig із адресою основного API-сервера Kubernetes і достатніми правами для створення subjectaccessreviews.authorization.k8s.io. Параметр необовʼязковий. Якщо його не задано, усі запити, які не пропущені під час авторизації, буде відхилено.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-cache-authorized-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування 'authorized' відповідей від авторизатора вебхука.</p></td>
      </tr>
      <tr>
         <td colspan="2">--authorization-webhook-cache-unauthorized-ttl duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість кешування 'unauthorized' відповідей від авторизатора вебхука.</p></td>
      </tr>
      <tr>
         <td colspan="2">--bind-address string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 0.0.0.0</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>IP-адреса, на якій буде прослуховуватися порт --secure-port. Відповідний інтерфейс(и) має бути доступним для решти кластера, а також для CLI/веб-клієнтів. Якщо цей параметр не вказано або вказано невизначену адресу (0.0.0.0 або ::), будуть використані всі інтерфейси та сімейства IP-адрес.</p></td>
      </tr>
      <tr>
         <td colspan="2">--cert-dir string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тека, в якій знаходяться TLS-сертифікати. Якщо вказано --tls-cert-file та --tls-private-key-file, цей прапорець буде проігноровано.</p></td>
      </tr>
      <tr>
         <td colspan="2">--client-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо встановлено, будь-який запит, що надає клієнтський сертифікат, підписаний одним із центрів сертифікації у клієнтському файлі, буде автентифіковано за допомогою ідентифікатора, що відповідає CommonName клієнтського сертифіката.</p></td>
      </tr>
      <tr>
         <td colspan="2">--config string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Шлях до файлу конфігурації.</p></td>
      </tr>
      <tr>
         <td colspan="2">--contention-profiling&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: увімкнути профілювання блокувань, якщо профілювання ввімкнено. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--disable-http2-serving</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, HTTP2-сервіс буде вимкнено [default=false].</p></td>
      </tr>
      <tr>
         <td colspan="2">--disabled-metrics strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Цей прапорець забезпечує аварійний вихід для метрик, що поводяться не належним чином. Щоб вимкнути метрику, ви маєте вказати її повну назву. Застереження: вимкнення метрик має вищий пріоритет, ніж показ прихованих метрик.</p></td>
      </tr>
      <tr>
         <td colspan="2">--emulated-version strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>У версіях різні компоненти емулюють свої можливості (API, функції, ...) інших компонентів.<br/>
         Якщо встановлено, компонент буде емулювати поведінку цієї версії замість базової двійкової версії.<br/>
         Формат версії може бути лише major.minor, наприклад: '--emulated-version=wardle=1.2,kube=1.31'.<br/>
         Можливі варіанти:<br/>
          kube=1.35..1.38 (Стандартно: 1.38)<br/>Якщо компонент не вказано, типово використовується &quot;kube&quot;</p></td>
      </tr>
      <tr>
         <td colspan="2">--feature-gates colonSeparatedMultimapStringString</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розділений комами список пар component:key=value, що визначають стан функціональних можливостей альфа- та експериментального рівнів у різних компонентах.<br/>
         Якщо компонент не вказано, типово використовується &quot;kube&quot;. Цей прапорець можна викликати багаторазово. Наприклад: --feature-gates 'wardle:featureA=true,wardle:featureB=false' --feature-gates 'kube:featureC=true'. Можливі варіанти:<br/>
         kube:APIResponseCompression=true|false (BETA - default=true)<br/>
         kube:APIServerIdentity=true|false (BETA - default=true)<br/>
         kube:APIServerWebhookAuthenticationToken=true|false (ALPHA - default=false)<br/>
         kube:APIServingWithRoutine=true|false (ALPHA - default=false)<br/>
         kube:AllAlpha=true|false (ALPHA - default=false)<br/>
         kube:AllBeta=true|false (BETA - default=false)<br/>
         kube:AllocatorPoolBufferCap=true|false (BETA - default=true)<br/>
         kube:AllowParsingUserUIDFromCertAuth=true|false (BETA - default=true)<br/>
         kube:AllowUnsafeMalformedObjectDeletion=true|false (BETA - default=true)<br/>
         kube:AtomicFIFO=true|false (BETA - default=true)<br/>
         kube:AtomicWriteVolumeUserFields=true|false (BETA - default=true)<br/>
         kube:CBORServingAndStorage=true|false (ALPHA - default=false)<br/>
         kube:CPUManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:CPUManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         kube:CRDObservedGenerationTracking=true|false (BETA - default=true)<br/>
         kube:CRIListStreaming=true|false (BETA - default=true)<br/>
         kube:CSIControllerGetNodeInfo=true|false (ALPHA - default=false)<br/>
         kube:CSIGlobalMountReconstruction=true|false (ALPHA - default=false)<br/>
         kube:CSIVolumeHealth=true|false (ALPHA - default=false)<br/>
         kube:CertificateSigningRequestMLDSA=true|false (BETA - default=false), or CertificateSigningRequestMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:CgroupNamespacesSupport=true|false (ALPHA - default=false)<br/>
         kube:CgroupOptions=true|false (ALPHA - default=false)<br/>
         kube:ClearingNominatedNodeNameAfterBinding=true|false (BETA - default=true)<br/>
         kube:ClientsAllowCARotation=true|false (BETA - default=true)<br/>
         kube:ClientsAllowCBOR=true|false (ALPHA - default=false)<br/>
         kube:ClientsAllowConnectionPool=true|false (BETA - default=true)<br/>
         kube:ClientsAllowConnectionPoolFailureAvoidance=true|false (BETA - default=true)<br/>
         kube:ClientsAllowTLSCacheGC=true|false (BETA - default=true)<br/>
         kube:ClientsPreferCBOR=true|false (ALPHA - default=false)<br/>
         kube:CloudControllerManagerWatchBasedRoutesReconciliation=true|false (BETA - default=false)<br/>
         kube:CloudControllerManagerWebhook=true|false (ALPHA - default=false)<br/>
         kube:CloudNodeAdditionalLabelsReconciliation=true|false (ALPHA - default=false)<br/>
         kube:ComponentFlagz=true|false (BETA - default=true)<br/>
         kube:ComponentStatusz=true|false (BETA - default=true)<br/>
         kube:CompositePodGroup=true|false (BETA - default=false)<br/>
         kube:ConcurrentWatchObjectDecode=true|false (BETA - default=true)<br/>
         kube:ConditionalAuthorization=true|false (ALPHA - default=false)<br/>
         kube:ConsistentGetFromCache=true|false (BETA - default=true)<br/>
         kube:ConsistentListFromCacheSkipTimeoutFallback=true|false (ALPHA - default=false)<br/>
         kube:ConstrainedImpersonation=true|false (BETA - default=true)<br/>
         kube:ContainerCheckpoint=true|false (BETA - default=true)<br/>
         kube:ContainerRestartRules=true|false (BETA - default=true)<br/>
         kube:ContainerScopedProbes=true|false (ALPHA - default=false)<br/>
         kube:ContainerStopSignals=true|false (BETA - default=true)<br/>
         kube:ContextualLogging=true|false (BETA - default=true)<br/>
         kube:ControllerManagerReleaseLeaderElectionLockOnExit=true|false (ALPHA - default=false)<br/>
         kube:CoordinatedLeaderElection=true|false (BETA - default=false)<br/>
         kube:CrossNamespaceVolumeDataSource=true|false (ALPHA - default=false)<br/>
         kube:DRADerivedAttributes=true|false (ALPHA - default=false)<br/>
         kube:DRADeviceCompatibilityGroups=true|false (ALPHA - default=false)<br/>
         kube:DRAExtendedResourceCapacity=true|false (ALPHA - default=false)<br/>
         kube:DRAListTypeAttributes=true|false (BETA - default=true)<br/>
         kube:DRANodeAllocatableResources=true|false (BETA - default=false), or DRANodeAllocatableResources=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:DRAOptionalNodeOperations=true|false (BETA - default=true)<br/>
         kube:DRAPartitionableDevicesType=true|false (ALPHA - default=false)<br/>
         kube:DRAPreemption=true|false (ALPHA - default=false)<br/>
         kube:DRAResourceClaimGranularStatusAuthorization=true|false (BETA - default=true)<br/>
         kube:DRAResourcePoolStatus=true|false (ALPHA - default=false)<br/>
         kube:DRASchedulerFilterTimeout=true|false (BETA - default=true)<br/>
         kube:DRASharedConsumableCapacity=true|false (ALPHA - default=false)<br/>
         kube:DRAWorkloadResourceClaims=true|false (BETA - default=false)<br/>
         kube:DeclarativeValidationBeta=true|false (BETA - default=true)<br/>
         kube:DefaultPodSysctls=true|false (BETA - default=true)<br/>
         kube:DeploymentReplicaSetTerminatingReplicas=true|false (BETA - default=true)<br/>
         kube:DetectCacheInconsistency=true|false (BETA - default=true)<br/>
         kube:DynamicContainers=true|false (ALPHA - default=false)<br/>
         kube:DynamicNodeLocalEphemeralVolumes=true|false (ALPHA - default=false)<br/>
         kube:EmptyDirVolumeMode=true|false (BETA - default=true)<br/>
         kube:EnvFiles=true|false (BETA - default=true)<br/>
         kube:EtcdRangeStream=true|false (BETA - default=true)<br/>
         kube:EventedPLEG=true|false (ALPHA - default=false)<br/>
         kube:EvictionRequestAPI=true|false (ALPHA - default=false)<br/>
         kube:ExcludeAdmissionWebhookVirtualResources=true|false (BETA - default=true)<br/>
         kube:GRPCContainerProbeTLS=true|false (BETA - default=true)<br/>
         kube:GenericWorkload=true|false (BETA - default=false)<br/>
         kube:GracefulNodeShutdown=true|false (BETA - default=true)<br/>
         kube:GracefulNodeShutdownBasedOnPodPriority=true|false (BETA - default=true)<br/>
         kube:H2CContainerProbe=true|false (BETA - default=true)<br/>
         kube:HPAOptimizedSelectorStore=true|false (BETA - default=true)<br/>
         kube:HPAScaleToZero=true|false (BETA - default=true)<br/>
         kube:HugepageAwareEviction=true|false (BETA - default=true)<br/>
         kube:ImageVolumeWithDigest=true|false (ALPHA - default=false)<br/>
         kube:InOrderInformersBatchProcess=true|false (BETA - default=true)<br/>
         kube:InPlaceNodeResourceResize=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingExclusiveCPUs=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingExclusiveMemory=true|false (ALPHA - default=false)<br/>
         kube:InPlacePodVerticalScalingMemoryBackedVolumes=true|false (BETA - default=true)<br/>
         kube:InPlacePodVerticalScalingSchedulerPreemption=true|false (BETA - default=true)<br/>
         kube:InterPodAffinityHostnameFastPath=true|false (ALPHA - default=false)<br/>
         kube:KubeAPIServerWorkloadsTrust=true|false (ALPHA - default=false)<br/>
         kube:KubeProxyNFTablesLocalhostNodePorts=true|false (BETA - default=true)<br/>
         kube:KubeServingCertificatesSigner=true|false (ALPHA - default=false)<br/>
         kube:KubeletAllocatedPodsEndpoint=true|false (ALPHA - default=false)<br/>
         kube:KubeletCrashLoopBackOffMax=true|false (BETA - default=true)<br/>
         kube:KubeletEnsureSecretPulledImages=true|false (BETA - default=true)<br/>
         kube:KubeletInUserNamespace=true|false (BETA - default=true)<br/>
         kube:KubeletSeparateDiskGC=true|false (BETA - default=true)<br/>
         kube:KubeletServiceAccountTokenForCredentialProviders=true|false (BETA - default=true)<br/>
         kube:LeaderElectionRecovery=true|false (ALPHA - default=false)<br/>
         kube:ListFromCacheSnapshot=true|false (BETA - default=true)<br/>
         kube:LocalStorageCapacityIsolationFSQuotaMonitoring=true|false (BETA - default=false)<br/>
         kube:LoggingAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:LoggingBetaOptions=true|false (BETA - default=true)<br/>
         kube:ManagedFieldsOptOut=true|false (ALPHA - default=false)<br/>
         kube:ManagedFieldsOptOutClient=true|false (ALPHA - default=false)<br/>
         kube:ManifestBasedAdmissionControlConfig=true|false (BETA - default=true)<br/>
         kube:MatchLabelKeysInPodTopologySpread=true|false (BETA - default=true)<br/>
         kube:MatchLabelKeysInPodTopologySpreadSelectorMerge=true|false (BETA - default=true)<br/>
         kube:MaxUnavailableStatefulSet=true|false (BETA - default=true)<br/>
         kube:MemoryQoS=true|false (BETA - default=true)<br/>
         kube:MutablePVNodeAffinity=true|false (ALPHA - default=false)<br/>
         kube:MutablePodResourcesForSuspendedJobs=true|false (BETA - default=true)<br/>
         kube:MutableSchedulingDirectivesForSuspendedJobs=true|false (BETA - default=true)<br/>
         kube:NFTablesNetlink=true|false (BETA - default=true)<br/>
         kube:NativeHistograms=true|false (BETA - default=true)<br/>
         kube:NetworkIsolatedPods=true|false (ALPHA - default=false)<br/>
         kube:NodeControllerLeaseCircuitBreaker=true|false (BETA - default=true)<br/>
         kube:NodeLifecycleConditions=true|false (ALPHA - default=false)<br/>
         kube:NodeMemoryReservationPolicy=true|false (ALPHA - default=false)<br/>
         kube:NominatedNodeNameForExpectation=true|false (BETA - default=true)<br/>
         kube:OpenAPIEnums=true|false (BETA - default=true)<br/>
         kube:OpenAPIV2LazyBuild=true|false (BETA - default=true)<br/>
         kube:OpportunisticBatching=true|false (BETA - default=true)<br/>
         kube:PerPodPIDLimit=true|false (ALPHA - default=false)<br/>
         kube:PersistentVolumeClaimUnusedSinceTime=true|false (BETA - default=true)<br/>
         kube:PodAndContainerStatsFromCRI=true|false (BETA - default=false)<br/>
         kube:PodCertificateMLDSA=true|false (BETA - default=false), or PodCertificateMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:PodDeletionCost=true|false (BETA - default=true)<br/>
         kube:PodFailurePolicyName=true|false (ALPHA - default=false)<br/>
         kube:PodLevelResourceManagers=true|false (BETA - default=false)<br/>
         kube:PodLevelResourcesFixInitContainerLimits=true|false (BETA - default=true)<br/>
         kube:PodLogsQuerySplitStreams=true|false (ALPHA - default=false)<br/>
         kube:PodTopologyLabelsAdmission=true|false (BETA - default=true)<br/>
         kube:PodsAPI=true|false (BETA - default=true)<br/>
         kube:QOSReserved=true|false (ALPHA - default=false)<br/>
         kube:ReduceDefaultCrashLoopBackOffDecay=true|false (ALPHA - default=false)<br/>
         kube:ReloadKubeletClientCAFile=true|false (BETA - default=true)<br/>
         kube:ReloadKubeletServerCertificateFile=true|false (BETA - default=true)<br/>
         kube:RemoteRequestHeaderUID=true|false (BETA - default=true)<br/>
         kube:RequestCostAggregation=true|false (ALPHA - default=false)<br/>
         kube:ResourceHealthStatus=true|false (BETA - default=true)<br/>
         kube:ResourceHealthStatusMessage=true|false (BETA - default=true)<br/>
         kube:RestartAllContainersOnContainerExits=true|false (BETA - default=true)<br/>
         kube:RotateKubeletServerCertificate=true|false (BETA - default=true)<br/>
         kube:RuntimeClassInImageCriApi=true|false (ALPHA - default=false)<br/>
         kube:SchedulerAsyncAPICalls=true|false (BETA - default=false)<br/>
         kube:SchedulerAsyncPreemption=true|false (BETA - default=true)<br/>
         kube:SchedulerPopFromBackoffQ=true|false (BETA - default=true)<br/>
         kube:SchedulerPreQueueingHints=true|false (BETA - default=true)<br/>
         kube:SecurityProfileOCI=true|false (ALPHA - default=false)<br/>
         kube:ServiceAccountNodeAudienceRestriction=true|false (BETA - default=true)<br/>
         kube:ServiceAccountTokenMLDSA=true|false (BETA - default=false), or ServiceAccountTokenMLDSA=true|false (BETA - default=true) if --min-compatibility-version&gt;=1.38<br/>
         kube:ShardedListAndWatch=true|false (BETA - default=true)<br/>
         kube:SizeBasedListCostEstimate=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyDaemonSet=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyHPA=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyJob=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyReplicaSet=true|false (BETA - default=true)<br/>
         kube:StaleControllerConsistencyStatefulSet=true|false (BETA - default=true)<br/>
         kube:StatefulSetRecreateStrategy=true|false (BETA - default=true)<br/>
         kube:StatefulSetSemanticRevisionComparison=true|false (BETA - default=true)<br/>
         kube:StorageCapacityScoring=true|false (BETA - default=true)<br/>
         kube:StorageVersionAPI=true|false (ALPHA - default=false)<br/>
         kube:StorageVersionHash=true|false (BETA - default=true)<br/>
         kube:StructuredAuthenticationConfigurationEgressSelector=true|false (BETA - default=true)<br/>
         kube:StructuredAuthenticationConfigurationJWKSMetrics=true|false (BETA - default=true)<br/>
         kube:TaintTolerationComparisonOperators=true|false (ALPHA - default=false)<br/>
         kube:TokenRequestServiceAccountUIDValidation=true|false (BETA - default=true)<br/>
         kube:TopologyAwareWorkloadScheduling=true|false (BETA - default=false)<br/>
         kube:TopologyManagerPolicyAlphaOptions=true|false (ALPHA - default=false)<br/>
         kube:TopologyManagerPolicyBetaOptions=true|false (BETA - default=true)<br/>
         kube:UnauthenticatedHTTP2DOSMitigation=true|false (BETA - default=true)<br/>
         kube:UnknownVersionInteroperabilityProxy=true|false (BETA - default=true)<br/>
         kube:UnlockWhileProcessingFIFO=true|false (BETA - default=true)<br/>
         kube:UserNamespacesHostNetworkSupport=true|false (ALPHA - default=false)<br/>
         kube:VolumeBindMountOptions=true|false (ALPHA - default=false)<br/>
         kube:VolumeLimitScaling=true|false (BETA - default=true)<br/>
         kube:WatchCacheStallResume=true|false (BETA - default=true)<br/>
         kube:WatchFromStorageWithoutPrevKV=true|false (BETA - default=true)<br/>
         kube:WatchListClientConcurrentDecoding=true|false (BETA - default=true)<br/>
         kube:WatchListCompression=true|false (BETA - default=true)<br/>
         kube:WebhookRoundTripLoadBalancing=true|false (BETA - default=true)<br/>
         kube:WindowsCPUAndMemoryAffinity=true|false (BETA - default=true)<br/>
         kube:WindowsGracefulNodeShutdown=true|false (BETA - default=true)<br/>
         kube:WorkloadControlledSwap=true|false (ALPHA - default=false)<br/>
         kube:WorkloadWithDeployment=true|false (ALPHA - default=false)<br/>
         kube:WorkloadWithJob=true|false (BETA - default=false)</p></td>
      </tr>
      <tr>
         <td colspan="2">-h, --help</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Довідка kube-scheduler</p></td>
      </tr>
      <tr>
         <td colspan="2">--http2-max-streams-per-connection int</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Обмеження, яке сервер надає клієнтам на максимальну кількість потоків у зʼєднанні HTTP/2. Нуль означає використання типових значень golang.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-burst int32&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 100</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: максимальний сплеск запитів під час взаємодії з API-сервером Kubernetes. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-content-type string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "application/vnd.kubernetes.protobuf"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: тип вмісту запитів, які надсилаються до API-сервера. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kube-api-qps float&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 50</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: кількість запитів за секунду (QPS) під час взаємодії з API-сервером Kubernetes. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--kubeconfig string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: шлях до файлу kubeconfig із даними для авторизації та адресою API-сервера. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Запускає клієнта виборів лідера і отримує лідерство перед виконанням основного циклу. Увімкніть цю опцію під час запуску реплікованих компонентів для забезпечення високої доступності.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-lease-duration duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 15s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тривалість, протягом якої кандидати, що не є лідерами, чекатимуть після поновлення лідерства, перш ніж спробувати зайняти лідерство в лідируючому, але не поновленому лідерському слоті. Це фактично максимальний час, протягом якого лідер може бути зупинений, перш ніж його замінить інший кандидат. Це застосовується лише у тому випадку, якщо вибори лідера увімкнені.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-renew-deadline duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Інтервал між спробами виконуючого обовʼязки майстра поновити слот лідера до того, як він перестане бути лідером. Він має бути меншим за тривалість оренди. Це застосовується лише у тому випадку, якщо вибори лідера увімкнені.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-resource-lock string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "leases"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Тип обʼєкта ресурсу, який використовується для блокування під час обрання лідера. Підтримувані варіанти: 'leases'.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-resource-name string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "kube-scheduler"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Імʼя обʼєкта ресурсу, який використовується для блокування під час виборів лідера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-resource-namespace string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "kube-system"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Простір імен обʼєкта ресурсу, який використовується для блокування під час виборів лідера.</p></td>
      </tr>
      <tr>
         <td colspan="2">--leader-elect-retry-period duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 2s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Час, протягом якого клієнти повинні чекати між спробою отримання та поновленням лідерства. Це стосується лише тих випадків, коли увімкнено обрання лідера.</p></td>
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
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі з розділеними потоками виводу інформаційні повідомлення можуть буферизуватися на деякий час для підвищення продуктивності. Стандартне значення, рівне нулю байт, вимикає буферизацію. Розмір можна вказати як кількість байт (512), кратну 1000 (1K), кратну 1024 (2Ki) або степінь (3M, 4G, 5Mi, 6Gi). Увімкніть функцію LoggingAlphaOptions, щоб скористатися цією можливістю.</p></td>
      </tr>
      <tr>
         <td colspan="2">--log-text-split-stream</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>[Alpha] У текстовому форматі записувати повідомлення про помилки до stderr та інформаційні повідомлення до stdout. Стандартно до stdout записується один потік. Увімкніть функцію LoggingAlphaOptions, щоб скористатися цією можливістю.</p></td>
      </tr>
      <tr>
         <td colspan="2">--logging-format string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "text"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Задає формат логу. Дозволені формати: &quot;text&quot;.</p></td>
      </tr>
      <tr>
         <td colspan="2">--master string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Адреса API-сервера Kubernetes (перевизначає будь-яке значення у файлі kubeconfig).</p></td>
      </tr>
      <tr>
         <td colspan="2">--min-compatibility-version strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальна версія компонентів панелі управління, з якою повинен бути сумісний сервер. <br/>Повинна бути меншою або дорівнювати емульованій версії. Формат версії може бути тільки major.minor, наприклад: '--min-compatibility-version=wardle=1.2,kube=1.31'.<br/>Варіанти: kube=1.35..1.38 (Стандартно: 1.37)<br/>Якщо компонент не вказано, типово використовується &quot;kube&quot;</p></td>
      </tr>
      <tr>
         <td colspan="2">--permit-address-sharing</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо це значення дорівнює true, SO_REUSEADDR буде використано при привʼязці порту. Це дозволяє паралельно привʼязуватись до підстановочних IP-адрес, таких як 0.0.0.0, і до конкретних IP-адрес, а також дозволяє уникнути очікування ядром звільнення сокетів у стані TIME_WAIT. [default=false]</p></td>
      </tr>
      <tr>
         <td colspan="2">--permit-port-sharing</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Якщо значення true, SO_REUSEPORT буде використано при привʼязці порту, що дозволяє більш ніж одному екземпляру привʼязуватися до однієї адреси та порту. [default=false]</p></td>
      </tr>
      <tr>
         <td colspan="2">--pod-max-in-unschedulable-pods-duration duration&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 5m0s</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: максимальний час, протягом якого Pod може перебувати в unschedulablePods. Якщо Pod залишається там довше за це значення, його переміщують до backoffQ або activeQ. Прапорець буде вилучено в наступній версії.</p></td>
      </tr>
      <tr>
         <td colspan="2">--profiling&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: true</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>ЗАСТАРІЛО: увімкнути профілювання через веб-інтерфейс host:port/debug/pprof/. Цей параметр ігнорується, якщо для --config вказано конфігураційний файл.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-allowed-names strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список загальних імен клієнтських сертифікатів, щоб дозволити вказувати імена користувачів у заголовках, визначених параметром --requestheader-username-headers. Якщо він порожній, можна використовувати будь-який сертифікат клієнта, підтверджений центрами сертифікації у файлі --requestheader-client-ca-file.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-client-ca-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Пакет кореневих сертифікатів для перевірки клієнтських сертифікатів на вхідних запитах перед тим, як довіряти іменам користувачів у заголовках, визначених параметром --requestheader-username-headers. ПОПЕРЕДЖЕННЯ: зазвичай не залежить від авторизації, яку вже виконано для вхідних запитів.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-extra-headers-prefix strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "x-remote-extra-"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список префіксів заголовків запитів для перевірки. Запропоновано X-Remote-Extra-.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-group-headers strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "x-remote-group"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність груп. Пропонується X-Remote-Group.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-uid-headers strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність UID. Пропонується X-Remote-Uid. Потребує увімкнення функції RemoteRequestHeaderUID.</p></td>
      </tr>
      <tr>
         <td colspan="2">--requestheader-username-headers strings&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: "x-remote-user"</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Список заголовків запитів для перевірки на наявність імен користувачів. X-Remote-User є поширеним.</p></td>
      </tr>
      <tr>
         <td colspan="2">--secure-port int&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Типово: 10259</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Порт, на якому обслуговувати HTTPS з автентифікацією та авторизацією. Якщо 0, не обслуговувати HTTPS взагалі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--show-hidden-metrics-for-version string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Попередня версія, для якої ви хочете показати приховані метрики. Значення має лише попередня мінорна версія, інші значення не будуть дозволені. Формат: &lt;major&gt;.&lt;minor&gt;, наприклад: '1.16'. Мета цього формату - переконатися, що ви маєте можливість помітити, що наступний реліз приховує додаткові метрики, замість того, щоб дивуватися, коли вони будуть назавжди вилучені в наступному релізі.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-cert-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл, що містить типовий сертифікат x509 для HTTPS. (Сертифікат центру сертифікації, якщо такий є, додається після сертифіката сервера). Якщо HTTPS-сервіс увімкнено, а --tls-cert-file і --tls-private-key-file не вказано, для публічної адреси буде згенеровано самопідписаний сертифікат і ключ, які буде збережено в теці, вказаній в --cert-dir.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-cipher-suites strings</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розділений комами список наборів шифрів для сервера. Якщо не вказано, буде використано типовий набір шифрів Go.<br/>
         Значення, яким надається перевага: TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256, TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384, TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305, TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256, TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384, TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305, TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256.<br/>
         Небезпечні значення: TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_ECDSA_WITH_RC4_128_SHA, TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA, TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256, TLS_ECDHE_RSA_WITH_RC4_128_SHA, TLS_RSA_WITH_3DES_EDE_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA, TLS_RSA_WITH_AES_128_CBC_SHA256, TLS_RSA_WITH_AES_128_GCM_SHA256, TLS_RSA_WITH_AES_256_CBC_SHA, TLS_RSA_WITH_AES_256_GCM_SHA384, TLS_RSA_WITH_RC4_128_SHA.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-curve-preferences int32Slice&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: []</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Розділений комами список числових значень Go crypto/tls CurveID, як дозволені механізми обміну ключами для сервера. Підтримувані значення залежать від версії Go, що використовується. Див. https://pkg.go.dev/crypto/tls#CurveID для значень, підтримуваних для кожної версії Go. Порядок списку ігнорується, а механізми обміну ключами обираються Go з цього списку за внутрішнім порядком пріоритету. Якщо не вказано, будуть використані типові криві Go.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-min-version string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Мінімальна підтримувана версія TLS. Можливі значення: VersionTLS10, VersionTLS11, VersionTLS12, VersionTLS13</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-private-key-file string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Файл, що містить типовий приватний ключ x509, який відповідає --tls-cert-file.</p></td>
      </tr>
      <tr>
         <td colspan="2">--tls-sni-cert-key string</td>
      </tr>
      <tr>
         <td></td>
         <td style="line-height: 130%; word-wrap: break-word;"><p>Пара шляхів до файлів сертифіката X.509 і приватного ключа, до яких за бажанням додається список шаблонів доменів у вигляді повних доменних імен, можливо, з префіксальними підстановними сегментами. У шаблонах доменів також можна вказувати IP-адреси, але лише якщо API-сервер має доступ до IP-адреси, яку запитує клієнт. Якщо шаблони доменів не задано, використовуються імена із сертифікатів. Збіги без підстановних знаків мають перевагу над збігами з підстановними знаками, а явні шаблони доменів мають перевагу над отриманими іменами. Для кількох пар ключа й сертифіката використовуйте --tls-sni-cert-key кілька разів. Приклади: &quot;example.crt,example.key&quot; або &quot;foo.crt,foo.key:*.foo.com,foo.com&quot;.</p></td>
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
