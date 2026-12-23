---
title: ubuntu
author: Jerry.Baijy
tags:
  - dev
  - os
  - ubuntu
  - debian
  - linux
  - unix
---

# Overview

[**Ubuntu**](https://ubuntu.com/) 是一个 [Linux](linux.md) 发行版，属于 [Debian](debian.md) 系的衍生版。

> [Docs](https://docs.ubuntu.com/)
>
> [Manpages](https://manpages.ubuntu.com/)：搜 utility
>
> [Ubuntu Core documentation](https://documentation.ubuntu.com/core/index.html)

# Shortcut Keys

<!-- prettier-ignore -->
| 操作 | 快捷键 |
| :---: | :---: |
| 打开终端 | <kbd>Ctrl</kbd> + <kbd>Shit</kbd> + <kbd>T</kbd> |
| 显示所有任务窗口 | <kbd>Win</kbd> |
| 显示所有程序 | <kbd>双击 Win</kbd> |
| 切换输入法 | <kbd>Win</kbd> + <kbd>Space</kbd> |

# FAQ

## Dock 栏最小化

- 使用 Ubuntu LTS 时，点击 Dock 栏上已打开的应用图标时，无法最小化。
- 终端运行如下代码

  ```bash
  gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize'
  ```

## 在 Ubuntu 中安装 Zsh

- 安装 [Zsh](zsh.md)

  ```bash
  # 安装
  sudo apt install zsh
  # 设置 Zsh 为默认 shell
  chsh -s $(which zsh)
  ```

- 安装 [Oh-My-Zsh](zsh.md#Oh-My-Zsh) 插件

  ```bash
  # 下载
  wget https://gitee.com/mirrors/oh-my-zsh/raw/master/tools/install.sh
  # 安装
  sh install.sh
  ```

- 安装 Zsh 主题和插件

  ```bash
  # PowerLevel10k主题
  git clone https://github.com/romkatv/powerlevel10k.git $ZSH_CUSTOM/themes/powerlevel10k
  # zsh-autosuggestions自动提示插件
  git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
  # zsh-syntax-highlighting语法高亮插件
  git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
  ```

- 编辑 `~/.zshrc` 文件启用插件和主题

  ```shell
  # 修改主题
  ZSH_THEME="powerlevel10k/powerlevel10k"

  # 启用插件
  plugins=(
    git
    zsh-autosuggestions
    zsh-syntax-highlighting
  )
  ```

- 重启终端，启动 PowerLevel10k 配置向导

  ```bash
  p10k configure
  ```

## 在 Ubuntu 中修改命令提示符

- 用户登录后，[命令提示符](unix.md#命令提示符)是默认黑色。

    <img src="assets/image-20260518152350834.png" alt="image-20260518152350834" style="zoom:50%;" />

- 需要修改 bash 启动脚本 `~/.bashrc` 中的 `PS1` 变量。

- 使用 `nano` 修改 `~/.bashrc` 文件，将这一行取消注释：

  ```shell
  #force_color_prompt=yes
  ```

- 让配置立刻生效

  ```bash
  source ~/.bashrc
  ```

- 如果想修改颜色

  修改第一个分支中的 PS1：

  ```shell
  if [ "$color_prompt" = yes ]; then
      PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[000m\]\$ '
  else
      PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
  fi
  ```

  可以修改为：

  ```shell
  PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '
  ```
