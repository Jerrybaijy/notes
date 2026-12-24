---
title: unix
author: Jerry.Baijy
tags:
  - dev
  - os
  - unix
---

# Overview

[**Unix**](https://www.unix.org/) 是一个...操作系统。

> [The Single UNIX Specification](https://www.unix.org/overview.html)：核心规范即 [POSIX](shell.md#POSIX)

# Base  Definitions

## Login Shell

**Login shell** 是用户登录系统时默认使用的 shell。

# Shell 环境

## 修改 Login Shell

- 查看 [login shell](<unix.md#Login Shell>)

  ```sh
  echo $SHELL
  ```

- 如果想将 shell 临时修改为 bash：

  ```sh
  bash
  ```

- 如果想将 login shell 永久修改为 bash：

  ```sh
  chsh -s /bin/bash
  ```

- 重启终端

- 再次检查 login shell，如果显示的是 `/bin/bash`，说明 login shell 为 bash。

## 查看系统中的 Shell

- **查看 [login shell](<unix.md#Login Shell>)**：如果显示的是 `/bin/sh`，说明 login shell 为 sh

  ```sh
  echo $SHELL
  ```

- 查看系统允许作为 login shell 的 shell，这个文件就是“合法登录 shell 白名单”，`chsh` 只允许切到该文件里的路径。以 Ubuntu 为例：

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

- 查看系统中是否装了以下 shell，以 Ubuntu 为例：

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

## 命令提示符

**命令提示符**（Prompt），广义上指交互 shell 的整行提示符文本，如 `user@host:~$`。

**启动脚本文件**：简单理解为命令提示符的配置文件。

### 修改命令提示符

可以通过修改 shell 的**启动脚本文件**来修改[命令提示符](unix.md#命令提示符)的组成和样式。每个交互 shell 的启动脚本文件和语言都不一样，以 macOS 中的 bash 为例：

1. 创建或编辑 bash 的启动脚本文件 `~/.bashrc`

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

# Utilities

本章节记录大多数[类 Unix](unix.md) 系统中都支持的 [utility](shell.md#Utility)，各家标准各不相同，默认以 [Debian](debian.md) 为例。

> [Debian Manpages](https://manpages.debian.org/)

## `chsh`

[`chsh`](https://manpages.debian.org/trixie/passwd/chsh.1.en.html)（change login shell），用于[修改 login shell](<unix.md#修改 Login Shell>)。

```sh
chsh [-option] [user]
```

```sh
chsh -s /bin/bash
# 修改 login shell 为 bash
```

## `which`

[`which`](https://manpages.debian.org/unstable/debianutils/which.1.en.html) 用于定位 [utility](shell.md#Utility) 的路径。

```bash
which [-a] filename ...
```

```bash
which cd
# 查看 cd 的路径
```

# FAQ

## 将普通用户加入 sudo 组

1. 切换至 root 用户

    ```bash
    su - root
    ```

2. 将 jerry 添加到 sudo 组

    ```bash
    usermod -aG sudo jerry
    ```

3. 查看 sudo 用户组的用户

    ```bash
    getent group sudo
    # 有 jerry
    ```

4. 重新登录生效

    ```bash
    logout
    ```

## 密码反馈

在 Unix 终端中，默认情况下，输入密码时是不可见的，这是出于安全性考虑。然而，如果你想让密码在输入时可见，有一些方法可以实现。

1. 通过 `vi` 打开 `sudoers` 文件：`sudo visudo`

2. 找到 `Defaults   env_reset` 行，添加 `pwfeedback`，如下

    ```bash
    Defaults env_reset,pwfeedback
    ```

3. 这将启用密码反馈功能，使得在输入密码时可以看到 `*`，但仍然不是明文显示。

# 相关条目

- [Linux](linux.md)
- [macOS](macos.md)
