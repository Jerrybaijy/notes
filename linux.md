---
title: linux
author: Jerry.Baijy
tags:
  - dev
  - os
  - linux
  - unix
---

# Overview

[**Linux**](https://www.kernel.org/) 是一个开源的[类 Unix](unix.md) 操作系统内核。它是一个多用户、多任务、支持多种处理器架构的操作系统。

> [Referenced Specifications](https://refspecs.linuxfoundation.org/)：Linux Foundation 的规范文档托管站
>
> - [**LSB 5.0**](https://refspecs.linuxfoundation.org/lsb.shtml#LSB_5.0_0)：Linux Standard Base，定义 Linux 发行版应提供的基础接口、命令、库、包格式等。
>   - Common Specification
>     - [Common Specification](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Common/LSB-Common/book1.html)
>     - [Common Specification](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Common/LSB-Common.html)：One page
>   - Core Specification
>     - [Core Specification - Generic](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Core-generic/LSB-Core-generic/book1.html)
>     - [Core Specification - Generic](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Core-generic/LSB-Core-generic.html)：On one page
> - [**FHS 3.0**](https://refspecs.linuxfoundation.org/fhs.shtml#FHS_3.0)：Filesystem Hierarchy Standard，文件系统层级结构，例如 `/etc`、`/usr`、`/var` 的用途。
>   - [FHS 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
>   - [FHS 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs-3.0.html)：One page
>
> [Linux 发行版镜像站](https://mirrors.kernel.org/)
>
> [Linux 社区](https://www.linux.org/)
>
> [Linux man pages online](https://man7.org/linux/man-pages/index.html)：第三方 Linux 在线手册
>
> 菜鸟教程
>
> - [Linux 教程](https://www.runoob.com/linux/linux-tutorial.html)
> - [Linux 命令](https://www.runoob.com/linux/linux-command-manual.html)

# Install

## 安装 Linux

### 安装 Linux

1. 语言选择 `English`，这会影响到：

   1. 如果选择中文，终端命令结果会出现中文及乱码。

   2. Desktop 界面语言

       > [!CAUTION]
       >
       > 不要在 desktop 将语言修改为中文，这会影响到终端命令结果。

   3. 可以在安装完成后手动[修改系统时区](linux.md#修改系统时区)

2. 关于输入密码

   > [!CAUTION]
   >
   > 1. 安装过程中及刚进入系统时，小键盘可能默认关闭，需要手动开启。
   > 2. 即使你输入密码，也不会在屏幕上显示，就像没输入一样。

3. 如果使用 CD 镜像安装，安装过程可能将 apt 仓库指向 CD，在安装完成以后需要[更新 apt 下载源](<apt.md#更新 apt 下载源>)。

### 在物理机上安装 Linux

> [在物理机上安装 Ubuntu Desktop](<ubuntu.md#在物理机上安装 Ubuntu Desktop>)

### 在 Windows 中安装 Linux

在 Windows 中安装 Linux 有以下方法：虚拟机、WSL、Live CD/USB、远程服务器。

#### 使用 WSL 安装 Linux

1. 确保 [WSL](wsl.md) 已安装。

2. 查看可用的 Linux 分发版

   ```bash
   wsl --list --online
   ```

3. 安装指定的 Linux 分发版，以 Ubuntu-24.04 为例

   ```bash
   wsl --install [Distro]
   # e.g.
   wsl --install Ubuntu-24.04
   ```

4. 安装成功以后会先设置 Linux 用户名和密码

5. 然后自动进入 Linux 系统，执行 `exit` 命令退出 Linux 系统。

6. 查看已安装的 Linux 分发版

   ```bash
   wsl -l -v
   ```

7. 重启终端，Windows Terminal 下拉菜单会自动出现 `Ubuntu-24.04` 选项。

8. [配置网络](wsl.md#配置网络)

## 配置 Linux

1. 结合具体 Linux 发行版
2. 全新系统
   1. 解挂 CD 光驱
3. SSH 公钥
    1. [发送主机 SSH 公钥至虚拟机](openssh.md#登录服务器)
4. 更新系统
5. [VMware Tools](<vmware-workstation.md#在 Linux 中安装 VMware Tools>)
6. 配置系统
   1. apt
      1. [修改 apt 下载源镜像](<apt.md#修改 apt 下载源镜像>)
      2. 使用 apt 更新包
   2. [密码反馈](unix.md#密码反馈)
   3. [修改系统时区](linux.md#修改系统时区)
   5. Desktop
      1. Dock
      2. 添加中文
      3. 显示隐藏文件
      4. 终端：光标、背景跟随系统
      5. 自动息屏和系统时间
      6. 150% 显示
      7. 剩余 Desktop
   6. chrome

# 发行版

由于 [Debian](debian.md) 更接近 Linux 基础，所以学习时以 Debian 为核心基础。

## 树形图

```
Linux 内核 + GNU 工具链
│
├─ Debian 家族（dpkg / apt，.deb）
│  └─ Debian
│     ├─ Ubuntu
│     │  ├─ Linux Mint
│     │  ├─ Pop!_OS
│     │  ├─ elementary OS
│     │  ├─ Zorin OS
│     │  ├─ Kubuntu
│     │  ├─ Xubuntu
│     │  ├─ Lubuntu
│     │  └─ 其他 Ubuntu 衍生版
│     ├─ Kali Linux
│     ├─ Knoppix
│     └─ 其他 Debian 衍生版
│
├─ Red Hat / RPM 家族（rpm / dnf）
│  ├─ Red Hat Linux（历史源头）
│  │
│  └─ Fedora
│     └─ CentOS Stream
│        └─ RHEL
│           ├─ Rocky Linux
│           ├─ AlmaLinux
│           └─ Oracle Linux
│
├─ Arch 家族（pacman）
│  ├─ Arch Linux
│  ├─ Manjaro
│  ├─ EndeavourOS
│  └─ Garuda Linux
│
├─ SUSE 家族（zypper，.rpm）
│  ├─ openSUSE
│  │  ├─ openSUSE Leap
│  │  └─ openSUSE Tumbleweed
│  └─ SUSE Linux Enterprise
│
├─ Slackware 家族
│  ├─ Slackware
│  ├─ Slax
│  └─ Puppy Linux
│
└─ 独立发行版
   ├─ Gentoo（Portage / emerge）
   ├─ Alpine Linux（apk / OpenRC）
   ├─ NixOS（Nix）
   └─ Void Linux（xbps）
```

## Mermaind 图

```mermaid
graph TD
    K[Linux 内核 + GNU 工具链]

    %% Debian 家族
    K --> D[Debian<br/>dpkg / apt · .deb]
    D --> U[Ubuntu<br/>apt · .deb]
    U --> LM[Linux Mint]
    U --> POP[Pop!_OS]
    U --> ELEM[elementary OS]
    U --> ZOR[Zorin OS]
    U --> KUB[Kubuntu]
    U --> XUB[Xubuntu]
    U --> LUB[Lubuntu]
    D --> KALI[Kali Linux]
    D --> KNX[Knoppix]

    %% Red Hat / RPM 家族
    K --> RH[Red Hat Linux<br/>历史源头 · RPM]
    RH --> FED[Fedora<br/>社区上游]
    FED --> CS[CentOS Stream]
    CS --> RHEL[RHEL<br/>企业版]
    RHEL --> ROCKY[Rocky Linux]
    RHEL --> ALMA[AlmaLinux]
    RHEL --> ORACLE[Oracle Linux]

    %% Arch 家族
    K --> ARCH[Arch Linux<br/>pacman · 滚动更新]
    ARCH --> MANJ[Manjaro]
    ARCH --> EOS[EndeavourOS]
    ARCH --> GAR[Garuda Linux]

    %% SUSE 家族
    K --> SUSE[SUSE / openSUSE<br/>zypper · .rpm]
    SUSE --> LEAP[openSUSE Leap]
    SUSE --> TUM[openSUSE Tumbleweed]
    SUSE --> SLE[SUSE Linux Enterprise]

    %% Slackware 家族
    K --> SLACK[Slackware<br/>tar 包 · 传统保守]
    SLACK --> SLAXX[Slax]
    SLACK --> PUPPY[Puppy Linux]

    %% 独立谱系
    K --> GENTOO[Gentoo<br/>Portage / emerge · 源码编译]
    K --> ALPINE[Alpine Linux<br/>apk · OpenRC · 轻量]
    K --> NIX[NixOS<br/>Nix 声明式配置]
    K --> VOID[Void Linux<br/>xbps]
```

# 系统管理

## 服务管理 systemctl

- 开机启动

  ```bash
  # 设置开机启动
  sudo systemctl enable $APP

  # 禁用开机启动
  sudo systemctl disable $APP

  # 查看开机启动
  sudo systemctl is-enabled $APP
  ```

- 运行和停止

  ```bash
  # 运行应用
  sudo systemctl start $APP

  # 停止应用
  sudo systemctl stop $APP

  # 查看应用状态
  sudo systemctl status $APP
  ```

- 其它服务管理

  ```bash
  # 以超级权限执行命令（让普通用户变成root用户）
  sudo $COMMAND
  ```

## 用户管理 usermod

- 修改用户组

  ```bash
  sudo usermod -aG docker jerry
  ```

  - 默认情况下，只有 `root` 用户或使用 `sudo` 前缀才能运行某些命令，如 `docker`。将当前用户加入 `docker` 组以后，可以不使用 `sudo` 来执行 Docker 命令。
  - 修改用户组以后，需退出当前终端并注销系统重新登录，使用户组生效。如果不想注销，可以直接在终端中使用 `newgrp docker` 命令，这个命令会让你切换到新的组，并使更改立即生效。但关闭当前终端再进入时，还是会失效，除非注销重新登录。

- 其它用户管理命令

  ```bash
  # 查看当前用户
  whoami
  
  # 创建用户
  sudo useradd -m jerry
  
  # 设置密码
  sudo passwd jerry
  
  # 切换用户
  su - jerry
  
  # 将 jerry 添加到 sudo 组（重启会话生效）
  usermod -aG sudo jerry
  
  # 查看 sudo 用户组的用户
  getent group sudo
  ```

# FAQ

## 安装软件

- 优先使用 `apt` 或 `snap` 包管理器在线安装

- 其次官网下载 `.deb` 包至本地，使用 `apt` 安装

  ```shell
  cd ~/下载
  sudo apt install ./google-chrome-stable_current_amd64.deb
  ```

- 如果官网只有 `.tar.xz` 包
  - 解压安装包 `tar -xf <package_name>`
  - 根据 `README` 文件说明安装。

- 再次官网下载官方脚本至本地，使用 `sh` 运行安装脚本

- 再次，手动安装，以 Docker 为例
  - 更新软件包列表

    ```bash
    sudo apt update
    sudo apt upgrade -y
    ```

  - 安装依赖

    ```bash
    sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
    ```

  - 添加 Docker 官方 GPG 密钥

    ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
    ```

  - 添加 Docker 软件源

    ```bash
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```

  - 再次更新软件包列表，以确保新添加的 Docker 软件源已经包含在软件包列表中

    ```bash
    sudo apt update
    ```

  - 安装 Docker Engine

    ```bash
    sudo apt install -y docker-ce docker-ce-cli containerd.io
    ```

- 最后，使用 `dpkg` 离线安装本地 `deb` 包，手动处理依赖，手动更新升级。

## 查看系统信息

执行以下命令，生成报告文件 `system_config.txt`：

```bash
{
    echo "==================== 服务器硬件综合报告 ===================="
    echo "生成时间: $(date)"
    echo -e "\n[1] 系统与虚拟化平台"
    echo "主机名: $(hostname)"
    echo "操作系统: $(grep PRETTY_NAME /etc/os-release | cut -d= -f2 | tr -d '"')"
    echo "内核版本: $(uname -r)"
    echo "架构: $(uname -m)"
    echo "虚拟化类型: $(systemd-detect-virt 2>/dev/null || echo 'Unknown/Physical')"

    echo -e "\n[2] CPU 信息"
    echo "CPU 型号: $(grep "model name" /proc/cpuinfo | head -1 | cut -d: -f2 | xargs)"
    echo "物理核心数: $(grep "physical id" /proc/cpuinfo | sort -u | wc -l)"
    echo "逻辑核心数/线程数: $(nproc)"
    echo "CPU 频率: $(grep "cpu MHz" /proc/cpuinfo | head -1 | awk '{print $4" MHz"}')"

    echo -e "\n[3] 内存信息"
    free -h | awk 'NR==1{print "       "$0} NR==2{print "Total: "$2 " Used: "$3 " Free: "$4}'

    echo -e "\n[4] 磁盘与存储"
    echo "磁盘分区与大小:"
    lsblk -o NAME,SIZE,TYPE,MOUNTPOINT | grep -v loop
    echo -e "\n文件系统使用情况:"
    df -h --output=source,fstype,size,used,avail,pcent,target | grep -v tmpfs

    echo -e "\n[5] 网络信息"
    echo "网卡接口与IP地址:"
    ip -o addr show | awk '{print $2": "$4}' | grep -v "127.0.0.1"
    echo -e "\n网络带宽（需安装工具，此处显示网卡速率）:"
    for iface in $(ls /sys/class/net/ | grep -v lo); do
        speed=$(cat /sys/class/net/$iface/speed 2>/dev/null)
        [ -n "$speed" ] && echo "  $iface: ${speed}Mbps" || echo "  $iface: 未知/虚拟网卡"
    done

} > system_config.txt
```

查看报告文件：

```bash
cat system_config.txt
```

## 修改系统时区

如果在安装过程中选择了 `English`，需要在安装完成后手动修改系统时区。

- 查看当前系统时区

  ```bash
  timedatectl
  ```

- 修改当前系统时区

  ```bash
  sudo timedatectl set-timezone Asia/Shanghai
  ```

- 查看当前系统时间

  ```bash
  date
  ```

# 相关条目

- 发行版
  - [Ubuntu](ubuntu.md)
  - [Debian](debian.md)
- 包管理器
  - [dpkg](dpkg.md)
  - [apt](apt.md)
  - [snap](snap.md)
- [grud](grud.md)
