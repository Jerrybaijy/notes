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

> [POSIX Docs](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)

它是一系列 Unix-like 操作系统的 Shell 规范，最常见和最有影响力的是 Bourne Shell (sh) 及其衍生品，如 [bash](bash.md)、[Zsh](zsh.md)、dash 等。

## POSIX

[**POSIX**](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)（Portable Operating System Interface，可移植操作系统接口），是 [IEEE](https://zh.wikipedia.org/wiki/IEEE) 为要在各种[类 UNIX](https://zh.wikipedia.org/wiki/类Unix系统) 操作系统上运行软件，而定义的一系列标准的总称，是一系列 Unix-like 操作系统 Shell 的规范。

POSIX 的文档分为四大部分：

> [!NOTE]
>
> 每部分的任意章节顶部，点击 `Home` 都会进入到该部分的完整索引目录。

1. [Base Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xbd.html)：基础定义
2. [System Interfaces](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xsh.html)：系统接口
3. [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html)：Shell 和 Standard Utilities
4. [Rationale](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xrat.html)：设计理由

POSIX 文档不同于一般用户文档，同一件事的定义和使用方法一般在不同的部分中，比如：

- 定义：在 [Base Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xbd.html) 中
- 使用方法：在 [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中

## Shell 解释器

### Interactive Shell

**Interactive Shell**（交互 Shell），就是会和你交互、等待你手动输入命令的 shell。Shell 脚本为非交互 shell。

### Login Shell

**Login shell** 是用户登录系统时默认使用的 shell 解释器。

#### 修改 Login Shell

- 查看 login shell

  ```sh
  echo $SHELL
  ```

- 如果想将 shell 解释器临时修改为 bash：

  ```sh
  bash
  ```

- 如果想将 login shell 永久修改为 bash：

  ```sh
  chsh -s /bin/bash
  ```

- 重启终端

- 再次检查 login shell，如果显示的是 `/bin/bash`，说明 login shell 为 bash。

### 查看系统中的 Shell 解释器

- **查看 login shell**：如果显示的是 `/bin/sh`，说明 login shell 为 sh

  ```sh
  echo $SHELL
  ```

- 查看系统允许作为 `login shell` 的 shell 解释器，这个文件就是“合法登录 shell 白名单”，`chsh` 只允许切到该文件里的路径。以 Ubuntu 为例：

  ```sh
  cat /etc/shells
  ```

  ```
  # /etc/shells: valid login shells
  /bin/sh
  /usr/bin/sh
  /bin/bash
  /usr/bin/bash
  /bin/rbash
  /usr/bin/rbash
  /usr/bin/dash
  /usr/bin/tmux
  ```

- 查看系统中是否装了以下 shell 解释器，以 Ubuntu 为例：

  ```sh
  for s in bash zsh fish dash ksh tcsh csh ash; do
    command -v $s && $s --version 2>&1 | head -1
  done
  ```

  ```
  /usr/bin/bash
  GNU bash, version 5.2.21(1)-release (x86_64-pc-linux-gnu)
  /usr/bin/dash
  dash: 0: Illegal option --
  ```

  > [!CAUTION]
  >
  > 虽然有些系统中的输出会有 `/bin/sh`，但这未必是真的 sh 解释器，也许它会软连接至 `/bin/bash`。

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

## Character

[**Character**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58)（字符），一个或多个字节组成的序列，表示某个 [Character Set](<shell.md#Character Set>) 的成员。

## Character Set

[**Character Set**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_61)（字符集），用于表示、组织或控制 Character 的有限集合。

## Character String

[**Character String**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_63)（字符串），一个连续字符序列，以（包含）第一个空字节结束。

# Shell Command

> [Shell Command](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09)
>
> [Shell Grammar](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_10)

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
fname() compound-command [io-redirect ...]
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

## 命令提示符

**命令提示符**（Prompt），广义上指交互 shell 的整行提示符文本，如 `user@host:~$`。

**启动脚本文件**：简单理解为命令提示符的配置文件。

### 修改命令提示符

可以通过修改交互 shell 的**启动脚本文件**来修改命令提示符的组成和样式。每个交互 shell 的启动脚本文件和语言都不一样，以 macOS 中的 Bash 为例：

1. 创建或编辑 Bash 的启动脚本文件 `~/.bashrc`

   ```sh
   nano ~/.bashrc
   ```

2. 在文件末尾添加以下内容并保存

   ```sh
   # ============================================================
   #  Git 分支显示
   # ============================================================

   # 加载 git-prompt.sh，提供 __git_ps1
   for _f in \
       /usr/share/git-core/contrib/completion/git-prompt.sh \
       /usr/local/share/git-core/contrib/completion/git-prompt.sh \
       /etc/bash_completion.d/git-prompt \
       "$HOME/.git-prompt.sh"
   do
       [ -r "$_f" ] && . "$_f" && break
   done
   unset _f

   # 可选：显示工作区状态标记（* 未提交、+ 已暂存）
   # GIT_PS1_SHOWDIRTYSTATE=1

   # 分支段：青色；不在 Git 仓库时输出空串
   # 注意：这里必须用 $'\001' / $'\002' 而非 \[ \]，
   # 因为命令替换的输出不经过 PS1 的解码阶段，\[ \] 会被原样打印。
   __git_branch_ps1() {
       local branch
       branch=$(__git_ps1 "%s")
       [ -n "$branch" ] && printf ' %s(%s)%s' \
           $'\001\e[36m\002' "$branch" $'\001\e[0m\002'
   }

   # 兜底：系统没有 __git_ps1 时自行读取分支名
   if ! declare -F __git_ps1 >/dev/null 2>&1; then
       __git_branch_ps1() {
           local ref
           ref=$(git symbolic-ref --short HEAD 2>/dev/null) \
               || ref=$(git rev-parse --short HEAD 2>/dev/null) \
               || return
           printf ' %s(%s)%s' \
               $'\001\e[36m\002' "$ref" $'\001\e[0m\002'
       }
   fi

   # ============================================================
   #  命令行提示符
   #  用户名@主机 绿色 / 路径 橙黄(214) / 分支 青色 / $ 或 # 换行到行首
   # ============================================================
   PS1='\[\e[32m\]\u@\h\[\e[0m\] \[\e[38;5;214m\]\w\[\e[0m\]$(__git_branch_ps1)\n\$ '
   ```

3. 重置生效

   ```sh
   source ~/.bashrc
   ```

4. 如果是 macOS，还需再配置 `~/.bash_profile`。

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

- [word](shell.md#Word)
- [operator](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_243)

## Token Recognition

[**Token Recognition**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_03)（Token 识别），把原始字符流切分成 shell 可处理的 [token](shell.md#Token)。

Shell 按行读取输入。输入行的长度不受限制。这些行使用两种主要模式进行解析：Token Recognition 以及 here-document 的处理。

# Word

## Word

[**Word**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_420)，属于一种 [token](shell.md#Token)，在某些情况下，一个 word 也是 word token 的一部分。

## Reserved Word

[**Reserved Word**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_04)（保留字）

### Reserved Words

|    Reserved Word    |     名称      | POSIX 状态 |                        作用                        |
| :-----------------: | :-----------: | :--------: | :------------------------------------------------: |
| [`!`](shell.md#`!`) |    逻辑非     |  强制识别  |               否定其后命令的退出状态               |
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

### `!`

`!` 是一个 [reserved word](<shell.md#Reserved Word>)，用于反转它后面的 [pipeline](shell.md#Pipeline) 的退出状态：

- 原命令成功，退出状态为 `0`；`!` 后变为非零。
- 原命令失败，退出状态为非零；`!` 后变为 `0`。

#### 基础实现

`my-file.txt`：

```
my-text aaa my-text bbb

ccc

ddd
```

默认的退出状态：

```bash
cat my-file.txt | grep my-text
# my-text aaa my-text bbb

echo "$?"
# 0
```

使用 `!` 保留字反转后的退出状态：

```bash
! cat my-file.txt | grep my-text
# my-text aaa my-text bbb

echo "$?"
# 1
```

## Word Expansion

### Word Expansion

[**Word Expansion**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06)

- [Tilde Expansion](<shell.md#Tilde Expansion>)
- [Parameter Expansion](<shell.md#Parameter Expansion>)
- [Command Substitution](<shell.md#Command Substitution>)
- [Arithmetic Expansion](<shell.md#Arithmetic Expansion>)
- [Field Splitting](<shell.md#Field Splitting>)
- [Pathname Expansion](<shell.md#Pathname Expansion>)
- [Quote Removal](<shell.md#Quote Removal>)

### Tilde Expansion

[Tilde Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_01)（波浪号展开），

### Parameter Expansion

[Parameter Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_02)（参数展开），

### Command Substitution

[Command Substitution](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_03)（命令替换），

### Arithmetic Expansion

[Arithmetic Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_04)（算数展开），

### Field Splitting

[Field Splitting](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_05)（字段分割），

### Pathname Expansion

[Pathname Expansion](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_06)（路径名展开），

### Quote Removal

[Quote Removal](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_07)（引号移除），

# Operator

## Operator

[**Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_243)（操作符），属于一种 [token](shell.md#Token)，有两种类型：

- [Control Operator](<shell.md#Control Operator>)
- [Redirection Operator](<shell.md#Redirection Operator>)

## Control Operator

[**Control Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_85)（控制操作符），属于一种 [operator](shell.md#Operator)，是执行 control function 的 [token](shell.md#Token)。

Shell 内部使用的 end-of-input indicator 也被视为 control operator。

| Control Operator | 名称 | 作用 |
| :---: | :---: | :--- |
| `|` | 管道符 | 将左侧命令的标准输出连接到右侧命令的标准输入 |
| `&` | 异步列表操作符 | 异步执行前面的命令；不等待其完成，立即继续执行后续命令 |
| `&&` | AND-IF | 仅当前面的命令成功时，才执行后面的命令 |
| `||` | OR-IF | 仅当前面的命令失败时，才执行后面的命令 |
| `(` | 左括号 | 开始子 shell 命令组；通常需要与 `)` 配对 |
| `)` | 右括号 | 结束子 shell 命令组 |
| `;` | 顺序分隔符 | 分隔命令；前一条命令执行后，再执行下一条 |
| `;;` | 双分号 | 结束 `case` 中的一个模式分支 |
| `;&` | 落空操作符 | 结束当前 `case` 分支，并继续执行下一个分支的命令列表 |
| `<newline>` | 换行符 | 命令分隔符，也可用于结束命令或构成命令列表 |

## Redirection Operator

[**Redirection Operator**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_304)（重定向操作符），属于一种 [operator](shell.md#Operator)，是执行 redirection function 的 [token](shell.md#Token)。

| Redirection Operator | 名称 | 作用 |
| :---: | :---: | :--- |
| `<` | 输入重定向 | 将文件作为命令的标准输入 |
| `>` | 输出重定向 | 将命令的标准输出写入文件；文件不存在时创建，已存在时截断 |
| `>|` | 强制输出重定向 | 与 `>` 类似，但即使文件已存在且设置了 `noclobber`，也允许覆盖 |
| `<<` | Here-Document | 从后续输入行读取内容作为标准输入，直到遇到指定的分隔符 |
| `>>` | 追加输出重定向 | 将命令的标准输出追加到文件末尾；文件不存在时创建 |
| `<&` | 输入复制 | 将指定文件描述符复制为标准输入；例如 `<&0` |
| `>&` | 输出复制 | 将指定文件描述符复制为标准输出；例如 `>&2` |
| `<<-` | 带制表符去除的 Here-Document | 与 `<<` 类似，但会去除 here-document 内容和分隔符前导的制表符 |
| `<>` | 读写重定向 | 打开文件用于标准输入和标准输出；通常用于可读写文件 |

# Field

[**Field**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_137) 是 [word expansion](<shell.md#Word Expansion>) 之后的一种[**文本单元**](shell.md#文本单元)。在命令处理过程中，生成的 field 被用作 [utility](shell.md#Utility) 名称及其 argument。

# Parameter

> [Parameters and Variables](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05)

## Parameter

[Parameter](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05)（形参），是存储值的实体，可以用名称、数字或 [special parameter](<shell.md#Special Parameter>) 中列出的特殊字符表示。Parameter 有三种类型：

- [Positional Parameter](<shell.md#Positional Parameter>)
- [Special Parameter](<shell.md#Special Parameter>)
- [Variable](shell.md#Variable)

## Positional Parameter

[**Positional Parameter**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_01)（位置参数），是由正整数的十进制表示表示的 [Parameter](shell.md#Parameter)。

在 `my-sh.sh` 中规定位置参数：`$<n>`，其中 `<n>` 代表第几个形参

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

| Special Parameter |        名称        |                                                                                作用                                                                                 |
| :---------------: | :----------------: | :-----------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|       `$0`        |  `.sh`&#32;文件名  |                                                                          `.sh`&#32;文件名                                                                           |
|       `$#`        |    位置参数数量    |                                          展开到&#32;[positional parameter](shell.md#Positional%20Parameter)&#32;的实际数量                                          |
|       `$*`        | 位置参数合并字符串 |                     以一个单字符串显示所有向脚本传递的参数。 如&#32;`$*`&#32;用单引号括起来的情况、以&#32;`$1 $2 … $n`&#32;的形式输出所有参数。                     |
|       `$$`        | 当前 Shell 进程 ID |                                                                      脚本运行的当前进程 ID 号                                                                       |
|       `$!`        |  最近后台进程 ID   |                                                                   后台运行的最后一个进程的 ID 号                                                                    |
|       `$@`        |    位置参数数组    | 与&#32;`$*`&#32;相同，但是使用时加引号，并在引号中返回每个参数。 如&#32;`$@`&#32;用单引号括起来的情况、以&#32;`$1`&#32;`$2`&#32;…&#32;`$n`&#32;的形式输出所有参数。 |
|       `$-`        |   Shell 选项标志   |                                            显示 shell 使用的当前选项，与&#32;[`set`](shell.md#%60set%60)&#32;功能相同。                                             |
|       `$?`        |      退出状态      |                                                            显示最后命令的[退出状态](shell.md#%60!%60)。                                                             |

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

[**Variable**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_05_03)（变量），是一个 [Parameter](shell.md#Parameter)。

### 赋值

> [4.23 Variable Assignment](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap04.html)
>
> [Variable Assignments](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_01_02)

等号之间不能有空格

```sh
NAME="World"
AGE=30
```

### 引用变量

通过[参数展开](<shell.md#Parameter Expansion>)引用变量

```sh
NAME="World"
echo "Hello, $NAME"
```

使用 `{}` 可规定变量的边界

```sh
NAME="World"

echo "Hello, $NAME!" # 此种写法也可以运行，容易产生歧义，但不易维护。
echo "Hello, ${NAME}!" # 使用花括号使变量名更清晰
```

### 环境变量

> [`export`](shell.md#`export`)

# Quoting

[**Quoting**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02)（引用），用于消除某些 [Character](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58) 或 [Word](shell.md#Word) 对 Shell 的特殊含义。Quoting 可以：

- 保留后续段落中[特殊字符](shell.md#特殊字符)的字面含义
- 阻止 [reserved word](<shell.md#Reserved Word>) 被识别为 Reserved Word
- 在 here-document 处理过程中阻止[参数展开](<shell.md#Parameter Expansion>)和[命令替换](<shell.md#Command Substitution>)

## 特殊字符

> [Qupting](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02)

```
|  &  ;  <  >  (  )  $  `  \  "  '  <space>  <tab>  <newline>

*  ?  [  ]  ^  -  !  #  ~  =  %  {  ,  }
```

## Escape Character

[Escape Character](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02_01)（转义字符），未被引用的 `\` 应保留其后 [Character](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58) 的字面值，但换行符除外。

使用转义字符 `\` 对**不以单引号引用**的[字符串](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_63)中的 [Character](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_58) 进行转义。

```sh
# 转义双引号字符串中的双引号
echo "Hello, \"World\"!" # Hello, "World"!

# 转义无边界标记字符串中的双引号
echo Hello, \"World\"! # Hello, "World"!

# 不能转义单引号字符串中的双引号
echo 'Hello, \"World\"!' # Hello, \"World\"!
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

# Utilities

> [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)
>
> [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)
>
> [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)

## Utility Definitions

### Utility

[**Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)（实用程序），是可以从 shell 中按名称调用的实用程序。

> [!CAUTION]
>
> [官方定义](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_410)中有提到 Utility 不包括 [Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html) 中的 [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)。

> [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)：含 [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06) 及其它 Standard Utility，不含 [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html) 和 [Declaration Utility](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_100)

### Built-In Utility

[**Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)（内建实用程序），是在 shell 内实现的 [Utility](shell.md#Utility)，包含两种类型：

- [Special Built-In Utility](<shell.md#Special Built-In Utility>)
- [Regular Built-In Utility](<shell.md#Regular Built-In Utility>)

### Special Built-In Utility

[**Special Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)（特殊内建实用程序），是具有特殊性质的 [Utility](shell.md#Utility)，属于 [Built-In Utility](<shell.md#Built-In Utility>)。

> [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15) | [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

它与 [Regular Built-In Utility](<shell.md#Regular Built-In Utility>) 在两个方面有所[不同](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)：

1. Special Built-In Utility 发生错误时，可能导致执行该 utility 的 shell 中止；而 Regular Built-In Utility 发生错误时，不允许导致执行该 utility 的 shell 中止。
2. 在调用 Special Built-In Utility 之前出现的变量赋值会保留在当前 shell 环境中；而 Regular Built-In Utility 或其他 utility 则不会如此。

### Regular Built-In Utility

[**Regular Built-In Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)（常规内建实用程序），可以通过大多数 [Standard Utility](<shell.md#Standard Utility>) 在命令语言解释器中实现，但不包括：

1. [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中描述的 [Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_15)
2. [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tagtcjh_13) 中的 intrinsic utilities，不含 [kill](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/kill.html)。

Regular Built-In Utility 属于 [Built-In Utility](<shell.md#Built-In Utility>)，但[不一定必须内建在 shell 中](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_54)。

> [Regular Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)：POSIX.1-2024 没有具体清单，且表述和 [POSIX.1-2017](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap01.html#tag_17_06) 差很多。

### Standard Utility

[**Standard Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_356)（标准实用程序），是 [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html) 中描述的 [Utility](shell.md#Utility)。

### Intrinsic Utility

[**Intrinsic Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_178)（内禀实用程序），是一种在命令查找过程中不需要进行 `PATH` 搜索的 [Utility](shell.md#Utility)，通常以 [Regular Built-In Utility](<shell.md#Regular Built-In Utility>) 的形式实现。

> [Intrinsic Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap01.html#tag_18_06)

### Declaration Utility

[**Declaration Utility**](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_100)（声明实用程序），是一种用于声明的 [Utility](shell.md#Utility)，它可以接收会产生变量赋值的参数，并且这些赋值会保留在当前 shell 环境中。

以下 Standard Utility 属于 Declaration Utility：：[`export`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/export.html)、[`readonly`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/readonly.html)，以及在特定条件下的 [`command`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/command.html)。

## Utility Argument Syntax

[Utility Argument Syntax](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap12.html#tag_12) 是 [Standard Utility](<shell.md#Standard Utility>) 的参数语法。

### 基础实现

```sh
utility_name [-a] [-b] [-c option_argument]
 [-d|-e] [-f[option_argument]] [operand...]
```

- `utility_name`：utility 名称
- `option`：选项
- `option_argument`：选项的实参
- [`operand`](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap03.html#tag_03_243)：操作数
- `[]`：可选
- `|`：互斥
- `...`：允许出现一个或多个

### 组合 `option`

可以将所有不带 `option_argument` 的独立 `option` 组合在一起

```sh
utility_name [-abcDxyz]
# e.g.
ls -al
```

### `option` 的位置

虽然一部分 Shell 对选项的位置兼容宽松，但 POSIX 标准是选项应当放在操作数前面：

```sh
# POSIX 标准，选项放在操作数前面
ls -a my-dir

# 部分 Shell 兼容，选项放在操作数后面
ls my-dir -a
```

### 不同命令的 `option`

POSIX 规定：每个 utility 各自文档说明自己支持哪些选项、含义是什么，不同命令的同名选项含义可能不同，比如 `-y`：

- `--yes`
- `--year`

## Utility Lists

此处列出常用的 utilities

### Directory and File

<!-- prettier-ignore -->
|                   命令                   |                  操作                   |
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
|    [`sed`](<shell.md#`sed`>)    |                流编辑器                 |
|   [`find`](<shell.md#`find`>)   |                查找文件                 |
|   [`cat`](<shell.md#`cat`>)   |           连接并打印文件内容            |
|    [`vi`](<shell.md#`vi`>)    |                vi 编辑器                |

### Text

<!-- prettier-ignore -->
|                   命令                   |                  操作                   |
| :--------------------------------------: | :-------------------------------------: |
|   [`grep`](<shell.md#`grep`>)   |                文本搜索                 |
|   [`sed`](<shell.md#`sed`>)   |                流编辑器                 |

### Others

<!-- prettier-ignore -->
|                   命令                   |                  操作                   |
| :--------------------------------------: | :-------------------------------------: |
|   [`type`](<shell.md#`type`>)   |              获取命令类型               |
|   [`echo`](<shell.md#`echo`>)   |                  输出                   |
| [`export`](<shell.md#`export`>) |          将变量导出为环境变量           |

## `cat`

[`cat`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cat.html) 命令用于链接并打印文件内容。

### 基础实现

```sh
cat <file>
# e.g.
cat my-file.txt # 在终端打印 my-file.txt 的内容
```

## `cd`

[`cd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cd.html) 命令用于切换工作目录。

### 基础实现

```sh
cd <dir>
# e.g.
cd my-dir
```

### `cd` 技巧

不指定 `<dir>` 时将进入 user 目录，等同于 `cd ~`。

## `cp`

[`cp`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cp.html) 命令用于复制文件或目录。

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

## `echo`

[`echo`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html) 命令用于为标准输出写入参数。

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

## `export`

[`export`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_23) 命令用于设置变量的导出属性，属于 [Special Built-In Utility](<shell.md#Special Built-In Utility>) 和 [Declaration Utility](<shell.md#Declaration Utility>)。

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

## `find`

[`find`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html) 命令用于查找文件。

### 基础实现

```sh
find <dir> <option> <matching-text> <action>
# e.g.
find . -name jquery* -print # 查找当前目录下所有文件名以jquery开头的文件，并打印路径
```

## `grep`

[`grep`](shell.md#`grep`) 命令用于在文件中搜索文本，默认情况下会输出文本所在的行。

## `ls`

[`ls`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html) 命令用于列出目录中的内容。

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

## `mkdir`

[`mkdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html) 命令用于创建目录。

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

## `mv`

[`mv`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mv.html) 命令用于移动文件或目录。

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

[`pwd`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pwd.html) 命令用于返回当前工作目录的绝对路径。

### 基础实现

```sh
pwd
# /home/jerry
```

## `rm`

[`rm`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html) 命令用于删除文件或非空目录。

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

[`rmdir`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rmdir.html) 命令用于删除**空目录**。

### 基础实现

```sh
rmdir <dir>
# e.g.
rmdir my-dir
```

## `sed`

[`sed`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html) 命令是一个流编辑器，用于对文本进行流式处理。

### 基础实现

`-i`：在原文件修改；`s`：替换；`g` ：全局替换

```sh
sed -i 's/<source-content>/<new-content>/g' '<file>'
# e.g.
sed -i 's/aaa/bbb/g' './my-file.txt' # 将当前目录下的 my-file.txt 文件中的 aaa 替换成 bbb
```

## `touch`

[`touch`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/touch.html) 命令用于创建或修改文件。

### 基础实现

1. **文件不存在**：新建一个空文件，同时设置时间戳。
2. **文件已存在**：更新它的时间戳（默认同时更新访问时间 `atime`、修改时间 `mtime`；注意一般不能直接改 `ctime`）。

```sh
touch <file>
# e.g.
touch my-file.txt
```

## `type`

[`type`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/type.html) 命令用于获取一个命令的类型。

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

## `vi`

[`vi`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/vi.html) 命令用于启动 vi 文本编辑器。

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

# Shell 花括号扩展

**花括号扩展**是 Shell 语言（特指 Bash、Zsh 等）提供的一种**字符串生成机制**，它主要用于方便地创建文件列表、路径或一系列命令参数。它在 Shell **解析命令行时**发生在变量替换和命令执行**之前**。

**注意**：花括号内的元素间不能有空格，否则 Shell 会视为普通字符（例：`{a, b}` 会被解析为 `{a,` 和 `b}` 两个错误字符串）。

## 基本语法

```sh
# 花括号扩展
前缀{项1,项2,项3...}后缀

# 扩展之后
前缀项1后缀 前缀项2后缀 前缀项3后缀 ...
```

## 创建多个同级目录/文件

```sh
# 目录：等价于 mkdir -p a b c（生成3个同级目录）
mkdir -p {a,b,c}

# 文件：等价于 touch file1.txt file2.txt file3.txt（生成3个文件）
touch file{1,2,3}.txt
```

## 共享前缀/后缀

```sh
# 目录：等价于 mkdir -p a/b a/c a/d（a下创建b、c、d子目录）
mkdir -p a/{b,c,d}

# 文件：等价于 touch src/index.js src/app.js src/utils.js（src目录下生成3个JS文件）
touch src/{index,app,utils}.js
```

## 嵌套扩展

```sh
# 目录：生成 a/b/x、a/b/y、a/c（嵌套+平级结合）
mkdir -p a/{b/{x,y},c}

# 最终结构：
a/
├── b/
│   ├── x/
│   └── y/
└── c/

# 扩展为: a1 a2 b1 b2
echo {a,b}{1,2}
```

## 范围扩展

```sh
# 数字范围：生成 dir1~dir5（5个目录）
mkdir -p dir{1..5}

# 字母范围：生成 file_a~file_e（5个文件）
touch file_{a..e}.txt

# 逆序范围：生成10~6（倒序目录）
mkdir -p num{10..6}

# 步长扩展（Bash 4.0+支持）：生成2、4、6（步长为2）
mkdir -p step{2..6..2}
```

## 综合示例

```sh
# 前端（React）+ 后端（Flask）+ 数据库（MySQL）目录一次性创建
mkdir -p \
frontend/{public/{static/{css,js,images},favicon.ico},src/{components,hooks,pages,utils}} \
backend/{app/{api,models,config,logs},src,requirements.txt} \
db/{sql,migrations,backup}
```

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

### 文本单元

**文本单元**是自己造的概念，是在 shell 命令处理过程中，不同阶段的单元。

```
输入字符
  ↓ Token Recognition
Tokens = Words + Operators
  ↓ Word Expansions
Fields：被用作 utility 名称及其 argument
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

# 待学习

- [Shell Grammar](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_10)

# 相关条目
