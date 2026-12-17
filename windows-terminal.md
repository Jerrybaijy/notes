---
title: win-terminal
author: Jerry.Baijy
tags:
  - dev
  - software
  - windows
  - terminal
---

# Overview

[**Windows Terminal**](https://apps.microsoft.com/detail/9n0dx20hk701) 是 Microsoft 开发的终端集合工具。

> [Windows Terminal Docs](https://learn.microsoft.com/zh-cn/windows/terminal/)

# Install

Microsoft Store 安装

# Config

- 下拉菜单中进入设置
- 左下角打开 JSON 文件，用 VS Code 编辑
- `notes` 笔记中有配置文件
- 主题：针对 Windows Terminal 全局
- 配色方案：针对各个窗口

## 配置备份

```json
{
  // ---------------- Windows Terminal 全局设置 ----------------

  // 帮助文档
  "$help": "https://aka.ms/terminal-documentation",
  // 验证设置有效性的架构定义
  "$schema": "https://aka.ms/terminal-profiles-schema",

  "theme": "system", // 主题设置：light、dark 或 system
  "themes": [], // 自定义主题
  "schemes": [], // 自定义配色方案

  "copyFormatting": "none", // 复制时的格式
  "copyOnSelect": false, // 选择时是否自动复制到剪贴板

  // 启动终端时的默认配置文件 GUID（当前对应 Git Bash）
  "defaultProfile": "{2ece5bfe-50ed-5f3a-ab87-5cd4baafed2b}",
  // 启动终端时窗口状态
  "launchMode": "maximized", // 启动时窗口最大化
  // 新建窗口时的行为
  "windowingBehavior": "useAnyExisting",
  // 新建标签页菜单的布局
  "newTabMenu": [
    {
      "type": "remainingProfiles" // 在下拉菜单显示所有未隐藏配置文件
    }
  ],

  // 动作定义：随后可以绑定到快捷键
  "actions": [
    {
      "command": {
        "action": "copy",
        "singleLine": false
      },
      "id": "User.copy.644BA8F2"
    },
    {
      "command": "paste",
      "id": "User.paste"
    },
    {
      "command": "find",
      "id": "User.find"
    }
  ],

  // 快捷键绑定
  "keybindings": [
    {
      "id": "User.copy.644BA8F2",
      "keys": "ctrl+c"
    },
    {
      "id": "User.paste",
      "keys": "ctrl+v"
    },
    {
      "id": "User.find",
      "keys": "ctrl+f"
    }
  ],

  // ---------------- 终端环境配置文件列表 ----------------

  "profiles": {
    // 所有配置文件的默认值
    "defaults": {
      "colorScheme": {
        "dark": "One Half Dark",
        "light": "One Half Light"
      },
      "tabColor": "#515C6B",
      "font": {
        "face": "\u65b0\u5b8b\u4f53"
      }
    },

    // 各个终端环境配置
    "list": [
      {
        "colorScheme": {
          "dark": "One Half Dark",
          "light": "VSCode Light Modern"
        },
        "commandline": "%SystemRoot%\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
        "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44bf}",
        "hidden": false,
        "name": "PowerShell"
      },
      {
        "commandline": "%SystemRoot%\\System32\\cmd.exe",
        "guid": "{0caa0dad-35be-5f56-a8ff-afceeeaa6101}",
        "hidden": false,
        "name": "CMD"
      },
      {
        "guid": "{2ece5bfe-50ed-5f3a-ab87-5cd4baafed2b}",
        "hidden": false,
        "name": "Git Bash",
        "source": "Git"
      },
      {
        "guid": "{b453ae62-4e3d-5e58-b989-0a998ec441b8}",
        "hidden": false,
        "name": "Azure Cloud Shell",
        "source": "Windows.Terminal.Azure"
      },
      {
        "cursorShape": "bar",
        "guid": "{605c7898-7fba-58fb-a44f-589a4bc64d16}",
        "hidden": false,
        "name": "Ubuntu-24.04",
        "source": "Microsoft.WSL"
      }
    ]
  }
}
```



# FAQ

## 添加终端

- 以 Git Bash 为例（Git Bash 可以在安装时勾选 `添加到 Windows Terminal`）

- 如果安装 Git Bash 时没有勾选 `添加到 Windows Terminal`，则执行以下步骤

- 电脑中安装好 Git

- 在 Microsoft Store 中安装 Windows Terminal 并运行

- 下拉菜单中进入设置

- 左下角打开 JSON 文件，用 VS Code 编辑

- 将以下内容加入到 `profiles` 的 `list` 中添加一项

  ```json
  {
    "guid": "{96E6AB7F-8963-20F8-5068-014DFAA8C12A}",
    "name": "Git Bash",
    "commandline": "D:\\Program Files\\Git\\bin\\bash.exe -l -i",
    "startingDirectory": "C:/Users/jerry",
    "icon": "D:\\Program Files\\Git\\mingw64\\share\\git\\git-for-windows.ico"
  }
  ```

  **在以上代码中**：
  - **`guid`**：唯一标识本命令行配置，可以使用[在线 guid 工具](http://tool.pfan.cn/guidgen)随机生成一个和 `list` 中其他配置不一样的 `guid` 即可。
  - **`name`**：本命令行配置的名字，会显示在菜单中。
  - **`commandline`**：表示如何启动一个命令行，前面是 Git Bash 的安装目录。
    - **`- l`**：表示以登录模式启动 Bash shell
    - **`- i`**：表示以交互模式启动 Bash shell

  - **`startingDirectory`**：启动时默认进入的目录
  - **`icon`**：显示在菜单中的图标

- 保存以后直接在下拉菜单打开 Git Bash。

## 无法读取历史命令

当再次进入 Git Bash，向上翻命令时，无法读取历史命令，可用如下方法解决：

- 进入用户目录。

- 记事本创建文件，在文件中添加以下内容。

  ```bash
  # 设置历史文件位置和大小
  export HISTFILE=~/.bash_history
  export HISTFILESIZE=1000
  export HISTSIZE=1000

  # 追加历史记录而不是覆盖
  shopt -s histappend

  # 实时更新历史记录
  PROMPT_COMMAND="history -a;$PROMPT_COMMAND"
  ```

- 保存以后，将文件名改为 `.bashrc`。

- 重启终端生效。
