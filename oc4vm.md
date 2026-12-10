---
title: oc4vm
author: Jerry.Baijy
tags:
  - vm
  - vmware-workstation
  - macos
---

# Overview

[**OC4VM**](https://github.com/DrDonk/OC4VM)（OpenCore for VMware），是开发者 DrDonk 维护的一个开源项目，核心定位是——在 VMware Fusion / Workstation 里跑 [macOS](macos.md) 虚拟机的一套 OpenCore 引导方案。它不是虚拟机软件本身，而是一份打包好的“引导盘 + 模板 + 工具 + 配置”，让你不用给 VMware 打 [Unlocker](unlocker.md) 补丁，就能开 macOS 客户机。

> [Docs](https://github.com/DrDonk/OC4VM/wiki)

# Install

1. [下载 OC4VM](https://github.com/DrDonk/OC4VM/releases)并解压

# Quickstart

1. [下载 OC4VM](https://github.com/DrDonk/OC4VM/releases)并解压

2. **复制模板**：把 OC4VM 解压包里 `oc4vm/vmware/amd` 整个目录复制到虚拟机根目录，比如 `D:\virtual-machine\vmware\macos`。

3. **导入虚拟机**：`文件` > `打开`，选中 `D:\virtual-machine\vmware\macos\amd\macos.vmx`

4. 如果使用**完整镜像**，需要使用 [macos-iso-builder](macos-iso-builder.md) 构建并下载镜像。

5. 如果使用**恢复镜像**，需要使用 OC4VM 下载镜像并转换镜像格式。

    1. 双击运行 `tools/windows/recoveryOS.exe`

    2. 下载 `.dwg` 格式的 macOS 恢复镜像

        > [!TIP]
        >
        > [OC4VM 作者建议使用 Sonoma 或 Sequoia 版本，OC4VM 对 Tahoe 的支持将有限。](https://github.com/DrDonk/OC4VM/wiki/Tahoe-Limitations)
        >
        > Sequoia 体验最流畅

    3. 下载完成选择 `VMware VMDK`，它会调用 qemu-img 将恢复镜像的格式由 `.dmg` 转换为 VMware 能直接用的 `.vmdk`。（需提前安装 [QEMU](qemu.md)）

    4. 转换完成后，这个目录里会有三个文件：

        | 文件                | 说明                            |
        | ------------------- | ------------------------------- |
        | `sequoia.dmg`       | 从 Apple 下载的原始恢复镜像     |
        | `sequoia.chunklist` | 校验清单                        |
        | `sequoia.vmdk`      | 转换出来的、VMware 要用的恢复盘 |

6. **虚拟机设置**：

    1. **内存**：32G
    2. **CPU**：2*4（不要使用1个 CPU，否则无法进入恢复系统）
    3. **挂载完整镜像**：
        1. 如果使用**完整镜像**，需要将下载的 iso 完整镜像挂载到虚拟机 CD 光驱。
        2. `CD/DVD(SATA)` > 勾选 `启动时连接` > `使用 ISO 映像文件` > 选择 `macOS_Sequoia_15.8.3.iso`
    4. **挂载恢复镜像**：
        1. 如果使用**恢复镜像**，需要向虚拟机添加 `sequoia.vmdk` 虚拟磁盘。
        2. `添加` > `硬盘` > `SATA` > `使用现有虚拟磁盘` > 选中刚生成的 `sequoia.vmdk`，弹出转换提示随便选、**别点 Cancel**
    5. [网络配置](<vmware-workstation.md#Mac 网络配置>)

7. **安装 macOS**

    1. 如果是**完整镜像**，正常离线安装系统。

    2. 如果是**恢复镜像**，启动后选 `macOS Base System`，进 Recovery 后走 `重新安装 macOS`，联网把完整系统装到虚拟硬盘上。

    3. OC4VM 模板中已经设置了硬盘，不需要重新抹掉硬盘，直接选择 `Macintosh HD` 安装即可。

        <img src="assets/image-20261209214959994.png" alt="image-20261209214959994" style="zoom:50%;" />

    4. 开始安装后，虚拟机会自动重启数次

8. **解除挂载**

    1. 关闭虚拟机

    2. 如果使用**完整镜像**，可以解除虚拟机 CD 光驱挂载的 iso 完整镜像，设置为 `使用物理驱动器`，并取消 `启动时连接`。

    3. 如果使用**恢复镜像**，可以移除 `sequoia.vmdk` 虚拟磁盘。

        <img src="assets/image-20261209220344036.png" alt="image-20261209220344036" style="zoom:50%;" />

9. **安装 VMware Tools**

    1. 在 `访达` 的侧边栏中有 `OPENCORE`，是 OC4VM 的工具
    2. `OC4VM/iso/darwin.iso` 即 VMware Tools，双击即可正常安装。
    3. [设置权限同 macOS 通用安装方法](<vmware-workstation.md#在 macOS 中安装 VMware Tools>)

10. [设置快照](<vmware-workstation.md#macOS 快照>)

# Darwin

Darwin 是 macOS 的 VMware Tools 安装镜像，可用于挂载到 VMware 的 CD 驱动器安装 VMware Tools。

在 `oc4vm/iso/` 目录中有两个 ISO 文件，这两个都是 VMware Tools 的 macOS 安装镜像，但主要区别在于适用的 [macOS 版本](macos.md#Versions)。

| ISO 文件          | 适用系统           | 说明            |
| ----------------- | ------------------ | --------------- |
| `darwin.iso`      | macOS 10.11 及以后 | 新版 macOS 使用 |
| `darwinPre15.iso` | macOS 10.10 及以前 | 旧版 OS X 使用  |

# 版本说明

使用 OC4VM 方式在 VMware 中安装的 macOS 虚拟机，各个版本体验不同。

## Sequoia

体验最流畅，OC4VM 作者使用此版本演示。

## Tahoe

安装期间，鼠标会很卡顿，正式进入系统以后会改善。