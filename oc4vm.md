---
title: oc4vm
author: Jerry.Baijy
tags:
  - dev
  - software
  - vm
  - macos
---

# Overview

[OC4VM](https://github.com/DrDonk/OC4VM)（OpenCore for VMware），是开发者 DrDonk 维护的一个开源项目，核心定位是——**在 VMware Fusion / Workstation 里跑 Intel 版 macOS 虚拟机的一套 OpenCore 引导方案**。它不是虚拟机软件本身，而是一份打包好的“引导盘 + 模板 + 工具 + 配置”，让你不用给 VMware 打 Unlocker 补丁，就能开 macOS 客户机。

本质是一个 OpenCore 引导盘 + VMware 虚拟机模板，通过 OpenCore 在客户机里打补丁绕过虚拟化软件的限制，相当于在 VMware 里造了一台"黑苹果"。官方明确写着——**它是 Unlocker 的替代品，且不修改 VMware 任何程序文件**。

# Install

1. [下载 OC4VM](https://github.com/DrDonk/OC4VM/releases)并解压