<!--
### Synopsis

Commands related to handling Kubernetes certificates
-->
### 概要

处理 Kubernetes 证书相关的命令。

```shell
kubeadm certs [flags]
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
<td colspan="2">-h, --help</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">  
<p>
<!--
help for certs
-->
<code>certs</code> 操作的帮助命令。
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
指向“真实”宿主机根文件系统的路径。这将导致 kubeadm 执行 chroot 操作，进入所提供的路径。  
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
用于表示日志详细程度的数值。
</p></td>  
</tr>  

</tbody>
</table>
