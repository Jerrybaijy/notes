---
title: zsh
author: Jerry.Baijy
tags:
  - dev
  - shell
---

# Overview

[**Zsh**](https://zsh.sourceforge.io/)（Z-Shell）是一种 [POSIX 兼容 Shell](shell.md)，它既是**交互式的命令解释器**，也是一门**脚本编程语言**。它最早由 Paul Falstad 在普林斯顿读书时写出，现在由 zsh-workers 邮件列表维护。它最大的价值在交互体验：可编程补全、拼写纠正、强大的 glob、主题和插件生态，这也是为什么它成了 macOS 从 Catalina 起的默认 shell。

> [Docs](https://zsh.sourceforge.io/Doc/)
>
> - [Docs on Line](https://zsh.sourceforge.io/Doc/Release/zsh_toc.html)
>
> [Guide](https://zsh.sourceforge.io/Guide/)

# Oh-My-Zsh

**Oh-My-Zsh** 是 [Zsh](zsh.md) 的插件。

# 命令提示符

让 Zsh 的[命令提示符](shell.md#命令提示符)像 GitBash 那样：

1. 创建或编辑 Zsh 的启动脚本文件 `~/.zshrc`

    ```bash
    nano ~/.zshrc
    ```

2. 在文件末尾添加以下内容并保存

    ```bash
    # 显示 Git 分支
    autoload -Uz vcs_info
    precmd_vcs_info() {
        vcs_info
    }
    precmd_functions+=( precmd_vcs_info )
    
    # Git 分支显示格式（蓝绿色/青色）
    zstyle ':vcs_info:git:*' formats '%F{cyan}(%b)%f'
    zstyle ':vcs_info:git:*' actionformats '%F{cyan}(%b|%a)%f'
    
    # 启用提示符变量替换
    setopt prompt_subst
    
    # 自定义命令行提示符
    # 用户名@主机：绿色
    # 路径：橙黄色 (214)
    # 分支：蓝绿色 (cyan)
    # %# 换行显示在行首
    PROMPT='%F{green}%n@%m%f %F{214}%~%f ${vcs_info_msg_0_}
    %# '
    ```

3. 重置生效

    ```bash
    source ~/.zshrc
    ```

# 相关条目

- [在 Ubuntu 中安装 Zsh](<linux.md#在 Ubuntu 中安装 Zsh>)