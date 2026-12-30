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
> - [Debian 管理员手册](https://www.debian.org/doc/manuals/debian-handbook/)
> - [Debian 参考手册](https://www.debian.org/doc/manuals/debian-reference/)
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

# Utilities

本章节记录大多数[类 Unix](unix.md) 系统中都支持的 [utility](shell.md#Utility)（不含 [POSIX utilities](shell.md#Utilities)），默认以 [Debian](debian.md) 为例，各家标准各不相同，具体的特例应记录在具体笔记中。

> [Debian Manpages](https://manpages.debian.org/)
>
> [Bash Builtins](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)

## Utility Index

### 用户

<!-- prettier-ignore -->
|                   Utility                   |                  作用                  |
| :--------------------------------------: | :-------------------------------------: |
| [`last`](<debian.md#`last`>) | 显示最近登录用户信息 |
|     [`useradd`](<debian.md#`useradd`>)     |                添加用户               |
| [`adduser`](<debian.md#`adduser`>) | 添加用户（Debian 系） |
| [`passwd`](debian.md#`passwd`) | 修改密码 |
| [`su`](debian.md#`su`) | 切换用户或组 ID |
| [`sudo`](debian.md#`sudo`) | 以其他用户身份执行命令 |
| [`usermod`](debian.md#`usermod`) | 修改用户账户文件 |

### 其它

<!-- prettier-ignore -->
|                   Utility                   |                  作用                 |
| :--------------------------------------: | :-------------------------------------: |
| [`getent`](debian.md#`getent`) | 获取 entries |

## `adduser`

[`adduser`](https://manpages.debian.org/trixie/adduser/adduser.8.en.html) 用于添加或操作用户，与 [`addgroup`](debian.md#`addgroup`) 用法相同。

> [!CAUTION]
>
> `adduser` 只适用于 Debian 系
>
> [`useradd`](debian.md#`useradd`) 更通用

```bash
sudo adduser jerry
```

## `addgroup`

[`addgroup`](https://manpages.debian.org/trixie/adduser/addgroup.8.en.html) 用于添加或操作组，与 [`adduser`](debian.md#`adduser`) 用法相同。

## `chsh`

[`chsh`](https://manpages.debian.org/trixie/passwd/chsh.1.en.html)（change login shell），用于[修改 login shell](<unix.md#修改 Login Shell>)。

```sh
chsh [options] [login]
```

```sh
chsh -s /bin/bash
# 修改 login shell 为 bash
```

## `getent`

[`getent`](https://manpages.debian.org/trixie/manpages/getent.1.en.html) 用于从 Name Service Switch libraries 获取 entries。

```bash
getent [option...] <database-key...>
# e.g.
getent group sudo
# 查看 sudo 组的用户
```

## `last`

[`last`](https://manpages.debian.org/unstable/util-linux/last.1.en.html) 用于显示最近登录用户信息。

```sh
last [options] [username...] [tty...]

lastb [options] [username...] [tty...]
```

## `passwd`

[`passwd`](https://manpages.debian.org/trixie/passwd/passwd.1.en.html) 用于修改用户密码。

```bash
passwd [option] [login]
# e.g.
sudo passwd jerry
```

## `sudo`

### `sudo`

[`sudo`](https://manpages.debian.org/trixie/sudo/sudo.8.en.html)（/ˈsuːduː/）用于以其他用户身份执行命令。当未指定 user 的时候，默认以 root 用户执行命令。

```bash
sudo [-u user] <command>
# e.g.
sudo apt update
```

### 将普通用户加入 sudo 组

```bash
# 将 jerry 加入 sudo 组
sudo usermod -aG sudo jerry
# 查看 sudo 组的用户
getent group sudo
# 重新登录生效
logout
```

## `su`

[`su`](debian.md#`su`) 用于切换用户或组 ID。

```bash
su [option...] [user [argument...]]
# e.g.
su - jerry
```

- `-`：即 `--login`，将 shell 作为登录 shell 启动。
- `user`：欲切换到的用户，缺省时为 `root`。

## `systemctl`

### `systemctl`

[`systemctl`](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html) 用于检查和控制 [systemd(1)](https://manpages.debian.org/trixie/manpages-zh/systemd.1.zh_CN.html) 系统与服务管理器的状态。

```bash
systemctl [option...] <command> [unit...]
```

- [option](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#OPTIONS)
- [command](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#COMMANDS)
  - [Parameter Syntax](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Parameter_Syntax)
  - [Unit Commands](<debian.md#`systemctl` Unit Commands>)
  - [Unit File Commands](<debian.md#`systemctl` Unit File Commands>)
  - [Machine Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Machine_Commands)
  - [Job Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Job_Commands)
  - [Environment Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Environment_Commands)
  - [Manager State Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Manager_State_Commands)
  - [System Commands](<debian.md#`systemctl` System Commands>)

### `systemctl` Unit Commands

`systemctl` [Unit Commands](<https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Unit_Commands_(Introspection_and_Modification)>)（单元命令）

```bash
# 查看状态
sudo systemctl status [pattern...|pid...]
# 启动
sudo systemctl start <pattern...>
# 停止
sudo systemctl stop <pattern...>
# 重启
sudo systemctl restart <pattern...>
```

### `systemctl` Unit File Commands

`systemctl` [Unit File Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Unit_File_Commands)（单元文件命令）

```bash
# 查看开机启动
sudo systemctl is-enabled <unit...>
# 设置开机启动
sudo systemctl enable <unit...|path...>
# 禁用开机启动
sudo systemctl disable <unit...>
```

### `systemctl` System Commands

[System Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#System_Commands)（系统命令）

```bash
# 关机
sudo systemctl poweroff
# 重启
sudo systemctl reboot
```

## `useradd`

[`useradd`](https://manpages.debian.org/trixie/passwd/useradd.8.en.html) 用于创建新用户或更新默认新用户信息。它是一个通用的低级实用程序。在 Debian 系上，管理员通常使用 [`adduser`](debian.md#`adduser`) 来替代。

```bash
useradd [option] <login>
# e.g.
sudo useradd -m jerry
# 创建 jerry 用户
```

## `usermod`

[`usermod`](https://manpages.debian.org/trixie/passwd/usermod.8.en.html) 用于修改用户账户文件。

```bash
usermod [option...] <login>
```

```bash
sudo usermod -aG sudo jerry
# 将 jerry 加入 sudo 组（重新登录生效）
```

```bash
sudo usermod -aG docker jerry
# 将 jerry 加入 docker 组
```

- 默认情况下，只有 `root` 用户或使用 `sudo` 前缀才能运行某些命令，如 `docker`。将当前用户加入 `docker` 组以后，可以不使用 `sudo` 来执行 `docker` 命令。
- 修改用户组以后，需重新登录，使用户组生效。

## `which`

[`which`](https://manpages.debian.org/trixie/gnu-which/which.1.en.html) 用于定位 [utility](shell.md#Utility) 的路径。

```bash
which [-a] filename ...
```

```bash
which cd
# 查看 cd 的路径
```

## 其它命令

```bash
# 查看当前用户
whoami
```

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
