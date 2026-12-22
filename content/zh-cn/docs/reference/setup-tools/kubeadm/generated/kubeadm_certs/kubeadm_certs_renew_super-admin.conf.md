<!--
### Synopsis

Renew the certificate embedded in the kubeconfig file for the super-admin.

Renewals run unconditionally, regardless of certificate expiration date; extra attributes such as SANs will be based on the existing file/certificates, there is no need to resupply them.
-->
### 概要

更新 kubeconfig 文件中超级管理员（super-admin）所对应的证书。

续期操作将无条件进行，不论证书的到期日期是何时；诸如 SAN（使用者可选名称）
之类的额外属性将基于现有文件/证书，无需重新提供。

<!--
Renewal by default tries to use the certificate authority in the local PKI managed by kubeadm; as alternative it is possible to use K8s certificate API for certificate renewal, or as a last option, to generate a CSR request.

After renewal, in order to make changes effective, is required to restart control-plane components and eventually re-distribute the renewed certificate in case the file is used elsewhere.
-->
默认情况下，证书续期会尝试使用由 kubeadm 管理的本地 PKI 中的证书颁发机构；
此外，也可以使用 Kubernetes 证书 API 来进行证书续期，或者作为最后一种选择，
生成一份证书签名请求（CSR）。

续期完成后，为使变更生效，需要重启控制平面组件；
若续期后的证书文件在其他地方也有使用，还需将其重新分发至相应位置。

```shell
kubeadm certs renew super-admin.conf [flags]
```

<!--
### Options
-->
### 选项

<table style="width: 100%; table-layout: fixed;">
<colgroup>
<col span="1" style="width: 10px;" />
<col span="1" />
</colgroup>
<tbody>

<tr>
<!--
--cert-dir string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: "/etc/kubernetes/pki"
-->
<td colspan="2">--cert-dir string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;默认值："/etc/kubernetes/pki"</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">   
<p>
<!--
The path where to save the certificates
-->
保存证书的路径。
</p>
</td>
</tr>

<tr>
<td colspan="2">--config string</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">   
<p>
<!--
Path to a kubeadm configuration file.
-->
kubeadm 配置文件的路径。
</p>
</td>
</tr>

<tr>
<td colspan="2">-h, --help</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">   
<p>
<!--
help for super-admin.conf
-->
<code>super-admin.conf</code> 的帮助信息。
</p>
</td>
</tr>

<tr>
<!--
--kubeconfig string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Default: "/etc/kubernetes/admin.conf"
-->
<td colspan="2">--kubeconfig string&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;默认值："/etc/kubernetes/admin.conf"</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">   
<p>
<!--
The kubeconfig file to use when talking to the cluster. If the flag is not set, a set of standard locations can be searched for an existing kubeconfig file.
-->
与集群交互时所使用的 kubeconfig 文件。
如果未设置该标志，系统会在若干标准位置中查找现有的 kubeconfig 文件。
</p>
</td>
</tr>

</tbody>
</table>

<!--
### Options inherited from parent commands
-->
### 从父命令继承的选项

<table style="width: 100%; table-layout: fixed;">
<colgroup>
<col span="1" style="width: 10px;" />
<col span="1" />
</colgroup>
<tbody>

<tr>
<td colspan="2">--rootfs string</td>
</tr>
<tr>
<td></td>  
<td style="line-height: 130%; word-wrap: break-word;">  
<p>
<!--
The path to the 'real' host root filesystem. This will cause kubeadm to chroot into the provided path.
-->
指向“真实”宿主机根文件系统的路径。这将促使 kubeadm 执行 chroot
操作，进入所提供的路径。
</p>
</td>
</tr>
  
<tr>
<td colspan="2">-v, --v int</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">   
<p>  
<!--  
number for the log level verbosity
-->  
日志级别详细程度的数字。
</p></td>
</tr>  
  
</tbody>
</table>
