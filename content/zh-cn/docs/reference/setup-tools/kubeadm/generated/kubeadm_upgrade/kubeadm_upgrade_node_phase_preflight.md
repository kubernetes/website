<!--
Run upgrade node pre-flight checks

### Synopsis

Run pre-flight checks for kubeadm upgrade node.
-->
执行升级节点的预检。

### 概要

执行 kubeadm 升级节点的预检。

```shell
kubeadm upgrade node phase preflight [flags]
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
help for preflight
-->
<code>preflight</code> 操作的帮助命令。
</p>
</td>
</tr>

<tr>
<td colspan="2">--ignore-preflight-errors strings</td>
</tr>
<tr>
<td></td>   
<td style="line-height: 130%; word-wrap: break-word;">  
<p>
<!--
A list of checks whose errors will be shown as warnings. Example: 'IsPrivilegedUser,Swap'. Value 'all' ignores errors from all checks.
-->
错误将显示为警告的检查清单。示例：'IsPrivilegedUser,Swap'。值为 'all'
表示忽略所有检查的错误。
</p>
</td>
</tr>

</tbody>
</table>

<!--
### Options inherited from parent commands
-->
### 继承于父命令的选项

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
指向“真实”宿主机根文件系统的路径。这将促使 kubeadm 执行 chroot 操作，进入所提供的路径。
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
</p>    
</td>   
</tr>  

</tbody>
</table>
