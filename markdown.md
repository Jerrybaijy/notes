---
title: markdown
author: Jerry.Baijy
tags:
  - dev
  - code-language
  - markdown
---

# Markdown

## 概述

[Markdown](https://commonmark.org/) 是一种轻量级的标记语言，可用于在纯文本文档中添加格式化元素。Markdown 由 John Gruber 于2004年创建，如今已成为世界上最受欢迎的标记语言之一。

**Markdown 资源**：

- [John Gruber 的 Markdown 文档](https://daringfireball.net/projects/markdown/)：Markdown 的创建者编写的原始指南。
- [CommonMark](https://spec.commonmark.org/)：现代 Markdown 标准
- [GitHub Flavored Markdown (GFM)](https://docs.github.com/zh/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)：GitHub 关于 Markdown 扩展的介绍。
- [Markdown 中文网](https://markdown.p2hp.com/index.html)
- [Markdown 中文教程](https://markdown.com.cn/basic-syntax/)
- [一个很好的 Markdown 项目](https://github.com/mundimark/awesome-markdown/tree/master)

**Markdown 工具**：

- [commonmark.js](https://spec.commonmark.org/dingus/)：Commonmark 的 Markdown 和 HTML 对比编辑器
- [在线 Markdown 编辑器](https://markdown.com.cn/editor/)
- [Markdown 转思维导图](https://markdown.p2hp.com/index.html)

## 速查表

<table style="text-align: left;">
  <tr>
    <th>元素</th>
    <th>Markdown语法</th>
    <th>预览效果</th>
  </tr>
  <tr>
    <td>标题（Heading）</td>
    <td>
      # H1<br>
      ## H2<br>
      ### H3<br>
    </td>
    <td>此处不展示</td>
  </tr>
  <tr>
    <td>段落（paragraph）</td>
    <td>
      <p>这是第一段，下面有一个空行。</p>
      <p>这是第二段，上面有一个空行。</p>
    </td>
    <td>
      <p>这是第一段，下面有一个空行。</p>
      <p>这是第二段，上面有一个空行。</p>
    </td>
  </tr>
  <tr>
    <td>换行</td>
    <td>这是第一行&lt;br&gt;这是第二行</td>
    <td>这是第一行<br>这是第二行</td>
  </tr>
  <tr>
    <td>粗体（Bold）</td>
    <td>**粗体**</td>
    <td><strong>粗体</strong></td>
  </tr>
  <tr>
    <td>斜体（Italic）</td>
    <td>*斜体*</td>
    <td><em>斜体</em></td>
  </tr>
  <tr>
    <td>删除线</td>
    <td>~~删除~~</td>
    <td><del>删除</del></td>
  </tr>
  <tr>
    <td>有序列表（Ordered List）</td>
    <td>
      1. 第一列表项<br>
      2. 第二列表项<br>
      3. 第三列表项
    </td>
    <td>
      <ol>
        <li>第一列表项</li>
        <li>第二列表项</li>
        <li>第三列表项</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>无序列表（Unordered List）</td>
    <td style="text-align:left">
      - 第一列表项<br>
      - 第二列表项<br>
      - 第三列表项
    </td>
    <td style="text-align:left">
      <ul>
        <li>第一列表项</li>
        <li>第二列表项</li>
        <li>第三列表项</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>行内代码</td>
    <td>`code`</td>
    <td><code>code</code></td>
  </tr>
  <tr>
    <td>围栏代码块</td>
    <td>
      ```json<br>
      {<br>
      &nbsp;&nbsp;"firstName": "John",<br>
      &nbsp;&nbsp;"lastName": "Smith",<br>
      &nbsp;&nbsp;"age": 25<br>
      }<br>
      ```
    </td>
    <td>此处不展示</td>
  </tr>
  <tr>
    <td>图片（Image）</td>
    <td>![Linux](/assets/Linux.png)</td>
    <td>此处不展示</td>
  </tr>
  <tr>
    <td>链接（Link）</td>
    <td>[alt](https://www.example.com)</td>
    <td><a href="https://www.example.com">alt</a></td>
  </tr>
  <tr>
    <td>引用块（Blockquote）</td>
    <td>&gt; blockquote</td>
    <td>此处不展示</td>
  </tr>
</table>

## 内嵌 HTML 标签

- 在 Markdown 中可以直接使用 HTML 元素，形成一个 **HTML 块**。
  - Markdown 语法可以和 HTML 元素相互嵌套。
  - 无法在 HTML *块级元素*内使用 Markdown 语法。

- 块级 HTML 元素（例如 `<div>`、、、 等）必须用空行与周围内容分隔，并且块的开始和结束标签不应使用制表符或空格缩进。
- 并非所有 Markdown 应用程序都支持在 Markdown 文档中添加 HTML。

## 代码风格

- 缩进：轻微影响，一般缩进2个空格。
  - 缩进代码块缩进4个空格
- 空行：仅对*新段落*和*列表的松紧*有影响。

## 块

[块](https://spec.commonmark.org/0.31.2/#blocks-and-inlines) 构成了 Markdown 文档的结构：

- [Container blocks](https://spec.commonmark.org/0.31.2/#container-blocks)：可以包含其他块
- [Leaf blocks](https://spec.commonmark.org/0.31.2/#leaf-blocks)：不能包含其他块

块的优先级大于内联。

## 转义

### 转义普通字符

- 使用反斜杠 `\` 转义普通字符。

  ```
  \   backslash
  `   backtick
  |   管道符
  *   asterisk
  _   underscore
  {}  curly braces
  []  square brackets
  ()  parentheses
  #   hash mark
  +   plus sign
  -   minus sign (hyphen)
  .   dot
  !   exclamation mark
  ```

### 转义特殊字符

- `<` 和 `&` 等字符，*无需*转换成 **HTML 实体**，Markdown 会自动转换。

### 转义行内代码

- 使用双重反引号 <code>\`\`</code> 转义带有行内代码的内容，为保证生效，最好前后都加一个空格。

  ```markdown
  ``请将 `none` 输入到文本框``
  `` Win + Shift + ` ``
  ```

- 渲染效果

  > ``请将 `none` 输入到文本框``
  >
  > `` Win + Shift + ` ``

## 注释

Markdown 原生语法没有注释功能，但可以使用 HTML 实现注释效果。

这种注释在导出或打印到其它格式（包括图片）时，是不可见的。

```html
<div>
  <!-- 这是一个单行注释 -->
  <h1>Hello, World!</h1>

  <!--
  多行注释第一行
  多行注释第二行
  多行注释第三行
  -->
  <h1>Hello, World!</h1>
</div>
```

# 标题

[ATX 标题](https://spec.commonmark.org/0.31.2/#atx-heading)：不同数量的 `#` 完成不同级别的标题，`#` 和标题内容之间留一个空格。

```markdown
# 一级标题

## 二级标题
```

```html
<h1>一级标题</h1>
<h2>二级标题</h2>
```

此外，还有 [Setext 标题](https://spec.commonmark.org/0.31.2/#setext-headings)。

# 段落

**段落**只是一行或多行连续的文本，由一个或多个空行分隔。（空行是任何看起来像空行的行 — 只包含空格或制表符的行被视为空白。）普通段落不应使用空格或制表符缩进。

**语法**：使用 `空白行` 将一行或多行文本进行分隔。

```markdown
这是第一段，下面有一个空行。

这是第二段，上面有一个空行。
```

```html
<p>这是第一段，下面有一个空行。</p>
<p>这是第二段，上面有一个空行。</p>
```

**注意**：

- 不要用空格（Spaces）或制表符（Tab）缩进段落。
- 要始终保持文本左对齐。

# 换行

## 硬换行

使用 <kbd>Space</kbd><kbd>Space</kbd><kbd>Enter</kbd> 在一个段落内创建换行。

```markdown
第一行  
第二行
```

```html
<p>第一行<br />第二行</p>
```

**说明**：**同一个段落内**，不要使用 <kbd>Enter</kbd> 换行，这仅仅会添加**单换行符**。

**技巧**：可以使用 HTML 的 `<br />` 元素代替 Markdown 的换行方式。

## 软换行

- **软换行**：即**单换行符**，文本中每一行结束时按一次 <kbd>Enter</kbd>，在代码或文本编辑中用来分隔内容的一种方式。
- 不要使用单换行符进行换行。
- **语法**：同一个段落内使用单换行符，渲染时不会真的分成两行，而是在换行符处表现为一个空格。
- **源码模式**

  ```markdown
  这是第一行
  这是第二行
  ```

- **渲染效果**

  > 这是第一行
  > 这是第二行

## 空行

Markdown 中的空行仅对以下两方面有实际影响：

- 新的段落
- 列表的紧密和松散。

块级元素之间的空行将被忽略，但最好在所有块元素之间添加一个空行（列表按实际需求添加）。

# 强调

## 粗体

**创建粗体**：在文本前后各加两个星号 `**` 。

<table style="text-align: center;">
  <tr>
    <th>Markdown语法</th>
    <th>HTML</th>
    <th>预览效果</th>
  </tr>
  <tr>
    <td>**这是一段粗体文本**</td>
    <td>&lt;strong&gt;这是一段粗体文本&lt;/strong&gt;</td>
    <td><strong>这是一段粗体文本</strong></td>
  </tr>
</table>
**链接文本粗体**：

- AI 回答应该使用 `[**链接名称**](URL)` 这种标准格式，对链接文本进行加重。
- 从维基百科中粘贴的 `**[链接名称](URL)**` 格式，是从 wiki 转换过来的，并不是标准。
- 在[正则表达式笔记](regex.md)中有批量转换的 regex 语句。

## 斜体

**创建斜体**：在文本前后各加一个星号 `*` 。

<table style="text-align: center;">
  <tr>
    <th>Markdown语法</th>
    <th>HTML</th>
    <th>预览效果</th>
  </tr>
  <tr>
    <td>*这是一段斜体文本*</td>
    <td>&lt;em&gt;这是一段斜体文本&lt;/em&gt;</td>
    <td><em>这是一段斜体文本</em></td>
  </tr>
</table>

## 删除线

- 删除线是 Markdown 的**扩展语法**。
- **语法**：在文本前后各加两个波浪号 `~~` 。

  <table style="text-align: center;">
    <tr>
      <th>Markdown语法</th>
      <th>HTML</th>
      <th>预览效果</th>
    </tr>
    <tr>
      <td>~~这是一段删除文本~~</td>
      <td>&lt;del&gt;这是一段删除文本&lt;/del&gt;</td>
      <td><del>这是一段删除文本</del></td>
    </tr>
  </table>

## 高亮

- 高亮是 Markdown 的**扩展语法**。
- **语法**：在文本前后各加两个等号 `==` 。

  <table style="text-align: center;">
    <tr>
      <th>Markdown语法</th>
      <th>HTML</th>
      <th>预览效果</th>
    </tr>
    <tr>
      <td>==这是一段高亮文本==</td>
      <td>&lt;mark&gt;这是一段高亮文本&lt;/mark&gt;</td>
      <td><mark>这是一段高亮文本</mark></td>
    </tr>
  </table>

## 嵌套

粗体和斜体可以相互嵌套

# 代码

## 行内代码

要想让行内代码不被渲染，可以将其包裹在一个或多个反引号 (<code>`</code>) 中。

<table style="text-align: center;">
  <tr>
    <th>Markdown语法</th>
    <th>HTML</th>
    <th>预览效果</th>
  </tr>
  <tr>
    <td>请输入行内代码 `none`</td>
    <td>&lt;code&gt;none&lt;/code&gt;</td>
    <td>请输入行内代码 <code>none</code></td>
  </tr>
</table>

## 缩进代码块

- 要创建缩进代码块，请将缩进代码块的每一行缩进**至少**4个空格或一个制表符。
- **段落之间**的代码块，相对于段首缩进4个空格。

  ```markdown
  这是第一段，下面是两个段落之间的 JSON 代码块（相对于段首缩进4个空格）

      {
      "firstName": "John",
      "lastName": "Smith",
      "age": 25
      }

  这是第二段
  ```

  > 这是第一段，下面是两个段落之间的 JSON 代码块（相对于段首缩进4个空格）
  >
  > ```json
  > {
  >   "firstName": "John",
  >   "lastName": "Smith",
  >   "age": 25
  > }
  > ```
  >
  > 这是第二段

- **一级列表项之内**的代码块，相对于段首缩进8个空格。

  ```markdown
  - 第一个列表项,下面是第一个列表项之内的 JSON 代码块（相对于段首缩进8个空格）
  
          {
          "firstName": "John",
          "lastName": "Smith",
          "age": 25
          }
  
  - 第二个列表项
  ```

  > - 第一个列表项（相对于段首缩进8个空格）
  >
  >   ```json
  >   {
  >     "firstName": "John",
  >     "lastName": "Smith",
  >     "age": 25
  >   }
  >   ```
  >
  > - 第二个列表项

## 围栏代码块

- 围栏代码块属于 Markdown 的**扩展语法**。
- **语法**：在代码块之前和之后的行上使用**至少三个反引号**（<code>\`\`\`</code>）。  
  如果在前面的反引号后加上**语言别名**，即可实现**语法高亮**。

  ````markdown
  ```json
  {
    "firstName": "John",
    "lastName": "Smith",
    "age": 25
  }
  ```
  ````

- **渲染效果**

  ```json
  {
    "firstName": "John",
    "lastName": "Smith",
    "age": 25
  }
  ```

# 链接

Markdown 支持两种样式的链接：*内联*和*引用*。都支持创建链接和图片。

- **内联链接**：替代文本和链接地址在一起，`[alt](SRC/URL)`
- **引用链接**：链接地址放在别处。

## 内联链接

- **链接文本**放在方括号内，**链接地址**放在后面的圆括号中。

- **语法**：`[alt](SRC/URL)`

  ```markdown
  <!-- Markdown 格式 -->

  这是一个基本链接：[Markdown 语法](https://markdown.com.cn)
  这是一个悬停带解释的链接：[Markdown 语法](https://markdown.com.cn "悬停链接的解释")

  <!-- HTML 格式 -->

  这是一个基本链接：<a href="https://markdown.com.cn">Markdown 语法</a>
  这是一个悬停带解释的链接：<a href="https://markdown.com.cn" title="悬停链接的解释">Markdown 语法</a>
  ```

- **渲染效果**

  > 这是一个基本链接：[Markdown 语法](https://markdown.com.cn)。
  >
  > 这是一个悬停带解释的链接：[Markdown 语法](https://markdown.com.cn "悬停链接的解释")。

## 引用链接

- 引用链接可以增加文章连续性和可读性。以链接为例，图片同理。
  - **第一部分**：使用两组括号进行格式设置。第一组方括号包围应显示为链接的文本。第二组括号显示了一个标签，该标签用于指向您存储在文档其他位置的链接。
  - **第二部分**：放在括号中的标签，其后紧跟一个冒号和至少一个空格，以及链接的 URL。

- **语法**：`[alt][label]` & `[label]: URL`

  ```markdown
  请访问 [John Gruber 的 Markdown 文档][John Gruber] 了解更多内容

  [John Gruber]: https://daringfireball.net/
  ```

- **渲染效果**

  > 请访问 [John Gruber 的 Markdown 文档][John Gruber] 了解更多内容
  >
  > [John Gruber]: https://daringfireball.net/

## 网址和 Email

- 使用**尖括号**把 URL 或者 Email 地址变成可点击的链接。
- **语法**：`<URL/Email>`

  ```markdown
  <https://markdown.com.cn>

  <fake@example.com>
  ```

- **渲染效果**

  > <https://markdown.com.cn>
  >
  > <fake@example.com>

## 自动链接

- 自动链接属于 Markdown 的**扩展语法**。
- 即使未使用内联或尖括号，某些 Markdown 处理器也会自动将其转换为链接。
- **语法**

  ```markdown
  请访问：https://markdown.com.cn
  ```

- **渲染效果**

  > 请访问：https://markdown.com.cn

## 锚点

锚点属于 Markdown 的**扩展语法**。

### 标题锚点

- Typora 中的标题自带 `id`，`id` 值为 `标题名`。
- **语法**：`[跳转文本](#id)`

  ```markdown
  # 第一部分

  回到[顶部](#第一部分)
  ```

- 也许可以通过 `### 标题名 {#custom-id}` 自定义标题锚点，但至今没有在任何一个 Markdown 处理器成功过。

### 跨文件锚点

```markdown
<!-- target.md -->

# Overview
```

```markdown
<!-- test.md -->

详见[Target 笔记](target.md#Overview)
```

**注意**：如果 `target.md` 文件事先处于关闭状态，要点击两次才能直达锚点。

### 自定义锚点

通过内嵌 HTML 标签为非标题内容自定义锚点，详见 [`html | 锚点`](html.md#锚点) 笔记。

```markdown
<span id="example">第一部分</span>

[点击跳转至百度](#example)
```

### 锚点中的空格

为了消除 Markdown 在不同解析器下的歧义，[CommonMark 规范](https://spec.commonmark.org/0.31.2/#links)规定，链接目标如果包含空格，则必须用尖括号 `< >` 包裹。

```markdown
[Cloud SQL 笔记](<cloud-sql.md#Quick Start>)
```

悬停链接的解释不应放在尖括号里。

```markdown
[Cloud SQL 笔记](<cloud-sql.md#Quick Start> "悬停链接的解释")
```

不同编辑器对尖括号锚点中的 `/` 的支持有差异。

### 锚点冲突

同一个 Markdown 文档，可能有多个同名标题，会引起锚点冲突，可在具体标题添加 `<a id="$ANCHOR"></a>`。

> [!WARNING]
>此方法不适用于 Obsidian

```markdown
# 第一章

## 第一节

# 第二章

## 第一节<a id="第二章第一节"></a>

# 第三章

## 第一节

请参照[第二章第一节](#第二章第一节)
```

# 图片

## 图片

- 由于 Markdown 文件是纯文本文件，因此不能直接在 Markdown 文件中插入图像数据，而是插入对图像文件的**引用**。
- **语法**：`![alt](SRC/URL)`

  ```markdown
  <!-- Markdown 格式 -->

  ![Linux](/assets/Linux.png)

  <!-- HTML 格式 -->
  <img src="/assets/Linux.png" alt="Linux">
  ```

- **渲染效果**

  > ![Linux](assets/Linux.png)

## 带解释的图片

- **语法**：`![alt](SRC/URL "title")`

  ```markdown
  <!-- Markdown 格式 -->

  ![Linux](/assets/Linux.png "Linux 图标")

  <!-- HTML 格式 -->
  <img src="/assets/Linux.png" alt="Linux" title="Linux 图标">
  ```

- **渲染效果**

  > ![Linux](assets/Linux.png "Linux 图标")

## 带链接的图片

- 将**图片的 Markdown 语法整体**括在方括号中，然后将**链接**添加在圆括号中；也可使用**引用链接**。
- **语法**：`[![alt](SRC/URL)](URL)`

  ```markdown
  <!-- Markdown 格式 -->

  [![Linux](/assets/Linux.png)](https://markdown.com.cn)

  <!-- HTML 格式 -->
  <a href="https://markdown.com.cn">
    <img src="/assets/Linux.png" alt="Linux">
  </a>
  ```

- **渲染效果**

  > [![Linux](assets/Linux-1758368876359-1.png)](https://markdown.com.cn)

# 列表

## 有序列表

**语法**：在每个列表项前添加**数字**并紧跟一个**英文句点**，然后空格。

```markdown
1. 列表项1
2. 列表项2
3. 列表项3
```

```html
<ol>
  <li>列表项1</li>
  <li>列表项2</li>
  <li>列表项3</li>
</ol>
```

> 1. 列表项1
> 2. 列表项2
> 3. 列表项3

## 无序列表

**创建无序列表**：在每个列表项前添加**减号**并紧跟一个**英文句点**，然后空格。

```markdown
- 列表项1
- 列表项2
- 列表项3
```

```html
<ul>
  <li>列表项1</li>
  <li>列表项2</li>
  <li>列表项3</li>
</ul>
```

> - 列表项1
> - 列表项2
> - 列表项3

## 紧密列表和松散列表

同级别的列表项之间如果没有空行，则称为**紧密列表**，否则为**松散列表**。

### 紧密列表

同级别的列表项之间如果没有空行，则称为**紧密列表**。

紧密列表的列表项内容不会被 `<p>` 元素包围，且在渲染时表现的更紧密。

```markdown
- 列表项1
- 列表项2
- 列表项3
- 列表项4
```

```html
<ul>
  <li>列表项1</li>
  <li>列表项2</li>
  <li>列表项3</li>
  <li>列表项4</li>
</ul>
```

<img src="assets/image-20251022210502509.png" alt="image-20251022210502509" style="zoom:50%;" />

### 松散列表

同级别的列表项之间如果有空行，则称为**松散列表**。

松散列表的列表项内容会被 `<p>` 元素包围，且在渲染时表现的更松散。

```markdown
- 列表项1
- 列表项2

- 列表项3
- 列表项4
```

```html
<ul>
  <li>
    <p>列表项1</p>
  </li>
  <li>
    <p>列表项2</p>
  </li>
  <li>
    <p>列表项3</p>
  </li>
  <li>
    <p>列表项4</p>
  </li>
</ul>
```

<img src="assets/image-20251022210421199.png" alt="image-20251022210421199" style="zoom:50%;" />

### 嵌套的松散列表

#### 松散的次级列表

次级列表项将被 `<p>` 元素包围，且在渲染时表现的更松散。

<img src="assets/image-20251022211721500.png" alt="image-20251022211721500" style="zoom:50%;" />

```markdown
- 列表项1
- 列表项2
  - 列表项2.1

  - 列表项2.2

- 列表项3
- 列表项4
```

```html
<ul>
  <li>列表项1</li>
  <li>
    列表项2
    <ul>
      <li>
        <p>列表项2.1</p>
      </li>
      <li>
        <p>列表项2.2</p>
      </li>
    </ul>
  </li>
  <li>列表项3</li>
  <li>列表项4</li>
</ul>
```

#### 松散的顶级列表

顶级列表项将被 `<p>` 元素包围，且在渲染时表现的更松散。

<img src="assets/image-20251022211629670.png" alt="image-20251022211629670" style="zoom:50%;" />

```markdown
- 列表项1
- 列表项2
  - 列表项2.1
  - 列表项2.2

- 列表项3
- 列表项4
```

```html
<ul>
  <li>
    <p>列表项1</p>
  </li>
  <li>
    <p>列表项2</p>
    <ul>
      <li>列表项2.1</li>
      <li>列表项2.2</li>
    </ul>
  </li>
  <li>
    <p>列表项3</p>
  </li>
  <li>
    <p>列表项4</p>
  </li>
</ul>
```

## 列表嵌套

列表嵌套时的空行处理：

- 嵌套块元素时，上下各空一行。
- 嵌套列表时，根据松散或紧密，按需添加空行。

### 嵌套列表

这是嵌套紧密列表示例。

```markdown
- 第一个列表项
- 第二个列表项
  - 第一个嵌套列表项
  - 第二个嵌套列表项
- 第三个列表项
- 第四个列表项
```

> - 第一个列表项
> - 第二个列表项
>   - 第一个嵌套列表项
>   - 第二个嵌套列表项
> - 第三个列表项
> - 第四个列表项

### 嵌套段落

```markdown
- 第一个列表项
- 第二个列表项

  第一个嵌套段落

  第二个嵌套段落

- 第三个列表项
- 第四个列表项
```

> - 第一个列表项
> - 第二个列表项
>
>   第一个嵌套段落
>
>   第二个嵌套段落
>
> - 第三个列表项
> - 第四个列表项

### 嵌套引用块

```markdown
- 第一个列表项
- 第二个列表项

  > 嵌套引用块

- 第三个列表项
- 第四个列表项
```

> - 第一个列表项
> - 第二个列表项
>
>   > 嵌套引用块
>
> - 第三个列表项
> - 第四个列表项

### 嵌套图片

```markdown
- 第一个列表项
- 第二个列表项

  ![Linux](/assets/Linux.png)

- 第三个列表项
- 第四个列表项
```

> - 第一个列表项
> - 第二个列表项
>
>   ![Linux](/assets/Linux.png)
>
> - 第三个列表项
> - 第四个列表项

### 嵌套围栏代码块

````markdown
- 第一列表项
- 第二列表项

  ```markdown
  这是一个**围栏代码块**
  ```

- 第三列表项
- 第四列表项
````

# 表格

- 表格属于 Markdown 的**扩展语法**。
- 可以使用 [Tables Generator](https://www.tablesgenerator.com/markdown_tables) 图形界面构建表格，然后将生成的 Markdown 格式的文本复制到文件中。
- Markdown 格式无法完成**合并单元格**等其它复杂操作，可以使用 **HTML** 的 `<table>`。

## 创建表格

**语法**：使用三个或多个连字符（`---`）创建每列的标题，并使用管道（`|`）分隔每列。

```markdown
| 表头 | 表头 |
| ---- | ---- |
| 内容 | 内容 |
| 内容 | 内容 |
```

> | 表头 | 表头 |
> | ---- | ---- |
> | 内容 | 内容 |
> | 内容 | 内容 |

## 对齐表格

**语法**：通过在标题行中的连字符的左侧，右侧或两侧添加冒号（`:`），将列中的文本对齐到左侧，右侧或中心。

```markdown
| 表头 | 表头 | 表头 |
| :--- | :--: | ---: |
| 内容 | 内容 | 内容 |
| 内容 | 内容 | 内容 |
```

> | 表头 | 表头 | 表头 |
> | :--- | :--: | ---: |
> | 内容 | 内容 | 内容 |
> | 内容 | 内容 | 内容 |

## 格式化表格

- **可以添加**：链接，行内代码和强调。
- **不可添加**：标题，块引用，列表，水平规则，图像或 HTML 标签。

## 换行

如果想在表格中换行，应该使用 HTML 的换行元素 `<br>`。

## 提示词

这是让 AI 根据所给图片，自动生成 markdown 格式的表格的提示词：

- 改成 markdown 格式
- 不要修改表格中的内容
- 所有单元格内容和管道符之间只保留一个空格，不需要对齐管道符
- 第二行的格式为 `| :---: |`（注意只有三个 `-`），以确保所有内容居中显示
- 最后以代码块形式给我 markdown 源码
- 以下是示范

  > ```markdown
  > | 表头 | 表头 | 表头 |
  > | :--: | :--: | :--: |
  > | 内容 | 内容 | 内容 |
  > ```

## Prettier 对表格的影响

在使用 [Prettier](prettier) 格式化 Markdown 时，表格源码会很乱，可以使用 [`prettier-ignore`](prettier.md#`prettier-ignore`)：在 Markdown 表格的前面添加注释 `<!-- prettier-ignore -->`

```markdown
<!-- prettier-ignore -->
| 操作 | Typora 快捷键 |
| :---: | :---: |
| ==系统== |  |
| 偏好设置 | <kbd>Ctrl</kbd> + <kbd>,</kbd> |
```

# 块引用

## 单个块引用

**语法**：在段落前添加一个 `>` 符号，然后空格。

```markdown
> 这是一个块引用。
```

> 这是一个块引用。

## 多个段落块引用

**语法**：在**段落之间的空白行**添加一个 `>` 符号，然后空格。

```markdown
> 这是块引用的第一个段落。
>
> 这是块引用的第一个段落。
```

> 这是块引用的第一个段落。
>
> 这是块引用的第二个段落。

## 嵌套

### 嵌套块引用

**语法**：在**要嵌套的段落前**添加一个 `>>` 符号，然后空格。

```markdown
> 这是块引用的第一个段落。
>
> > 这是嵌套的块引用。
```

> 这是块引用的第一个段落。
>
> > 这是嵌套的块引用。

### 嵌套其它元素

**语法**：块引用可以包含其他 Markdown 格式的元素，并非所有元素都可以使用。

```markdown
> #### 嵌套四级标题
>
> - 嵌套无序列表
> - 嵌套无序列表
>
> 嵌套**粗体文本**和*斜体文本*
```

> #### 嵌套四级标题
>
> - 嵌套无序列表
> - 嵌套无序列表
>
> 嵌套**粗体文本**和*斜体文本*

## Alert

[Alert](https://docs.github.com/zh/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) (或 Callout) 属于 Markdown 的**扩展语法**。

**语法**：多个引用之间**没有空行**。

```markdown
> [!NOTE]
> 这是一个 callout
```

> [!NOTE]
> 这是一个 Alert

**其它 Alert**：

> [!NOTE]
> 补充说明：用户快速浏览时也需了解的实用信息。

> [!TIP]
> 实用技巧：帮助把事情做得更好、更简便的建议。

> [!IMPORTANT]
> 重要：达成目标必须知晓的关键信息。

> [!WARNING]
> 警告：需立即注意，避免出现问题的紧急提示。

> [!CAUTION]
> 谨慎：提示某些操作存在风险或可能导致不良后果。

# 脚注

脚注属于 Markdown 的**扩展语法**。

**语法**：在方括号（`[^1]`）内添加插入符号和标识符。

```markdown
Here's a simple footnote,[^1] and here's a longer one.[^bignote]

[^1]: This is the first footnote.

[^bignote]: Here's one with multiple paragraphs and code.
```

> Here's a simple footnote,[^1] and here's a longer one.[^bignote]
>
> [^1]: This is the first footnote.
>
> [^bignote]: Here's one with multiple paragraphs and code.

# 任务列表

任务列表属于 Markdown 的**扩展语法**。

**语法**：在任务列表项之前添加**减号**和**方括号**，并在方括号前面加上**空格**。  
要选择一个复选框，请在方括号`[x]`之间添加 x 。

```markdown
- [x] 工作列表1
- [ ] 工作列表2
- [ ] 工作列表3
```

> - [x] 工作列表1
> - [ ] 工作列表2
> - [ ] 工作列表3

# 定义列表

定义列表属于 Markdown 的**扩展语法**。

该列表的 Markdown 语法没有试验成功。

**语法**：在第一行上键入术语。在下一行，键入一个冒号，后跟一个空格和定义。

```markdown
First Term
: This is the definition of the first term.

Second Term
: This is one definition of the second term.
: This is another definition of the second term.
```

```html
<dl>
  <dt>First Term</dt>
  <dd>This is the definition of the first term.</dd>
  <dt>Second Term</dt>
  <dd>This is one definition of the second term.</dd>
  <dd>This is another definition of the second term.</dd>
</dl>
```

> <dl>
>      <dt>First Term</dt>
>      <dd>This is the definition of the first term.</dd>
>      <dt>Second Term</dt>
>      <dd>This is one definition of the second term.</dd>
>      <dd>This is another definition of the second term.</dd>
> </dl>

# 主题分割

**语法**：在**单独一个段落**（即前后都有空白行）使用三个或多个星号 (`***`)、破折号 (`---`) 或下划线 (`___`) ，并且不能包含其他内容。

```markdown
---
---

---
```

**以上三个分隔线的渲染效果如下：**

---

# Emoji 表情

Emoji 表情属于 Markdown 的**扩展语法**。

> [表情符号简码列表](https://github.com/ikatyang/emoji-cheat-sheet/blob/github-actions-auto-update/README.md)

**语法**：在**表情符号短代码**前后各加1个**冒号**。

```markdown
真好笑！:joy:
```

> 真好笑！:joy:

# 扩展语法

John Gruber 的原始设计文档中概述了 Markdown 的**基本语法**，后来人们通过以下两种方式添加**扩展语法**：

- 使用基于 Markdown 基本语法的**轻量级标记语言**
- 向兼容的 **Markdown 处理器**添加扩展来启用某些元素
- **注意**：并非所有 Markdown 应用程序都支持扩展语法元素。如果不支持，那么可以在 Markdown 处理器中启用扩展。

## 轻量标记语言

有几种轻量级标记语言是 Markdown 的超集。它们包含 Gruber 的基本语法，并通过添加其他元素（例如表格，围栏代码块，语法高亮显示，URL 自动链接和脚注）在此基础上构建。许多最受欢迎的 Markdown 应用程序使用以下轻量级标记语言之一：

- [CommonMark](https://commonmark.org/)
- [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/)
- [Markdown Extra(opens new window)](https://michelf.ca/projects/php-markdown/extra/)
- [MultiMarkdown(opens new window)](https://fletcherpenney.net/multimarkdown/)
- [R Markdown](https://rmarkdown.rstudio.com/)

## GFM

[**GFM**](https://github.github.com/gfm/)（**G**itHub **F**lavored **M**arkdown），是标准 Markdown 的一种扩展。

## Markdown 处理器

有许多 [Markdown 处理器 (opens new window)](https://github.com/markdown/markdown.github.com/wiki/Implementations) 可用。它们中的许多允许您添加启用扩展语法元素的扩展。查看您所使用处理器的文档以获取更多信息。

## YAML Front Matter

可以在 Markdown 文件顶部使用 YAML Front Matter 嵌入元数据，详见 [`yaml | YAML Front Matter`](yaml.md#YAML Front Matter) 笔记。

# FAQ

## Prettier 对 Markdown 的影响

- 默认缩进2个空格。
- 不会格式化 `<img>` 的缩进，目前手动调整。
- 会把部分 `*斜体*` 自动格式化为 `_斜体_`。
- 同级列表项之间的空行不会删除。
- [Prettier 对表格的影响](<markdown.md#Prettier 对表格的影响>)
- 会强制把围栏代码块中的 `JSON` 语言的缩进量设置为2个空格，其它语言正常。
- 代码块内部不能有连续空行，否则会把行首的 `#` 误认为是标题。
- 不会格式化*内联 HTML 代码*的缩进。
