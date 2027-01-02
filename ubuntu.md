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

[**Ubuntu**](https://ubuntu.com/)（/ʊˈbʊntuː/）是一个 [Linux](linux.md) 发行版，属于 [Debian](debian.md) 系的衍生版。

> [Docs](https://docs.ubuntu.com/)
>
> [Manpages](https://manpages.ubuntu.com/)：搜 utility
>
> [Ubuntu Core documentation](https://documentation.ubuntu.com/core/index.html)

# Install

## 下载 Ubuntu

- [最新版本](https://ubuntu.com/download)
- [所有版本](https://releases.ubuntu.com/)

## 安装 Ubuntu

### 在物理机上安装 Ubuntu Desktop

- 整体步骤详见[安装 Linux](<linux.md#安装 Linux>)

- 下载 [Ubuntu Desktop](https://ubuntu.com/download/desktop) 的 iso 镜像，存入 [Ventoy](ventoy.md) 启动 U 盘。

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

### 在 VMware Workstation 上安装 Ubuntu Server

1. 整体步骤详见[安装 Linux](<linux.md#安装 Linux>)

2. 下载 [Ubuntu Server](https://ubuntu.com/download/server) 的 iso 镜像，挂载到 VMware Workstation CD 光驱。

3. 除以下列出部分，其它部分默认即可。

4. 设置 apt 下载镜像

    <img src="assets/image-20261226212809343.png" alt="image-20261226212809343" style="zoom:50%;" />

5. 设置用户信息

    <img src="assets/image-20261226213154705.png" alt="image-20261226213154705" style="zoom:50%;" />

6. 选择 `Install openSSH server`

    <img src="assets/image-20261226213329707.png" alt="image-20261226213329707" style="zoom:50%;" />

## 配置 Ubuntu

1. 通用配置详见[配置 Linux](<linux.md#配置 Linux>)
2. SSH 公钥
    1. 如果是 Ubuntu Desktop，使用 `apt` [安装 openssh-server](<openssh.md#安装 openssh-server>)。
3. Desktop
   1. Dock
       1. [窗口遮挡时不隐藏 Dock 栏](<debian.md#窗口遮挡时不隐藏 Dock 栏>)
       2. [最小化到 Dock 栏](<debian.md#最小化到 Dock 栏>)
   2. 剩余 Desktop
       1. Display
       2. Ubuntu Desktop

# Shortcut Keys

<!-- prettier-ignore -->
| 操作 | 快捷键 |
| :---: | :---: |
| 打开终端 | <kbd>Ctrl</kbd> + <kbd>Shit</kbd> + <kbd>T</kbd> |
| 显示所有任务窗口 | <kbd>Win</kbd> |
| 显示所有程序 | <kbd>双击 Win</kbd> |
| 切换输入法 | <kbd>Win</kbd> + <kbd>Space</kbd> |
| 显示隐藏文件 | <kbd>Ctrl</kbd> + <kbd>H</kbd> |

# FAQ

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

## Ubuntu 中的 Root 用户

> [Ubuntu 中的 Root 用户](https://ubuntu.com/server/docs/how-to/security/user-management/)

在 Ubuntu 里，root 用户默认是被禁用的，没有可用密码，所以执行 `su - root` 输入任何密码都会报：

```
su: Authentication failure
```

这不是你输错了，是系统默认设计。

推荐：直接用 sudo 拿 root 环境，输入用户自己的密码即可，不需要 root 密码。：

```
sudo -i
```

如果一定要用 `su` 命令，先给 root 设置密码：

```
sudo passwd root
```

设置完成后，再执行：

```
su - root
```

用完想重新锁定 root：

```
sudo passwd -l root
```
