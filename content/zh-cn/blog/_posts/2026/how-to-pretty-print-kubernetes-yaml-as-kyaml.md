---
layout: blog
title: "如何将 Kubernetes YAML 格式化输出为 KYAML，以及为什么要这样做"
date: 2026-08-11T10:00:00-08:00
slug: how-to-pretty-print-kubernetes-yaml-as-kyaml
author: >
  [Kashish Verma](https://github.com/KashishV999)
translator: >
  [Xin Li](https://github.com/my-git9) (DaoCloud)
---
<!--
layout: blog
title: "How to Pretty-Print Your Kubernetes YAML as KYAML and Why You'd Want To"
date: 2026-08-11T10:00:00-08:00
slug: how-to-pretty-print-kubernetes-yaml-as-kyaml
author: >
  [Kashish Verma](https://github.com/KashishV999)
-->

<!--
YAML has been the standard way to write Kubernetes manifests for years. Every example, tutorial, and configuration file you come across is written in it. The problem isn't that YAML is a bad format. It's that YAML gives you a lot of choices, and not all of them are equally good for writing Kubernetes manifests. Some features make files harder to read, some are easy to misuse and others can lead to surprising behavior.
-->
多年来，YAML 一直是编写 Kubernetes 清单的标准方式。
你看到的每个示例、教程和配置文件都使用 YAML 编写。
问题并不在于 YAML 是一种糟糕的格式，而在于它提供了很多选择，
但并非所有选择都适合编写 Kubernetes 清单。
有些特性会让文件更难阅读，有些容易被误用，还有一些可能导致出乎意料的行为。

<!--
The interesting part is that Kubernetes doesn't actually need most of those features. It only relies on a small subset of YAML. This led to a simple question: if Kubernetes only needs a small part of YAML, why not *standardize*  on that part and avoid the rest? Instead of introducing a new configuration language, [SIG CLI](https://github.com/kubernetes/community/tree/main/sig-cli) introduced **KYAML**, a stricter, more consistent way to write YAML. 
-->
有趣的是，Kubernetes 实际上并不需要其中大多数特性，它只依赖 YAML 的一个小子集。
这引出了一个简单的问题：既然 Kubernetes 只需要 YAML 的一小部分，
为什么不将这部分**标准化**，同时避开其余部分呢？
[SIG CLI](https://github.com/kubernetes/community/tree/main/sig-cli) 没有引入新的配置语言，
而是提出了 **KYAML**：一种更严格、更一致的 YAML 编写方式。

<!--
## What is KYAML? 
-->
## 什么是 KYAML？

<!--
***KYAML is a strict subset (or "dialect") of standard YAML, designed to be parseable by the existing ecosystem without any changes, as proposed in [KEP 5295](https://www.kubernetes.dev/resources/keps/5295/).*** It does not introduce a new format or a new parser. It just narrows the scope of choices you make when writing YAML, so everyone ends up making the same ones.
-->
**正如 [KEP 5295](https://www.kubernetes.dev/resources/keps/5295/) 所提出的，
KYAML 是标准 YAML 的严格子集（或“方言”），其设计目标是无需任何改动即可由现有生态系统解析。**
它没有引入新的格式或解析器，只是缩小了你编写 YAML 时的选择范围，
让所有人最终采用相同的写法。

<!--
Think of it less like a new language and more like an agreed-upon style. ***Everything valid in KYAML is valid YAML.*** 
-->
与其把它看作一门新语言，不如把它看作一种约定俗成的风格。
**所有有效的 KYAML 内容都是有效的 YAML。**

<!--
## How KYAML solves it

Standard YAML has a few well-known traps and JSON is not without its own.
-->
## KYAML 如何解决这些问题

标准 YAML 有一些众所周知的陷阱，JSON 也并非没有自己的问题。

<!--
**Whitespace sensitivity.** Indentation defines structure in YAML, which means a wrongly indented file can remain syntactically valid while representing a different object than intended. This gets especially painful with templating tools like Helm, where you are manipulating indentation from outside the YAML context.
-->
**对空白字符敏感。**YAML 使用缩进定义结构，这意味着缩进错误的文件在语法上仍可能有效，
但表示的对象却不是你的本意。
使用 Helm 等模板工具时，这个问题尤其棘手，因为你需要在 YAML 上下文之外操控缩进。

<!--
**Silent type coercion.** String quoting is optional in YAML, which sounds convenient until it is not. Some values that look like strings get coerced into other types without warning. The classic example is the ["Norway Bug"](https://hitchdev.com/strictyaml/why/implicit-typing-removed/).
-->
**隐式类型转换。**YAML 中的字符串可以不使用引号，这听起来很方便，但有时却会带来麻烦。
一些看起来像字符串的值会在没有警告的情况下被转换成其他类型。
经典例子就是[“挪威问题”（Norway Bug）](https://hitchdev.com/strictyaml/why/implicit-typing-removed/)。

```yaml
country: NO
```

<!--
In standard YAML, `NO` is parsed as a boolean `false`, not the string `"NO"` and it has caught more than a few people off guard.
-->
在标准 YAML 中，`NO` 会被解析为布尔值 `false`，而不是字符串 `"NO"`，
这一点已经让不少人感到意外。

<!--
**JSON is not the answer either.** It lacks comment support, is strict about trailing commas, and requires every key to be quoted, none of which makes for a good config writing experience.
-->
**JSON 也不是答案。**它不支持注释，不允许尾随逗号，还要求每个键都加引号；
这些特点都让配置编写体验不够好。

<!--
***KYAML addresses all of these by making structure and types explicit:***

- Does not depend on whitespace for structure
- Always quotes value strings so no silent type coercion
- Always uses `{}` for maps and structs
- Always uses `[]` for lists
- Allows comments and trailing commas, unlike JSON
- Includes a `---` header to distinguish it from JSON at a glance, since both start with `{`
-->
**KYAML 通过明确表达结构和类型来解决上述所有问题：**

- 不依赖空白字符表达结构
- 始终为字符串值加引号，避免隐式类型转换
- 始终使用 `{}` 表示映射和结构体
- 始终使用 `[]` 表示列表
- 与 JSON 不同，允许注释和尾随逗号
- 包含 `---` 头部，以便与 JSON 一目了然地区分，因为两者都以 `{` 开头

<!--
YAML calls this **flow style**, as opposed to the conventional **block style** most people use. KYAML sits halfway between JSON and YAML, more explicit than default YAML, friendlier than JSON.
-->
YAML 将这种写法称为**流式（flow style）**，
与之相对的是大多数人惯用的传统**块式（block style）**。
KYAML 介于 JSON 和 YAML 之间：比默认 YAML 更明确，比 JSON 更友好。

<!--
Here is the same Pod manifest written in both formats for comparison.
-->
下面用两种格式分别编写同一个 Pod 清单，以便对比。

<!--
### Standard YAML
-->
### 标准 YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: demo
spec:
  containers:
    - name: nginx
      image: nginx:1.20
```

### KYAML

```yaml
---
{
  apiVersion: "v1",
  kind: "Pod",
  metadata: {
    name: "my-pod",
    labels: {
      app: "demo",
    },
  },
  spec: {
    containers: [{
      name: "nginx",
      image: "nginx:1.20",
    }],
  },
}
```

<!--
Notice the double-quoted string values, the braces around every mapping, the brackets around the list and the trailing commas. The additional syntax makes the document structure explicit instead of relying on indentation.
-->
请注意用双引号括起来的字符串值、每个映射外层的花括号、列表外层的方括号，以及尾随逗号。
这些额外的语法让文档结构变得明确，而不再依赖缩进。

<!--
## How to pretty print YAML as KYAML

There are different ways to get KYAML output.
-->
## 如何将 YAML 格式化输出为 KYAML 

可以通过多种方式获得 KYAML 输出。

<!--
### Option 1: kubectl -o kyaml
-->
### 方式一：kubectl -o kyaml {#option-1-kubectl--o-kyaml}

<!--
Since Kubernetes 1.34, `kubectl` supports KYAML as a native output format. 
-->
从 Kubernetes 1.34 开始，`kubectl` 原生支持将 KYAML 作为输出格式。

<!--
```bash
# Kubernetes 1.35+ (beta; feature enabled by default, still requires -o kyaml CLI param)
kubectl get deployment my-app -o kyaml

# Kubernetes 1.34 (alpha, opt-in)
export KUBECTL_KYAML=true
kubectl get deployment my-app -o kyaml
```
-->
```bash
# Kubernetes 1.35+（Beta；特性默认启用，但仍需指定 -o kyaml 命令行参数）
kubectl get deployment my-app -o kyaml

# Kubernetes 1.34（Alpha，需要主动启用）
export KUBECTL_KYAML=true
kubectl get deployment my-app -o kyaml
```

<!--
To save the output to a file:
-->
要将输出保存到文件，请运行：

```bash
kubectl get deployment my-app -o kyaml > my-app.yaml
```

<!--
There are currently no plans to make KYAML the default output format. If you prefer using KYAML by default, you can configure your preferred default with `kuberc`. For more details, see the [kuberc documentation](https://kubernetes.io/docs/reference/kubectl/kuberc/).
-->
目前没有将 KYAML 设为默认输出格式的计划。
如果你希望默认使用 KYAML，可以通过 `kuberc` 配置首选默认值。
更多细节请参阅 [kuberc 文档](/zh-cn/docs/reference/kubectl/kuberc/)。

<!--
```bash
# Kubernetes 1.36+
kubectl kuberc set --section defaults --command get --option output=kyaml

# Kubernetes 1.33–1.35 (alpha prefix still required)
kubectl alpha kuberc set --section defaults --command get --option output=kyaml
```
-->
```bash
# Kubernetes 1.36+
kubectl kuberc set --section defaults --command get --option output=kyaml

# Kubernetes 1.33–1.35（仍需 alpha 前缀）
kubectl alpha kuberc set --section defaults --command get --option output=kyaml
```

<!--
### Option 2: Kubernetes' yamlfmt
-->
### 方式二：Kubernetes 的 yamlfmt {#option-2-kubernetes-yamlfmt}

<!--
[sigs.k8s.io/yaml](https://github.com/kubernetes-sigs/yaml) ships a `yamlfmt` tool that can convert files to KYAML. 
-->
[sigs.k8s.io/yaml](https://github.com/kubernetes-sigs/yaml) 附带一个 `yamlfmt` 工具，
可将文件转换为 KYAML。

<!--
Install via Go:
-->
通过 Go 安装：

```bash
go install sigs.k8s.io/yaml/yamlfmt@latest
```

<!--
Running it against a file prints the KYAML version to **stdout**. It also accepts a directory, in which case it converts and prints every file in that directory. 
_So you'll need to redirect the output to a file (or files) if you want the conversion to stick._
-->
对文件运行该命令会将 KYAML 版本打印到**标准输出（stdout）**。
它也接受目录作为参数；此时会转换并打印该目录中的每个文件。
**因此，如果你希望保留转换结果，就需要将输出重定向到一个或多个文件。**

```bash
yamlfmt -o=kyaml my-deployment.yaml
```

<!--
It can also show you a diff instead of a full conversion:
-->
它还可以显示差异，而不输出完整转换结果：

```bash
yamlfmt -o=kyaml -d my-deployment.yaml
```

<!--
### Option 3: Google's yamlfmt
-->
### 方式三：Google 的 yamlfmt {#option-3-googles-yamlfmt}

<!--
For converting existing files, Google's `yamlfmt` added a dedicated [`kyaml` formatter](https://github.com/google/yamlfmt/blob/main/docs/config-file.md#kyaml-formatter) in v0.21.0.
-->
对于现有文件的转换，Google 的 `yamlfmt` 在 v0.21.0 中新增了专用的
[`kyaml` 格式化器](https://github.com/google/yamlfmt/blob/main/docs/config-file.md#kyaml-formatter)。

<!--
Install via Go, or grab a binary from the [releases page](https://github.com/google/yamlfmt/releases):
-->
通过 Go 安装，或从[发布页面](https://github.com/google/yamlfmt/releases)下载二进制文件：

```bash
go install github.com/google/yamlfmt/cmd/yamlfmt@latest
```

<!--
It is also available as a [pre-commit hook](https://github.com/google/yamlfmt/blob/main/docs/pre-commit.md) and as a [Docker image](https://github.com/google/yamlfmt#basic-usage) for CI pipelines.
-->
它还提供 [pre-commit 钩子](https://github.com/google/yamlfmt/blob/main/docs/pre-commit.md)和
[Docker 镜像](https://github.com/google/yamlfmt#basic-usage)，可用于 CI 流水线。

<!--
Add a `.yamlfmt` config to your project root:
-->
在项目根目录中添加 `.yamlfmt` 配置：

```yaml
formatter:
  type: kyaml
```

<!--
Preview the output without modifying your file:
-->
预览输出而不修改文件：

```bash
yamlfmt -dry my-deployment.yaml
```

<!--
then apply:
-->
然后应用更改：

```bash
yamlfmt my-deployment.yaml
```

<!--
To convert an entire directory:
-->
要转换整个目录，请运行：

```bash
yamlfmt ./k8s/
```

<!--
The `kyaml` formatter takes no additional configuration and does not share options with the default formatter so mixing them will cause an error.
-->
`kyaml` 格式化器不接受额外配置，也不与默认格式化器共享选项，因此混用二者会导致错误。

<!--
For more on the available modes and flags, check the [command usage docs](https://github.com/google/yamlfmt/blob/main/docs/command-usage.md).
-->
有关可用模式和命令行参数的更多信息，请查阅[命令用法文档](https://github.com/google/yamlfmt/blob/main/docs/command-usage.md)。

<!--
## Is KYAML worth adopting?

Every valid KYAML file is a valid YAML file. So whatever you write in KYAML, your existing tools, your `kubectl`, your CI pipelines, none of them need to change. You can even pass KYAML as input to any version of `kubectl`, not just 1.34+, because at the end of the day it is just YAML.
-->
## KYAML 值得采用吗？

每个有效的 KYAML 文件都是有效的 YAML 文件。
因此，无论你用 KYAML 编写什么，现有工具、`kubectl` 和 CI 流水线都无需更改。
你甚至可以将 KYAML 作为输入传给任意版本的 `kubectl`，而不仅是 1.34 及更高版本，
因为归根结底，它仍然只是 YAML。

<!--
KYAML is not strictly necessary. You can keep writing block-style YAML and things will work. But it is a *deliberate choice* to make your configs less error-prone and more consistent especially across a team or a larger repo. 
-->
KYAML 并非必不可少。你可以继续编写块式 YAML，一切也能正常工作。
但这是一个**深思熟虑的选择**，可以让配置更不容易出错、更加一致，
尤其是在团队协作或大型仓库中。

<!--
*It is less of a migration and more of a better habit.*
-->
**与其说这是一次迁移，不如说这是养成一个更好的习惯。**
