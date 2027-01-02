---
title: virtual-machine
author: Jerry.Baijy
tags:
  - dev
  - software
  - vm
---

# 名词解释

- **宿主机**：指物理机的系统
- **客户机**：指虚拟机的系统
- **虚拟机**：指虚拟机平台，如 `Vmware workstation`

# 虚拟机平台

- [Vmware Workstation](vmware-workstation.md)
- [Hyper-V](hyper-v.md)
- [QEMU](qemu.md)
- [Docker](docker.md)
- [Proxmox VE](https://www.proxmox.com/)
- [VirtualBox](https://www.virtualbox.org/)

# 嵌套虚拟化

**嵌套虚拟化**是指想在虚拟机中再运行虚拟机（如 Docker）。

嵌套虚拟化的基本条件是在虚拟机中[开启 CPU 虚拟化](<windows.md#开启 CPU 虚拟化>)，对于不同虚拟机平台：

- 开启方法不同
- 额外条件也不同
- 条件允许时应优先使用 [Hyper-V](hyper-v.md#嵌套虚拟化)