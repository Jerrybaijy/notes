---
title: macos
author: Jerry.Baijy
tags:
  - dev
  - os
  - macos
---

# Overview

MacOS 是苹果电脑的操作系统。

# Shortcut Key

## 系统

<!-- prettier-ignore -->
| 操作 | macOS 快捷键 |
| :---: | :---: |
| 显示/隐藏文件 | <kbd>Opt</kbd> + <kbd>Shift</kbd> + <kbd>.</kbd> |

# Terminal

## 终端光标

1. 打开 `终端` > 菜单栏 `终端` > `设置` > `描述文件`
2. 选中 `竖线` 和 `闪动光标`

# Shell 解释器

## macOS 中的 Shell 解释器

- 从 macOS Catalina 起，macOS 默认的 [login shell](shell.md#Login Shell) 是 [Zsh](zsh.md)。

- 在 macOS 中查看系统中是否装了以下 shell 解释器

  ```bash
  for s in bash zsh fish dash ksh tcsh csh ash; do
    p=$(command -v $s) && printf '%-6s %s\n' "$s" "$p"
  done
  ```

- `/bin/sh` 不是 dash，是 bash 3.2

    ```bash
    /bin/sh --version
    
    # GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin24)
    # Copyright (C) 2007 Free Software Foundation, Inc.
    ```

    

## macOS 中的 Bash

Bash 4.0 起改用 GPLv3，苹果不接受 GPLv3，就永远停在 Bash 3.2.57 了（2007 年的版本，十几年没动过）。这意味着 bash 4+ 的一大批语法在 macOS 自带 bash 里直接报错。

即使可以手动通过 homebrew 安装 bash 5+ 版本，但还会出现一堆其它问题。

### 在 macOS 中修改 Bash 的命令提示符

1. [修改 Login Shell](<shell.md#修改 Login Shell>) 为 Bash

2. 以下为[修改命令提示符](shell.md#修改命令提示符)

3. 创建或编辑 Bash 的启动脚本文件 `~/.bashrc`

    ```bash
    nano ~/.bashrc
    ```

4. 在文件末尾添加以下内容并保存

   ```bash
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

5. 重置生效

   ```bash
   source ~/.bashrc
   ```

6. macOS 的终端默认启动的是 **login shell**。bash 作为登录 shell 启动时，只会依次查找 `~/.bash_profile`、`~/.bash_login`、`~/.profile`，读完第一个存在的就停，根本不会去读 `~/.bashrc`。所以手动 `source` 有效，重开窗口就丢。因此需要执行以下命令，创建并配置 `~/.bash_profile`

   ```bash
   cat > ~/.bash_profile <<'EOF'
   # 登录 shell 启动时读取本文件，转发到 ~/.bashrc
   if [ -f ~/.bashrc ]; then
       . ~/.bashrc
   fi
   EOF
   ```

# Versions

**关于版本号，有三个值得注意的地方**：

1. 从 Big Sur（11）开始，苹果不再沿用 10.x 的主版本号体系。
2. Tahoe 从 26 开始，苹果调整了版本编号，使其与年份体系对应。
3. Golden Gate 是 macOS 27 的名称，不要与 Big Sur 的内部代号 GoldenGate 混淆。

macOS / Mac OS X **历代版本**

| 系统名称              | 主版本号 | 首次发布日期 | 最新版本号 | 备注                |
| --------------------- | -------- | ------------ | ---------- | ------------------- |
| Mac OS X Cheetah      | 10.0     | 2001-03      | 10.0.4     |                     |
| Mac OS X Puma         | 10.1     | 2001-09      | 10.1.5     |                     |
| Mac OS X Jaguar       | 10.2     | 2002-08      | 10.2.8     |                     |
| Mac OS X Panther      | 10.3     | 2003-10      | 10.3.9     |                     |
| Mac OS X Tiger        | 10.4     | 2005-04      | 10.4.11    |                     |
| Mac OS X Leopard      | 10.5     | 2007-10      | 10.5.8     |                     |
| Mac OS X Snow Leopard | 10.6     | 2009-08      | 10.6.8     |                     |
| Mac OS X Lion         | 10.7     | 2011-07      | 10.7.5     |                     |
| OS X Mountain Lion    | 10.8     | 2012-07      | 10.8.5     |                     |
| OS X Mavericks        | 10.9     | 2013-10      | 10.9.5     |                     |
| OS X Yosemite         | 10.10    | 2014-10      | 10.10.5    |                     |
| OS X El Capitan       | 10.11    | 2015-09      | 10.11.6    |                     |
| macOS Sierra          | 10.12    | 2016-09      | 10.12.6    |                     |
| macOS High Sierra     | 10.13    | 2017-09      | 10.13.6    |                     |
| macOS Mojave          | 10.14    | 2018-09      | 10.14.6    |                     |
| macOS Catalina        | 10.15    | 2019-10      | 10.15.8    |                     |
| macOS Big Sur         | 11       | 2020-11      | 11.7.11    |                     |
| macOS Monterey        | 12       | 2021-10      | 12.7.6     |                     |
| macOS Ventura         | 13       | 2022-10      | 13.7.8     |                     |
| macOS Sonoma          | 14       | 2023-09      | 14.8.9     |                     |
| macOS Sequoia         | 15       | 2024-09      | 15.8.3     |                     |
| macOS Tahoe           | 26       | 2025-09      | 26.7.3     |                     |
| macOS Golden Gate     | 27       | 2026-09      | 27.2.1     | 不再支持 Intel 芯片 |

# FAQ

## 显示隐藏文件

```bash
defaults write com.apple.finder AppleShowAllFiles -bool true
killall Finder
```

# 相关条目

- OS Images
  - [macos-iso-builder](macos-iso-builder.md)：构建 macOS 镜像的构建工具
  - [gibMacOS](https://github.com/corpnewt/gibMacOS)：可通过执行 `gibMacOS.bat` 脚本下载 MacOS 镜像**组件**
  - [Releases 聚合页](https://github.com/LongQT-sea/macos-iso-builder/releases)：这个页面会汇总各 Fork 最近的构建产物，可下载各种格式的镜像
  - [QEMU](qemu.md)：可将恢复镜像的格式由 `.dmg` 转换为 VMware 能直接用的 `.vmdk`
- Package Managers
  - [Homebrew](homebrew.md)
  - [MacPorts](macports.md)
- [Xcode](xcode.md)
