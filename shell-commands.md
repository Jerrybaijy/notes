---
title: shell-commands
author: Jerry.Baijy
tags:
  - dev
  - shell
---

# Overview

[**Shell 命令**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap03.html)，官方称为 **Utilities**，是 Shell 中调用程序的命令。

> [Utilities - POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)

# POSIX 标准命令

此处列出常用的部分 [POSIX 标准命令](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)

<!-- prettier-ignore -->

|                 命令                 |             操作             |          类型           |
| :----------------------------------: | :--------------------------: | :---------------------: |
|               ==目录==               |                              |                         |
|                 `cd`                 |           切换目录           |     Shell 内置命令      |
|               `mkdir`                |           创建目录           |        外部命令         |
|               `rmdir`                |          删除空目录          |        外部命令         |
|               `rm -r`                |         删除非空目录         | 外部命令（`-r` 是参数） |
|                 `ls`                 |         列出目录内容         |        外部命令         |
|               `ls -a`                |    列出目录内容（含隐藏）    | 外部命令（`-a` 是参数） |
|               `ls -l`                | 列出目录内容（以详细长格式） | 外部命令（`-l` 是参数） |
|               ==文件==               |                              |                         |
|               `touch`                |           创建文件           |        外部命令         |
|                 `cp`                 |           复制文件           |        外部命令         |
|                 `mv`                 |           移动文件           |        外部命令         |
|                 `rm`                 |           删除文件           |        外部命令         |
|  [`sed`](<shell-commands.md#`sed`>)  |           流编辑器           |        外部命令         |
| [`grep`](<shell-commands.md#`grep`>) |           文本搜索           |        外部命令         |
|               ==其它==               |                              |                         |
| [`type`](<shell-commands.md#`type`>) |         获取命令类型         |     Shell 内置命令      |
| [`echo`](<shell-commands.md#`echo`>) |             输出             |     Shell 内置命令      |

# 命令选项

- `-rf` 选项是 `-r` 和 `-f` 的组合
    - `-r` 选项，递归删除子目录和文件。
    - `-f` 选项，强制删除。
- `-y`：默认同意

# `echo`

[`echo`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html) 命令用于为标准输出写入参数，是一个 [POSIX 标准命令](<shell-commands.md#POSIX 标准命令>)，属于 Shell 内置命令。

## 基础实现

`echo` 命令用于在标准输出（终端）上打印文本。

```bash
echo "输出文本"
```

## `-e`

`-e` 选项用于启用 `echo` 命令的**转义功能**。以下是改变输出文本样式的示例：

```bash
echo -e "\033[1;32m输出文本\033[0m"
```

![image-20261113205258042](assets/image-20261113205258042.png)

# `grep`

[`grep`](<shell-commands.md#`grep`>) 命令用于在文件中搜索文本，是一个 [POSIX 标准命令](<shell-commands.md#POSIX 标准命令>)，属于外部命令。



# `sed`

[`sed`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html) 命令是一个流编辑器，用于对文本进行流式处理，是一个 [POSIX 标准命令](<shell-commands.md#POSIX 标准命令>)，属于外部命令。

`-i`：在原文件修改；`s`：替换；`g` ：全局替换

```bash
sed -i 's/SOURCE_CONTENT/NEW_CONTENT/g' 'PATH/FILE'
# e.g.
sed -i 's/aaa/bbb/g' './html.py' # 将当前目录下的html.py文件中的aaa替换成bbb
```

# `type`

[`type`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/type.html) 命令用于获取一个命令的类型，是一个 [POSIX 标准命令](<shell-commands.md#POSIX 标准命令>)，属于 Shell 内置命令。

## 基础实现

```bash
type echo
# echo is a shell builtin
```

## `type -a`

带 `-a` 参数可列出全部定义

```bash
type grep
# grep is aliased to `grep --color=auto'

type -a grep
# grep is aliased to `grep --color=auto'
# grep is /usr/bin/grep
# grep is /bin/grep
```

