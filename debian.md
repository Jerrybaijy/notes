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

[**Debian**](https://www.debian.org/)（/ˈdebiən/）是一个 [Linux](linux.md) 发行版。

> [Docs](http://debian.org/doc/)
>
> [Manpages](https://manpages.debian.org/)：搜 utility

# Install

## 下载 Debian

- 最新版本
- 所有版本

## 安装 Debian

1. Debian Desktop 和 Debian Server 共用一个系统镜像

2. 整体步骤详见[安装 Linux](<linux.md#安装 Linux>)

3. 除以下列出部分，其它部分默认即可。

4. 选择 `Graphical install`

<img src="assets/image-20261224122425644.png" alt="image-20261224122425644" style="zoom:50%;" />

5. 语言选择默认的 `English`，可以在安装完成后手动[修改系统时区](linux.md#修改系统时区)。

6. 主机名称

<img src="assets/image-20261225152129126.png" alt="image-20261225152129126" style="zoom:50%;" />

7. Root 密码留空，否则会[对 root 用户和 sudo 产生影响](<debian.md#Debian 设置 Root 密码的影响>)。

<img src="assets/image-20261226112847781.png" alt="image-20261226112847781" style="zoom:50%;" />

8. 将磁盘分区写入磁盘

<img src="assets/image-20261224123338486.png" alt="image-20261224123338486" style="zoom:50%;" />

9. 使用网络镜像站点，站点选择 `China` > `deb.debian.org`

   <img src="assets/image-20261224123542632.png" alt="image-20261224123542632" style="zoom:50%;" />

   <img src="assets/image-20261224123644528.png" alt="image-20261224123644528" style="zoom:50%;" />

   <img src="assets/image-20261225152652972.png" alt="image-20261225152652972" style="zoom:50%;" />

10. 选择 `SSH server`；如果不需要桌面环境，取消 `Debian desktop environment` 和 `GNOME`。

    <img src="assets/image-20261224124021472.png" alt="image-20261224124021472" style="zoom:50%;" />

11. 将 GRUB 启动引导器安装至主驱动器

   <img src="assets/image-20261224124249972.png" alt="image-20261224124249972" style="zoom:50%;" />

   <img src="assets/image-20261224124336429.png" alt="image-20261224124336429" style="zoom:50%;" />

## 配置 Debian

1. 通用配置详见[配置 Linux](<linux.md#配置 Linux>)
2. apt
   1. [清除指向 CD 光驱的 apt 下载源](<apt.md#清除指向 CD 光驱的 apt 下载源>)
3. Desktop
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

# Debian Utilities

与 Debian 有关的 [Utility](shell.md#Utility) 都记录在 [Utilities](utilities.md) 中。

> [Manpages](https://manpages.debian.org/)：搜外部 utility
>
> [Bash Built-In Utilities on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)：即 [Index of Shell Builtin Commands](https://www.gnu.org/software/bash/manual/html_node/Builtin-Index.html) 中的 utility

# FAQ

## Debian 设置 Root 密码的影响

在安装 Debian 系系统时，是否设置了 Root 密码有以下影响：

- 设置 Root 密码：默认可以切换至 root 用户，但 Debian Server 无 `sudo`。
- 未设置 Root 密码：默认不可以切换至 root 用户，但有 `sudo`，且会将安装系统时创建的普通用户加入 sudo 组。

## Dash to Dock

Debian Desktop GNOME 活动概览里的 Dash，不是常驻 Dock，需要安装 Dash to Dock 扩展才可以常驻。

### 安装

1. 安装 Dash to Dock

   ```bash
   sudo apt update
   sudo apt install gnome-shell-extension-dash-to-dock -y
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
# 查询
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
# 设置
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

### 窗口遮挡时不隐藏 Dock 栏

避免窗口遮挡时自动隐藏

Dock `settings` > `Position and Size` > 关闭 `Intelligent auto-hide`；或执行命令：

```bash
# 查询
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
# 设置
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

### 最小化到 Dock 栏

点击 Dock 栏上已打开的应用图标时，可以最小化到 Dock 栏。这个功能不是很灵敏。

Dock `settings` > `Behavior` > `Click action` : `Minimize`；或执行命令：

```bash
# 查询
gsettings get org.gnome.shell.extensions.dash-to-dock click-action
# 设置
gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize'
```

# 相关条目

- [apt](apt.md)
- [dpkg](dpkg.md)
- [Utilities](utilities.md)
