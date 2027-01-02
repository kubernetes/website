---
title: DRAデバイスメタデータにアクセスする
content_type: task
min-kubernetes-server-version: v1.37
weight: 30
---

{{< feature-state state="beta" for_k8s_version="v1.37" >}}

<!-- overview -->

このページでは、_Dynamic Resource Allocation(DRA)_ を使用するコンテナから[デバイスメタデータ](/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#device-metadata)にアクセスする方法を示します。
デバイスメタデータにより、ワークロードはコンテナ内の既知のパスにあるJSONファイルを読むことで、デバイス属性やネットワークインターフェースの詳細など、割り当てられたデバイスに関する情報を検出できます。

このページを読む前に、[Dynamic Resource Allocation(DRA)](/docs/concepts/resource-management/dynamic-resource-allocation/)と、[ワークロードにデバイスを割り当てる](/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/)方法を理解してください。

<!-- body -->

## {{% heading "prerequisites" %}}

{{< include "task-tutorial-prereqs.md" >}} {{< version-check >}}

* クラスター管理者によりDRAのセットアップ、デバイスの接続、ドライバーのインストールが完了していることを確認してください。
  詳細については、[クラスターでDRAをセットアップする](/docs/tasks/configure-pod-container/assign-resources/set-up-dra-cluster)を参照してください。
* クラスターにデプロイされているDRAドライバーが、デバイスメタデータをサポートしていることを確認してください。
  [DRA kubeletプラグイン](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/kubeletplugin)を使用するドライバー作成者は、[`EnableDeviceMetadata`](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/kubeletplugin#EnableDeviceMetadata)を用いてサポートを有効にし、選択したバージョンに`metadata.resource.k8s.io/v1beta1`を含める必要があります。
  ドライバーは、古いコンシューマーとの互換性のために`v1alpha1`を発行することもできます。

## ResourceClaimを使用してデバイスメタデータにアクセスする {#access-metadata-resourceclaim}

直接参照するResourceClaimを使用してデバイスを割り当てる場合、デバイスメタデータファイルはコンテナ内の次のパスに配置されます:

```
/var/run/kubernetes.io/dra-device-attributes/resourceclaims/<claimName>/<requestName>/<driverName>-metadata.json
```

1. 次のマニフェストの例を確認します:

   {{% code_sample file="dra/dra-device-metadata-pod.yaml" %}}

   このマニフェストは、`gpu.example.com` DeviceClassからデバイスを要求する`gpu-claim`という名前のResourceClaimと、デバイスメタデータを読み取るPodを作成します。

1. ResourceClaimとPodを作成します:

   ```shell
   kubectl apply -f https://k8s.io/examples/dra/dra-device-metadata-pod.yaml
   ```

1. Podが実行中になった後、メタデータを確認するためにコンテナのログを表示します:

   ```shell
   kubectl logs gpu-metadata-reader
   ```

   出力は次のようになります:

   ```
   === DRA device metadata ===
   /var/run/kubernetes.io/dra-device-attributes/resourceclaims/gpu-claim/gpu/gpu.example.com-metadata.json
   {
     "kind": "DeviceMetadata",
     "apiVersion": "metadata.resource.k8s.io/v1beta1",
     ...
   }
   ```

1. メタデータファイル全体を調べるには、コンテナに対してexecを実行します:

   ```shell
   kubectl exec gpu-metadata-reader -- \
     cat /var/run/kubernetes.io/dra-device-attributes/resourceclaims/gpu-claim/gpu/gpu.example.com-metadata.json
   ```

   メタデータファイルはJSONストリームです。
   ドライバーが選択した各APIバージョンにつき1つのオブジェクトが、ドライバーによって構成された順序で含まれます。
   ドライバーは、最新のバージョンを先頭に置くべきです。
   各オブジェクトのデバイスメタデータは互いに同等であり、このコマンドはJSONオブジェクトを複数出力する場合があります。

   出力には、モデル、ドライバーのバージョン、デバイスUUIDなどのデバイス属性が含まれます。
   デバイス容量は、メタデータスキーマの一部ではありません。
   JSON構造の詳細については、[メタデータスキーマ](/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#device-metadata-schema)を参照してください。

## ResourceClaimTemplateを使用してデバイスメタデータにアクセスする {#access-metadata-template}

ResourceClaimTemplateを使用する場合、KubernetesはPodごとにResourceClaimを生成します。
生成されるクレーム名は予測できないため、メタデータファイルは、代わりにPodのクレーム参照名を使用するパスに配置されます:

```
/var/run/kubernetes.io/dra-device-attributes/resourceclaimtemplates/<podClaimName>/<requestName>/<driverName>-metadata.json
```

`<podClaimName>`は、Podの`spec.resourceClaims[]`エントリにある`name`フィールドに対応します。
JSONメタデータは、この対応を記録する`podClaimName`フィールドも含みます。

1. 次のマニフェスト例を確認します:

   {{% code_sample file="dra/dra-device-metadata-template-pod.yaml" %}}

   このマニフェストは、ResourceClaimTemplateとPodを作成します。
   各Podは、生成された独自のResourceClaimを持ちます。
   メタデータのパスには、Podのクレーム参照名 `my-gpu` を使用します。

1. ResourceClaimTemplateとPodを作成します:

   ```shell
   kubectl apply -f https://k8s.io/examples/dra/dra-device-metadata-template-pod.yaml
   ```

1. Podが実行中になった後、メタデータを表示します:

   ```shell
   kubectl exec gpu-metadata-template-reader -- \
     cat /var/run/kubernetes.io/dra-device-attributes/resourceclaimtemplates/my-gpu/gpu/gpu.example.com-metadata.json
   ```

## アプリケーションでメタデータを読み取る {#read-metadata-application}

### Goアプリケーション {#go-applications}

[`k8s.io/dynamic-resource-allocation/devicemetadata`](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/devicemetadata)パッケージは、メタデータファイルを読み取るために用意された関数を提供します。
これらの関数は、バージョンネゴシエーションを自動的に処理し、メタデータストリームをデコードして内部型に変換します。
これにより、手動でバージョンを確認しなくても、スキーマのバージョンをまたいでコードが動作します。
これらは、不明なAPIバージョンのオブジェクトをスキップし、互換性のある最初のオブジェクトを返します。

直接参照するResourceClaimの場合:

```go
import "k8s.io/dynamic-resource-allocation/devicemetadata"

dm, err := devicemetadata.ReadResourceClaimMetadata("gpu-claim", "gpu")
```

テンプレートから生成されたクレームの場合(Podのクレーム参照名を使用):

```go
dm, err := devicemetadata.ReadResourceClaimTemplateMetadata("my-gpu", "gpu")
```

特定のドライバー名がわかっている場合は、1つのドライバーのメタデータファイルを読み取れます:

```go
dm, err := devicemetadata.ReadResourceClaimMetadataWithDriverName("gpu.example.com", "gpu-claim", "gpu")
```

すべてのドライバーを読み取る関数は、マージされたリクエストとデバイスごとの属性を含む`*metadata.DeviceMetadata`を返します。
ドライバー名を受け取る関数は、そのドライバーのファイルから完全なメタデータオブジェクトを返します。

読み取りヘルパー関数は、それを検証せずにデコードします。
検証をオプトインするには、ファイルを開いて[`DecodeMetadataFromStream`](https://pkg.go.dev/k8s.io/dynamic-resource-allocation/devicemetadata#DecodeMetadataFromStream)を使用します:

```go
import (
	"encoding/json"
	"os"

	"k8s.io/dynamic-resource-allocation/api/metadata"
	"k8s.io/dynamic-resource-allocation/devicemetadata"
)

func readMetadata(path string) (*metadata.DeviceMetadata, error) {
	file, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer file.Close()

	var deviceMetadata metadata.DeviceMetadata
	var validationErr error
	err = devicemetadata.DecodeMetadataFromStream(
		json.NewDecoder(file),
		&deviceMetadata,
		devicemetadata.DecodeMetadataWithValidationResult(&validationErr),
	)
	if err != nil {
		return nil, err
	}
	if validationErr != nil {
		return nil, validationErr
	}
	return &deviceMetadata, nil
}
```

デコードと検証は別々の結果を持ちます。
検証エラーがあっても、デコーダーが`deviceMetadata`に値を設定することは妨げられません。
DRA kubeletプラグインはオブジェクトを書き込む前に検証しないため、メタデータがカスタムドライバーから来る場合に検証は有用です。

他の言語のアプリケーションは、JSONストリームを1オブジェクトずつデコードし、各`apiVersion`の確認、および不明なバージョンのスキップをして、サポートする最初のバージョンを使用できます。

## クリーンアップ {#clean-up}

作成したリソースを削除します:

```shell
kubectl delete -f https://k8s.io/examples/dra/dra-device-metadata-pod.yaml
kubectl delete -f https://k8s.io/examples/dra/dra-device-metadata-template-pod.yaml
```

## {{% heading "whatsnext" %}}

* [DRAデバイスメタデータについてさらに学ぶ](/docs/concepts/resource-management/dynamic-resource-allocation/dra-observability/#device-metadata)
* [DRAを使用してワークロードにデバイスを割り当てる](/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/)
* 設計の詳細については、[KEP-5304](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/5304-dra-attributes-downward-api)を参照してください。
