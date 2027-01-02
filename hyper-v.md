---
title: hyper-v
author: Jerry.Baijy
tags:
  - dev
  - software
  - vm
  - windows
---

# Overview

[**Hyper-V**](https://learn.microsoft.com/zh-cn/windows-server/virtualization/hyper-v/overview) 是微软内置于 Windows 系统的[虚拟机平台](virtual-machine.md)。

> [Hyper-v Docs](https://learn.microsoft.com/zh-cn/windows-server/virtualization/hyper-v/)

Windows 系统开启 Hyper-V 之后，无论是 Windows 系统本身，还是 WSL，都运行在 Hyper-V 平台上。

Hyper-V 在[嵌套虚拟化](virtuala-machine.md#嵌套虚拟化)方面较好，否则其它场景，目前主要使用 [Vmware Workstation](vmware-workstation.md)。

# Install

> [安装 Hyper-V](https://learn.microsoft.com/zh-cn/windows-server/virtualization/hyper-v/get-started/install-hyper-v?tabs=gui&pivots=windows)

## 前提条件

- 无法在 Windows 家庭版上安装 Hyper-V
- [开启 CPU 虚拟化](<windows.md#开启 CPU 虚拟化>)

## 安装 Hyper-V

- 在[启用或关闭 Windows 功能](<windows.md#启用或关闭 Windows 功能>)中开启 `Hyper-V`

    <img src="assets/image-20260606162743215.png" alt="image-20260606162743215" style="zoom: 67%;" />

- 重启计算机生效。

- 重启后在开始菜单搜索“Hyper-V”，会出现如下图标：

    - Hyper-V 管理器
    - Hyper-V 快速创建

# 创建虚拟机

> [在 Hyper-V 中创建虚拟机](https://learn.microsoft.com/zh-cn/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v?tabs=hyper-v-manager)

- `新建` > `虚拟机`

    <img src="assets/image-20260608054451586.png" alt="image-20260608054451586" style="zoom: 40%;" />

- `指定代数`：Windows11 系统选择 `第二代`

    <img src="assets/image-20260608054616141.png" alt="image-20260608054616141" style="zoom: 50%;" />

- `配置网络` 选择 `Default Switch`

    <img src="assets/image-20260608054800981.png" alt="image-20260608054800981" style="zoom:50%;" />

- 将 CD 驱动器设置为系统映像文件

    <img src="assets/image-20260608054938886.png" alt="image-20260608054938886" style="zoom:50%;" />

- 如果想安装的不是 Windows 系统，需要将模板切换至 `Microsoft UEFI 证书颁发机构`

    <img src="assets/image-20261231171817583.png" alt="image-20261231171817583" style="zoom: 33%;" />

- 如果是 Windows11 系统，需开启虚拟机 TPM

    <img src="assets/image-20260608055229168.png" alt="image-20260608055229168" style="zoom:33%;" />

- 安装客户机操作系统

- 如果是 Windows 系统，开机密码应该是微软账户的密码，而不是常规的 PIN 码。

- 开启增强会话

- 将 CD 驱动器设置为无

# 增强会话

## 增强会话

[**增强会话**](https://learn.microsoft.com/zh-cn/windows-server/virtualization/hyper-v/enhanced-session-mode)功能类似于 [VMware Tools](<vmware-workstation.md#VMware Tools>)，可以：

- 全屏
- 与宿主机共享剪贴板。**不能**拖拽文件。

## 开启增强会话

> [!CAUTION]
>
> 以下是 Windows 虚拟机的开启方法，不支持 Linux。
>
> Linux 会比较麻烦，没弄明白。

### 宿主机

以管理员身份运行 PowerShell：

```powershell
# 查看状态
Get-VMHost | fl -Property EnableEnhancedSessionMode # 返回 `True` 代表主机策略已开
# 开启
Set-VMHost -EnableEnhancedSessionMode $True
```

### Hyper-V

1. 打开 Hyper-V 管理器，左侧选中主机名 → 右侧点 `Hyper-V 设置`

    <img src="assets/image-20261231180142515.png" alt="image-20261231180142515" style="zoom: 33%;" />

2. 服务器 → 增强会话模式策略：勾选 `允许增强会话模式`（全局允许）

    <img src="assets/image-20261231180305304.png" alt="image-20261231180305304" style="zoom: 50%;" />

3. 用户 → 增强会话模式：勾选 `使用增强会话模式`（当前用户）

    <img src="assets/image-20261231180515377.png" alt="image-20261231180515377" style="zoom:50%;" />

### 客户机

- `客户机` > `查看` > `增强会话`

    <img src="assets/image-20261231181838322.png" alt="image-20261231181838322" style="zoom:50%;" />

- 如果是 Windows 虚拟机，需要[关闭 Windows Hello 功能](<windows.md#Windows Hello>)，否则无法输入进入系统的密码。

# 嵌套虚拟化

- 此方法适用于开启 Hyper-V 的[嵌套虚拟化](virtuala-machine.md#嵌套虚拟化)。

- 在开启该功能前，目标虚拟机必须处于**关机**状态，且只能在 CLI 中开启。

- 在**宿主机**以**管理员**身份打开 PowerShell

- 开启虚拟机嵌套虚拟化

    ```powershell
    Set-VMProcessor -VMName "<vm-name>" -ExposeVirtualizationExtensions $true
    # e.g.
    Set-VMProcessor -VMName "win11" -ExposeVirtualizationExtensions $true
    ```

- 查看虚拟机嵌套虚拟化状态

    ```powershell
    Get-VMProcessor -VMName "<vm-name>" | Select-Object VMName, ExposeVirtualizationExtensions
    # e.g.
    Get-VMProcessor -VMName "win11" | Select-Object VMName, ExposeVirtualizationExtensions
    ```

    ```
    # 如果输出结果中名为 Win11 的虚拟机的 ExposeVirtualizationExtensions 显示为 True，说明已经成功透传。
    
    VMName ExposeVirtualizationExtensions
    ------ ------------------------------
    Win11                            True
    ```

- 重新开启虚拟机，即可在虚拟机中[查看已开启虚拟化](<windows.md#开启 CPU 虚拟化>)。

- 以此类推，这种方法可以无限嵌套。

# FAQ

## 全部虚拟机

```
# debian-desktop
ssh jerry@172.21.109.70

# debian-server
ssh jerry@172.21.109.208
```