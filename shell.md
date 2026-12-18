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

[**Shell**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html) 是一个命令解释器和脚本语言，本质上是一个命令行程序，负责读取用户输入的命令（或脚本文件），解析后交给操作系统内核执行，再把结果返回给用户。它是用户与系统内核之间的“翻译层”。

> [POSIX Docs](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)
>
> [Shell Command Language](shell-command-language.md)
>
> [Shell Commands](shell-commands.md)

它是一系列 Unix-like 操作系统 Shell 的规范，最常见和最有影响力的是 **Bourne Shell (sh)** 及其衍生品，如 [bash](bash.md)、[Zsh](zsh.md)、dash 等。

常用 shell 解释器：

- sh
- [Bash](bash.md)
- [Zsh](zsh.md)
- ...

在命令行里敲一个名字，它可能是以下三类之一：

| 类型                    | 本质                       | 例子                                 | 特点                                                         |
| ----------------------- | -------------------------- | ------------------------------------ | ------------------------------------------------------------ |
| **Shell 内建命令**      | 代码就在 shell 程序内部    | `cd`、`echo`、`pwd`、`alias`、`exit` | 不产生新进程，速度最快，`cd` 必须是内建（否则改不了父进程工作目录） |
| **外部命令 / 独立程序** | 磁盘上一个独立的可执行文件 | `ls`、`grep`、`sed`、`awk`、`cat`    | 有独立路径（如 `/bin/ls`），通过 fork+exec 运行              |
| **Shell 关键字/函数**   | 语法或用户定义             | `if`、`for`、自定义函数              | 属于 shell 语法层面                                          |

# POSIX

[**POSIX**](https://pubs.opengroup.org/onlinepubs/9799919799/nframe.html)（Portable Operating System Interface，可移植操作系统接口），是 [IEEE](https://zh.wikipedia.org/wiki/IEEE) 为要在各种[类 UNIX](https://zh.wikipedia.org/wiki/类Unix系统) 操作系统上运行软件，而定义的一系列标准的总称，是一系列 Unix-like 操作系统 Shell 的规范。

POSIX 的文档分为四大部分：

> [!NOTE]
>
> 每部分的任意章节顶部，点击 `Home` 都会进入到该部分的完整索引目录。

1. [Base Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xbd.html)：基础定义
2. [System Interfaces](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xsh.html)：系统接口
3. [Shell & Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xcu.html)：Shell 和 Standard Utilities
4. [Rationale](https://pubs.opengroup.org/onlinepubs/9799919799/idx/xrat.html)：设计理由

## 待学习

- [Shell Commands](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09)
- [Shell Grammar](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_10)

# Shell 解释器

## Interactive Shell

**Interactive Shell**（交互 Shell），就是会和你交互、等待你手动输入命令的 shell。Shell 脚本为非交互 shell。

## Login Shell

**Login shell** 是用户登录系统时默认使用的 shell 解释器。

### 修改 Login Shell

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

- 再次检查 login shell，如果显示的是 `/bin/bash`，说明  login shell  为 bash。

## 查看系统中的 Shell 解释器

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

# 命令提示符

**命令提示符**（Prompt），广义上指交互 shell 的整行提示符文本，如 `user@host:~$`。

**启动脚本文件**：简单理解为命令提示符的配置文件。

## 修改命令提示符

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

# Shell 脚本

**Shell 脚本**是一个包含了一系列 **Shell 命令**的文本文件。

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

## 传递参数

在执行 Shell 脚本时，可向脚本传递参数。脚本内获取参数的格式为 `$n`，**n** 代表第几个参数，`$0` 代表脚本文件名。

> [Shell 传递参数](https://www.runoob.com/linux/linux-shell-passing-arguments.html)

```sh
#!/bin/bash

echo "Shell 传递参数实例！";
echo "执行的文件名：$0";
echo "第一个参数为：$1";
echo "第二个参数为：$2";
echo "第三个参数为：$3";
```

```sh
$ ./my-sh.sh 1 2 3
Shell 传递参数实例！
执行的文件名：./test.sh
第一个参数为：1
第二个参数为：2
第三个参数为：3
```

### 特殊参数

| 参数处理 |                                                                说明                                                                |
| :------: | :--------------------------------------------------------------------------------------------------------------------------------: |
|    $#    |                                                        传递到脚本的参数个数                                                        |
|   $\*    |           以一个单字符串显示所有向脚本传递的参数。<br />如 `$*` 用「"」括起来的情况、以"$1 $2 … $n"的形式输出所有参数。            |
|    $$    |                                                      脚本运行的当前进程 ID 号                                                      |
|    $!    |                                                   后台运行的最后一个进程的 ID 号                                                   |
|    $@    | 与 `$*` 相同，但是使用时加引号，并在引号中返回每个参数。<br />如 `$@` 用「"」括起来的情况、以"$1" "$2" … "$n" 的形式输出所有参数。 |
|    $-    |                  显示Shell使用的当前选项，与[set命令](https://www.runoob.com/linux/linux-comm-set.html)功能相同。                  |
|    $?    |                                   显示最后命令的退出状态。0表示没有错误，其他任何值表明有错误。                                    |

## 脚本其它

创建并进入目录

```sh
DIR=/d/projects/todo-fullstack/terraform/argocd && mkdir -p $DIR && cd $DIR
```

# Shell 模式

## POSIX 模式

**POSIX 模式**是 shell 的一组兼容开关，用于让 shell 的行为尽量符合 POSIX 标准。

### 主要影响

- 调整内建命令、变量、展开、错误处理等行为，使其更接近 POSIX 规范。
- 可能禁用或改变 shell 自身的扩展特性。
- 影响启动文件、命令查找、脚本退出和部分语法解析。
- 不同 shell 的具体实现和选项可能存在差异。

### 不同 shell 的 POSIX 支持程度不同

Bash、Zsh、Dash、Ksh 等都可能提供 POSIX 兼容模式，但：

- 不是所有 shell 都有完全相同的选项；
- 某些 shell 可能默认就更接近 POSIX；
- 某些非标准特性在 POSIX 模式下会被禁用或改变；
- 即使开启 POSIX 模式，也不一定能消除所有实现差异。

### 生效范围

仅影响当前 shell 进程；重启终端后默认恢复，除非写入启动配置文件。

### 常用命令

```sh
# 查看状态
set -o | grep posix
# 开启
set -o posix
# 关闭
set +o posix
```

# 路径

## 路径符号

| 符号 |      名称      |                       备注                        |
| :--: | :------------: | :-----------------------------------------------: |
| `/`  |   路径分隔符   |                                                   |
| `/`  |     根目录     |                                                   |
| `~`  |    用户目录    | 绝对路径 `/home/<username>`<br />环境变量 `$HOME` |
| `.`  |    当前目录    |         大多数情况都可以省略当前目录路径          |
| `..` |    上级目录    |                                                   |
| `-`  | 上一次工作目录 |                                                   |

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

# 相关条目

- [Shell Command Language](shell-command-language.md)
- [Shell Commands](shell-commands.md)

