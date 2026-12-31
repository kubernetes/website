---
title: Cài đặt và cấu hình kubectl trên Windows
content_type: task
weight: 10
---

## {{% heading "prerequisites" %}}

Bạn phải sử dụng phiên bản kubectl chênh lệch không quá một phiên bản phụ (minor version)
so với cụm của bạn. Ví dụ, client v{{< skew currentVersion >}} có thể giao tiếp
với các control plane v{{< skew currentVersionAddMinor -1 >}}, v{{< skew currentVersionAddMinor 0 >}}
và v{{< skew currentVersionAddMinor 1 >}}.
Sử dụng phiên bản kubectl tương thích mới nhất giúp tránh các sự cố không lường trước.

## Cài đặt kubectl trên Windows {#install-kubectl-on-windows}

Có các cách sau để cài đặt kubectl trên Windows:

- [Cài đặt tệp nhị phân kubectl trên Windows (tải xuống trực tiếp hoặc dùng curl)](#install-kubectl-binary-on-windows-via-direct-download-or-curl)
- [Cài đặt trên Windows bằng Chocolatey, Scoop hoặc winget](#install-nonstandard-package-tools)

### Cài đặt tệp nhị phân kubectl trên Windows (tải xuống trực tiếp hoặc dùng curl) {#install-kubectl-binary-on-windows-via-direct-download-or-curl}

1. Bạn có hai lựa chọn để cài đặt kubectl trên thiết bị Windows của mình

   - Tải xuống trực tiếp:
     
     Truy cập [trang phát hành Kubernetes](https://kubernetes.io/releases/download/#binaries) để tải xuống trực tiếp tệp nhị phân của bản vá {{< skew currentVersion >}} mới nhất dành cho kiến trúc máy của bạn. Hãy đảm bảo chọn đúng tệp nhị phân cho kiến trúc đó (ví dụ: amd64, arm64, v.v.).
   
   - Dùng curl:

     Nếu bạn đã cài đặt `curl`, hãy dùng lệnh sau:

     ```powershell
     curl.exe -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl.exe"
     ```

   {{< note >}}
   Để biết phiên bản ổn định mới nhất (ví dụ: để dùng trong script), hãy xem
   [https://dl.k8s.io/release/stable.txt](https://dl.k8s.io/release/stable.txt).
   {{< /note >}}

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc)

   Tải xuống tệp checksum của `kubectl`:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl.exe.sha256"
   ```

   Kiểm tra tệp nhị phân `kubectl` bằng tệp checksum:

   - Dùng Command Prompt để so sánh thủ công kết quả của `CertUtil` với tệp checksum đã tải xuống:

     ```cmd
     CertUtil -hashfile kubectl.exe SHA256
     type kubectl.exe.sha256
     ```

   - Dùng PowerShell để tự động kiểm tra bằng toán tử `-eq`,
     cho kết quả `True` hoặc `False`:

     ```powershell
      $(Get-FileHash -Algorithm SHA256 .\kubectl.exe).Hash -eq $(Get-Content .\kubectl.exe.sha256)
     ```

1. Thêm thư mục chứa tệp nhị phân `kubectl` vào cuối hoặc đầu biến môi trường `PATH` của bạn.

1. Kiểm tra để đảm bảo phiên bản `kubectl` trùng với phiên bản đã tải xuống:

   ```cmd
   kubectl version --client
   ```
   
   Hoặc dùng lệnh sau để xem thông tin chi tiết về phiên bản:

   ```cmd
   kubectl version --client --output=yaml
   ```



{{< note >}}
[Docker Desktop cho Windows](https://docs.docker.com/docker-for-windows/#kubernetes)
thêm phiên bản `kubectl` riêng của nó vào `PATH`. Nếu đã cài đặt Docker Desktop trước đó,
bạn có thể cần đặt mục `PATH` của mình trước mục do trình cài đặt Docker Desktop
thêm vào, hoặc xóa `kubectl` của Docker Desktop.
{{< /note >}}

### Cài đặt trên Windows bằng Chocolatey, Scoop hoặc winget {#install-nonstandard-package-tools}

1. Để cài đặt kubectl trên Windows, bạn có thể sử dụng trình quản lý gói [Chocolatey](https://chocolatey.org),
   trình cài đặt dòng lệnh [Scoop](https://scoop.sh) hoặc trình quản lý gói
   [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/).

   {{< tabs name="kubectl_win_install" >}}
   {{% tab name="choco" %}}
   ```powershell
   choco install kubernetes-cli
   ```
   {{% /tab %}}
   {{% tab name="scoop" %}}
   ```powershell
   scoop install kubectl
   ```
   {{% /tab %}}
   {{% tab name="winget" %}}
   ```powershell
   winget install -e --id Kubernetes.kubectl
   ```
   {{% /tab %}}
   {{< /tabs >}}

1. Kiểm tra để đảm bảo phiên bản bạn đã cài đặt là mới nhất:

   ```powershell
   kubectl version --client
   ```

1. Di chuyển đến thư mục home của bạn:

   ```powershell
   # Nếu bạn đang dùng cmd.exe, hãy chạy: cd %USERPROFILE%
   cd ~
   ```

1. Tạo thư mục `.kube`:

   ```powershell
   mkdir .kube
   ```

1. Chuyển đến thư mục `.kube` bạn vừa tạo:

   ```powershell
   cd .kube
   ```

1. Cấu hình kubectl để sử dụng một cụm Kubernetes từ xa:

   ```powershell
   New-Item config -type file
   ```

{{< note >}}
Chỉnh sửa tệp config bằng trình soạn thảo văn bản bạn muốn, chẳng hạn như Notepad.
{{< /note >}}

## Kiểm tra cấu hình kubectl {#verify-kubectl-configuration}

{{< include "included/verify-kubectl.md" >}}

## Các cấu hình và plugin kubectl tùy chọn {#optional-kubectl-configurations-and-plugins}

### Bật tính năng tự động hoàn thành của shell {#enable-shell-autocompletion}

kubectl hỗ trợ tự động hoàn thành lệnh cho Bash, Zsh, Fish và PowerShell,
giúp bạn tiết kiệm rất nhiều thao tác gõ phím.

Dưới đây là các bước thiết lập tự động hoàn thành cho PowerShell.

{{< include "included/optional-kubectl-configs-pwsh.md" >}}

### Cấu hình kuberc {#configure-kuberc}

Xem [kuberc](/docs/reference/kubectl/kuberc) để biết thêm thông tin.

Để xem hướng dẫn từng bước, hãy tham khảo
[Cấu hình kubectl bằng tệp kuberc](/docs/tasks/extend-kubectl/configure-kuberc/).

### Cài đặt plugin `kubectl convert` {#install-kubectl-convert-plugin}

{{< include "included/kubectl-convert-overview.md" >}}

1. Tải xuống bản phát hành mới nhất bằng lệnh:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/release/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl-convert.exe"
   ```

1. Kiểm tra tính hợp lệ của tệp nhị phân (không bắt buộc).

   Tải xuống tệp checksum của `kubectl-convert`:

   ```powershell
   curl.exe -LO "https://dl.k8s.io/v{{< skew currentPatchVersion >}}/bin/windows/amd64/kubectl-convert.exe.sha256"
   ```

   Kiểm tra tệp nhị phân `kubectl-convert` bằng tệp checksum:

   - Dùng Command Prompt để so sánh thủ công kết quả của `CertUtil` với tệp checksum đã tải xuống:

     ```cmd
     CertUtil -hashfile kubectl-convert.exe SHA256
     type kubectl-convert.exe.sha256
     ```

   - Dùng PowerShell để tự động kiểm tra bằng toán tử `-eq`,
     cho kết quả `True` hoặc `False`:

     ```powershell
     $($(CertUtil -hashfile .\kubectl-convert.exe SHA256)[1] -replace " ", "") -eq $(type .\kubectl-convert.exe.sha256)
     ```

1. Thêm thư mục chứa tệp nhị phân `kubectl-convert` vào cuối hoặc đầu biến môi trường `PATH` của bạn.

1. Xác minh plugin đã được cài đặt thành công.

   ```shell
   kubectl convert --help
   ```

   Nếu bạn không thấy lỗi nào, nghĩa là plugin đã được cài đặt thành công.

1. Sau khi cài đặt plugin, hãy dọn dẹp các tệp cài đặt:

   ```powershell
   del kubectl-convert.exe
   del kubectl-convert.exe.sha256
   ```

## {{% heading "whatsnext" %}}

{{< include "included/kubectl-whats-next.md" >}}
