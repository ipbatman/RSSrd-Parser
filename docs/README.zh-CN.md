# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · **简体中文** · [繁體中文](README.zh-TW.md)

![RSSrd Parser Studio 图标](../icons/icon-128.png)

**适用于 [RSSrd](https://github.com/ipbatman/RSSrd) 的文章提取模板可视化编辑器。**

Parser Studio 帮助用户配置各个资源的网页处理方式，无需手动研究 HTML。用户选择文章容器，标记不需要的区块，检查结果并将规则导出为 JSON。RSSrd 在加载相应网站的文章全文时使用此模板。

该扩展基于 Manifest V3，适用于 Google Chrome 和 Microsoft Edge。无需单独的服务器。

## 功能

- 可视化选取文章正文和要排除的元素。
- 在父级和子级 HTML 元素之间切换。
- 考虑父级元素的上下文，自动生成 CSS 选择器。
- 手动编辑选择器。
- 诊断匹配数量并预览找到的容器内容。
- 细化范围过宽的选择器。
- 检测选定容器与被排除的祖先元素之间的冲突。
- 分别根据当前 DOM 和源 HTML 预览文本。
- 为每个域名在本地保存草稿。
- 导入和导出 JSON v1 格式的模板。

## 安装

**当前版本：0.2.0。**

1. 将 `RSSrd-Parser-Studio-v0.2.0.zip` 压缩包解压到单独的文件夹中。压缩包仅包含浏览器扩展，不包含 RSSrd Android 应用程序。
2. 打开扩展管理页面：
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. 启用**开发者模式**。
4. 点击**加载已解压的扩展程序**。
5. 选择包含 `manifest.json` 文件的 `parser-studio` 文件夹。
6. 如有需要，将 RSSrd Parser Studio 图标固定到浏览器工具栏。

更新时，将已安装扩展的文件替换为新版本，点击扩展重新加载按钮，然后刷新打开的网页。

目前尚未在官方扩展商店发布。

## 创建模板

### 1. 打开文章

打开所需资源的文章发布页面，然后点击 Parser Studio 图标。编辑器将显示在已打开的页面上方。再次点击图标或关闭按钮即可停用编辑器。

### 2. 设置适用范围

指定模板名称、域名和 URL 路径模式。

| 字段 | 示例 | 用途 |
| --- | --- | --- |
| 名称 | Smart-Lab | 模板名称 |
| 域名 | `smart-lab.ru` | 精确的主机名 |
| 地址模式 | `/blog/news/*` | 规则适用的网站部分 |

`/*` 模式涵盖网站的所有路径。如果资源对新闻和评论采用不同布局，请为这些部分创建单独的模板文件。

### 3. 选择文章正文

1. 点击**+ 文章正文**。
2. 将光标移到主要文本上，然后点击所需元素。
3. 如有需要，使用 **↑ 父级** 和 **↓ 子级** 按钮细化区块边界。
4. 点击**添加**。

扩展会生成 CSS 选择器并将其填入“文章正文”字段。可以选择多个容器；嵌套匹配不应导致文本重复。

### 4. 排除不需要的区块

点击 **− 排除**，选择广告区块、推荐内容、登录表单或其他不需要的元素，然后点击**添加**。

对其余区块重复操作。也可以手动输入 CSS 选择器，每行一个。

| 选择器 | 选择的内容 |
| --- | --- |
| `.advertisement` | 具有 advertisement 类的元素 |
| `#login-form` | ID 为 login-form 的元素 |
| `form[action="/login/"]` | 具有指定 action 属性的表单 |
| `div.topic > div.content` | 直接位于 topic 内的 content 容器 |

排除规则在所选内容范围内生效。如果被排除的元素是所选容器的祖先元素，编辑器将建议细化选择，以确保与 RSSrd 兼容。

### 5. 检查选择器

在**选择器检查**部分，编辑器显示：

- 每个选择器的匹配数量；
- 找到的容器及其文本片段；
- 包含和排除的容器；
- 与文章正文相交的排除项；
- 兼容性冲突。

如果一个选择器找到多个区块，请使用所需容器旁边的**仅保留此区块**按钮。编辑器会尝试找到更精确的选择器。

如果存在排除祖先元素的冲突，请细化文章正文选择器，或点击**直接排除容器**。冲突未解决时会阻止导出。

### 6. 检查结果

点击**预览**，查看从页面当前 DOM 中提取的文本。

然后点击**源 HTML**。扩展将尝试在不传送凭据的情况下重新加载页面，并在不执行 JavaScript 的情况下，根据获取的 HTML 检查选择器。

这对于动态布局的网站尤其重要：有些元素存在于浏览器中，却不存在于 RSSrd 获取的 HTML 中。

在该资源的多篇文章中检查模板。草稿将针对当前域名保存在本地。

### 7. 导出 JSON

点击**导出 JSON**。浏览器将下载类似 `smart-lab.ru.rssrd.json` 的文件。

如果编辑器检测到排除祖先元素的冲突、当前页面结果为空，或已检查的源 HTML 中缺少文本，就会阻止导出。如果最终有多个容器，扩展将要求确认导出。

要修改之前创建的模板，请点击**导入 JSON**，然后选择包含一条 v1 格式规则的文件。

## 在 RSSrd 中应用模板

在支持自定义模板的 RSSrd 版本中：

1. 将 JSON 文件传输到 Android 设备。
2. 打开**设置 → 解析模板**。
3. 选择**导入 JSON**。
4. 指定文件，并在应用程序版本支持该功能时重新加载文章全文。

RSSrd 将文章的域名和路径与模板规则进行匹配，提取选定容器，并移除排除的元素。如果没有合适的规则或可用结果，应用程序可能会使用内置的自动解析器。

> Parser Studio 不替代 RSSrd，也不修改 RSS 订阅源本身。使用 JSON 需要支持 v1 模板格式的 RSSrd 版本。重新解析、备份和模板管理功能是否可用取决于 Android 应用程序的版本。

## JSON v1 格式

Smart-Lab 的示例模板：

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `version` | 数字 | 格式版本，目前为 1 |
| `name` | 字符串 | 模板名称 |
| `hosts` | 字符串数组 | 允许的主机名 |
| `rules` | 对象数组 | 网站各部分的规则 |
| `rules[].path` | 字符串 | URL 路径模式 |
| `rules[].body` | 字符串数组 | 内容的 CSS 选择器 |
| `rules[].exclude` | 字符串数组 | 排除项的 CSS 选择器，可以为空 |

域名必须完全匹配。路径模式中的 `*` 字符匹配任意字符序列。URL 查询参数和片段不包含在模式中。

当前编辑器一次只能导入和导出一条规则。JSON v1 允许多条规则，但编辑器不会覆盖包含多条规则的文件：它会拒绝此类导入，且不会丢失数据。

示例：

- [通用示例](example.rssrd.json)
- [Smart-Lab 模板](smart-lab.example.rssrd.json)

## 常见问题解决方法

### 文章中出现登录表单

在 Smart-Lab 上，通用选择器 `div.content` 同时匹配文章正文和登录区块。

请使用更精确的选择器：

```css
div.topic > div.content
```

在诊断部分可以看到两个匹配项并保留所需容器。只有当相应区块确实与所选文章正文相交时，额外的排除项 `#login-form` 才有用。

### 浏览器中有文本，但 RSSrd 无法获取

检查源 HTML。如果文章通过 JavaScript 加载或需要身份验证，RSSrd 可获取的 HTML 结构可能不同于浏览器的 DOM。模板不执行 JavaScript，也不提供对受限内容的访问权限。

## VirusTotal 验证

截至 2026 年 12 月 31 日，65 个扫描引擎均未将该文件标记为恶意文件（0/65）。

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60,407 字节
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`