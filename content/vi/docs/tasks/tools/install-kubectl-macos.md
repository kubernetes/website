---
title: Cài đặt và cấu hình kubectl trên macOS
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Bạn phải sử dụng phiên bản kubectl chênh lệch không quá một phiên bản phụ (minor version)
so với cụm của bạn. Ví dụ, client v{{< skew currentVersion >}} có thể giao tiếp
với các control plane v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
và v{{< skew currentVersionAddMinor 1 >}}.
Sử dụng phiên bản kubectl tương thích mới nhất giúp tránh các sự cố không lường trước.

## Cài đặt kubectl trên macOS {#install-kubectl-on-macos}

Có các cách sau để cài đặt kubectl trên macOS:

- [Cài đặt kubectl trên macOS](#install-kubectl-on-macos)
  - [Cài đặt tệp nhị phân kubectl bằng curl trên macOS](#install-kubectl-binary-with-curl-on-macos)
  - [Cài đặt bằng Homebrew trên macOS](#install-with-homebrew-on-macos)
  - [Cài đặt bằng Macports trên macOS](#install-with-macports-on-macos)
- [Kiểm tra cấu hình kubectl](#verify-kubectl-configuration)
- [Các cấu hình và plugin kubectl tùy chọn](#optional-kubectl-configurations-and-plugins)
  - [Bật tính năng tự động hoàn thành của shell](#enable-shell-autocompletion)
  - [Cài đặt plugin `kubectl convert`](#install-kubectl-convert-plugin)

### Cài đặt tệp nhị phân kubectl bằng curl trên macOS {#install-kubectl-binary-with-curl-on-macos}

1. Tải xuống bản phát hành mới nhất:

   {{< tabs name="download_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl"
   {{< /tab >}}
   {{< /tabs >}}

   {{< note >}}
   Để tải xuống một phiên bản cụ thể, hãy thay phần `$(curl -L -s https://dl.k8s.io/release/stable.txt)`
   trong câu lệnh bằng phiên bản đó.

   Ví dụ, để tải xuống phiên bản {{< skew currentPatchVersion >}} trên macOS dùng chip Intel, hãy nhập:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/amd64/kubectl"
   ```

   Còn với macOS dùng chip Apple Silicon, hãy nhập:

   ```bash
   curl -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/darwin/arm64/kubectl"
   ```

   {{< /note >}}

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc)

   Tải xuống tệp checksum của kubectl:

   {{< tabs name="download_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl.sha256"
   {{< /tab >}}
   {{< /tabs >}}
  
   Kiểm tra tệp nhị phân kubectl bằng tệp checksum:

   ```bash
   echo "$(cat kubectl.sha256)  kubectl" | shasum -a 256 --check
   ```

   Nếu hợp lệ, kết quả sẽ là:

   ```console
   kubectl: OK
   ```

   Nếu kiểm tra thất bại, `shasum` sẽ thoát với mã trạng thái khác 0 và in ra kết quả tương tự như sau:

   ```console
   kubectl: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Hãy tải xuống tệp nhị phân và tệp checksum có cùng phiên bản.
   {{< /note >}}

1. Cấp quyền thực thi cho tệp nhị phân kubectl.

   ```bash
   chmod +x ./kubectl
   ```

1. Di chuyển tệp nhị phân kubectl đến một vị trí nằm trong `PATH` của hệ thống.

   ```bash
   sudo mv ./kubectl /usr/local/bin/kubectl
   sudo chown root: /usr/local/bin/kubectl
   ```

   {{< note >}}
   Hãy đảm bảo `/usr/local/bin` có trong biến môi trường PATH của bạn.
   {{< /note >}}

1. Kiểm tra để đảm bảo phiên bản bạn đã cài đặt là mới nhất:

   ```bash
   kubectl version --client
   ```
   
   Hoặc dùng lệnh sau để xem thông tin chi tiết về phiên bản:

   ```cmd
   kubectl version --client --output=yaml
   ```

1. Sau khi cài đặt và kiểm tra kubectl, hãy xóa tệp checksum:

   ```bash
   rm kubectl.sha256
   ```

### Cài đặt bằng Homebrew trên macOS {#install-with-homebrew-on-macos}

Nếu bạn đang dùng macOS và sử dụng trình quản lý gói [Homebrew](https://brew.sh/),
bạn có thể cài đặt kubectl bằng Homebrew.

1. Chạy lệnh cài đặt:

   ```bash
   brew install kubectl
   ```

   hoặc

   ```bash
   brew install kubernetes-cli
   ```

1. Kiểm tra để đảm bảo phiên bản bạn đã cài đặt là mới nhất:

   ```bash
   kubectl version --client
   ```

### Cài đặt bằng Macports trên macOS {#install-with-macports-on-macos}

Nếu bạn đang dùng macOS và sử dụng trình quản lý gói [Macports](https://macports.org/),
bạn có thể cài đặt kubectl bằng Macports.

1. Chạy lệnh cài đặt:

   ```bash
   sudo port selfupdate
   sudo port install kubectl
   ```

1. Kiểm tra để đảm bảo phiên bản bạn đã cài đặt là mới nhất:

   ```bash
   kubectl version --client
   ```

## Kiểm tra cấu hình kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Các cấu hình và plugin kubectl tùy chọn {#optional-kubectl-configurations-and-plugins}

### Bật tính năng tự động hoàn thành của shell {#enable-shell-autocompletion}

kubectl hỗ trợ tự động hoàn thành lệnh cho Bash, Zsh, Fish và PowerShell,
giúp bạn tiết kiệm rất nhiều thao tác gõ phím.

Dưới đây là các bước thiết lập tự động hoàn thành cho Bash, Fish và Zsh.

{{< tabs name="kubectl_autocompletion" >}}
{{< tab name="Bash" include="included/optional-kubectl-configs-bash-mac.md" />}}
{{< tab name="Fish" include="included/optional-kubectl-configs-fish.md" />}}
{{< tab name="Zsh" include="included/optional-kubectl-configs-zsh.md" />}}
{{< /tabs >}}

### Cấu hình kuberc {#configure-kuberc}

Xem [kuberc](/docs/reference/kubectl/kuberc) để biết thêm thông tin.

Để xem hướng dẫn từng bước, hãy tham khảo
[Cấu hình kubectl bằng tệp kuberc](/docs/tasks/extend-kubectl/configure-kuberc/).

### Cài đặt plugin `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Tải xuống bản phát hành mới nhất bằng lệnh:

   {{< tabs name="download_convert_binary_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert"
   {{< /tab >}}
   {{< /tabs >}}

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc)

   Tải xuống tệp checksum của kubectl-convert:

   {{< tabs name="download_convert_checksum_macos" >}}
   {{< tab name="Intel" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< tab name="Apple Silicon" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/arm64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Kiểm tra tệp nhị phân kubectl-convert bằng tệp checksum:

   ```bash
   echo "$(cat kubectl-convert.sha256)  kubectl-convert" | shasum -a 256 --check
   ```

   Nếu hợp lệ, kết quả sẽ là:

   ```console
   kubectl-convert: OK
   ```

   Nếu kiểm tra thất bại, `shasum` sẽ thoát với mã trạng thái khác 0 và in ra kết quả tương tự như sau:

   ```console
   kubectl-convert: FAILED
   shasum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Hãy tải xuống tệp nhị phân và tệp checksum có cùng phiên bản.
   {{< /note >}}

1. Cấp quyền thực thi cho tệp nhị phân kubectl-convert

   ```bash
   chmod +x ./kubectl-convert
   ```

1. Di chuyển tệp nhị phân kubectl-convert đến một vị trí nằm trong `PATH` của hệ thống.

   ```bash
   sudo mv ./kubectl-convert /usr/local/bin/kubectl-convert
   sudo chown root: /usr/local/bin/kubectl-convert
   ```

   {{< note >}}
   Hãy đảm bảo `/usr/local/bin` có trong biến môi trường PATH của bạn.
   {{< /note >}}

1. Xác minh plugin đã được cài đặt thành công

   ```shell
   kubectl convert --help
   ```

   Nếu bạn không thấy lỗi nào, nghĩa là plugin đã được cài đặt thành công.

1. Sau khi cài đặt plugin, hãy dọn dẹp các tệp cài đặt:

   ```bash
   rm kubectl-convert kubectl-convert.sha256
   ```

### Gỡ cài đặt kubectl trên macOS {#uninstall-kubectl-on-macos}

Tùy thuộc vào cách bạn đã cài đặt `kubectl`, hãy sử dụng một trong các cách sau.

### Gỡ cài đặt kubectl bằng dòng lệnh {#uninstall-kubectl-using-the-command-line}

1.  Tìm vị trí tệp nhị phân `kubectl` trên hệ thống của bạn:

    ```bash
    which kubectl
    ```

1.  Xóa tệp nhị phân `kubectl`:

    ```bash
    sudo rm <path>
    ```
    Thay `<path>` bằng đường dẫn đến tệp nhị phân `kubectl` ở bước trước. Ví dụ: `sudo rm /usr/local/bin/kubectl`.

### Gỡ cài đặt kubectl bằng Homebrew {#uninstall-kubectl-using-homebrew}

Nếu bạn đã cài đặt `kubectl` bằng Homebrew, hãy chạy lệnh sau:

```bash
brew remove kubectl
```
  
## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}


