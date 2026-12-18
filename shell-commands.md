---
title: shell-commands
author: Jerry.Baijy
tags:
  - dev
  - shell
---

# Overview

[**Shell 命令**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap03.html)，官方称为 [**Utility**](shell-commands.md#Utility)，是 Shell 中调用程序的命令。

> [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)
>
> [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)
>
> [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)

# Utility Definitions

## Utility

[**Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)（实用程序），是可以从 shell 中按名称调用的实用程序。

> [!CAUTION]
>
> [官方定义](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)中有提到 Utility 不包括 [Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html) 中的 [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)。

> [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)：含 [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06) 及其它 Standard Utility，不含 [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html) 和 [Declaration Utility](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_100)

## Built-In Utility

[**Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)（内建实用程序），是在 shell 内实现的 [Utility](shell-commands.md#Utility)，包含两种类型：

- [Special Built-In Utility](<shell-commands.md#Special Built-In Utility>)
- [Regular Built-In Utility](<shell-commands.md#Regular Built-In Utility>)

## Special Built-In Utility

[**Special Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)（特殊内建实用程序），是具有特殊性质的 [Utility](shell-commands.md#Utility)，属于 [Built-In Utility](<shell-commands.md#Built-In Utility>)。

> [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15) | [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

它与 [Regular Built-In Utility](<shell-commands.md#Regular Built-In Utility>) 在两个方面有所[不同](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)：

1. Special Built-In Utility 发生错误时，可能导致执行该 utility 的 shell 中止；而 Regular Built-In Utility 发生错误时，不允许导致执行该 utility 的 shell 中止。
2. 在调用 Special Built-In Utility 之前出现的变量赋值会保留在当前 shell 环境中；而 Regular Built-In Utility 或其他 utility 则不会如此。

## Regular Built-In Utility

[**Regular Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)（常规内建实用程序），可以通过大多数 [Standard Utility](<shell-commands.md#Standard Utility>) 在命令语言解释器中实现，但不包括：

1. [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中描述的 [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)
2. [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tagtcjh_13) 中的 intrinsic utilities，不含 [kill](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/kill.html)。

Regular Built-In Utility 属于 [Built-In Utility](<shell-commands.md#Built-In Utility>)，但[不一定必须内建在 shell 中](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)。

> [Regular Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)：POSIX.1-2024 没有具体清单，且表述和 [POSIX.1-2017](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap01.html#tag_17_06) 差很多。

## Standard Utility

[**Standard Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_356)（标准实用程序），是 [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中描述的 [Utility](shell-commands.md#Utility)。

## Intrinsic Utility

[**Intrinsic Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_178)（内禀实用程序），是一种在命令查找过程中不需要进行 `PATH` 搜索的 [Utility](shell-commands.md#Utility)，通常以 [Regular Built-In Utility](<shell-commands.md#Regular Built-In Utility>) 的形式实现。

> [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)

## Declaration Utility

[**Declaration Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_100)（声明实用程序），是一种用于声明的 [Utility](shell-commands.md#Utility)，它可以接收会产生变量赋值的参数，并且这些赋值会保留在当前 shell 环境中。

以下 Standard Utility 属于 Declaration Utility：：[`export`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/export.html)、[`readonly`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/readonly.html)，以及在特定条件下的 [`command`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/command.html)。

# Utility Argument Syntax

[Utility Argument Syntax](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html#tag_12) 是 [Standard Utility](<shell-commands.md#Standard Utility>) 的参数语法。

```sh
utility_name [-a] [-b] [-c option_argument]
 [-d|-e] [-f[option_argument]] [operand...]
```

- `utility_name`：utility 名称
- `option`：选项
- `option_argument`：选项的参数
- `operand`：操作数
- `[]`：可选
- `|`：互斥
- `...`：允许出现一个或多个

## 组合选项

可以将所有不带 `option_argument` 的独立 `option` 组合在一起

```sh
utility_name [-abcDxyz]
# e.g.
ls -al
```



# POSIX 标准命令

**POSIX 标准命令**是符合 POSIX 标准的命令，包含：

- [独立命令](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)
    - 普通 Shell 内建命令
    - 外部命令
- [特殊 Shell 内建命令](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)

## 命令分组

### 文件与目录

- `basename`
- `cat`
- `chgrp`
- `chmod`
- `chown`
- `cksum`
- `cp`
- `dd`
- `df`
- `dirname`
- `du`
- `find`
- `ln`
- `ls`
- `mkdir`
- `mkfifo`
- `mv`
- `pathchk`
- `pax`
- `pwd`
- `rm`
- `rmdir`
- `test`
- `touch`
- `unlink`

### 文本与数据处理

- `awk`
- `bc`
- `cmp`
- `comm`
- `csplit`
- `cut`
- `diff`
- `ed`
- `expand`
- `expr`
- `fold`
- `grep`
- `head`
- `join`
- `nl`
- `od`
- `paste`
- `printf`
- `sed`
- `sort`
- `split`
- `tail`
- `tee`
- `tr`
- `unexpand`
- `uniq`
- `wc`

### 进程、调度、信号

- `at`
- `batch`
- `kill`
- `nice`
- `nohup`
- `ps`
- `renice`
- `time`
- `wait`

### Shell intrinsic（基础强制）

- `alias`
- `cd`
- `command`
- `getopts`
- `hash`
- `read`
- `type`
- `ulimit`
- `umask`
- `unalias`

### Special Built‑in

- `.`
- `:`
- `break`
- `continue`
- `eval`
- `exec`
- `exit`
- `export`
- `readonly`
- `return`
- `set`
- `shift`
- `times`
- `trap`
- `unset`

### 软件开发

- `ar`
- `make`

### 系统、终端、身份、信息查询

- `date`
- `echo`
- `getconf`
- `id`
- `logger`
- `logname`
- `mesg`
- `newgrp`
- `stty`
- `tput`
- `tty`
- `uname`
- `who`

### 杂项、逻辑常量、解释器

- `false`
- `sh`
- `sleep`
- `true`

### 可选组（UP、C_DEV、XSI、UUCP 等）

- `admin`
- `asa`
- `bg`
- `c17`
- `compress`
- `crontab`
- `ctags`
- `cxref`
- `ex`
- `fc`
- `fg`
- `fort77`
- `get`
- `ipcrm`
- `ipcs`
- `lex`
- `localedef`
- `lp`
- `m4`
- `man`
- `more`
- `nm`
- `patch`
- `prs`
- `qalter`
- `qdel`
- `qhold`
- `qmove`
- `qmsg`
- `qrerun`
- `qrls`
- `qselect`
- `qsig`
- `qstat`
- `qsub`
- `rmdel`
- `sact`
- `sccs`
- `strings`
- `strip`
- `talk`
- `unget`
- `uucp`
- `uustat`
- `uux`
- `val`
- `vi`
- `what`
- `yacc`

## 命令列表

此处列出常用的部分**POSIX 标准命令**。

<!-- prettier-ignore -->

|                   命令                   |                  操作                   |        类型         |
| :--------------------------------------: | :-------------------------------------: | :-----------------: |
|             ==目录 & 文件==              |                                         |                     |
|     [`cd`](<shell-commands.md#`cd`>)     |                切换目录                 | 普通 Shell 内建命令 |
|    [`pwd`](<shell-commands.md#`pwd`>)    |       返回当前工作目录的绝对路径        | 普通 Shell 内建命令 |
|  [`mkdir`](<shell-commands.md#`mkdir`>)  |                创建目录                 |      外部命令       |
|  [`rmdir`](<shell-commands.md#`rmdir`>)  |               删除空目录                |      外部命令       |
|     [`ls`](<shell-commands.md#`ls`>)     |              列出目录内容               |      外部命令       |
|  [`touch`](<shell-commands.md#`touch`>)  |             创建或修改文件              |      外部命令       |
|     [`rm`](<shell-commands.md#`rm`>)     | `rm` 删除文件<br />`rm -r` 删除非空目录 |      外部命令       |
|     [`cp`](<shell-commands.md#`cp`>)     |   `cp` 复制文件<br />`cp -R` 复制目录   |      外部命令       |
|     [`mv`](<shell-commands.md#`mv`>)     |             移动文件或目录              |      外部命令       |
|    [`sed`](<shell-commands.md#`sed`>)    |                流编辑器                 |      外部命令       |
|   [`find`](<shell-commands.md#`find`>)   |                查找文件                 |      外部命令       |
|   [`cat`](<shell-commands.md#``cat``>)   |           连接并打印文件内容            |      外部命令       |
|    [`vi`](<shell-commands.md#``vi``>)    |                vi 编辑器                |      外部命令       |
|                 ==文本==                 |                                         |                     |
|   [`grep`](<shell-commands.md#`grep`>)   |                文本搜索                 |      外部命令       |
|   [`sed`](<shell-commands.md#``sed``>)   |                流编辑器                 |      外部命令       |
|                 ==其它==                 |                                         |                     |
|   [`type`](<shell-commands.md#`type`>)   |              获取命令类型               | 普通 Shell 内建命令 |
|   [`echo`](<shell-commands.md#`echo`>)   |                  输出                   |      内建命令       |
| [`export`](<shell-commands.md#`export`>) |          将变量导出为环境变量           | 特殊 Shell 内建命令 |
|                                          |                                         |                     |

## 命令选项

`<option>` 是 Shell 命令的选项。

### 选项的位置

虽然一部分 Shell 对选项的位置兼容宽松，但 POSIX 标准是选项应当放在操作数前面：

```sh
# POSIX 标准，选项放在操作数前面
ls -a my-dir

# 部分 Shell 兼容，选项放在操作数后面
ls my-dir -a
```

### 不同命令的选项

POSIX 规定：每个 utility 各自文档说明自己支持哪些选项、含义是什么，不同命令的同名选项含义可能不同，比如 `-y`：

- `--yes`
- `--year`

# Directory and File

## `cd`

[`cd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cd.html) 命令用于切换工作目录，属于[普通 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
cd <dir>
# e.g.
cd my-dir
```

### `cd` 技巧

不指定 `<dir>` 时将进入 user 目录，等同于 `cd ~`。

## `pwd`

[`pwd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pwd.html) 命令用于返回当前工作目录的绝对路径，属于[普通 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
pwd
# /home/jerry
```

## `mkdir`

[`mkdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html) 命令用于创建目录，属于[普通 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
mkdir <dir>
# e.g.
mkdir my-dir
```

多种创建目录

```sh
# 创建 b 目录（必须有 a）
mkdir a/b

# 递归创建缺失的目录（缺哪个创建哪个）
mkdir -p a/b

# 创建多个目录：a 和 b
mkdir a b
```

## `rmdir`

[`rmdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rmdir.html) 命令用于删除**空目录**，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
rmdir <dir>
# e.g.
rmdir my-dir
```

## `rm`

[`rm`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html) 命令用于删除文件或非空目录，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

`rm` 用于删除文件

```sh
rm <file>
# e.g.
rmdir my-file.txt
```

### `rm -r`

`rm -r` 用于删除非空目录

```sh
rm -r <dir>
# e.g.
rmdir -r my-dir # 删除非空目录 my-dir
```

## `ls`

[`ls`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html) 命令用于列出目录中的内容，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

`ls` 用于列出目录中的非隐藏内容

```sh
ls <dir>
# e.g.
ls my-dir
```

### `ls -a`

`ls -a` 用于列出目录中的全部内容（含隐藏）

```sh
ls -a <dir>
ls -a my-dir
# .  ..  .env
```

### `ls -l`

`ls -l` 用于以详细长格式列出目录中的内容

```sh
ls -l <dir>
ls -l my-dir
# total 4
# drwxr-xr-x 2 jerry jerry 4096 Dec 16 18:22 test
```

## `touch`

[`touch`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/touch.html) 命令用于创建或修改文件，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

1. **文件不存在**：新建一个空文件，同时设置时间戳。
2. **文件已存在**：更新它的时间戳（默认同时更新访问时间 `atime`、修改时间 `mtime`；注意一般不能直接改 `ctime`）。

```sh
touch <file>
# e.g.
touch my-file.txt
```

## `cp`

[`cp`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cp.html) 命令用于复制文件或目录，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

`cp` 用于复制文件

```sh
cp <file> <target-dir>
# e.g.
cp my-file.txt my-dir
```

### `cp -R`

`cp -R` 用于复制目录

```sh
cp -R <dir> <target-dir>
# e.g.
cp -R my-dir my-dir2
```

## `mv`

[`mv`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mv.html) 命令用于移动文件或目录，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

**跨文件系统**：`mv` 用于**移动**文件或目录

```sh
mv <file> <target-dir>
# e.g.
mv my-file.txt my-dir
```

**同文件系统**：`mv` 用于**重命名**文件或目录

```sh
mv <file> <file1>
# e.g.
mv my-file.txt my-file1.txt
```

### `cp -R`

`cp -R` 用于复制目录

```sh
cp -R <dir> <target-dir>
# e.g.
cp -R my-dir my-dir2
```

## `find`

[`find`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html) 命令用于查找文件，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
find <dir> <option> <matching-text> <action>
# e.g.
find . -name jquery* -print # 查找当前目录下所有文件名以jquery开头的文件，并打印路径
```

## `cat`

[`cat`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cat.html) 命令用于链接并打印文件内容，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
cat <file>
# e.g.
cat my-file.txt # 在终端打印 my-file.txt 的内容
```

## `vi`

[`vi`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/vi.html) 命令用于启动 vi 文本编辑器，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
vi <file>
# e.g.
vi my-file.txt # 启动 vi 文本编辑器编辑 my-file.txt
```

### Basics

```sh
# show version
vi
# open / create file
vi <file>
# into insert mode
i
# back to command mode
`Esc`
# exit
:q
# save and exit
:wq
```

### Command mode

- Default enter into command mode.

    ![image-20240406160608629](assets/image-20240406160608629.png)

- `Esc`: Back to command mode

- `dd`: Cut cursor line. `2dd`: Cut cursor and next line

- `yy`: Copy cursor line. `2yy`: Copy cursor and next line

- `p`: Paste at next line of cursor. `2p`: Paste at next line of cursor 2 times

- `Ctrl + F`: Page Up. `Ctrl + U`: Page Up Half.

- `Ctrl + B`: Page Down. `Ctrl + D`: Page Down Half.

### Insert mode

- Into insert mode
    - `i`: before cursor
    - `I`: line beginning
    - `a`: after cursor
    - `A`: line end
    - `o`: next new line
    - `O`: previous new line

- Edit
    - `^`: jump to line beginning
    - `$`: jump to line end

### Last line mode

- `:`: Into last line mode
- `:q`: exit
- `:wq`: save and exit
- `:set nu`: show line number
- `:set nonu`: close line number

# Text

## `grep`

[`grep`](<shell-commands.md#`grep`>) 命令用于在文件中搜索文本，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

## `sed`

[`sed`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html) 命令是一个流编辑器，用于对文本进行流式处理，属于[外部命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

`-i`：在原文件修改；`s`：替换；`g` ：全局替换

```sh
sed -i 's/<source-content>/<new-content>/g' '<file>'
# e.g.
sed -i 's/aaa/bbb/g' './my-file.txt' # 将当前目录下的 my-file.txt 文件中的 aaa 替换成 bbb
```

## 文本其它

### 替换

```sh
sed -i 's/<source-content>/<new-content>/g' '<file>'
# e.g.
sed -i 's/aaa/bbb/g' './my-file.txt' # 将当前目录下的 my-file.txt 文件中的 aaa 替换成 bbb
```

### 快速向文件添加内容

```sh
echo "<content>" > <file>
# e.g.
echo "Hello World!" > my-file.txt
```

# 未分类

## `echo`

[`echo`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html) 命令用于为标准输出写入参数，属于[普通 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

`echo` 命令用于在标准输出（终端）上打印文本。

```sh
echo "输出文本"
```

### `echo -e`

`-e` 选项用于启用 `echo` 命令的**转义功能**。以下是改变输出文本样式的示例：

```sh
echo -e "\033[1;32m输出文本\033[0m"
```

![image-20261113205258042](assets/image-20261113205258042.png)

## `type`

[`type`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/type.html) 命令用于获取一个命令的类型，属于[普通 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

```sh
type <command-name>
# e.g.
type echo
# echo is a shell builtin
```

### `type -a`

`-a` 选项可列出全部定义

```sh
type grep
# grep is aliased to `grep --color=auto'

type -a grep
# grep is aliased to `grep --color=auto'
# grep is /usr/bin/grep
# grep is /bin/grep
```

## `export`

[`export`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_23) 命令用于设置变量的导出属性，属于[特殊 Shell 内建命令](<shell-commands.md#POSIX 标准命令>)。

### 基础实现

使用 `export` 关键字将变量提升为环境变量。仅在当前的 **Shell 会话**（或当前终端窗口）及其派生出的子进程中有效。

```sh
export PATH="/usr/local/bin:$PATH"
```

### 用户名和密码

避免在历史记录 (Shell History) 或脚本中直接暴露敏感的用户名和 Token。虽然它们不是永久的，但对于单次会话中的多次操作非常实用。

以下是一个 Helm 登录 GitLab Container Registry 的示例：

**慎用！！！第一次用就导致网页端无法登录！！！**

- 设置环境变量

    ```sh
    export GL_USERNAME="<Your_GitLab_Username>"
    export GL_TOKEN="<Your_Personal_Access_Token>"
    ```

- 使用环境变量

    ```sh
    helm registry login registry.gitlab.com \
      --username "${GL_USERNAME}" \
      --password-stdin <<< "${GL_TOKEN}"
    # 如果您没有使用环境变量，您可以直接输入：
    # helm registry login registry.gitlab.com -u <Your_GitLab_Username>
    # (然后会提示您输入密码/PAT)
    ```
