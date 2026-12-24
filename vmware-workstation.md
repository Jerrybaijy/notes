---
title: vmware-workstation
author: Jerry.Baijy
tags:
  - vm
  - vmware-workstation
---

# Overview

[**VMware Workstation**](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/17-0.html) 是一个[虚拟机平台](virtual-machine.md)。

> [VMware Workstation Pro 17.0 Docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/17-0.html)
>
> [VMware Workstation Pro 17.0 Docs/zh-cn](https://techdocs.broadcom.com/cn/zh-cn/vmware-cis/desktop-hypervisors/workstation-pro/17-0.html)



# Install

1. [官网下载 VMware Workstation Pro](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware%20Workstation%20Pro&freeDownloads=true)

    1. 登录 Broadcom

    2. 需要先点击 `Terms and Conditions` 打开协议页面，然后回到下载页面选中复选框才可下载。

        > [!CAUTION]
        >
        > 不要使用鼠标中键点击，要使用鼠标左键正常点击，否则无法选中复选框。

        <img src="assets/image-20261214052056883.png" alt="image-20261214052056883" style="zoom: 33%;" />

2. 主板最好开启 `CSM` 功能，否则 `Linux` 可能进不去系统。

3. 以下是从网上找的 VMware Workstation Pro 密钥
  - 15.5 秘钥：`YG5H2-ANZ0H-M8ERY-TXZZZ-YKRV8`
  - 17 秘钥：`MC60H-DWHD5-H80U9-6V85M-8280D`
  - 17.5.2 之后不再需要密钥即可正常使用

4. 设置客户机存储位置：`编辑` > `首选项` > `虚拟机默认存储位置`

# 汉化

从 25H2 开始，VMware Workstation 官方移除了对中文的支持，可以使用 [VMware-Workstation-Chinese-Localization](https://github.com/BoHe-dev/VMware-Workstation-Chinese-Localization)（已 fork 至[自己仓库](https://github.com/Jerrybaijy/VMware-Workstation-Chinese-Localization)）进行汉化。

> [Release & Docs](https://github.com/BoHe-dev/VMware-Workstation-Chinese-Localization/releases)

1. 完全退出 VMware（含任务栏托盘图标）
2. 双击 `一键安装中文.cmd`，如果弹出UAC 提示就点「是」
3. 启动 VMware

脚本会：找到安装目录 → 检查版本 → 校验文件 → 备份已有的 `messages\zh_CN` → 复制三个文件 → 在 `%APPDATA%\VMware\preferences.ini` 写入 `pref.locale = "zh_CN"`。

# 创建虚拟机

## 创建虚拟机

- `创建虚拟机` > `典型` > `稍后安装操作系统`

  <img src="assets/image-20250215041011255.png" alt="image-20250215041011255" style="zoom: 50%;" />

- 这里即使是 Win11 也不要选择 Win11，会给 U 盘的使用造成麻烦。

  <img src="assets/image-20250215041254403.png" alt="image-20250215041254403" style="zoom: 50%;" />

- 更改虚拟系统显示名称和存储位置

  <img src="assets/image-20231215171623920.png" alt="image-20231215171623920" style="zoom:50%;" />

- 配置磁盘空间（后期可增容）

  <img src="assets/image-20231215171802761.png" alt="image-20231215171802761" style="zoom: 67%;" />

- 如果最初选择了 `安装程序光盘映像文件`，在此处先取消勾选 `创建后开启此虚拟机`。

  <img src="assets/image-20250215035158300.png" alt="image-20250215035158300" style="zoom:50%;" />

- 点击 `完成`，至此完成客户机的创建。
- 使用 CD 或启动 U 盘安装系统。
- 安装 VMware Tools，重启客户机生效。

## CD 安装系统

- **挂载 ISO 镜像文件**：`编辑虚拟机设置` > `硬件` > `CD/DVD`

  <img src="assets/image-20250215043201031.png" alt="image-20250215043201031" style="zoom:50%;" />

- 进入固件选择 CD 启动
  - 下拉 `电源` 图标 > `打开电源时进入固件`
  - 选择代表 CD 的选项启动进入 CD 启动

    ![image-20231215172305532](assets/image-20231215172305532.png)

- 进入 CD 启动后，需要按任意键确认，否则会返回固件页面。

  <img src="assets/image-20250215035649268.png" alt="image-20250215035649268" style="zoom:50%;" />

- 正常分区、安装系统
- 系统安装完毕以后，需要关闭客户机，然后在设置里把 `CD` 切换至 `使用物理驱动器` > `自动选择`。

## U 盘安装系统

- **挂载 U 盘**
  - `编辑虚拟机设置` > `添加硬盘` > `NVMe` > `使用物理磁盘` > 设备选最后一个

    <img src="assets/image-20250215044323641.png" alt="image-20250215044323641" style="zoom:50%;" />

  - 如果使用物理磁盘报错，找到 `VMware.exe` 文件，右键属性，在 `兼容` 窗口勾选 `以管理员身份运行此程序`
  - `新添加的 U 盘` > `高级` > 勾选 `独立`，这样 U 盘不会被快照还原

- 进入 BIOS 选择 U 盘启动
  - `菜单栏` > `虚拟机` > `电源` > 打开电源时进入固件
  - 选择代表 U 盘的选项启动进入 U 盘启动

- 正常分区、安装系统
- 系统安装完毕以后，需要关闭客户机，然后在设置里把新添加的硬盘移除。

## 安装 macOS

### 安装方法

- 优先使用 [OC4VM](oc4vm.md) 方法安装，且 AMD 平台的宿主机只能使用此种方法。
- Intel 平台的宿主机还可以使用 [Unlocker](unlocker.md) 方法安装

### macOS 网络配置

创建 Mac 客户机时，网络的表现很诡异：

- 安装系统时，有时需要切换到 `仅主机模式` 或 `自定义模式`
- 安装完以后，有的系统可以切换回 `NAT 模式`，有的需要停留在 `仅主机模式`

#### 仅主机模式

1. 主机：`网络和 Internet` > `高级网络设置` > 选择主机在用的网络，如 `以太网` > `更多适配器选项` > `共享` > `允许其它网络用户通过此计算机的internet连接来连接` > `家庭网络连接` 选择 `VMware net1`；

    <img src="assets/image-20250114184028232.png" alt="image-20250114184028232" style="zoom:50%;" />

2. 虚拟机：`设置` > `网络适配器` > `仅主机模式：与主机共享的专用网络`；

    <img src="assets/image-20250114184318329.png" alt="image-20250114184318329" style="zoom:50%;" />

3. Mac 客户机网络选择 `以太网`

#### 自定义模式

1. 这是在设置了 `仅主机模式` 之后的实验，在安装 `Tahoe` 版本时成功联网了。

2. 虚拟机：`设置` > `网络适配器` > `自定义（U）：特定虚拟网络`；

    <img src="assets/image-20261208193733779.png" alt="image-20261208193733779" style="zoom:50%;" />

3. 这种模式在安装完系统以后，进入系统后无法联网，切换回 `NAT 模式` 又能联网了。

### macOS 快照

使用 OC4VM 创建的 macOS 虚拟机，需要在关机状态下拍摄及恢复快照。

```
全新系统
VMware Tools
1. 安装 VMware Tools
2. 授权
初始化设置
1. 清理程序扩展坞
2. 设置 Terminal：光标竖线、闪动光标，背景颜色，Zsh 启动脚本文件（弹出安装 Xcode CLT，带 Git）
3. 显示隐藏文件
4. 在访达边栏添加用户目录
5. 设置休眠
6. 墙纸
7. 桌面
8. 安装并登录 Chrome：默认浏览器，标签页页脚，取消启动时选择用户
安装 Xcode CLT
1. 自带 Git
设置 Git
1. 设置 Git 本身
2. 网页端登录 GitHub 和 GitLab
3. Git 登录 GitHub 和 GitLab
VS Code
1. 安装
2. 登录同步
3. 手动复制配置文件
4. 复制 Claude Code 的 CLAUDE.MD 和 skills
5. 测试 Claude Code 能连通
拉取 GA
1. 切换到 dev 分支
2. 添加到 VS Code 并信任
3. 验证 Claude Code 可以识别
WorkBuddy
1. 安装 python 依赖
2. 切换大模型为快速
GA
1. 登录生产 GA
2. 插件
3. skill使用方法
4. 跑通一次
```

# VMware Tools

[**VMware Tools**](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1/using-vmware-fusion/creating-virtual-machines/installing-and-using-vmware-tools.html) 是 VMware Workstation 的一组实用程序：

> [下载官方 VMware Tools](https://packages-prod.broadcom.com/tools/frozen/)

- **提升图形性能**：调整屏幕分辨率，全屏， 3D 加速。
- **更好的鼠标集成**：可以在虚拟机和主机之间无缝移动鼠标，而不需要点击或按键来捕获或释放鼠标指针。
- **文件共享**：支持拖放功能和剪贴板共享，可以在主机和虚拟机之间轻松复制、粘贴文本或文件。
- **时间同步**：自动将虚拟机的时钟与主机系统的时间同步。
- **性能增强**：包括磁盘和网络性能优化，提升虚拟机的整体运行效率。
- **虚拟机管理**：提供关机、重启和自动恢复等操作的改进，使虚拟机管理更加便捷。

## 在 Windows 中安装 VMware Tools

> [在 Windows 中安装 VMware Tools](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1/using-vmware-fusion/creating-virtual-machines/installing-and-using-vmware-tools/installing-or-upgrading-vmware-tools/manually-install-vmware-tools-on-windows.html)

### Windows 通用安装

- Windows 客户机系统已安装完成
- **挂载光驱**：
    - 点击虚拟机界面的 `虚拟机`，安装 VMware Tools，下方有提示
    - 新版 VMware 不再随软件自带 VMware Tools，需按官方提示[下载](https://packages-prod.broadcom.com/tools/frozen/)（个人网盘有备份）
    - 下载之后需把 iso 文件挂载到虚拟机光驱。
- 然后进客户机，我的电脑，光盘那个磁盘就是，双击安装
    - 如果客户机安装的是 Windows XP 系统
- 安装完成后把光驱设置回物理光驱

### 在 Windows XP 中的特殊情况

#### 3D 加速

- 对于 Windows XP 系统，安装完 VMware Tools 重启后，可能黑屏，需要关闭 3D 加速。
- `编辑虚拟机设置` > `硬件` > `显示` > 关闭 `加速 3D 图形`

#### 拖拽文件

在 Windows XP 中安装 VMware Tools 以后，不能在客户机和主机之间拖拽文件，但可以复制粘贴。

## 在 Linux 中安装 VMware Tools

> [在 Linux 中安装 VMware Tools](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1/using-vmware-fusion/creating-virtual-machines/installing-and-using-vmware-tools/installing-or-upgrading-vmware-tools.html)

### open-vm-tools

> [!WARNING]
>
> [某些版本的 Linux 并不支持此方法。VMware Tar Tool for Linux 虚拟机功能冻结在 10.3.10 版本，因此其中包含的 tar 工具（linux.iso）为 10.3.10，不会更新。](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1/using-vmware-fusion/creating-virtual-machines/installing-and-using-vmware-tools/installing-or-upgrading-vmware-tools/manually-install-vmware-tools-on-linux.html)

- 官方推荐 [open-vm-tools](https://github.com/vmware/open-vm-tools)

- 对于主流的 Linux 发行版，已经集成了 open-vm-tools 包。验证：

    ```bash
    apt list --installed | grep open-vm-tools
    # open-vm-tools-desktop/stable,now 2:12.5.0-2+deb13u1 amd64 [installed]
    # open-vm-tools/stable,now 2:12.5.0-2+deb13u1 amd64 [installed,automatic]
    ```

- 如果没有集成，可以通过命令行的方式安装 open-vm-tools。如 Debian 系：

    ```bash
    sudo apt update
    sudo apt install open-vm-tools open-vm-tools-desktop -y
    ```

- 重启系统生效

### Tar 包

- 此种方法是一种保留备份，无特殊情况不再使用。

- **挂载光驱**：点击虚拟机界面的 `虚拟机`，安装 VMware Tools

- **安装依赖**

    ```bash
    sudo apt update
    sudo apt install build-essential open-vm-tools-desktop linux-headers-$(uname -r)
    ```

- **解压 VMware Tools 安装包**

    ```bash
    cd /media/jerry/VMware\ Tools
    
    # 注意此处的 -C 为大写
    tar -zxvf VMwareTools-10.3.23-16594550.tar.gz -C /tmp
    ```

- **运行安装脚本**

    ```bash
    cd /tmp/vmware-tools-distrib
    sudo ./vmware-install.pl -d
    ```

- **重启系统**

    ```bash
    sudo reboot
    ```

## 在 macOS 中安装 VMware Tools

> [在 macOS 中安装 VMware Tools](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1/using-vmware-fusion/creating-virtual-machines/installing-and-using-vmware-tools/installing-or-upgrading-vmware-tools/manually-install-vmware-tools-on-macos.html)

`darwin.iso` 是 macOS 的 VMware Tools 安装镜像，可用于挂载到 VMware 的 CD 驱动器安装 VMware Tools。

[官方目录](https://packages-prod.broadcom.com/tools/frozen/darwin/)中有两个 `.iso` 文件，这两个都是 VMware Tools 的 macOS 安装镜像，主要区别在于适用的 [macOS 版本](macos.md#Versions)。

| ISO 文件          | 适用系统           | 说明            |
| ----------------- | ------------------ | --------------- |
| `darwin.iso`      | macOS 10.11 及以后 | 新版 macOS 使用 |
| `darwinPre15.iso` | macOS 10.10 及以前 | 旧版 OS X 使用  |

1. [下载官方 `darwin.iso`](https://packages-prod.broadcom.com/tools/frozen/darwin/darwin.iso)（网盘有备份）
3. Mac 客户机系统已安装完成，弹出客户机桌面右上角的光驱。
4. 将 VMware 光驱设置为 `darwin.iso`

  <img src="assets/image-20250114174953709.png" alt="image-20250114174953709" style="zoom:50%;" />

6. Mac 客户机自动弹出 VMware Tools 安装，双击安装并授权允许安装；安装完以后 Mac 客户机会重启。

7. 检查权限

    1. `设置` > `隐私与安全性` > `安全性`，底部是否出现 `已阻止使用来自开发者‘VMware, Inc.’的系统软件`
    2. `设置` > `隐私与安全性` > `完全磁盘访问权限`，打开 `vmware-tools-daemon`
    3. 如果遇到无法拖拽文件的现象，重开一下 `vmware-tools-daemon` 可能就好了。

8. 完成安装以后，将 VMware 光驱设置回 `物理驱动器`

  <img src="assets/image-20250114175502021.png" alt="image-20250114175502021" style="zoom:50%;" />

# 快捷键

<!-- prettier-ignore -->
| 操作 | 快捷键 |
| :---: | :---: |
| 释放鼠标 | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> |
| 打开任务管理器 | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Insert</kbd> |

# 共享宿主机文件

- 步骤如图

  <img src="assets/image-20231124132515149.png" alt="image-20231124132515149" style="zoom:50%;" />

  <img src="assets/image-20231124132617902.png" alt="image-20231124132617902" style="zoom:50%;" />

  <img src="assets/image-20231124132638232.png" alt="image-20231124132638232" style="zoom:50%;" />

- 确定直到完成，最后启动虚拟机在我的电脑里能看见（前提是必须安装 VMware Tools）。
- 设置完以后，为了防止客户机污染主机，应该在虚拟机将共享权限设为只读。

  <img src="assets/image-20231212235628124.png" alt="image-20231212235628124" style="zoom:50%;" />

# 网络设置

## 网络模式

- **桥接模式**：虚拟机作为独立设备连接连接互联网；可以在局域网内互相访问。
- **NAT 模式**：虚拟机通过宿主机的网络连接互联网；可以在局域网访问其它计算机，但不能被访问。
- **仅主机模式**：默认情况不能访问互联网；只能与宿主机进行网络通信。

## 访问谷歌

- 虚拟机网络适配器选择 `NAT 模式`

  <img src="assets/image-20250219190955471.png" alt="image-20250219190955471" style="zoom:50%;" />

- 主机代理软件开启 `网卡模式` 或 `TUN 模式`

  <img src="assets/image-20250219190817621.png" alt="image-20250219190817621" style="zoom: 67%;" />

  <img src="assets/image-20261107122502629.png" alt="image-20261107122502629" style="zoom: 38%;" />

- 开启 `网卡模式` 之后需要重启 `VMware`，或者重启代理软件。

# 移动虚拟机

## 移动方式

- 克隆虚拟机：不能克隆快照
- 复制虚拟机存储文件夹：可以复制快照

## 复制虚拟机

- 这种方式比克隆好，可以复制快照。
- 将虚拟机存储文件夹整体复制到其它文件夹下。
- 在左侧 `库` 的空白处，右键 > `打开` > 选择复制的虚拟机存储文件夹。

  <img src="assets/image-20250221210406682.png" alt="image-20250221210406682" style="zoom:50%;" />

- 得到和原来一模一样的虚拟机。

# 虚拟嵌套

- 当想在虚拟机 Windows11 中运行 Docker 时，涉及到虚拟嵌套。
- `编辑虚拟机设置` > `处理器` > 开启 `虚拟化 Interl VT-x/EPT 或 AMD-V/RVI(V)`

  <img src="assets/image-20250225120444161.png" alt="image-20250225120444161" style="zoom:50%;" />

- 如果主机未关闭 `基于虚拟化的安全性`，VMware 会报错。

  <img src="assets/image-20250225115608956.png" alt="image-20250225115608956" style="zoom:50%;" />

- 此时应在宿主机中关闭 [`基于虚拟化的安全性`](<windows.md#基于虚拟化的安全性（VBS）>)。
- 正常开启 CPU 虚拟化即可。

# FAQ

## 释放鼠标

新版 VMware 在默认情况下，当把鼠标移动到屏幕边缘时，鼠标会切换到宿主机系统，可以通过以下方式关闭该功能：

- `编辑` > `首选项` > `输入` > 取消 `自动抓取和取消抓取鼠标`
- 设置完以后，如果想切换到宿主机，应该按 `Ctrl + Alt` 键。

# 相关条目

- [OC4VM](oc4vm.md)：通过引导的方式，在 VMware 安装 MacOS 系统
- [Unlocker](unlocker.md)：通过向 VMware 打补丁的方式，在 VMware 安装 MacOS 系统
