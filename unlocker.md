---
title: unlocker
author: Jerry.Baijy
tags:
  - vm
  - vmware-workstation
  - macos
---

# Overview

[**Unlocker**](https://github.com/DrDonk/unlocker) 是 [DrDonk](https://github.com/DrDonk) 维护的一个开源项目，可用于通过 [VMware Workstation/Player](vmware-workstation.md) 启动一个基于 **Intel** 芯片的 [macOS](macos.md) 虚拟机。

它的作用是为 [VMware Workstation/Player](vmware-workstation.md) **打补丁**，以解锁 VMware 中被禁用（仅在苹果硬件上的 Fusion/ESXi 才开放）的 macOS 客户机支持，让你能在非苹果电脑的虚拟机里创建并安装 macOS 系统。

Unlocker 主要针对 **Intel** 平台的宿主机，AMD 平台的宿主机则需用 [OC4VM](oc4vm.md)。

> [!CAUTION]
>
> VMware 升级后补丁会失效：新版 VMware 会覆盖被修改的文件，需要重新运行 unlock 程序再次打补丁

# Install

[下载 Unlocker](https://github.com/DrDonk/unlocker/releases)，解压后无需安装。

# Quickstart

1. 由于 VMware 不自带 macOS 系统选项，所以先要执行 `unlocker.exe` 为 VMware 打补丁。

    - [下载 Unlocker](https://github.com/DrDonk/unlocker/releases)（网盘中有备份）。
    - 安装及破解完成以后，关闭科学上网，将 VMware 进程全部结束（注意会自动启动），管理员运行 `unlocker.exe` 文件，读取完成以后，虚拟机系统选项即可看见 macOS 系统选项。

2. 准备

    1. 关闭科学上网

    2. 将 VMware 进程全部结束（注意会自动启动）

3. 以管理员身份运行 `unlocker/windows/unlocker.exe` 文件打补丁

4. 以管理员身份运行 `unlocker/windows/check.exe` 文件检查补丁生效，`Patched`。

    ```
    WMware is installed at: C: \Program Files (x86) \WMware\WMware Workstation\
    VMware version: 17.6.2.24409262
    Patch Status: Patched (1)
    SHA256: 8cd721e13ef3ccca38790631cf0a64ab09e994a20b2374c863e3766625405978
    Patch Status: Patched (1)
    SHA256: d69f0d278dc83ble27da9cefcaea5dd77f03elf6a783d946d4db62d78d0a7a57
    Patch Status: Patched (1)
    SHA256: c68eaccf9c08d089c126b43febc51a18e07c8cb9a8302fb311b748b88411353a
    Patch Status: Patched (1)
    SHA256: e4e6fa860fa594a51471b1f3587b24c8466ecfb7e642a31d8a37bc21d3abd5a2
    ```

5. 补丁生效以后，选择客户机操作系统时会出现 `Apple macOS` 选项

    <img src="assets/image-20261214033638440.png" alt="image-20261214033638440" style="zoom: 80%;" />

6. 注意内存至少为 3G；进入虚拟机，开始做系统；

7. 将 macOS 镜像挂载到虚拟机 CD 光驱，正常装系统。

8. 选完语言不要点继续，在空白处单击，客户机屏幕上方给虚拟机分区：`实用工具` > `磁盘工具` > 选择 VM 开头的磁盘 > `抹掉`。

9. `关闭磁盘工具` > `继续`；正常安系统，等进度条走完，开始配置电脑。

10. [网络配置](<vmware-workstation.md#macOS 网络配置>)

11. 如果网络配置成功，则系统可以继续配置，直到进入系统正式界面。

12. [安装 VMware Tools](<vmware-workstation.md#在 macOS 中安装 VMware Tools>)，`unlocker/iso/` 自带 VMware Tools 安装镜像。

13. [设置快照](<vmware-workstation.md#macOS 快照>)

14. 注意：升级 VMware 时会覆盖掉 unlocker 的补丁，需要重新打补丁。

15. 如果需要取消补丁，恢复 VMware Workstation 默认状态，需执行 `unlocker/windows/relock.exe` 文件。

# 相关条目

- [BDisp/unlocker](https://github.com/BDisp/unlocker)：另一个 unlocker