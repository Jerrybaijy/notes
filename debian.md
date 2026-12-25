---
title: debian
author: Jerry.Baijy
tags:
  - dev
  - os
  - debian
  - linux
  - unix
---

# Overview

[**Debian**](https://www.debian.org/) 是一个 [Linux](linux.md) 发行版。

> [Docs](http://debian.org/doc/)
>
> - [Debian 管理员手册](https://www.debian.org/doc/manuals/debian-handbook/)
> - [Debian 参考手册](https://www.debian.org/doc/manuals/debian-reference/)
>
> [Manpages](https://manpages.debian.org/)：搜 utility

# Install

## 下载 Debian

- 最新版本
- 所有版本

## 安装 Debian

1. 整体步骤详见[安装 Linux](<linux.md#安装 Linux>)

2. 除以下列出部分，其它部分默认即可。

3. 选择 `Graphical install`

    <img src="assets/image-20261224122425644.png" alt="image-20261224122425644" style="zoom:50%;" />

4. 语言选择默认的 `English`，这会影响到：
   1. 如果选择中文，终端命令结果会出现中文及乱码。

   2. Desktop 界面语言

      > [!CAUTION]
      >
      > 不要在 desktop 将语言修改为中文，这会影响到终端命令结果。

   3. 只能选择英语的地区及对应的系统时区，可以在安装完成后手动[修改系统时区](linux.md#修改系统时区)。

5. 主机名称

    <img src="assets/image-20261225152129126.png" alt="image-20261225152129126" style="zoom:50%;" />

6. 将磁盘分区写入磁盘

    <img src="assets/image-20261224123338486.png" alt="image-20261224123338486" style="zoom:50%;" />

7. 使用网络镜像站点，站点选择 `China` > `deb.debian.org`

   <img src="assets/image-20261224123542632.png" alt="image-20261224123542632" style="zoom:50%;" />

   <img src="assets/image-20261224123644528.png" alt="image-20261224123644528" style="zoom:50%;" />

   <img src="assets/image-20261225152652972.png" alt="image-20261225152652972" style="zoom:50%;" />

8. 选择 `SSH server`；如果不需要桌面环境，取消 `Debian desktop environment` 和 `GNOME`。

    <img src="assets/image-20261224124021472.png" alt="image-20261224124021472" style="zoom:50%;" />

9. 将 GRUB 启动引导器安装至主驱动器

   <img src="assets/image-20261224124249972.png" alt="image-20261224124249972" style="zoom:50%;" />

   <img src="assets/image-20261224124336429.png" alt="image-20261224124336429" style="zoom:50%;" />

## 配置 Debian

1. 通用配置详见[配置 Linux](<linux.md#配置 Linux>)
2. apt
    1. 如果是 Debian Server，在安装 sudo 之前使用 root 用户处理 apt。
    2. [清除指向 CD 光驱的 apt 下载源](<apt.md#清除指向 CD 光驱的 apt 下载源>)
3. sudo
   1. 如果是 Debian Server，使用 `apt` 安装 sudo。
   2. [将普通用户加入 sudo 组](<unix.md#将普通用户加入 sudo 组>)
4. Desktop
   1. Dock
       1. [Dash to Dock](<debian.md#Dash to Dock>)

# Shortcut Keys

<!-- prettier-ignore -->
| 操作 | 快捷键 |
| :---: | :---: |
| 显示所有任务窗口 | <kbd>Win</kbd> |
| 显示所有程序 | <kbd>双击 Win</kbd> |
| 切换输入法 | <kbd>Win</kbd> + <kbd>Space</kbd> |
| 显示隐藏文件 | <kbd>Ctrl</kbd> + <kbd>H</kbd> |

# Utilities

# FAQ

## Debian CLI

1. 新系统无 `sudo` utility，需要 root 用户使用 `apt` 安装，然后[将普通用户加入 sudo 组](unix.md#将普通用户加入 sudo 组)。

2. 不能把光标改为 `|`

3. 关机和重启

   ```bash
   sudo systemctl poweroff
   
   sudo systemctl reboot
   ```

## Dash to Dock

Debian Desktop GNOME 活动概览里的 Dash，不是常驻 Dock，需要安装 Dash to Dock 扩展才可以常驻。

### 安装

1. 安装 Dash to Dock

   ```bash
   sudo apt update
   sudo apt install gnome-shell-extension-dash-to-dock
   ```

2. 注销系统重新登录

3. `Apps` > `Extensions` 中会出现 Dash to Dock，手动打开；或执行命令：

   ```bash
   gnome-extensions enable dash-to-dock@micxgx.gmail.com
   ```

4. 设置：右键点击 Dock > `settings`；或执行命令：

   ```bash
   gnome-extensions prefs dash-to-dock@micxgx.gmail.com
   ```

### Dock 栏固定停靠

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

### 窗口遮挡时不隐藏 Dock 栏

避免窗口遮挡时自动隐藏

Dock `settings` > `Position and Size` > 关闭 `Intelligent auto-hide`；或执行命令：

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

### 最小化到 Dock 栏

点击 Dock 栏上已打开的应用图标时，可以最小化到 Dock 栏。这个功能不是很灵敏。

Dock `settings` > `Behavior` > `Click action` : `Minimize`；或执行命令：

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize'
```

# 相关条目

- [apt](apt.md)
- [dpkg](dpkg.md)
