---
title: bash
author: Jerry.Baijy
tags:
  - dev
  - shell
---

# Overview

[**Bash**](https://www.gnu.org/software/bash/)（Bourne Again SHell）是 [GNU](https://www.gnu.org/) 开发的 [POSIX 兼容 Shell](shell.md)，也是绝大多数 Linux 发行版的默认 shell。它在 POSIX Shell 的基础上扩展出很多语法和命令。在 Linux 中能体验到最纯正的 bash。它既是**交互式的命令解释器**，也是一门**脚本编程语言**。

> [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)：Bash Shell
>
> - [GNU Bash Manual](https://www.gnu.org/software/bash/manual/html_node/index.html)
> - [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)：One page
>
> [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/html_node/index.html)：Core GNU utilities
>
> - [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/html_node/index.html)
> - [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html)：One page

# Bash Utility

除 [POSIX Standard Utilities](<shell.md#Standard Utility>) 以外，Bash 有很多扩展的 [utilities](<shell.md#Utility>)，此处列出常用 utilities。

> [Bash Builtin Commands](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html)：Bash builtin utilities
>
> [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/html_node/index.html)：Core GNU utilities

## Bash Utility List

<!-- prettier-ignore -->
|           命令           |        操作        |
| :----------------------: | :----------------: |
| [`help`](bash.md#`help`) | Shell 内置命令帮助 |
| [`stat`](bash.md#`stat`) | 显示指定文件的信息 |

## `help`

[`help`](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-help) utility 用于显示有关内置命令的有用信息。

```bash
help [-dms] [pattern]
```

- `pattern`：模式匹配符，[Pattern Matching - Bash](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html) | [Pattern Matching Notation - POSIX](<shell.md#Pattern Matching Notation>)

```bash
help cd
# 在终端打印 cd 的帮助信息
```

## `stat`

### `stat`

[`stat`](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html) utility 用于显示指定文件的信息。

```bash
stat [option]... [file]..
```

### `stat -c`

`-c` 选项，是 `--format` 的简写，用于格式化 [`stat`](bash.md#`stat`) 显示的信息。

```sh
stat -c <format-directive...> <file>
```

```bash
stat -c %w my-file.txt
# 2026-12-22 00:25:52.130289474 +0800
```

- `%w`：格式符，创建时间
