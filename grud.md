---
title: grud
author: Jerry.Baijy
tags:
  - dev
  - bootloader
  - linux
---

# Overview

[**GRUB**](https://www.gnu.org/software/grub/)（GRand Unified Bootloader）是一个 bootloader（引导加载程序），通常用于 Linux 系统，它的主要功能是引导操作系统的启动。GRUB 支持多种操作系统的启动，因此它常常被用于在同一台计算机上安装多个操作系统的场景。它的工作方式是先加载引导程序到内存，然后让用户选择需要启动的操作系统或内核。

> [Docs](https://www.gnu.org/software/grub/grub-documentation.html)
>
> - [Doc - user](https://www.gnu.org/software/grub/manual/grub/)
> - [Doc - dev](https://www.gnu.org/software/grub/manual/grub-dev/)

GRUB 的主要特点包括：

- **加载操作系统**：当计算机开机时，GRUB 会被加载，它会读取配置文件，显示操作系统的选择菜单，并将控制权转交给选择的操作系统。
- **多重引导支持**：GRUB 允许你安装并选择不同的操作系统，例如 Windows、各种 Linux 发行版、甚至是其他的类 Unix 系统。
- **内核加载**：GRUB 可以加载 Linux 内核，并将内核与根文件系统（root filesystem）一起加载到内存中。
- **灵活的配置**：GRUB 的配置文件通常是 `grub.cfg`，它包含了启动项和内核加载的配置。用户可以通过编辑这个配置文件来增加或修改启动选项。
- **支持多种文件系统**：GRUB 能够从多种文件系统中加载引导文件，包括 ext4、Btrfs、FAT、NTFS 等。
- **命令行界面**：GRUB 提供了一个命令行界面，用户可以在启动过程中输入命令进行故障排查或引导特定内核。
- **图形和文本模式**：GRUB 支持图形模式和文本模式，你可以选择不同的显示风格，增强用户体验。
- **支持内核参数**：GRUB 允许在启动时向内核传递参数，这对于调整内核的行为（例如调整内存、处理器参数等）非常有用。
- **链式引导**：GRUB 可以与其他引导程序配合使用，如 Windows 的引导程序，它会调用其他引导程序来启动相应的操作系统。

GRUB 的工作过程大致如下：

- BIOS 或 UEFI 启动时，GRUB 作为引导加载程序被加载到内存中。
- GRUB 读取配置文件（通常位于 `/boot/grub/grub.cfg`）并显示启动菜单。
- 用户从菜单中选择一个操作系统或内核进行启动。
- GRUB 将控制权交给选定的操作系统或内核，完成引导过程。

# GRUB 修复

- U 盘启动，进入 Live USB 环境。

- 查询每个分区的文件系统类型，进而确认 `根分区` 和 `EFI 分区` 路径

    ```bash
    lsblk -f
    ```

      <img src="assets/image-20250217041113536.png" alt="image-20250217041113536" style="zoom:50%;" />

- **挂载分区并修复 GRUB**

    ```bash
    # 挂载 Linux 根分区（文件类型为 EXT4）
    sudo mount /dev/nvme0n1p6 /mnt
    
    # 挂载 EFI 分区（文件类型为 FAT32）
    sudo mount /dev/nvme0n1p1 /mnt/boot/efi
    
    # 挂载虚拟文件系统
    sudo mount --bind /dev /mnt/dev
    sudo mount --bind /proc /mnt/proc
    sudo mount --bind /sys /mnt/sys
    
    # 使用 chroot 进入已经挂载的 Linux 系统
    sudo chroot /mnt
    
    # 手动挂载 EFI 变量文件系统
    mount -t efivarfs efivarfs /sys/firmware/efi/efivars
    
    # 重新安装 GRUB 并更新（nvme0n1 为 NVMe 硬盘，就是系统所在的硬盘）
    grub-install /dev/nvme0n1
    update-grub
    
    # 退出 chroot 并重启
    exit
    sudo reboot
    
    # 重启后即可进入 Ubuntu 系统，但没有 Windows Boot Manager
    ```

- 修复 GRUB 后，Windows 的引导程序 `Windows Boot Manager` 会消失

- Ubuntu 默认禁用 `os-prober`（用于探测其他操作系统），需手动启用

    ```bash
    # 编辑 GRUB 配置文件
    sudo nano /etc/default/grub
    
    # 添加如下，取消禁用
    GRUB_DISABLE_OS_PROBER=false
    
    # 修改如下，显示启动菜单
    GRUB_TIMEOUT_STYLE=menu
    
    # 更新并重启
    sudo update-grub
    sudo reboot
    ```

- 重启后可在启动菜单里看见 `Windows Boot Manager`

- 从 `Windows Boot Manager` 进入 Windows 以后，Windows 会自动修复。

# GRUB 菜单

## GRUB 默认菜单

- GRUB 默认说明

    ```
    # 启动 Ubuntu
    Ubuntu
    
    # 选择 Ubuntu 其它内核
    Advanced options for Ubuntu
    
    # 启动内存检测
    Memory test (memtest86+x64.efi)
    Memory test (memtest86+x64.efi, serial console)
    
    # 启动 Windows 引导加载程序
    Windows Boot Manager (ondev/nvme0n1p1) # 启动 Windows
    
    # 进入固件
    UEFI Firmware Settings
    ```

## GRUB 设置

- 打开 GRUB 配置文件

    ```bash
    sudo nano /etc/defualt/grub
    ```

- 修改

    ![image-20250215022232841](assets/image-20250215022232841.png)

    ```bash
    # 默认启动项为 Windows（第一项为0）
    GRUB_DEFAULT=4
    
    # GRUB 菜单倒计时
    GRUB_TIMEOUT=3
    ```

- 更新 GRUB 配置并重启

    ```bash
    sudo update-grub
    sudo reboot
    ```

- 系统倒计时3秒后自动进入 Windows 系统。