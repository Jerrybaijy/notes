---
title: win-powershell
author: Jerry.Baijy
tags:
  - dev
  - shell
  - windows
---

# Overview

[**Windows PowerShell**](https://github.com/PowerShell/PowerShell) 是一个由 Microsoft 开发的工具，由命令行 shell、脚本语言和配置管理框架组成。

> [PowerShell Docs](https://learn.microsoft.com/zh-cn/powershell/)
>
> [PowerShell-Docs - GitHub](https://learn.microsoft.com/zh-cn/powershell/)

# Install

> [Install PowerShell](https://learn.microsoft.com/zh-cn/powershell/scripting/install/install-powershell)

# 脚本执行策略

## 解决方案

因为 Windows 出于安全考虑，默认禁止运行 `.ps1` 脚本。默认限制模式下会有如下错误：

```
iex : 无法加载文件 C:\Program Files\nodejs\npm.ps1，因为在此系统上禁止运行脚本。
```

以**管理员身份**运行 PowerShell，设置脚本的执行策略：允许运行本地的脚本，以及从网络下载的有可信数字签名的脚本。

```powershell
# 如果想临时允许
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
# 如果想长期允许
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## 相关命令

```powershell
# 查看当前实际生效的执行策略
Get-ExecutionPolicy
# 查看所有作用域的执行策略
Get-ExecutionPolicy -List

# 设置脚本执行策略
Set-ExecutionPolicy -ExecutionPolicy <execution-policy> -Scope <scope>
# e.g. 临时允许
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
# e.g. 长期允许
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## `ExecutionPolicy`

`ExecutionPolicy`（执行策略）参数用来指定 `.ps1` 脚本的执行策略。

|       值       |                          说明                          |
| :------------: | :----------------------------------------------------: |
|  `Undefined`   |              未定义，等同于 `Restricted`               |
|  `Restricted`  |    默认限制模式。禁止运行脚本，只能执行交互式命令。    |
|  `AllSigned`   |            所有脚本都必须必须有可信数字签名            |
| `RemoteSigned` | 本地脚本可以运行；从网络下载的脚本必须有可信数字签名。 |
| `Unrestricted` |     允许运行脚本，但从网络下载的脚本会有安全提示。     |
|    `Bypass`    |             不阻止脚本运行，也不显示警告。             |

## `Scope`

`Scope`（作用域）参数用于指定执行策略的作用域。

| 值 | 说明 |
|:-:|:-:|
| `MachinePolicy` | 由计算机组策略设置，通常不手动修改 |
| `UserPolicy` | 由用户组策略设置，通常不手动修改 |
| `Process` | 只对当前 PowerShell 进程生效，关闭 PowerShell 窗口后自动失效 |
| `CurrentUser` | 对当前用户生效 |
| `LocalMachine` | 对本机所有用户生效，通常需要管理员权限 |

# 在命令行中调用

对于所有 Shell 来说，PowerShell 可以作为一个可被调用的普通可执行程序

```bash
which powershell
# /c/WINDOWS/System32/WindowsPowerShell/v1.0/powershell
type powershell
# powershell is /c/WINDOWS/System32/WindowsPowerShell/v1.0/powershell
```

在所有 Shell 中都可以启动一个新的 PowerShell 进程来执行引号内的 PowerShell 命令

```bash
powershell -Command ’<powershell-command>‘
# e.g.
powershell -Command 'Write-Host "Hello World!"'
```

# FAQ
