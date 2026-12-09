---
title: unlocker
author: Jerry.Baijy
tags:
  - vm
  - vmware-workstation
  - macos
---

# Overview

[**Unlocker**](https://github.com/DrDonk/unlocker) 是一个为 [VMware Workstation / Player](vmware-workstation.md) 打补丁的开源工具，作用是解锁 VMware 中被禁用（仅在苹果硬件上的 Fusion/ESXi 才开放）的 macOS 客户机支持，让你能在非苹果电脑的虚拟机里创建并安装 macOS 系统。

Unlocker 原本主要针对 Intel 平台，AMD 平台的宿主机则需用 [OC4VM](oc4vm.md)。

> [!CAUTION]
>
> VMware 升级后补丁会失效：新版 VMware 会覆盖被修改的文件，需要重新运行 unlock 程序再次打补丁

# Install

[下载 Unlocker](https://github.com/DrDonk/unlocker/releases)，解压后无需安装。

# Quickstart

1. 注意：升级 VMware 时会覆盖掉 unlocker 打的补丁

2. 由于 VMware 不自带 macOS 系统选项，所以先要添加 `unlocker.exe` 文件。

    - [下载 Unlocker](https://github.com/DrDonk/unlocker/releases)（网盘中有备份）。
    - 安装及破解完成以后，关闭科学上网，将 VMware 进程全部结束（注意会自动启动），管理员运行 `unlocker.exe` 文件，读取完成以后，虚拟机系统选项即可看见 macOS 系统选项。

3. `典型安装` > `安装程序光盘映像文件` > `所有文件` > 选择 macOS 的 `.cdr` 文件 > 下一步；

    <img src="assets/image-20231124125842980.png" alt="image-20231124125842980" style="zoom:50%;" />

4. 选择 `Apple macOS`，版本号为系统的版本号；

    <img src="assets/image-20231124131216340.png" alt="image-20231124131216340" style="zoom:50%;" />

5. 注意内存至少为 3G；进入虚拟机，开始做系统；

6. 选完语言不要点继续，在空白处单击，客户机屏幕上方给虚拟机分区：`实用工具` > `磁盘工具` > 选择 VM 开头的磁盘 > `抹掉`；

7. `关闭磁盘工具` > `继续`；正常安系统，等进度条走完，开始配置电脑。

8. [网络配置](<vmware-workstation.md#Mac 网络配置>)

9. 如果网络配置成功，则系统可以继续配置，直到进入系统正式界面。

10. [安装 VMware Tools](<vmware-workstation.md#在 macOS 中安装 VMware Tools>)

11. [设置快照](<vmware-workstation.md#macOS 快照>)