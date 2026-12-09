---
title: qemu
author: Jerry.Baijy
tags:
  - vm
  - vmware-workstation
  - macos
---

# Overview

[**QEMU**](https://www.qemu.org/)（Quick Emulator）是一个**通用的开源机器模拟器与虚拟化器**，由 Fabrice Bellard 于 2003 年发起，采用 GPL 许可。它能让一台机器“扮演”另一台机器——无论是跑不同 CPU 架构的操作系统，还是在同一架构上开出接近原生性能的虚拟机，QEMU 都能胜任，也是今天 Linux 虚拟化生态里事实上的底层引擎 。

# Install

1. [官网下载安装包](https://www.qemu.org/download/)并安装
2. 把安装目录 `C:\Program Files\qemu` 加入[用户环境变量](windows.md#用户变量)

# 用途

[OC4VM](oc4vm.md) 会调用 qemu-img 将恢复镜像的格式由 `.dmg` 转换为 VMware 能直接用的 `.vmdk`。