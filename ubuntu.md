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

# Install

## 在 Windows 中安装

1. 在 Windows 中安装 Linux 有以下方法：虚拟机、WSL、Live CD/USB、远程服务器。

2. 接下来使用 WSL 方法。

3. 确保 [WSL](../windows/windows.md#WSL) 已安装。

4. 在 Microsoft Store 中选择的 Linux 发行版，例如 "Ubuntu 20.04 LTS"。

5. 安装完成后，点击启动，设置用户名和密码。

> [!CAUTION]
>
> 即使你输入密码，也不会在屏幕上显示，就像没输入一样。

## 在物理机上安装

- [官网下载 Ubuntu Desktop 的 ISO 文件](https://ubuntu.com/download/desktop)，存入 Ventoy 启动 U 盘。

- 从 BIOS 进入 U 盘启动，选择 Ubuntu。

- 选择 `Try Or Install Ubuntu`，进入类似 PE 的 Ubuntu 系统。

- 右下角双击 `Install Ubuntu` 图标开始安装。

- 安装过程中会询问如何分区
  - 如果想把整个磁盘作为 Ubuntu 的运行磁盘，选择 `擦除磁盘并安装 Ubuntu` 即可，安装程序会自动修改分区类型和重新分区。

      <img src="assets/image-20250214220744413.png" alt="image-20250214220744413" style="zoom:50%;" />

  - 如果是双系统
    - 提前使用 `磁盘管理工具` 或 `DiskGenius` 准备一个空分区供 Ubuntu 使用

    - 选择 `在 Windows Boot Manager 中安装 Ubuntu`

        <img src="assets/image-20250214220639232.png" alt="image-20250214220639232" style="zoom:50%;" />

    - 根据磁盘容量选择分区，并将分区拉满

        <img src="assets/image-20250214221137495.png" alt="image-20250214221137495" style="zoom:50%;" />

- 正常下一步设置其他项，直到安装

    <img src="assets/image-20250214221957424.png" alt="image-20250214221957424" style="zoom:50%;" />

- 安装完成后，手动重启，根据提示，应先拔掉 U 盘，然后按 `Enter` 重启。

- 重启后即可进行初始设置。

- 如果是双系统，可以在 Ubuntu 安装完成后，进行引导设置，详见 `Linux > 系统引导`。

## 新系统配置

- VMware Tools
- 系统更新
- 系统设置
  - Dock 栏：图标，底部，最小化
  - 终端光标
  - 密码反馈
- VPN，Chrome，VSCode，Git，python，docker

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
      PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
  else
      PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
  fi
  ```

  可以修改为：

  ```shell
  PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '
  ```
