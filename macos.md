---
title: macos
author: Jerry.Baijy
tags:
  - dev
  - os
  - macos
  - unix
---

# Overview

MacOS 是苹果电脑的操作系统，是一个[类 Unix](unix.md) 操作系统。

# Install

## 下载 macOS

## 安装 macOS

### 在 VMware Workstation 中安装 macOS

#### 安装方法

- 优先使用 [OC4VM](oc4vm.md) 方法安装，且 AMD 平台的宿主机只能使用此种方法。
- Intel 平台的宿主机还可以使用 [Unlocker](unlocker.md) 方法安装

#### 在 VMware Workstation 中配置 macOS 网络

创建 Mac 客户机时，网络的表现很诡异：

- 安装系统时，有时需要切换到 `仅主机模式` 或 `自定义模式`
- 安装完以后，有的系统可以切换回 `NAT 模式`，有的需要停留在 `仅主机模式`

##### 仅主机模式

1. 主机：`网络和 Internet` > `高级网络设置` > 选择主机在用的网络，如 `以太网` > `更多适配器选项` > `共享` > `允许其它网络用户通过此计算机的internet连接来连接` > `家庭网络连接` 选择 `VMware net1`；

    <img src="assets/image-20250114184028232.png" alt="image-20250114184028232" style="zoom:50%;" />

2. 虚拟机：`设置` > `网络适配器` > `仅主机模式：与主机共享的专用网络`；

    <img src="assets/image-20250114184318329.png" alt="image-20250114184318329" style="zoom:50%;" />

3. Mac 客户机网络选择 `以太网`

##### 自定义模式

1. 这是在设置了 `仅主机模式` 之后的实验，在安装 `Tahoe` 版本时成功联网了。

2. 虚拟机：`设置` > `网络适配器` > `自定义（U）：特定虚拟网络`；

    <img src="assets/image-20261208193733779.png" alt="image-20261208193733779" style="zoom:50%;" />

3. 这种模式在安装完系统以后，进入系统后无法联网，切换回 `NAT 模式` 又能联网了。

## 配置 macOS

使用 OC4VM 创建的 macOS 虚拟机，需要在关机状态下拍摄及恢复快照。

1. 全新系统
2. VMware Tools
    1. 安装 VMware Tools
    2. 授权
3. 初始化设置
    1. 清理程序扩展坞
    2. 设置 Terminal：光标竖线、闪动光标，背景颜色，Zsh 启动脚本文件（弹出安装 Xcode CLT，带 Git）
    3. 显示隐藏文件
    4. 在访达边栏添加用户目录
    5. 设置休眠
    6. 墙纸
    7. 桌面
4. 安装并登录 Chrome：默认浏览器，标签页页脚，取消启动时选择用户安装 Xcode CLT
    1. 自带 Git
      设置 Git
    2. 设置 Git 本身
    3. 网页端登录 GitHub 和 GitLab
    4. Git 登录 GitHub 和 GitLab
5. VS Code
    1. 安装
    2. 登录同步
    3. 手动复制配置文件
    4. 复制 Claude Code 的 CLAUDE.MD 和 skills
    5. 测试 Claude Code 能连通
      拉取 GA
    6. 切换到 dev 分支
    7. 添加到 VS Code 并信任
    8. 验证 Claude Code 可以识别
6. WorkBuddy
    1. 安装 python 依赖
    2. 切换大模型为快速
7. GA
    1. 登录生产 GA
    2. 插件
    3. skill使用方法
    4. 跑通一次

# Shortcut Keys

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

- 从 macOS Catalina 起，macOS 默认的 [login shell](unix.md#Login Shell) 是 [Zsh](zsh.md)。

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

1. [修改 login shell](<unix.md#修改 Login Shell>) 为 bash

2. 完成[修改命令提示符](unix.md#修改命令提示符)通用步骤

3. macOS 的终端默认启动的是 **login shell**。bash 作为登录 shell 启动时，只会依次查找 `~/.bash_profile`、`~/.bash_login`、`~/.profile`，读完第一个存在的就停，根本不会去读 `~/.bashrc`。所以手动 `source` 有效，重开窗口就丢。因此需要执行以下命令，创建并配置 `~/.bash_profile`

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
