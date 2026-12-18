---
title: bash
author: Jerry.Baijy
tags:
  - dev
  - shell
---

# Overview

[**Bash**](https://www.gnu.org/software/bash/)（Bourne Again SHell）是 GNU 项目开发的 [Unix Shell](shell.md)，也是绝大多数 Linux 发行版的默认 shell。它既是**交互式的命令解释器**，也是一门**脚本编程语言**。

> [Bash Docs Index](https://www.gnu.org/software/bash/manual/)
>
> [Bash Docs](https://www.gnu.org/software/bash/manual/bash.html)：所有节点都在同一页
>
> [Bash Docs](https://www.gnu.org/software/bash/manual/html_node/index.html)：每个节点都有独立页

Bash 能解析全部 [POSIX Shell](shell.md)，但语义有已知偏差，它在 POSIX Shell 的基础上扩展出很多语法和命令。

在 Linux 中能体验到最纯正的 bash。

# Bash 命令

除 [POSIX Standard Utilities](<shell.md#Standard Utility>) 以外，Bash 有很多扩展的 [utilities](<shell.md#Utility>)，此处列出常用 utilities。

<!-- prettier-ignore -->
|   命令   |        操作        |      类型      |
| :------: | :----------------: | :------------: |
| ==全局== |                    |                |
|  `help`  | Shell 内置命令帮助 | Shell 内置命令 |
