---
title: cli
author: Jerry.Baijy
tags:
  - dev
  - computer
  - 交互工具
  - cli
---

# Overview

**CLI**（**C**ommand **L**ine **I**nterface，命令行界面），是一种通过输入文本命令与计算机或软件交互的方式。与 [**GUI**](computer.md#GUI)（图形用户界面）不同，CLI 主要依赖键盘输入命令行指令，而不是鼠标点击操作。

## **CLI 的特点**

- **高效性**：比 GUI 快速，适用于自动化任务。
- **可编写脚本**：CLI 命令可以编写成脚本，自动化执行任务。
- **资源占用低**：比 GUI 需要的计算资源更少。
- **远程操作**：可以通过 SSH 远程管理服务器。
- **精准控制**：提供更细粒度的操作能力。

## CLI 实例

- **Windows** ：CMD、[PowerShell](powershell.md)、[Windows Terminal](windows-terminal.md) 和 Git Bash
- **Linux / macOS**：Terminal

## CLI 常识

在命令行界面有以下常识和快捷键：

- **大小写**：命令中的大小写不敏感（Windows 中的文件名敏感）
- **`$`**：行首的 `$` 表示终端正在等待输入命令
- **跨行输入**：行尾使用 `\`
- **多条命令**：以 `;` 隔开

# Shortcut Keys

<!-- prettier-ignore -->

| 操作 | 快捷键 |
| :---: | :---: |
| ==光标== |  |
| 将光标移动到行首 | <kbd>Home</kbd> \| <kbd>Ctrl</kbd> + <kbd>A</kbd> |
| 将光标移动到行尾 | <kbd>End</kbd> \| <kbd>Ctrl</kbd> + <kbd>E</kbd> |
| ==退出== |  |
| 强制从输出中退出 | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| 退出系统 | `exit` \| <kbd>Ctrl</kbd> + <kbd>D</kbd> |
| ==复制粘贴== |  |
| 复制 | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd> |
| 粘贴 | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>V</kbd> |
| ==删除== |  |
| 删除光标到行首的内容 | <kbd>Ctrl</kbd> + <kbd>U</kbd> |
| 删除光标到行尾的内容 | <kbd>Ctrl</kbd> + <kbd>K</kbd> |
| ==其它== |  |
| 向上/下翻一条命令 | <kbd>↑</kbd> \| <kbd>↓</kbd> |

# CLI 命令工具

**CLI 命令工具**，性质等同于 shell 中的 [utility](shell.md#Utility)。

## 命令来源

CLI 中的命令工具来自于3个方面：

- Shell
- 系统工具
- 用户自装的 CLI 程序

## 命令归属

在记笔记时，CLI [utility](shell.md#Utility) 可能来自多个来源，应该将命令记录在最基础的来源上，以便形成递归式管理。应按照以下优先级记录：

**关于命令**：

1. Shell 命令
    1. [POSIX](shell.md#POSIX) 中的 [Standard Utility](<shell.md#Standard Utility>) 优先记录在 [POSIX Standard Utilities](<shell.md#POSIX Standard Utilities>) 中
    2. 具体 shell 扩展的  utility  记录在具体 shell 中
2. 系统提供的外部  utility
    1. 大部分命令记录在 [Debian Utilitis](<debian.md#Utilities>) 中
    2. 有独立项目的（如 [`curl`](curl.md)），记录在独立笔记中。
    3. 具体 Linux 发行版特有的  utility  记录在具体 Linux 发行版中
    4. macOS 特有的  utility 记录在 macOS 中

**关于其它问题**：

1. 通用 Unix 问题优先记录在 [Unix](unix.md) 中
2. 通用 Linux 问题记录在 [Linux](linux.md) 中
3. 具体问题记录在具体笔记中

# 相关条目

- [命令提示符](unix.md#命令提示符)
