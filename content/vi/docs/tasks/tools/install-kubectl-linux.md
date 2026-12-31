---
title: Cài đặt và cấu hình kubectl trên Linux
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Bạn phải sử dụng phiên bản kubectl chênh lệch không quá một phiên bản phụ (minor version)
so với cụm của bạn. Ví dụ, client v{{< skew currentVersion >}} có thể giao tiếp
với các control plane v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
và v{{< skew currentVersionAddMinor 1 >}}.
Sử dụng phiên bản kubectl tương thích mới nhất giúp tránh các sự cố không lường trước.

## Cài đặt kubectl trên Linux {#install-kubectl-on-linux}

Có các cách sau để cài đặt kubectl trên Linux:

- [Cài đặt tệp nhị phân kubectl bằng curl trên Linux](#install-kubectl-binary-with-curl-on-linux)
- [Cài đặt bằng trình quản lý gói mặc định của hệ thống](#install-using-native-package-management)
- [Cài đặt bằng trình quản lý gói khác](#install-using-other-package-management)

### Cài đặt tệp nhị phân kubectl bằng curl trên Linux {#install-kubectl-binary-with-curl-on-linux}

1. Tải xuống bản phát hành mới nhất bằng lệnh:

   {{< tabs name="download_binary_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl"
   {{< /tab >}}
   {{< /tabs >}}

   {{< note >}}
   Để tải xuống một phiên bản cụ thể, hãy thay phần `$(curl -L -s https://dl.k8s.io/release/stable.txt)`
   trong câu lệnh bằng phiên bản đó.

   Ví dụ, để tải xuống phiên bản {{< skew currentPatchVersion >}} trên Linux x86-64, hãy nhập:

   ```bash
   curl -LO https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/linux/amd64/kubectl
   ```

   Còn với Linux ARM64, hãy nhập:

   ```bash
   curl -LO https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/linux/arm64/kubectl
   ```

   {{< /note >}}

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc)

   Tải xuống tệp checksum của kubectl:

   {{< tabs name="download_checksum_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Kiểm tra tệp nhị phân kubectl bằng tệp checksum:

   ```bash
   echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
   ```

   Nếu hợp lệ, kết quả sẽ là:

   ```console
   kubectl: OK
   ```

   Nếu kiểm tra thất bại, `sha256` sẽ thoát với mã trạng thái khác 0 và in ra kết quả tương tự như sau:

   ```console
   kubectl: FAILED
   sha256sum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Hãy tải xuống tệp nhị phân và tệp checksum với cùng phiên bản.
   {{< /note >}}

1. Cài đặt kubectl

   ```bash
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
   ```

   {{< note >}}
   Nếu không có quyền root trên hệ thống đích, bạn vẫn có thể cài đặt
   kubectl vào thư mục `~/.local/bin`:

   ```bash
   chmod +x kubectl
   mkdir -p ~/.local/bin
   mv ./kubectl ~/.local/bin/kubectl
   # sau đó thêm ~/.local/bin vào cuối (hoặc đầu) biến $PATH
   ```

   {{< /note >}}

1. Kiểm tra để đảm bảo phiên bản bạn đã cài đặt là mới nhất:

   ```bash
   kubectl version --client
   ```

   Hoặc dùng lệnh sau để xem thông tin chi tiết về phiên bản:

   ```cmd
   kubectl version --client --output=yaml
   ```

### Cài đặt bằng trình quản lý gói mặc định của hệ thống {#install-using-native-package-management}

{{< tabs name="kubectl_install" >}}
{{% tab name="Các bản phân phối dựa trên Debian" %}}

1. Cập nhật chỉ mục gói `apt` và cài đặt các gói cần thiết để sử dụng kho lưu trữ `apt` của Kubernetes:

   ```shell
   sudo apt-get update
   # apt-transport-https có thể là một gói giả (dummy package); nếu vậy, bạn có thể bỏ qua gói này
   sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
   ```

2. Tải xuống khóa ký công khai cho các kho lưu trữ gói Kubernetes. Tất cả các kho lưu trữ đều dùng chung một khóa ký, vì vậy bạn có thể bỏ qua phiên bản trong URL:

   ```shell
   # Nếu thư mục `/etc/apt/keyrings` không tồn tại, cần tạo thư mục này trước khi chạy lệnh curl, hãy đọc ghi chú bên dưới.
   # sudo mkdir -p -m 755 /etc/apt/keyrings
   curl -fsSL https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
   sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg # cho phép các chương trình APT không có đặc quyền có thể đọc keyring này
   ```
   
{{< note >}}
Trên các bản phát hành cũ hơn Debian 12 và Ubuntu 22.04, thư mục `/etc/apt/keyrings` không tồn tại theo mặc định và cần được tạo trước khi chạy lệnh curl.
{{< /note >}}

3. Thêm kho lưu trữ `apt` phù hợp của Kubernetes. Nếu bạn muốn sử dụng phiên bản Kubernetes khác {{< param "version" >}},
   hãy thay {{< param "version" >}} bằng phiên bản phụ mong muốn trong câu lệnh bên dưới:

   ```shell
   # Lệnh này ghi đè mọi cấu hình hiện có trong /etc/apt/sources.list.d/kubernetes.list
   echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
   sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list   # giúp các công cụ như command-not-found hoạt động đúng
   ```

{{< note >}}
Để nâng cấp kubectl lên một bản phát hành phụ khác, bạn cần tăng phiên bản trong `/etc/apt/sources.list.d/kubernetes.list` trước khi chạy `apt-get update` và `apt-get upgrade`. Quy trình này được mô tả chi tiết hơn trong [Thay đổi kho lưu trữ gói Kubernetes](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

4. Cập nhật chỉ mục gói `apt`, sau đó cài đặt kubectl:

   ```shell
   sudo apt-get update
   sudo apt-get install -y kubectl
   ```

{{% /tab %}}

{{% tab name="Các bản phân phối dựa trên Red Hat" %}}

1. Thêm kho lưu trữ `yum` của Kubernetes. Nếu bạn muốn sử dụng phiên bản Kubernetes
   khác {{< param "version" >}}, hãy thay {{< param "version" >}} bằng
   phiên bản phụ mong muốn trong câu lệnh bên dưới.

   ```bash
   # Lệnh này ghi đè mọi cấu hình hiện có trong /etc/yum.repos.d/kubernetes.repo
   cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
   [kubernetes]
   name=Kubernetes
   baseurl=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/
   enabled=1
   gpgcheck=1
   gpgkey=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/repodata/repomd.xml.key
   EOF
   ```

{{< note >}}
Để nâng cấp kubectl lên một bản phát hành phụ khác, bạn cần tăng phiên bản trong `/etc/yum.repos.d/kubernetes.repo` trước khi chạy `dnf update`. Quy trình này được mô tả chi tiết hơn trong [Thay đổi kho lưu trữ gói Kubernetes](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

2. Cài đặt kubectl bằng `dnf`:

   ```bash
   sudo dnf install -y kubectl
   ```

{{% /tab %}}

{{% tab name="Các bản phân phối dựa trên SUSE" %}}

1. Thêm kho lưu trữ `zypper` của Kubernetes. Nếu bạn muốn sử dụng phiên bản Kubernetes
   khác {{< param "version" >}}, hãy thay {{< param "version" >}} bằng
   phiên bản phụ mong muốn trong câu lệnh bên dưới.

   ```bash
   # Lệnh này ghi đè mọi cấu hình hiện có trong /etc/zypp/repos.d/kubernetes.repo
   cat <<EOF | sudo tee /etc/zypp/repos.d/kubernetes.repo
   [kubernetes]
   name=Kubernetes
   baseurl=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/
   enabled=1
   gpgcheck=1
   gpgkey=https://pkgs.k8s.io/core:/stable:/{{< param "version" >}}/rpm/repodata/repomd.xml.key
   EOF
   ```

{{< note >}}
Để nâng cấp kubectl lên một bản phát hành phụ khác, bạn cần tăng phiên bản trong `/etc/zypp/repos.d/kubernetes.repo`
trước khi chạy `zypper update`. Quy trình này được mô tả chi tiết hơn trong
[Thay đổi kho lưu trữ gói Kubernetes](/docs/tasks/administer-cluster/kubeadm/change-package-repository/).
{{< /note >}}

2. Cập nhật `zypper` và xác nhận việc thêm kho lưu trữ mới:
   
   ```bash
   sudo zypper update
   ```

   Khi thông báo này xuất hiện, hãy nhấn 't' hoặc 'a':

   ```
   New repository or package signing key received:

   Repository:       Kubernetes
   Key Fingerprint:  1111 2222 3333 4444 5555 6666 7777 8888 9999 AAAA
   Key Name:         isv:kubernetes OBS Project <isv:kubernetes@build.opensuse.org>
   Key Algorithm:    RSA 2048
   Key Created:      Thu 25 Aug 2022 01:21:11 PM -03
   Key Expires:      Sat 02 Nov 2024 01:21:11 PM -03 (expires in 85 days)
   Rpm Name:         gpg-pubkey-9a296436-6307a177

   Note: Signing data enables the recipient to verify that no modifications occurred after the data
   were signed. Accepting data with no, wrong or unknown signature can lead to a corrupted system
   and in extreme cases even to a system compromise.

   Note: A GPG pubkey is clearly identified by its fingerprint. Do not rely on the key's name. If
   you are not sure whether the presented key is authentic, ask the repository provider or check
   their web site. Many providers maintain a web page showing the fingerprints of the GPG keys they
   are using.

   Do you want to reject the key, trust temporarily, or trust always? [r/t/a/?] (r): a
   ```
   
3. Cài đặt kubectl bằng `zypper`:

   ```bash
   sudo zypper install -y kubectl
   ```

{{% /tab %}}
{{< /tabs >}}

### Cài đặt bằng trình quản lý gói khác {#install-using-other-package-management}

{{< tabs name="other_kubectl_install" >}}
{{% tab name="Snap" %}}
Nếu bạn đang dùng Ubuntu hoặc một bản phân phối Linux khác có hỗ trợ
trình quản lý gói [snap](https://snapcraft.io/docs/core/install), kubectl
có sẵn dưới dạng ứng dụng [snap](https://snapcraft.io/).

```shell
snap install kubectl --classic
kubectl version --client
```

{{% /tab %}}

{{% tab name="Homebrew" %}}
Nếu bạn đang dùng Linux và sử dụng trình quản lý gói [Homebrew](https://docs.brew.sh/Homebrew-on-Linux),
kubectl có sẵn để [cài đặt](https://docs.brew.sh/Homebrew-on-Linux#install).

```shell
brew install kubectl
kubectl version --client
```

{{% /tab %}}

{{< /tabs >}}

## Kiểm tra cấu hình kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Các cấu hình và plugin kubectl tùy chọn {#optional-kubectl-configurations-and-plugins}

### Bật tính năng tự động hoàn thành của shell {#enable-shell-autocompletion}

kubectl hỗ trợ tự động hoàn thành lệnh cho Bash, Zsh, Fish và PowerShell,
giúp bạn tiết kiệm rất nhiều thao tác gõ phím.

Dưới đây là các bước thiết lập tự động hoàn thành cho Bash, Fish và Zsh.

{{< tabs name="kubectl_autocompletion" >}}
{{< tab name="Bash" include="included/optional-kubectl-configs-bash-linux.md" />}}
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

   {{< tabs name="download_convert_binary_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl-convert"
   {{< /tab >}}
   {{< /tabs >}}

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc)

   Tải xuống tệp checksum của kubectl-convert:

   {{< tabs name="download_convert_checksum_linux" >}}
   {{< tab name="x86-64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< tab name="ARM64" codelang="bash" >}}
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl-convert.sha256"
   {{< /tab >}}
   {{< /tabs >}}

   Kiểm tra tệp nhị phân kubectl-convert bằng tệp checksum:

   ```bash
   echo "$(cat kubectl-convert.sha256) kubectl-convert" | sha256sum --check
   ```

   Nếu hợp lệ, kết quả sẽ là:

   ```console
   kubectl-convert: OK
   ```

   Nếu kiểm tra thất bại, `sha256` sẽ thoát với mã trạng thái khác 0 và in ra kết quả tương tự như sau:

   ```console
   kubectl-convert: FAILED
   sha256sum: WARNING: 1 computed checksum did NOT match
   ```

   {{< note >}}
   Hãy tải xuống tệp nhị phân và tệp checksum có cùng phiên bản.
   {{< /note >}}

1. Cài đặt kubectl-convert

   ```bash
   sudo install -o root -g root -m 0755 kubectl-convert /usr/local/bin/kubectl-convert
   ```

1. Xác minh plugin đã được cài đặt thành công

   ```shell
   kubectl convert --help
   ```

   Nếu bạn không thấy lỗi nào, nghĩa là plugin đã được cài đặt thành công.

1. Sau khi cài đặt plugin, hãy dọn dẹp các tệp cài đặt:

   ```bash
   rm kubectl-convert kubectl-convert.sha256
   ```

## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}
