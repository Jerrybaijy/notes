---
title: shell
author: Jerry.Baijy
tags:
  - dev
  - computer
  - code-language
  - script
  - shell
---

# Overview

[**Shell**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_01) 是一个[**命令语言解释器**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_77)，本质上是一个命令行程序，负责读取用户输入的命令（或脚本文件），解析后交给操作系统内核执行，再把结果返回给用户。它是用户与系统内核之间的“翻译层”。

Shell 与终端、操作系统内核之间的关系：

```
用户
  ↓ 输入命令
终端（Terminal / PTY）
  ↓ 把键盘输入交给
Shell（命令行解释器）
  ↓ 解析、执行、调用系统调用
操作系统内核（Kernel）
  ↓ 管理进程、文件、网络、硬件
```

## Bourne Shell

**Bourne Shell**（sh）是最早期的 shell，奠定了 [POSIX](shell.md#POSIX) 的基础。sh 有很多衍生品，如 [bash](bash.md)、[zsh](zsh.md)、dash 等，这些衍生品都是 POSIX 兼容 shell。

```
Shell（命令解释器，统称）
├─ Bourne Shell（sh，1977，Stephen Bourne）
│  └─ 各类 POSIX 兼容 shell
│     ├─ Bash
│     ├─ Dash
│     ├─ Zsh
│     └─ ...
├─ C Shell（csh）
└─ 其他 shell（fish 等）
```

## POSIX

[**POSIX**](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)（Portable Operating System Interface，可移植操作系统接口），是 [IEEE](https://zh.wikipedia.org/wiki/IEEE) 为要在各种[类 Unix](unix.md) 系统上运行软件，而定义的一系列标准的总称，是一系列 POSIX 兼容 shell 的规范。

> [POSIX Docs](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)
>
> - [Base Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xbd.html)：基础定义
> - [System Interfaces](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xsh.html)：系统接口
> - [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html)：Shell 和 Standard Utilities
> - [Rationale](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xrat.html)：设计理由

> [!TIP]
>
> 1. POSIX 文档中同一件事的定义和使用方法一般分散在不同的部分中
> 2. 每部分的任意章节顶部，点击 `Home` 都会进入到该部分的完整索引目录。

## Shell 模式

### POSIX 模式

**POSIX 模式**是 shell 的一组兼容开关，用于让 shell 的行为尽量符合 POSIX 标准。

#### 主要影响

- 调整内建命令、变量、展开、错误处理等行为，使其更接近 POSIX 规范。
- 可能禁用或改变 shell 自身的扩展特性。
- 影响启动文件、命令查找、脚本退出和部分语法解析。
- 不同 shell 的具体实现和选项可能存在差异。

#### 不同 shell 的 POSIX 支持程度不同

Bash、Zsh、Dash、Ksh 等都可能提供 POSIX 兼容模式，但：

- 不是所有 shell 都有完全相同的选项；
- 某些 shell 可能默认就更接近 POSIX；
- 某些非标准特性在 POSIX 模式下会被禁用或改变；
- 即使开启 POSIX 模式，也不一定能消除所有实现差异。

#### 生效范围

仅影响当前 shell 进程；重启终端后默认恢复，除非写入启动配置文件。

#### 常用命令

```sh
# 查看状态
set -o | grep posix
# 开启
set -o posix
# 关闭
set +o posix
```

## 代码规范

- **大小写**：各个 shell 不统一
- **缩进**：不敏感，POSIX 文档中的示例一般缩进4个空格。
- **分号**：行尾不加 `;`
- **空白行**：不敏感
- **换行**：敏感

# Base Definitions

> [Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html)

## Interactive Shell

**Interactive Shell**（交互 Shell），就是会和你交互、等待你手动输入命令的 shell。Shell 脚本为非交互 shell。

## Character

[**Character**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58)（字符），一个或多个字节组成的序列，表示某个 [Character Set](<shell.md#Character Set>) 的成员。

## Character Set

[**Character Set**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_61)（字符集），用于表示、组织或控制 Character 的有限集合。

## Character String

[**Character String**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_63)（字符串），一个连续字符序列，以（包含）第一个空字节结束。

## Name

[**Name**](https://pubs.opengroup.org/onlinepubs/9799919799.2024edition/basedefs/V1_chap03.html#tag_03_216) 是一个 [Word](shell.md#Word)。规范：

- 仅由下划线、数字和字母组成
- 第一个字符不是数字

## 文本单元

**文本单元**是自己创造的概念，是在 shell 命令处理过程中，不同阶段的单元。

```
输入字符
  ↓ Token Recognition
Tokens = Words + Operators
  ↓ Word Expansions
Fields：被用作 utility 名称及其 argument
```

## File Descriptor

[**File Descriptor**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_141)（文件描述符），是每个进程内唯一的非负整数，用于标识一个 [open file](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_240)，以便进行文件访问。

除非在 [redirection](shell.md#Redirection) 中显示指定 file descriptor，否则程序根据默认文件描述符编号进行输入、输出和报错。

默认文件描述符编号：

| File Descriptor |                                              作用                                               |
| :-------------: | :---------------------------------------------------------------------------------------------: |
|        0        | [标准输入](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_354) |
|        1        | [标准输出](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_355) |
|        2        |                                            标准错误                                             |

## File Mode Bit

[**File Mode Bit**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_145)（文件模式位），用于表示文件的权限。

- 查看权限：[`ls -l`](shell.md#`ls -l`)
- 修改权限：[`chmod`](shell.md#`chmod`)

## Pattern Matching Notation

[Pattern Matching Notation](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_14)（模式匹配符），类似于[通配符](computer.md#通配符)，可用于 [pathname expansion](<shell.md#Pathname Expansion>)。

## Special Character

**Special Character** 是自己创造的概念，指一切具有特殊含义的字符。

- [Reserved Word](<shell.md#Reserved Word>)
- [Operator](shell.md#Operator)
- [Quoting Character](<shell.md#Quoting Character>)
- [Pattern Matching Notation](<shell.md#Pattern Matching Notation>)
- [Special Quoting Character](<shell.md#Special Quoting Character>)

# Shell Grammar

[**Shell Grammar**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_10)

**主要讲什么：**

用形式化语法描述 POSIX Shell 命令语言的结构。

与 Token Recognition 不同：

- Token Recognition 研究如何识别词法单元。
- Shell Grammar 研究这些词法单元如何组成合法的 Shell 命令。

例如：

```sh
if [ "$value" = "yes" ]; then
    echo "Yes"
fi
```

Shell Grammar 规定 `if`、条件命令、`then`、命令列表和 `fi` 如何组合。

**建议记录：**

- Shell Grammar 的基本概念。
- Grammar 中使用的语法符号。
- Simple Command 的语法结构。
- Compound Command 的语法结构。
- Pipeline 和 List 的语法结构。
- 函数定义的语法结构。

# Shell Command

## Shell Command

[**Shell Command**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09) 是一种执行特定任务的指令。有五种类型：

- [Simple Command](<shell.md#Simple Command>)
- [Pipeline](shell.md#Pipeline)
- [List](shell.md#List)
- [Compound Command](<shell.md#Compound Command>)
- [Function Definition Command](<shell.md#Function Definition Command>)

## Simple Command

[**Simple Command**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_01) 是最基础的 [shell command](<shell.md#Shell Command>) 单元，由 [control operator](<shell.md#Control Operator>) 结束。

```sh
[变量赋值...] [重定向...] [命令名 参数...] [重定向...]
```

## Pipeline

[**Pipeline**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_02)（管道），是一个 command 序列，[control operator](<shell.md#Control Operator>) 为 `|`，前一个 command 的标准输出会作为下一个 command 的标准输入。

```sh
[!] command1 [ | command2 ...]

# e.g.：打开 my-file.txt 文件，然后打印 my-text 所在行
cat my-file.txt | grep my-text
```

## List

### List

[**List**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_03) 是一个 [AND-OR list](<shell.md#AND-OR List>) 序列，[control operator](<shell.md#Control Operator>) 可以为：`;` | `&` | `<newline>`。

```sh
AND-OR list [分隔符 AND-OR list ...]
```

### AND-OR List

[**AND-OR list**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_03) 是一个 [pipeline](shell.md#Pipeline) 序列，[control operator](<shell.md#Control Operator>) 可以为：`&&` | `||`。

```
Pipeline [&& Pipeline | || Pipeline ...]
```

## Compound Command

### Compound Command

[**Compound Command**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04) 是复合的 [shell command](<shell.md#Shell Command>) 单元，用于为 command 提供控制流程。有六种类型：

- [Grouping Command](<shell.md#Grouping Command>)
- [The for Loop](<shell.md#The for Loop>)
- [Case Conditional Construct](<shell.md#Case Conditional Construct>)
- [The if Conditional Construct](<shell.md#The if Conditional Construct>)
- [The while Loop](<shell.md#The while Loop>)
- [The until Loop](<shell.md#The until Loop>)

### Grouping Command

[**Grouping Command**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_01)（分组命令），是一种 [compound command](<shell.md#Compound Command>)，用于将 command 分组。有两种类型：

- [Subshell](shell.md#Subshell)
- [Brace Group](<shell.md#Brace Group>)

#### Subshell

**Subshell**（子 Shell），是一种 [grouping command](<shell.md#Grouping Command>)，是当前 shell 创建的一个新的 shell 执行环境，用于执行一组 command。

```sh
( list )
```

- 在子 Shell 中执行；
- 内部的变量赋值、`cd` 等不会影响父 Shell；
- `(` 和 `)` 是 [control operator](<shell.md#Control Operator>)，两侧通常需要空白；
- `)` 前的命令需要正确结束，通常用 `;` 或 `<newline>`。

```sh
(
    cd /tmp
    pwd
)
pwd

# /tmp
# /home/jerry
```

#### Brace Group

**Brace Group**（花括号分组），是一种 [grouping command](<shell.md#Grouping Command>)，用于在**当前 shell 环境**中执行一组 command。

```
{ list; }
```

- 在当前 Shell 中执行；
- 内部的变量赋值、`cd` 等会影响当前 Shell；
- `{` 和 `}` 是 [reserved word](<shell.md#Reserved Word>)，两侧通常需要空白；
- `{` 后必须有空白；
- `}` 前的命令需要正确结束，通常用 `;` 或 `<newline>`。

```sh
{
    cd /tmp
    pwd
}
pwd

# /tmp
# /tmp
```

### The for Loop

[**The for Loop**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_03)（for 循环），是一种 [compound command](<shell.md#Compound Command>)，作用类似于编程语言的 [for-in 语句](<code-general.md#for-in 语句>)。

```sh
for name [ in [word ... ]]
do
    compound-list
done
```

- `for`、`in`、`do` 和 `done` 都是 [reserved word](<shell.md#Reserved Word>)

```sh
for file in a.txt b.txt c.txt
do
    echo "$file"
done

# a.txt
# b.txt
# c.txt
```

### Case Conditional Construct

[**Case Conditional Construct**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_05)（case 条件结构），是一种 [compound command](<shell.md#Compound Command>)，作用类似于编程语言的 [switch 语句](code-general.md#switch 语句)。

```sh
case word in
    pattern [| pattern ...] )
        compound-list
        ;;
    ...
esac
```

- 类似于编程语言的 switch 分支
- `case`、`in` 和 `esac` 都是 [reserved word](<shell.md#Reserved Word>)
- `word` 类似于 switch 分支的 `条件值`
- `pattern` 类似于 switch 分支的 `比较值`
- `compound-list` 类似于 switch 分支的 `执行语句`
- `;;` 是 [control operator](<shell.md#Control Operator>)，结束 `case` 中的一个模式分支，作用类似于编程语言中 [switch 语句](code-general.md#switch 语句)的 `break`
- `esac` 用于结束 `case` 结构

```sh
file=my-text.txt
case "$file" in
    *.txt)
        echo "text file"
        ;;
    *.log)
        echo "log file"
        ;;
    *)
        echo "other file"
        ;;
esac

# text file
```

### The if Conditional Construct

[**The if Conditional Construct**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_07)（if 条件结构），是一种 [compound command](<shell.md#Compound Command>)，作用类似于编程语言的 [if 语句](<code-general.md#if 语句>)。

```sh
if compound-list
then
    compound-list
[elif compound-list
 then
    compound-list] ...
[else
    compound-list]
fi
```

- `if`、`then`、`elif`、`else`、`fi` 都是 [reserved word](<shell.md#Reserved Word>)

`my-sh.sh`：

```sh
if [ "$1" = "start" ]; then
    echo "starting"
elif [ "$1" = "stop" ]; then
    echo "stopping"
else
    echo "unknown command"
fi
```

执行 `my-sh.sh`：

```sh
bash my-sh.sh start
# starting
```

### The while Loop

[**The while Loop**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_09)（while 循环），是一种 [compound command](<shell.md#Compound Command>)，作用类似于编程语言的 [while 语句](<code-general.md#while 语句>)。

```sh
while compound-list-1
do
    compound-list-2
done
```

- `while`、`do` 和 `done` 都是 [reserved word](<shell.md#Reserved Word>)

```sh
count=1

while [ "$count" -le 3 ]
do
    echo "$count"
    count=$((count + 1))
done

# 1
# 2
# 3
```

### The until Loop

[**The until Loop**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_04_11)（until 循环），是一种 [compound command](<shell.md#Compound Command>)，与 [the while loop](<shell.md#The while Loop>) 相反：条件为假时才执行循环体。

```sh
until compound-list-1
do
    compound-list-2
done
```

- `until`、`do` 和 `done` 都是 [reserved word](<shell.md#Reserved Word>)

```sh
count=1

until [ "$count" -gt 3 ]
do
    echo "$count"
    count=$((count + 1))
done

# 1
# 2
# 3
```

## Function Definition Command

[**Function Definition Command**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_05)（函数定义命令），是一种 [compound command](<shell.md#Compound Command>)，

```sh
<function-name>() <compound-command> [io-redirect ...]
```

```sh
# 定义
greet() {
    echo "Hello, $1"
}

# 调用
greet Jerry
# Hello, Jerry
```

```sh
greet Jerry
```

## Shell Command 层级关系

```
List
└── AND-OR list
    └── Pipeline
        └── Command
            └── Simple Command / Compound Command / Function Definition
```

# Shell Script

[**Shell Script**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_335)（Shell 脚本），是一个包含一系列 **Shell 命令**的脚本文件。

```sh
#!/bin/bash
echo "Hello World!"
```

- `#!/bin/bash`：Shebang，指定 shell 解释器。
- `#`，注释，可以在行尾注释。
- **`exec $SHELL`**：执行完毕保持窗口。

## 注释

```sh
#!/bin/bash

# /**
#  * 这是一个文档注释示例。
#  * 它通常包含有关类、方法或字段的详细信息。
#  * 例如，描述类的作用或方法的功能。
#  */

# 这是一个单行注释，描述下面的方法。
main() {
  # 多行注释第一行
  # 多行注释第二行
  # 多行注释第三行
  # 这里是对下面的输出代码块的解释。

  echo "Hello World"
}

# 调用 main 方法
main
```

## 执行 Shell 脚本

执行 shell 脚本有三种方法：

- 作为可执行程序
- 作为解释器参数
- 直接双击 `.sh` 文件

### 作为可执行程序

```sh
./my-sh.sh
```

注意，一定要写成 `./my-sh.sh`，而不是 `my-sh.sh`，如果直接写 `my-sh.sh`，系统会去 PATH 里寻找有没有叫 `my-sh.sh` 的，而只有 `/bin`、`/sbin`、`/usr/bin`、`/usr/sbin` 等在 PATH 里，而你的**当前目录**通常不在 PATH 里，所以要用 `./my-sh.sh` 告诉系统说，就在当前目录找。

### 作为解释器参数

直接运行解释器，其参数就是 shell 脚本的文件名。

```sh
/bin/bash my-sh.sh
```

### 直接双击 `.sh` 文件

在 Windows 中可直接双击执行 Shell 脚本。

## 脚本传参

> [Parameter](shell.md#Parameter)

## 脚本其它

创建并进入目录

```sh
DIR=/d/projects/todo-fullstack/terraform/argocd && mkdir -p $DIR && cd $DIR
```

# Token

## Token

[**Token**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_399)，是 [token recognition](<shell.md#Token Recognition>) 之后、[word expansion](<shell.md#Word Expansion>) 之前的一种[**文本单元**](shell.md#文本单元)。Token 有两种类型：

- [Word](shell.md#Word)
- [Operator](shell.md#Operator)

## Token Recognition

Shell 按行读取输入。输入行的长度不受限制。这些行使用两种主要模式进行解析：Token Recognition 以及 here-document 的处理。

[**Token Recognition**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_03)（Token 识别），是 Shell 解析命令的第一步，把原始字符流切分成 shell 可处理的 [token](shell.md#Token)。

Shell 先读取字符，再根据 `<blank>`、[operator](shell.md#Operator) 和 [reserved word](<shell.md#Reserved Word>) 等识别 [token](shell.md#Token)。

例如：

```sh
ls -l my-dir
```

会根据 `<blank>` 被识别为3个 token：

```
ls
-l
my-dir
```

# Word

## Word

[**Word**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_420)，属于一种 [token](shell.md#Token)，在某些情况下，一个 word 也是 word token 的一部分。

## Word Expansion

### Word Expansion

[**Word Expansion**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06)（词展开），用于将 [word token](shell.md#Word) 展开为 [field](shell.md#Field)。

- [Tilde Expansion](<shell.md#Tilde Expansion>)
- [Parameter Expansion](<shell.md#Parameter Expansion>)
- [Command Substitution](<shell.md#Command Substitution>)
- [Arithmetic Expansion](<shell.md#Arithmetic Expansion>)
- [Field Splitting](<shell.md#Field Splitting>)
- [Pathname Expansion](<shell.md#Pathname Expansion>)
- [Quote Removal](<shell.md#Quote Removal>)

### Tilde Expansion

[Tilde Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_01)（波浪号展开），是 [word expansion](<shell.md#Word Expansion>) 的第一步，用于把 `~` 开头的 [word](shell.md#Word) 替换成特定路径。只有在特定位置才会触发 tilde expansion：

> [!CAUTION]
>
> [Quoting](shell.md#Quoting) 会阻止 tilde expansion。

- Word 开头；
- 赋值语句中 `=` 后面；
- 某些重定向、参数展开等上下文中的特定位置。

|     写法      |             展开结果             |
| :-----------: | :------------------------------: |
|      `~`      |       当前用户的 home 目录       |
| `~<username>` |     用户 `user` 的 home 目录     |
|     `~+`      |   当前工作目录，等价于 `$PWD`    |
|     `~-`      | 上一次工作目录，等价于 `$OLDPWD` |

### Parameter Expansion

[Parameter Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_02)（参数展开），是 [word expansion](<shell.md#Word Expansion>) 的一个步骤，用于把 [parameter](shell.md#Parameter) 的值替换到当前位置。

#### 基础实现

```sh
$parameter
${parameter}
```

```sh
name="Jerry"
echo "$name"
# Jerry

# 当变量名后面紧跟其他字符时，建议使用 {} 规定 parameter 的边界
name="world"
echo "Hello, ${name}!"
# Hello, world!
```

#### 获取长度

```sh
${#parameter}
```

```sh
name="Jerry"
echo "${#name}"
# 5
```

#### 切片

```sh
${parameter:offset}
${parameter:offset:length}
```

```sh
name="Jerry"

echo "${name:1}"
# erry

echo "${name:0:3}"
# Jer
```

### Command Substitution

[Command Substitution](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_03)（命令替换），是 [word expansion](<shell.md#Word Expansion>) 的一个步骤，用于把 command 的标准输出替换到当前位置。

```sh
$(command)
```

```sh
today=$(date +%Y-%m-%d)
echo "$today"
# 2026-12-21
```

### Arithmetic Expansion

[Arithmetic Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_04)（算数展开），是 [word expansion](<shell.md#Word Expansion>) 的一个步骤，用于把 expression 的值替换到当前位置。

```sh
$(( expression ))
```

```sh
echo $(( 1 + 2 ))
# 3
```

### Field Splitting

[Field Splitting](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_05)（字段拆分），是 [word expansion](<shell.md#Word Expansion>) 的一个步骤：

- 发生在 [parameter expansion](<shell.md#Parameter Expansion>)、[command substitution](shell.md#Command Substitution) 和 [arithmetic expansion](shell.md#Arithmetic Expansion) 之后
- 根据 [`IFS`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_03) 中的字符对展开和替换结果进行拆分
- 只拆分未在双引号中进行展开和替换的结果
- 拆分后的[文本单元](shell.md#文本单元)为 [field](shell.md#Field)

默认 `IFS` 通常是：

```sh
空格、制表符、换行符
```

未加引号的 `$word` 会被拆分：

```sh
word="a b c"
for item in $word; do
    echo "$item"
done

# a
# b
# c
```

加引号的 `"$word"` 不会被拆分：

```sh
word="a b c"
for item in "$word"; do
    echo "$item"
done

# a b c
```

### Pathname Expansion

[Pathname Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_06)（路径名展开），是 [word expansion](<shell.md#Word Expansion>) 的一个步骤：

- 发生在 [field splitting](<shell.md#Field Splitting>) 之后
- 使用 [pattern matching notation](<shell.md#Pattern Matching Notation>) 展开路径名

```sh
ls *.txt
# my-file1.txt  my-file2.txt
```

### Quote Removal

[Quote Removal](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_07)（引号移除），是 [word expansion](<shell.md#Word Expansion>) 的最后一步，去掉用于保护内容的引号字符，但保留引号原本的作用。

```sh
echo "hello world"
# hello world
```

### Brace Expansion

[**Brace Expansion**](https://pubs.opengroup.org/onlinepubs/9799919799/xrat/V4_xcu_chap01.html#tag_23_02_06)（花括号展开），是一种**字符串展开机制**，它主要用于方便地创建文件列表、路径或一系列命令参数。

> [!CAUTION]
>
> 这是一种扩展语法，仅部分 shell 支持；
>
> 它必须在所有标准 [word expansion](<shell.md#Word Expansion>) 之前执行；
>
> 花括号内的元素间不能有空格，否则会被 shell 视为普通字符（例：`{a, b}` 会被解析为 `{a,` 和 `b}` 两个错误字符串）。

#### 基本语法

```sh
# 花括号扩展
前缀{项1,项2,项3...}后缀

# 扩展之后
前缀项1后缀 前缀项2后缀 前缀项3后缀 ...
```

```sh
# 创建3个文件：等价于 touch file1.txt file2.txt file3.txt
touch file{1,2,3}.txt
```

#### 展开嵌套

```sh
# 生成 a/b/x、a/b/y、a/c
mkdir -p a/{b/{x,y},c}

# 最终结构：
a/
├── b/
│   ├── x/
│   └── y/
└── c/

# 展开为: a1 a2 b1 b2
echo {a,b}{1,2}
```

#### 展开范围

```sh
# 数字范围：生成 dir1~dir5（5个目录）
mkdir dir{1..5}

# 字母范围：生成 file_a~file_e（5个文件）
touch file_{a..e}.txt

# 逆序范围：生成 num10~num6（倒序目录）
mkdir num{10..6}

# 按步长展开（Bash 4.0+支持）：生成 step2~step6（步长为1）
mkdir step{2..6..1}
```

#### 综合示例

```sh
# 前端（React）+ 后端（Flask）+ 数据库（MySQL）目录一次性创建
mkdir -p \
frontend/{public/{static/{css,js,images},favicon.ico},src/{components,hooks,pages,utils}} \
backend/{app/{api,models,config,logs},src,requirements.txt} \
db/{sql,migrations,backup}
```

# Operator

## Operator

[**Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_243)（操作符），属于一种 [token](shell.md#Token)，有两种类型：

- [Control Operator](<shell.md#Control Operator>)
- [Redirection Operator](<shell.md#Redirection Operator>)

## Control Operator

[**Control Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_85)（控制操作符），是执行 control function 的 [operator](shell.md#Operator)。

Shell 内部使用的 end-of-input indicator 也被视为 control operator。

<!-- prettier-ignore -->
| Control Operator |      名称      | 作用                                                   |
| :--------------: | :------------: | :----------------------------------------------------- |
|        `|`        | 管道符                                                 | 将左侧命令的标准输出连接到右侧命令的标准输入 |
|       `&`        | 异步列表操作符 | 异步执行前面的命令；不等待其完成，立即继续执行后续命令 |
|       `&&`       |     AND-IF     | 仅当前面的命令成功时，才执行后面的命令                 |
|        `||`      | OR-IF                                        | 仅当前面的命令失败时，才执行后面的命令 |
|       `(`        |     左括号     | 开始子 shell 命令组；通常需要与 `)` 配对               |
|       `)`        |     右括号     | 结束子 shell 命令组                                    |
|       `;`        |   顺序分隔符   | 分隔命令；前一条命令执行后，再执行下一条               |
|       `;;`       |     双分号     | 结束 `case` 中的一个模式分支                           |
|       `;&`       |   落空操作符   | 结束当前 `case` 分支，并继续执行下一个分支的命令列表   |
|   `<newline>`    |     换行符     | 命令分隔符，也可用于结束命令或构成命令列表             |

## Redirection Operator

[**Redirection Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_304)（重定向操作符），是执行 [Redirection](shell.md#Redirection) 的 [Operator](shell.md#Operator)。

<!-- prettier-ignore -->
| Redirection Operator |             名称             | 作用                                                          |
| :------------------: | :--------------------------: | :------------------------------------------------------------ |
|         `<`          |          输入重定向          | 将文件作为命令的标准输入                                      |
|         `>`          |          输出重定向          | 将命令的标准输出写入文件；文件不存在时创建，已存在时截断      |
|          `>|`               | 强制输出重定向                                                | 与 `>` 类似，但即使文件已存在且设置了 `noclobber`，也允许覆盖 |
|         `<<`         |        Here-Document         | 从后续输入行读取内容作为标准输入，直到遇到指定的分隔符        |
|         `>>`         |        追加输出重定向        | 将命令的标准输出追加到文件末尾；文件不存在时创建              |
|         `<&`         |           输入复制           | 将指定文件描述符复制为标准输入；例如 `<&0`                    |
|         `>&`         |           输出复制           | 将指定文件描述符复制为标准输出；例如 `>&2`                    |
|        `<<-`         | 带制表符去除的 Here-Document | 与 `<<` 类似，但会去除 here-document 内容和分隔符前导的制表符 |
|         `<>`         |          读写重定向          | 打开文件用于标准输入和标准输出；通常用于可读写文件            |

# Field

[**Field**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_137) 是 [field splitting](<shell.md#Field Splitting>) 之后的一种[**文本单元**](shell.md#文本单元)。在命令处理过程中，生成的 field 被用作 [utility](shell.md#Utility) 名称及其 argument。

> [Field Splitting](<shell.md#Field Splitting>)

# Parameter

## Parameter

[**Parameter**](https://pubs.opengroup.org/onlinepubs/9799919799.2024edition/basedefs/V1_chap03.html#tag_03_216)（形参），是存储值的实体，引入字符为 `$`。Parameter 有三种类型：

> [Parameters and Variables](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05)

- [Positional Parameter](<shell.md#Positional Parameter>)
- [Special Parameter](<shell.md#Special Parameter>)
- [Variable](shell.md#Variable)

[规范](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05)：可以用 [Name](shell.md#Name)、数字或 [Special Parameter](<shell.md#Special Parameter>) 表示

## Positional Parameter

[**Positional Parameter**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_01)（位置参数），是由正整数的十进制表示表示的 [Parameter](shell.md#Parameter)。

在 `my-sh.sh` 中规定位置参数：`$n`，其中 `n` 代表第几个形参

```sh
#!/bin/bash

echo "第一个参数为：$1";
echo "第二个参数为：$2";
echo "第三个参数为：$3";
```

执行 `my-sh.sh`，并向脚本传递位置参数：

```sh
bash my-sh.sh 1 2 3

# 第一个参数为：1
# 第二个参数为：2
# 第三个参数为：3
```

## Special Parameter

### Special Parameter

[**Special Parameter**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_02)（特殊参数），是具有特殊性质的 [Parameter](shell.md#Parameter)。

### Special Parameters

|   Special Parameter   |                名称                |                                                                                作用                                                                                 |
| :-------------------: | :--------------------------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|         `$0`          |          `.sh`&#32;文件名          |                                                                          `.sh`&#32;文件名                                                                           |
|         `$#`          |            位置参数数量            |                                          展开到&#32;[positional parameter](shell.md#Positional%20Parameter)&#32;的实际数量                                          |
|         `$*`          |         位置参数合并字符串         |                     以一个单字符串显示所有向脚本传递的参数。 如&#32;`$*`&#32;用单引号括起来的情况、以&#32;`$1 $2 … $n`&#32;的形式输出所有参数。                     |
|         `$$`          |         当前 Shell 进程 ID         |                                                                      脚本运行的当前进程 ID 号                                                                       |
|         `$!`          |          最近后台进程 ID           |                                                                   后台运行的最后一个进程的 ID 号                                                                    |
|         `$@`          |            位置参数数组            | 与&#32;`$*`&#32;相同，但是使用时加引号，并在引号中返回每个参数。 如&#32;`$@`&#32;用单引号括起来的情况、以&#32;`$1`&#32;`$2`&#32;…&#32;`$n`&#32;的形式输出所有参数。 |
|         `$-`          |           Shell 选项标志           |                                            显示 shell 使用的当前选项，与&#32;[`set`](shell.md#%60set%60)&#32;功能相同。                                             |
| [`$?`](shell.md#`$?`) | [退出状态](<shell.md#Exit Status>) |                                                                      显示最后命令的退出状态。                                                                       |

### 基础实现

在 `my-sh.sh` 中规定特殊参数：`$<special-parameter>`，其中 `<special-parameter>` 代表 special parameter 的代表符号

```sh
#!/bin/bash

echo "脚本文件名：$0";
```

执行 `my-sh.sh`，并向脚本传递特殊参数：

```sh
bash my-sh.sh 1 2 3
# 脚本文件名：my-sh.sh
```

## Variable

[**Variable**](https://pubs.opengroup.org/onlinepubs/9799919799.2024edition/basedefs/V1_chap03.html#tag_03_216)（变量），是一个命名的 [Parameter](shell.md#Parameter)。

> [Shell Variables](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_03)

变量名：符合 [Parameter](shell.md#Parameter) 的规范。

> [!WARNING]
>
> 变量名不能有 `-`

### Variable Assignment

[4.23 Variable Assignment](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap04.html)（变量分配），即变量赋值。

> [Variable Assignments](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_01_02)

> [!CAUTION]
>
> 在 shell 中进行变量赋值时，`=` 两侧不能有空格。

```sh
<var-name>=<var-value>
```

变量分配：

```sh
name="Jerry"
```

引用变量：通过 [parameter expansion](<shell.md#Parameter Expansion>)

```sh
echo "Hello, $name"
```

## Environment Variable

[**Environment Variable**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html)

# Quoting

[**Quoting**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02)（引用），用于消除某些 [Character](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58) 或 [Word](shell.md#Word) 对 Shell 的特殊含义。Quoting 可以：

- 保留某些[特殊字符](<shell.md#Special Quoting Character>)的特殊含义
- 阻止 [reserved word](<shell.md#Reserved Word>) 被识别为 reserved word
- 在 here-document 处理过程中阻止 [parameter expansion](<shell.md#Parameter Expansion>) 和 [command substitution](<shell.md#Command Substitution>)

有以下几种：

- [Escape Character](<shell.md#Escape Character>)
- [Single-Quotes](shell.md#Single-Quotes)
- [Double-Quotes](shell.md#Double-Quotes)
- [Dollar-Single-Quotes](shell.md#Dollar-Single-Quotes)

## Quoting Character

**Quoting Character** 是用于 [quoting](shell.md#Quoting) 的特殊字符。

|           Quoting Character           |     名称     |          作用          |
| :-----------------------------------: | :----------: | :--------------------: |
|  [`\`](<shell.md#Escape Character>)   |   转义字符   |   转义其后的特殊字符   |
|    [`''`](shell.md#Single-Quotes)     |  单引号引用  |  保留所有字符的字面值  |
|    [`""`](shell.md#Double-Quotes)     |  双引号引用  | 允许特殊字符的特殊含义 |
| [`$'`](shell.md#Dollar-Single-Quotes) | $ 单引号引用 |        特殊含义        |

## Escape Character

[Escape Character](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_01)（转义字符），`\` 用于转义其后的特殊字符。

对**不以 [single-quotes ](shell.md#Single-Quotes) 引用的 [operand](shell.md#Operand)** 内的特殊字符进行转义：

```sh
# 转义双引号字符串中的双引号
echo "Hello, \"World\"!" # Hello, "World"!

# 转义无边界标记字符串中的双引号
echo Hello, \"World\"! # Hello, "World"!

# 不能转义单引号字符串中的双引号
echo 'Hello, \"World\"!' # Hello, \"World\"!
```

转义换行符：

```sh
echo \
"Hello, \
world!"
# Hello, world!
```

## Single-Quotes

[**Single-Quotes**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_02)（单引号），`''` 内的字符会保留字面值，不可以进行任何特殊的处理。单引号不能出现在 `''` 中。

```sh
NAME="World"
echo 'Hello, ${NAME}!' # Hello, ${NAME}!
```

## Double-Quotes

[**Double-Quotes**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_03)（双引号），`""` 内的字符会保留字面值，但 <code>\`</code>、`$` 和 `\` 除外。双引号不能出现在 `""` 中。

优先使用 `"`，可以对字符串中的字符进行[**特殊处理**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_03)，如[参数展开](<shell.md#Parameter Expansion>)、转义等。

```sh
# 参数展开
NAME="World"
echo "Hello, ${NAME}!" # Hello, World!

# 转义
echo "Hello, \"World\"!" # Hello, "World"!
```

## Dollar-Single-Quotes

[Dollar-Single-Quotes](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_04)

## Special Quoting Character

**Special Quoting Character**（特殊引用字符），是自己创造的概念，即在 POSIX 文档 [Quoting](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02) 章节中的提到的**特殊字**符：

- 未引用、[Double-Quotes](shell.md#Double-Quotes)：表示特殊含义
- [Escape Character](shell.md#Escape Character)、[Single-Quotes](shell.md#Single-Quotes)：表示字面含义

<!-- prettier-ignore -->
|                                     Special Quoting Character                                      |   名称   |     POSIX 状态     |                                  作用                                  |
| :------------------------------------------------------------------------------------------------: | :------: | :----------------: | :--------------------------------------------------------------------: |
|                                                 `|`     |   竖线 / 管道符    |                                必须引用                                | 管道操作符，连接命令并传递标准输出 |
|                                                `&`                                                 |    与    |      必须引用      |                   后台执行、命令分隔或异步列表操作符                   |
|                                                `;`                                                 |   分号   |      必须引用      |                               命令分隔符                               |
|                                                `<`                                                 |  小于号  |      必须引用      |                            输入重定向操作符                            |
|                                                `>`                                                 |  大于号  |      必须引用      |                            输出重定向操作符                            |
|                                                `(`                                                 | 左圆括号 |      必须引用      |                   子 Shell、分组或语法结构的起始符号                   |
|                                                `)`                                                 | 右圆括号 |      必须引用      |                   子 Shell、分组或语法结构的结束符号                   |
|                                                `$`                                                 | 美元符号 |      必须引用      |                参数展开、命令替换、算术展开等的引入字符                |
|                                              `` ` ``                                               |  反引号  |      必须引用      |                         旧式命令替换的引入字符                         |
|                                                `\`                                                 |  反斜杠  |      必须引用      |                    转义字符，保留其后字符的字面含义                    |
|                                                `"`                                                 |  双引号  |      必须引用      |        双引号引用边界；内部仍保留 `$`、反引号、反斜杠等特定含义        |
|                                                `'`                                                 |  单引号  |      必须引用      |              单引号引用边界；内部字符通常全部保持字面含义              |
|  [`<space>`](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_346)  |   空格   |      必须引用      |                      空白分隔符；未引用时用于分词                      |
|   [`<tab>`](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_383)   |  制表符  |      必须引用      |                      空白分隔符；未引用时用于分词                      |
| [`<newline>`](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_224) |  换行符  |      必须引用      |     行结束符；未引用时可作为命令分隔符，被反斜杠转义时可用于行连接     |
|                                                `*`                                                 |   星号   | 特定上下文可能特殊 |                   文件名模式匹配中的任意字符串通配符                   |
|                                                `?`                                                 |   问号   | 特定上下文可能特殊 |                     文件名模式匹配中的单字符通配符                     |
|                                                `[`                                                 | 左方括号 | 特定上下文可能特殊 |                  引入括号表达式，用于匹配指定字符集合                  |
|                                                `]`                                                 | 右方括号 | 特定上下文可能特殊 |              结束括号表达式；在特定位置也可能作为普通字符              |
|                                                `^`                                                 |  脱字符  | 特定上下文可能特殊 | 在部分语法或实现中可能具有特殊含义；Shell 文件名模式的取反通常使用 `!` |
|                                                `-`                                                 |  连字符  | 特定上下文可能特殊 |      可用于选项、范围表达式等；POSIX 注明它属于可移植文件名字符集      |
|                                                `!`                                                 |  感叹号  | 特定上下文可能特殊 | 在 Shell 模式括号表达式中表示非匹配列表；也可能用于历史展开等实现扩展  |
|                                                `#`                                                 |   井号   | 特定上下文可能特殊 |  位于 token 起始位置且未引用时，开始注释；也可出现在参数展开等语法中   |
|                                                `~`                                                 |  波浪号  | 特定上下文可能特殊 |                    引入波浪号展开，如 `~`、`~user`                     |
|                                                `=`                                                 |   等号   | 特定上下文可能特殊 |                  赋值、参数展开默认值等语法中的操作符                  |
|                                                `%`                                                 |  百分号  | 特定上下文可能特殊 |           参数展开中的后缀删除操作符，如 `${parameter%word}`           |
|                                                `{`                                                 | 左花括号 | 特定上下文可能特殊 |                   引入大括号展开、参数展开等语法结构                   |
|                                                `,`                                                 |   逗号   | 特定上下文可能特殊 |         可用于大括号展开中的列表分隔；具体是否特殊取决于上下文         |
|                                                `}`                                                 | 右花括号 | 特定上下文可能特殊 |                   结束参数展开、大括号展开等语法结构                   |

# Redirection

[**Redirection**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_07)（重定向），是把命令的输入、输出或错误输出连接到文件、设备或其他命令的机制。

> [Redirection Operator](<shell.md#Redirection Operator>)

## 基本实现

Redirection 内部：

```sh
[n]<redir-operator> <word>
# e.g.
> my-file.txt
```

- `n`：[文件描述符编号](<shell.md#File Descriptor>)；
- [`redir-operator`](shell.md#Redirection Operator)：重定向操作符；
- `word`：文件名、Here-Document 结束标记或目标文件描述符等。

Shell command 里的 redirection：

```sh
<command> [redirection...]
```

```sh
echo "Hello, World!" > my-file.txt
# 将 echo 的标准输出写入 my-file.txt，而不是终端命令行里。
```

# Reserved Word

[**Reserved Word**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_04)（保留字），是对 shell 有特殊意义的 [word](shell.md#Word)。

## Reserved Words

|    Reserved Word    |     名称      | POSIX 状态 |                        作用                        |
| :-----------------: | :-----------: | :--------: | :------------------------------------------------: |
| [`!`](shell.md#`!`) |    逻辑非     |  强制识别  |                        取反                        |
|         `{`         |   分组开始    |  强制识别  |           开始分组命令；必须以 `}` 结束            |
|         `}`         |   分组结束    |  强制识别  |              结束 `{ ... }` 分组命令               |
|       `case`        |   case 开始   |  强制识别  |                开始 `case` 选择结构                |
|        `do`         |  循环体开始   |  强制识别  |        开始 `for`、`while`、`until` 循环体         |
|       `done`        |   循环结束    |  强制识别  |         结束 `for`、`while`、`until` 循环          |
|       `elif`        |   elif 分支   |  强制识别  |            `if` 结构中的“否则如果”分支             |
|       `else`        |   else 分支   |  强制识别  |               `if` 结构中的默认分支                |
|       `esac`        |   case 结束   |  强制识别  |                  结束 `case` 结构                  |
|        `fi`         |    if 结束    |  强制识别  |                   结束 `if` 结构                   |
|        `for`        |   for 循环    |  强制识别  |                  开始 `for` 循环                   |
|        `if`         |    if 条件    |  强制识别  |                  开始条件判断结构                  |
|        `in`         | 词表/模式列表 |  强制识别  |   用于 `for` 循环的词表，也用于 `case` 模式列表    |
|       `then`        |   then 分支   |  强制识别  |         `if` 条件成立后执行的命令列表开始          |
|       `until`       |  until 循环   |  强制识别  |            开始条件为假时继续执行的循环            |
|       `while`       |  while 循环   |  强制识别  |            开始条件为真时继续执行的循环            |
|        `[[`         | 扩展条件开始  |  可选识别  |               扩展条件表达式开始标记               |
|        `]]`         | 扩展条件结束  |  可选识别  |               扩展条件表达式结束标记               |
|     `function`      |   函数定义    |  可选识别  |                   函数定义关键字                   |
|     `namespace`     | 命名空间定义  |  可选识别  |    命名空间定义关键字，主要见于特定 shell 扩展     |
|      `select`       |  交互式菜单   |  可选识别  |                   交互式菜单循环                   |
|       `time`        |     计时      |  可选识别  | 计时关键字；特定情况下也可能按 `time` 实用程序处理 |

## `!`<a id="bang"></a>

`!` 是一个 [reserved word](<shell.md#Reserved Word>)，用于取反。

```sh
! command
```

```sh
! false && echo "执行了"
# 执行了
```

# Utilities

## Utility Definitions

### Utility

[**Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)（实用程序），是可以从 shell 中按名称调用的实用程序。

- [Standard Utility](<shell.md#Standard Utility>)
- 非标准 Utility

> [!CAUTION]
>
> [官方定义](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)中有提到 Utility 不包括 [Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html) 中的 [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)。

```
Utility
│
├── Standard Utility
│   │
│   ├── Built-In Utility
│   │   │
│   │   ├── Special Built-In Utility
│   │   └── Regular Built-In Utility
│   │
│   └── 非内建 Standard Utility
│
└── 非标准 Utility
```

### Standard Utility

[**Standard Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_356)（标准实用程序），是 [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中描述的全部 [Utility](shell.md#Utility)。

> [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)：不含 [Special Built-In Utility](<shell.md#Special Built-In Utility>) 的 [Standard Utility](<shell.md#Standard Utility>) 列表
>
> [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

- [Built-In Utility](<shell.md#Built-In Utility>)
  - [Special Built-In Utility](<shell.md#Special Built-In Utility>)
  - [Regular Built-In Utility](<shell.md#Regular Built-In Utility>)
- 非内建 Standard Utility

### Built-In Utility

[**Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)（内建实用程序），是在 shell 内实现的 [Utility](shell.md#Utility)（[不一定必须内置在 shell 中](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)），包含两种类型：

- [Special Built-In Utility](<shell.md#Special Built-In Utility>)
- [Regular Built-In Utility](<shell.md#Regular Built-In Utility>)

### Special Built-In Utility

[**Special Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)（特殊内建实用程序），是具有特殊性质的 [Built-In Utility](<shell.md#Built-In Utility>)。

> [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15) | [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)
>
> [Bash Butiins on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)

它与 [Regular Built-In Utility](<shell.md#Regular Built-In Utility>) 在两个方面有所[不同](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)：

1. Special Built-In Utility 发生错误时，可能导致执行该 utility 的 shell 中止；而 Regular Built-In Utility 发生错误时，不允许导致执行该 utility 的 shell 中止。
2. 在调用 Special Built-In Utility 之前出现的变量赋值会保留在当前 shell 环境中；而 Regular Built-In Utility 或其他 utility 则不会如此。

### Regular Built-In Utility

[**Regular Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)（常规内建实用程序），如果一个 [Standard Utility](<shell.md#Standard Utility>) 被实现为 [Built-In Utility](<shell.md#Built-In Utility>)，并且不属于 [Special Built-In Utility](<shell.md#Special Built-In Utility>) 和 [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tagtcjh_13) 中的 [kill](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/kill.html)，那么这个 utility 就是 Regular Built-In Utility，属于 [Built-In Utility](<shell.md#Built-In Utility>)。

> [Regular Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)：POSIX.1-2024 没有具体清单，且表述和 [POSIX.1-2017](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap01.html#tag_17_06) 差很多。

对于具体的 shell，Regular Built-In Utility 可以是 POSIX [Standard Utility](<shell.md#Standard Utility>)，也可以是外部扩展的 utility。

### Intrinsic Utility

[**Intrinsic Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_178)（内禀实用程序），是一种在[命令查找过程](<shell.md#Shell Utility 优先级>)中不需要进行 `PATH` 搜索的 [Utility](shell.md#Utility)，通常以 [Regular Built-In Utility](<shell.md#Regular Built-In Utility>) 的形式实现。

> [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)

### Declaration Utility

[**Declaration Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_100)（声明实用程序），是一种用于声明的 [Utility](shell.md#Utility)，它可以接收会产生变量赋值的参数，并且这些赋值会保留在当前 shell 环境中。

以下 [Standard Utility](<shell.md#Standard Utility>) 属于 Declaration Utility：[`export`](shell.md#`export`)、[`readonly`](shell.md#`readonly`)，以及在特定条件下的 [`command`](shell.md#`command`)。

## Argument

**Argument**（实参），是 [Utility](shell.md#Utility) 的实参，包括 [option](shell.md#Option)、[option-argument](shell.md#Option Argument) 和 [operand](shell.md#Operand)。

### Utility Argument Syntax

[**Utility Argument Syntax**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html#tag_12_01) 是 [Standard Utility](<shell.md#Standard Utility>) 的参数语法。

> [Utility Syntax Guidelines](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html#tag_12_02)

```sh
<utility> [-a] [-b] [-c option-argument]
 [-d|-e] [-f[option-argument]] [operand...]
```

- `utility`：utility 名称
- [`option`](shell.md#Option)：选项
- [`option-argument`](shell.md#Option Argument)：选项的实参
- [`operand`](shell.md#Operand)：操作数
- `[]`：可选
- `|`：互斥
- `...`：允许出现一个或多个 [operand](shell.md#Operand)

### Option

[**Option**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_04) 是 [Utility](shell.md#Utility) 的选项。

#### Option 的位置

虽然一部分 Shell 对选项的位置兼容宽松，但 POSIX 标准是选项应当放在 [operand](shell.md#Operand) 前面：

```sh
# POSIX 标准，选项放在操作数前面
ls -a my-dir

# 部分 Shell 兼容，选项放在操作数后面
ls my-dir -a
```

#### 组合 Option

可以将所有不带 option-argument 的独立 option 组合在一起

```sh
utility-name [-abcDxyz]
# e.g.
ls -al
```

#### 不同命令的 Option

POSIX 规定：每个 utility 各自文档说明自己支持哪些选项、含义是什么，不同命令的同名选项含义可能不同，比如 `-y`：

- `--yes`
- `--year`

### Option Argument

**Option Argument**，是 [option](shell.md#Option) 的实参。

### Operand

[**Operand**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_242)，操作数

## Exit Status

[**Exit Status**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_04)（退出状态），用于描述 [utility](shell.md#Utility) 应返回给调用程序或 shell 的值，以及导致这些值返回的条件。类似[编程语言的布尔值](code-general.md#布尔值)，但0和1相反。

默认的退出状态：

| Exit Status | 作用 |
| :---------: | :--: |
|      0      | 成功 |
|      1      | 失败 |

### `$?`

`$?` 是用于获取最后 [utility](shell.md#Utility) [exit status](<shell.md#Exit Status>) 的 [special parameter](<shell.md#Special Parameter>)。

```sh
false
echo $?
# 1
```

## Utility Index

此处列出 [Standard Utility](<shell.md#Standard Utility>) 的分组 index

### 目录与文件

<!-- prettier-ignore -->
|                   Utility                   |                  作用                   |
| :--------------------------------------: | :-------------------------------------: |
|     [`cd`](<shell.md#`cd`>)     |                切换目录                 |
|    [`pwd`](<shell.md#`pwd`>)    |       返回当前工作目录的绝对路径        |
|  [`mkdir`](<shell.md#`mkdir`>)  |                创建目录                 |
|  [`rmdir`](<shell.md#`rmdir`>)  |               删除空目录                |
|     [`ls`](<shell.md#`ls`>)     |              列出目录内容               |
|  [`touch`](<shell.md#`touch`>)  |             创建或修改文件              |
|     [`rm`](<shell.md#`rm`>)     | `rm` 删除文件<br />`rm -r` 删除非空目录 |
|     [`cp`](<shell.md#`cp`>)     |   `cp` 复制文件<br />`cp -R` 复制目录   |
|     [`mv`](<shell.md#`mv`>)     |             移动文件或目录              |
|   [`find`](<shell.md#`find`>)   |                查找文件                 |
|   [`cat`](<shell.md#`cat`>)   |           连接并打印文件内容            |
|    [`vi`](<shell.md#`vi`>)    |                vi 编辑器                |
| [`chown`](shell.md#`chown`) | 修改文件的归属权 |
| [`chmod`](shell.md#`chmod`) | 修改文件的 [File Mode Bit](<shell.md#File Mode Bit>) |
| [`umask`](shell.md#`umask`) | 查看 / 设置当前进程的文件创建掩码 |
| [`.`](shell.md#dot) | 在当前 Shell 环境中执行指定文件 |

### 文本与数据

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`echo`](<shell.md#`echo`>) | 将 string 打印到标准输出 |
|   [`grep`](<shell.md#`grep`>)   |                文本搜索                 |
|   [`sed`](<shell.md#`sed`>)   |                流编辑器                 |

### 进程与任务

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`bg`](shell.md#`bg`)   |     把作业放到后台继续运行               |
| [`fg`](shell.md#`fg`) | 把作业放到前台继续运行 |
| [`jobs`](shell.md#`jobs`) | 显示当前 shell 的 job status |
| [`kill`](shell.md#`kill`) | 发送信号给进程 / 作业 |
| [`wait`](shell.md#`wait`) | 等待进程完成 |

### 跳转

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`continue`](shell.md#`continue`) | 重新执行 [for](shell.md#The for Loop)、[while](shell.md#The while Loop) 和 [until](shell.md#The until Loop) 循环 |
|    [`break`](shell.md#`break`)    | 退出 [for](shell.md#The for Loop)、[while](shell.md#The while Loop) 和 [until](shell.md#The until Loop) 循环 |
|   [`return`](shell.md#`return`)   |             结束函数或 [`.`](shell.md#dot) 脚本              |
| [`command`](shell.md#`command`) | 绕过同名函数或别名 |
| [`exit`](shell.md#`exit`) | 使 shell 退出其当前执行环境 |
| [`exec`](shell.md#`exec`) | 重定向当前 shell 后续命令的标准输出<br />执行 utility 以后，关闭当前 shell |

### Utility

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`man`](<shell.md#`man`>) | 在线查看手册 |
| [`type`](<shell.md#`type`>) | 获取 utility 类型 |
|   [`alias`](<shell.md#`alias`>)   |              别名               |
| [`unalias`](<shell.md#`unalias`>) | 删除别名 |
| [`hash`](<shell.md#`hash`>) | 维护当前 shell 的 utility 位置缓存表 |
| [`getopts`](shell.md#`getopts`) | 解析 utility 的 option |

### 命令

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`fc`](<shell.md#`fc`>)   |   处理 shell 命令历史               |
| [`eval`](shell.md#`eval`) | 通过拼接参数构造命令 |

### 用户、系统状态与终端控制

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`who`](<shell.md#`who`>) | 列出登录用户信息 |
|   [`uname`](<shell.md#`uname`>)   |          列出系统信息             |

### 用户通信与 UUCP 工具

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`示例`](<shell.md#`示例`>)   |                作用               |

### 软件开发工具

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`示例`](<shell.md#`示例`>)   |                作用               |

### SCCS 版本控制系统工具

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`示例`](<shell.md#`示例`>)   |                作用               |

### 打印与格式化输出

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`示例`](<shell.md#`示例`>)   |                作用               |

### 压缩归档

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
|   [`示例`](<shell.md#`示例`>)   |                作用               |

### 其它

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`:`](shell.md#colon) | 空命令 |
| [`export`](<shell.md#`export`>) |          将变量导出为环境变量           |
| [`read`](<shell.md#`read`>) | 将标准输入赋值给变量 |
| [`readonly`](shell.md#`readonly`) | 给变量打上只读标记 |
| [`set`](shell.md#`set`) | 设置当前 shell 的规则和 [Positional Parameter](<shell.md#Positional Parameter>) |
| [`unset`](shell.md#`unset`) | 取消 [Variable Assignment](shell.md#Variable Assignment) 和 [Function Definition](shell.md#Function Definition Command) |
| [`shift`](shell.md#`shift`) | 偏移当前 shell 的 [Positional Parameter](<shell.md#Positional Parameter>) |
| [`times`](shell.md#`times`) | 输出 shell 自身、以及它所创建子进程累计占用的 CPU 时间 |
| [`ulimit`](shell.md#`ulimit`) | 查看或设置当前 shell 进程的资源限制 |
| [`trap`](shell.md#`trap`) | 修改捕获信号的动作 |

## `:`<a id="colon"></a>

[`:`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_17)（colon）是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，它是一个 null utility（空命令），除了返回 0 退出状态外，无其它语义。

> [`:` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)

```sh
: [argument...]
```

```sh
if false
then
    :   # 这里必须放一条命令，用 colon 占位
else
    echo ok
fi
```

## `.`<a id="dot"></a>

[`.`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_19)（dot）是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于在当前 Shell 环境中执行指定文件中的命令，在 bash 等 shell 中被也称为 [`source`](bash.md#`source`)。

```bash
. <file>
# e.g.
. ~/.bashrc
# 让 .bashrc 文件中的内容在当前 Shell 环境中立即生效
```

## `alias`

[`alias`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/alias.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于创建、重定义、打印别名；别名会在 shell 解析阶段替换命令词。

> [`alias` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)

```sh
alias [alias-name[=string]...]
```

```sh
alias ll='ls -l'
alias          # 列出全部别名
alias ll       # 只看 ll 的定义
```

## `bg`

[`bg`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/bg.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于把暂停（stopped）的作业放到后台继续运行。

> [`bg` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#bg)

```sh
bg [job-id...]
```

```sh
# 先按 Ctrl+Z 暂停前台任务
bg %1
```

## `break`

[`break`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_16) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于退出 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环，用法同[编程语言中的 `break`](code-general.md#跳转结构)。

> [`break` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#break)

## `cat`

[`cat`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cat.html) 用于链接并打印文件内容。

> [`cat` on Debian](https://manpages.debian.org/trixie/coreutils/cat.1.en.html)

### 基础实现

```sh
cat <file>
# e.g.
cat my-file.txt # 在终端打印 my-file.txt 的内容
```

## `cd`

### `cd`

[`cd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cd.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于切换工作目录。

> [`cat` on Debian](https://manpages.debian.org/trixie/coreutils/cat.1.en.html)

```sh
cd [option...] [dir]
```

```sh
cd my-dir
```

### `cd` 技巧

不指定 `<dir>` 时将进入当前用户的 home 目录，等同于 `cd ~`。

## `command`

### 基础实现

[`command`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/command.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，在特定条件下也是一个 [Declaration Utility](<shell.md#Declaration Utility>)，用于绕过同名函数或别名。

> [`command` on Debian](https://manpages.debian.org/trixie/ivtools-dev/Command.3u.en.html)

```sh
command [option] utility-name [argument...]
```

```sh
command ls
```

### `command -option`

| Option |                                          作用                                           |
| :----: | :-------------------------------------------------------------------------------------: |
|  `-v`  | 输出 utility 的解析结果；如果是 builtin、函数等，输出命令名；如果是可执行文件，输出路径 |
|  `-V`  |                                输出更详细的命令类型信息                                 |
|  `-p`  |                 使用默认的 `PATH` 搜索，忽略当前 Shell 中的 `PATH` 修改                 |

## `continue`

[`continue`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_18) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于重新执行 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环，用法同[编程语言中的 `continue`](code-general.md#跳转结构)。

> [`continue` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#continue)

## `cp`

### 基础实现

[`cp`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cp.html) 用于复制文件或目录。

> [`cp` on Debian](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)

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

## `chmod`

### `chmod`

[`chmod`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html)（change mode）用于修改文件的 [File Mode Bit](<shell.md#File Mode Bit>)。

> [`chmod` on Debian](https://manpages.debian.org/trixie/coreutils/chmod.1.en.html)

```sh
chmod [-R] <mode> <file...>

# e.g.
chmod u+x my-sh.sh
# 为当前用户添加 my-sh.sh 的执行权限
```

- `mode`：要切换到的 [File Mode Bit](<shell.md#File Mode Bit>)，可以是 [_Symbolic Mode Expression_](<shell.md#Symbolic Mode Expression>) 或*非负八进制整数*。

### Symbolic Mode Expression

**Symbolic Mode Expression**（符号模式表达式），是 [`chmod`](shell.md#`chmod`) 的一种 [operand](shell.md#Operand)，`chmod` 页面的 [Grammar for chmod](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html#tag_20_17_13_01) 详细说明了它的语法。

> [Symbolic Mode Expression Symbol](<shell.md#Symbolic Mode Expression Symbol>)

```sh
[who...][operator][permission...]
# e.g.
u+x
```

### Symbolic Mode Expression Symbol

\*_Symbolic Mode Expression Symbols_（符号模式表达式符号），这是自己创建的概念，是 [Symbolic Mode Expression](<shell.md#Symbolic Mode Expression>) 的各部分的符号，在 `chmod` 页面的 [EXTENDED DESCRIPTION](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html#tag_20_17_13) 中有详细说明。

#### Who Symbols

<!-- prettier-ignore -->
| Who |   含义   |
| :-: | :------: |
| `u` |  所有者  |
| `g` |  所属组  |
| `o` | 其他用户 |
| `a` | 所有用户 |

#### Operator Symbols

<!-- prettier-ignore -->
| Operator |      含义      |
| :------: | :------------: |
|   `+`    |    添加权限    |
|   `-`    |    删除权限    |
|   `=`    | 覆盖为指定权限 |

#### Permission Symbols

<!-- prettier-ignore -->
| Permission |            含义             |
| :--------: | :-------------------------: |
|    `r`     |             读              |
|    `w`     |             写              |
|    `x`     | 执行；目录中表示进入 / 查找 |
|    `-`     |           无权限            |

## `chown`

[`chown`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chown.html)（change ownnership）用于修改某个文件的归属权。

> [`chown` on Debian](https://manpages.debian.org/trixie/coreutils/chown.1.en.html)

## `echo`

### `echo`

[`echo`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html) 用于将 string 打印到标准输出。

> [`echo` on Debian](https://manpages.debian.org/trixie/coreutils/echo.1.en.html)

```sh
echo [string...]
```

```sh
echo "输出文本" # 输出文本
```

### `echo -e`

`-e` 选项用于启用 `echo` 命令的**转义功能**。以下是改变输出文本样式的示例：

```sh
echo -e "\033[1;32m输出文本\033[0m"
```

![image-20261113205258042](assets/image-20261113205258042.png)

## `eval`

[`eval`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_20) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于通过拼接参数构造命令。即把传给它的参数拼接成一条命令，再交给 shell 重新解析、执行一次。相当于多一轮 shell 解析。

> [`eval` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#eval)

```sh
eval [argument...]
```

```sh
arg1="echo"
arg2="hello"
eval $arg1 $arg2 # hello
```

## `exec`

### `exec`

[`exec`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_21) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于：

- [Redirection](shell.md#Redirection) 当前 shell 后续命令的标准输出。
- 执行 utility 以后，关闭当前 shell。

> [`exec` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#exec)

```sh
exec [utility [argument...]] [redirection...]
```

```sh
exec > my-file.txt
# 当前 shell 中，所有后续标准输出被修改到 my-file.txt。

exec echo "hello"
# 执行完 echo "hello" 之后，当前 shell 会关闭。
```

### `exec $SHELL`

`$SHELL` 展开后得到一个可执行文件路径，作为 `utility`，这将关闭当前 shell，同时拉起一个新 shell。

如 `git-push.sh` 示例：

```sh
git add .
git commit -m "Daily preservation"
git push
exec $SHELL
```

如果没有 `exec $SHELL`，脚本结束后会直接关闭当前 shell 窗口。

## `exit`

[`exit`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_22) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于使 shell 退出其当前执行环境。

> [`exit` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#exit)

## `export`

[`export`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_23) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，同时也是一个 [Declaration Utility](<shell.md#Declaration Utility>)，用于设置变量的导出属性。

> [`export` on Debian](https://manpages.debian.org/trixie/libafterimage-dev/export.3x.en.html)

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

## `fc`

[`fc`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/fc.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于处理 shell 命令历史。

> [`fc` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#fc)

```sh
fc [-r] [-e editor] [first [last]]

fc -l [-nr] [first [last]]

fc -s [old=new] [first]
```

```sh
fc -l        # 列出历史
fc 10        # 编辑第 10 条历史命令，保存后自动执行
fc -e - 10   # 直接执行第 10 条（不打开编辑器）
```

## `fg`

[`fg`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/fg.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于把已暂停的后台作业调到前台继续运行。

> [`fg` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#fg)

```sh
fg [job-id]
```

```sh
fg %1
fg   # 不带参数，取默认作业
```

## `find`

[`find`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html) 用于查找文件。

> [`find` on Debian](https://manpages.debian.org/trixie/findutils/find.1.en.html)

### 基础实现

```sh
find <dir> <option> <matching-text> <action>
# e.g.
find . -name jquery* -print # 查找当前目录下所有文件名以jquery开头的文件，并打印路径
```

## `getopts`

[`getopts`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/getopts.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于解析 utility 的 option。

> [`getopts` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#getopts)

```sh
getopts <optstring-name> [param...]
```

```sh
while getopts ab: opt; do
    case "$opt" in
        a) echo "option a" ;;
        b) echo "option b, arg: $OPTARG" ;;
    esac
done
```

## `grep`

[`grep`](shell.md#`grep`) 用于在文件中搜索文本，默认情况下会输出文本所在的行。

> [`grep` on Debian](https://manpages.debian.org/trixie/grep/grep.1.en.html)

```sh
grep "Hello" test.txt

# 忽略大小写
grep -i "hello" test.txt

# 反向搜索
grep -v "hello" test.txt

# 显示行号
grep -n "hello" test.txt

# 结合管道符使用，过滤其他命令的输出。
netstat -an | grep "LISTEN"

# 结合正则表达式，搜索以 "I" 开头的行
grep "^I" test.txt
```

## `hash`

[`hash`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/hash.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于维护当前 shell 的 utility 位置缓存表：记住外部 utility 在 PATH 里找到的路径，避免每次都扫描 PATH。

> [`hash` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#hash)

```sh
hash [utility...]
```

```sh
hash          # 列出已经缓存的外部命令路径
hash ls       # 主动搜索 ls 并加入缓存
hash -r       # 清空全部缓存
```

## `jobs`

[`jobs`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/jobs.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于显示当前 shell 的 job status。

> [`jobs` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#jobs)

```sh
jobs [-l|-p] [job-id...]
```

```sh
jobs
jobs -l   # 附带 PID
```

## `kill`

[`kill`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/kill.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于发送信号给进程 / 作业；默认发送 `TERM`（终止信号）。

> [`kill` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#kill)

```sh
kill [-s signal-name] <pid...>
kill -l [exit-status]
kill [-signal-name] <pid...>
kill [-signal-number] <pid...>
```

```sh
kill 1234
kill -INT 1234
kill %1
```

## `ls`

[`ls`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html) 用于列出目录中的内容。

> [`ls` on Debian](https://manpages.debian.org/trixie/coreutils/ls.1.en.html)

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
```

```sh
ls -a my-dir
# .  ..  my-file.txt
```

### `ls -l`

`ls -l` 用于以详细长格式列出目录或文件的元数据。

> [File Mode Bit](<shell.md#File Mode Bit>)
>
> [Symbolic Mode Expression Symbol](<shell.md#Symbolic Mode Expression Symbol>)

```sh
ls -l [operand...]
```

```sh
ls -l
# total 4
# drwxr-xr-x 2 jerry jerry 4096 Dec 22 00:25 muy-dir
# -rw-r--r-- 1 jerry jerry    0 Dec 22 00:25 my-file.txt
```

| 列号          | 1               | 2        | 3       | 4       | 5           | 6              | 7             |
| :------------ | :-------------- | :------- | :------ | :------ | :---------- | :------------- | :------------ |
| 字段          | 文件类型 + 权限 | 硬链接数 | 所有者  | 所属组  | 大小        | 最后修改时间   | 文件名        |
| `muy-dir`     | `drwxr-xr-x`    | `2`      | `jerry` | `jerry` | `4096` 字节 | `Dec 22 00:25` | `muy-dir`     |
| `my-file.txt` | `-rw-r--r--`    | `1`      | `jerry` | `jerry` | `0` 字节    | `Dec 22 00:25` | `my-file.txt` |

`muy-dir` 详解：

```
d  rwx  r-x  r-x
│  │    │    └── 其他用户权限
│  │    └──────── 组用户权限
│  └───────────── 文件所有者权限
└──────────────── 文件类型
```

| 位置     | 字符 | 含义                                                                                                                                 |
| :------- | :--- | :----------------------------------------------------------------------------------------------------------------------------------- |
| 第 1 位  | `d`  | **文件类型**：目录。`d` 表示目录，`-` 表示普通文件，`l` 表示符号链接，`b` 表示块设备，`c` 表示字符设备，`p` 表示管道，`s` 表示套接字 |
| 第 2 位  | `r`  | 所有者读权限：允许读取目录内容                                                                                                       |
| 第 3 位  | `w`  | 所有者写权限：允许在目录中新建、删除、重命名文件                                                                                     |
| 第 4 位  | `x`  | 所有者执行权限：对目录来说，表示允许进入目录、访问其中的文件                                                                         |
| 第 5 位  | `r`  | 用户组读权限                                                                                                                         |
| 第 6 位  | `-`  | 用户组没有写权限                                                                                                                     |
| 第 7 位  | `x`  | 用户组可进入 / 访问目录                                                                                                              |
| 第 8 位  | `r`  | 其他用户读权限                                                                                                                       |
| 第 9 位  | `-`  | 其他用户没有写权限                                                                                                                   |
| 第 10 位 | `x`  | 其他用户可进入 / 访问目录                                                                                                            |

`my-file.txt` 详解：

```
-  rw-  r--  r--
│  │    │    └── 其他用户权限
│  │    └──────── 组用户权限
│  └───────────── 文件所有者权限
└──────────────── 文件类型
```

| 位置     | 字符 | 含义                                                                                                                                     |
| :------- | :--- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| 第 1 位  | `-`  | **文件类型**：普通文件。`d` 表示目录，`-` 表示普通文件，`l` 表示符号链接，`b` 表示块设备，`c` 表示字符设备，`p` 表示管道，`s` 表示套接字 |
| 第 2 位  | `r`  | 所有者读权限：允许读取文件内容                                                                                                           |
| 第 3 位  | `w`  | 所有者写权限：允许修改文件内容                                                                                                           |
| 第 4 位  | `-`  | 所有者没有执行权限                                                                                                                       |
| 第 5 位  | `r`  | 用户组读权限：允许读取文件内容                                                                                                           |
| 第 6 位  | `-`  | 用户组没有写权限                                                                                                                         |
| 第 7 位  | `-`  | 用户组没有执行权限                                                                                                                       |
| 第 8 位  | `r`  | 其他用户读权限：允许读取文件内容                                                                                                         |
| 第 9 位  | `-`  | 其他用户没有写权限                                                                                                                       |
| 第 10 位 | `-`  | 其他用户没有执行权限                                                                                                                     |

## `man`

[`man`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/man.html)（manual），用于在线查看手册。各平台的具体实现见 [man-db](man-db.md#`man`)。

> [`man` on Debian](https://manpages.debian.org/trixie/man-db/man.1.en.html)

```sh
man [option] name...
```

```sh
man man
```

## `mkdir`

[`mkdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html) 用于创建目录。

> [`mkdir` on Debian](https://manpages.debian.org/trixie/coreutils/mkdir.1.en.html)

### 基础实现

```sh
mkdir <dir...>
# e.g.
mkdir my-dir
```

### `mkdir -p`

`mkdir -p`，创建目录时，如果父目录不存在，就一并创建；目录已存在也不会报错。

```sh
mkdir -p <dir>[/<parent-dir>...]
```

```sh
mkdir -p my-dir/my-dir1/my-dir2
```

## `mv`

[`mv`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mv.html) 用于移动文件或目录。

> [`mv` on Debian](https://manpages.debian.org/trixie/coreutils/mv.1.en.html)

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

## `pwd`

[`pwd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pwd.html) 用于返回当前工作目录的绝对路径。

> [`pwd` on Debian](https://manpages.debian.org/trixie/coreutils/pwd.1.en.html)

### 基础实现

```sh
pwd
# /home/jerry
```

## `read`

[`read`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/read.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于从标准输入读取一行，拆分后赋值给变量。

> [`read` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#read)

```sh
read [-r] [-d delim] <var...>
```

```sh
# 赋值给单个变量
read my_var # 执行此命令，然后手动输入 my_var 的值为 hello
echo "$my_var" # hello

# 将标准输入按 IFS 拆分，赋值给单个变量
read my_var_1 my_var_2 my_var_3  # 执行此命令，然后手动输入 apple orange banana
echo "$my_var_1" # apple
echo "$my_var_2" # orange
echo "$my_var_3" # banana
```

## `readonly`

[`readonly`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_24) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，同时也是一个 [Declaration Utility](shell.md#Declaration Utility)，用于给变量打上只读标记：之后不能再 [Variable Assignment](<shell.md#Variable Assignment>)、也不能 [`unset`](shell.md#`unset`) 删除。

> [`readonly` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#readonly)

```sh
readonly <name>[=word]...

readonly -p
```

```sh
# 声明只读变量
readonly my_var=10

# 也可以分开声明
my_var=10
readonly my_var

my_var=20   # 报错，不能修改
unset my_var # 报错，不能删除
```

## `return`

[`return`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_25) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于结束函数或 [`.`](shell.md#dot) 脚本，用法同[编程语言中的 `return`](code-general.md#跳转结构)。

> [`return` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#return)

## `rm`

[`rm`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html) 用于删除文件或非空目录。

> [`rm` on Debian](https://manpages.debian.org/trixie/coreutils/rm.1.en.html)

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

## `rmdir`

[`rmdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rmdir.html) 用于删除**空目录**。

> [`rmdir` on Debian](https://manpages.debian.org/trixie/coreutils/rmdir.1.en.html)

### 基础实现

```sh
rmdir <dir>
# e.g.
rmdir my-dir
```

## `sed`

[`sed`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html) 命令是一个流编辑器，用于对文本进行流式处理。

> [`sed` on Debian](https://manpages.debian.org/trixie/sed/sed.1.en.html)

### 基础实现

`-i`：在原文件修改；`s`：替换；`g` ：全局替换

```sh
sed -i 's/<source-content>/<new-content>/g' '<file>'
# e.g.
sed -i 's/aaa/bbb/g' './my-file.txt' # 将当前目录下的 my-file.txt 文件中的 aaa 替换成 bbb
```

## `set`

### `set`

[`set`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_26) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于设置当前 shell 的规则和 [Positional Parameter](<shell.md#Positional Parameter>)。

> [`set` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#set)

```sh
set [-abCefhmnuvx] [-o option] [argument...]

set [+abCefhmnuvx] [+o option] [argument...]

set -- [argument...]

set -o

set +o
```

```sh
set # 打印 shell 变量
```

#### 设置 shell 的规则

```sh
set -u
echo "$not_exist"
# 展开未定义的参数时会报错

set +u
# 关闭这个规则
```

#### 设置 shell 的 Positional Parameter

```sh
set -- [positional-parameter...]

set -- orange grape
echo "$1" # orange
echo "$2" # grape

set --    # 清空全部位置参数
echo "$1" # 空
```

## `shift`

[`shift`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_27) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于偏移当前 shell 的 [Positional Parameter](<shell.md#Positional Parameter>)。即把位置参数 `$1, $2, $3 …` 整体往前挪。`shift n` 丢弃前 `n` 个位置参数；不带 `n` 等价 `shift 1`。

> [`shift` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#shift)

```sh
shift [n]
```

```sh
set -- a b c d
echo "$1 $2 $3" # a b c

shift
echo "$1 $2 $3" # b c d

shift 2
echo "$1" # d
```

## `times`

[`times`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_28) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于输出 shell 自身、以及它所创建子进程累计占用的 CPU 时间。

> [`times` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#times)

```sh
times
```

```sh
times
# 0m0.026s 0m0.009s
# 0m0.003s 0m0.002s
```

## `touch`

[`touch`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/touch.html) 用于创建或修改文件。

> [`touch` on Debian](https://manpages.debian.org/trixie/coreutils/touch.1.en.html)

### 基础实现

1. **文件不存在**：新建一个空文件，同时设置时间戳。
2. **文件已存在**：更新它的时间戳（默认同时更新访问时间 `atime`、修改时间 `mtime`；注意一般不能直接改 `ctime`）。

```sh
touch <file...>
# e.g.
touch my-file.txt
```

## `trap`

[`trap`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_29) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于修改捕获信号的动作；当收到信号，执行预设动作。

> [`trap` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#trap)

```sh
trap n [condition...]

trap -p [condition...]

trap [action condition...]
```

```sh
# INT 即按下 Ctrl+C 信号

# 修改 INT 信号的预设动作为 echo "got ctrl+c"
trap 'echo "got ctrl+c"' INT
Ctrl + C # 按 Ctrl+C 时打印 got ctrl+c，而不是直接退出

# 恢复 INT 默认行为
trap - INT
# 忽略 INT
trap '' INT
```

## `type`

[`type`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/type.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于获取一个 utility 的类型。

> [`type` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#type)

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

## `ulimit`

[`ulimit`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ulimit.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于查看或设置当前 shell 进程的资源限制。

> [`ulimit` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#ulimit)

```sh
ulimit [-H|-S] -a

ulimit [-H|-S] [-c|-d|-f|-n|-s|-t|-v] [newlimit]
```

```sh
ulimit -a       # 查看全部限制
ulimit -f 1024  # 设置文件大小上限
```

## `umask`

[`umask`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/umask.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于查看 / 设置当前进程的文件创建掩码，决定新建文件、目录默认要关掉哪些权限。

> [`umask` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#umask)

```sh
umask [-S] [mask]
```

```sh
umask          # 输出掩码
umask -S       # 符号形式输出
umask 022      # 设置掩码
```

## `unalias`

[`unalias`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/unalias.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于删除别名。

> [`unalias` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#unalias)

```sh
unalias <alias-name...>
unalias -a
```

```sh
unalias ll          # 删除 ll 别名
unalias -a          # 删除全部别名
```

## `uname`

[`uname`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/uname.html) 用于列出系统信息。

> [`uname` on Debian](https://manpages.debian.org/trixie/coreutils/uname.1.en.html)

```sh
uname [option...]
```

```sh
uname          # 内核名
uname -s       # 内核名
uname -a       # 全部信息
uname -r       # 内核版本
uname -m       # 机器硬件名
```

## `unset`

[`unset`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_30) 是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于取消 [Variable Assignment](<shell.md#Variable Assignment>) 和 [Function Definition](<shell.md#Function Definition Command>)。

> [`unset` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#unset)

```sh
unset [-fv] <name...>
```

```sh
# 变量
var=hello
unset var
echo "$var" # 空

# 函数
foo() { echo hi; }
unset foo
foo # 找不到命令
```

## `vi`

[`vi`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/vi.html) 用于启动 vi 文本编辑器。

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

## `wait`

[`wait`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/wait.html) 是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)，用于等待进程完成。

> [`wait` on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#wait)

```sh
wait [pid...]
```

```sh
sleep 5 & # [1] 3292，休眠5秒，放到后台执行
wait "$!" # [1]+  Done  sleep 5，等待上一个后台进程完成
echo $?   # 0，打印最后一条命令的退出状态
```

## `who`

[`who`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/who.html) 用于列出当前登录到系统的用户信息。

> [`who` on Debian](https://manpages.debian.org/trixie/coreutils/who.1.en.html)

```sh
who [option...] [file | arg1 arg2]
```

```sh
who      # 列出系统上所有登录会话
who am i # 只看自己当前终端登录会话，等价 who -m
who -a   # 等价于 who -b -d --login -p -r -t -T -u
```

# Job Control

[**Job Control**](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

**主要讲什么：**

Shell 如何管理和控制正在运行的作业（Job）。

主要涉及：

- Jobs（作业）
- Job Control（作业控制）
- Foreground Jobs（前台作业）
- Background Jobs（后台作业）
- Job Identifiers（作业标识符）
- Job Suspension（作业挂起）
- Job Resumption（作业恢复）

例如：

```sh
# 后台执行
sleep 100 &

# 查看作业
jobs

# 将作业恢复到前台
fg
```

**建议记录：**

- Job 与 Process 的区别。
- 前台作业与后台作业。
- 作业标识符。
- `jobs`、`fg`、`bg` 的作用。
- 作业挂起和恢复。
- 作业控制与终端之间的关系。

# Signals and Error Handling

[**Signals and Error Handling**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_12)

**主要讲什么：**

Shell 如何处理操作系统发送的信号，以及如何处理执行过程中发生的错误。

主要涉及：

- Signals（信号）
- Signal Handling（信号处理）
- Trap Actions（信号捕获动作）
- Shell 在不同执行环境中的错误处理。

例如：

```sh
trap 'echo "Interrupted"' INT

while :
do
    sleep 1
done
```

这里通过 `trap` 设置对 `INT` 信号的处理动作。

**建议记录：**

- 信号的基本概念。
- 常见信号及其作用。
- `trap` 命令。
- 信号默认处理行为。
- Shell 收到信号后的处理规则。
- 不同类型 Shell 错误的处理方式。

# Shell Execution Environment

[**Shell Execution Environment**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_13)

**主要讲什么：**

定义 Shell 执行命令时所处的环境，以及不同执行环境之间的关系。

主要涉及：

- Shell Environment（Shell 环境）
- Subshell Environment（子 Shell 环境）
- Working Directory（工作目录）
- Environment Variables（环境变量）
- Shell Options（Shell 选项）
- Shell Functions（Shell 函数）
- File Descriptors（文件描述符）
- Traps（信号捕获设置）

例如：

```sh
name="Jerry"

(
    name="Tom"
    echo "$name"
)

echo "$name"
```

输出：

```text
Tom
Jerry
```

括号中的命令在子 Shell 环境中执行，对变量的修改不会影响外部 Shell。

**建议记录：**

- Shell 执行环境的组成。
- 当前 Shell 与 Subshell 的区别。
- 子 Shell 的创建条件。
- 环境变量的继承。
- 工作目录的继承。
- Shell 变量和函数的继承规则。

# FAQ

## 文本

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

## 路径中的特殊字符

如果路径中包含特殊字符（如空格），需要特殊处理来避免错误，例如进入 `VMware Tools` 目录：

- 使用转义字符 `\` 进行转义

  ```sh
  # 使用反斜杠 \ 转义
  cd /media/jerry/VMware\ Tools
  ```

- 使用边界标记

  ```sh
  # 使用引号标记
  cd '/media/jerry/VMware Tools'
  ```

## 在 shell 中获取帮助

- [`tldr`](tldr-pages.md)：第三方
- [`help`](bash.md#`help`)：Bash 环境
- [`man`](shell.md#``man`)：POSIX
- [`type`](shell.md#`type`)：POSIX

## Shell Utility 优先级

Utility 查找顺序大致：special built‑in → shell function → regular built‑in → PATH 外部 utility

# 待学习

- [Shell Grammar](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_10)
- [Job Control](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)
- [Signals and Error Handling](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_12)
- [Shell Execution Environment](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_13)

# 相关条目

- [Bash](bash.md)
- [Zsh](zsh.md)
