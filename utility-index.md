---
title: utility-index
author: Jerry.Baijy
tags:
  - dev
  - utility
  - shell
  - bash
  - linux
---

# Overview

此条目列出了 POSIX、Bash、Debian 及独立命令行工具的常用 [Utility](shell.md#Utility)。

> [POSIX Standard Utilities](<shell.md#POSIX Standard Utilities>)
>
> [Bash Utilities](bash.md#Utilities)
>
> [Debian Utilities](debian.md#Utilities)

# 目录与文件

<!-- prettier-ignore -->

|            Utility            |                         作用                         |
| :---------------------------: | :--------------------------------------------------: |
|    [`cd`](<shell.md#`cd`>)    |                       切换目录                       |
|   [`pwd`](<shell.md#`pwd`>)   |              返回当前工作目录的绝对路径              |
| [`mkdir`](<shell.md#`mkdir`>) |                       创建目录                       |
| [`rmdir`](<shell.md#`rmdir`>) |                      删除空目录                      |
|    [`ls`](<shell.md#`ls`>)    |                     列出目录内容                     |
| [`touch`](<shell.md#`touch`>) |                    创建或修改文件                    |
|    [`rm`](<shell.md#`rm`>)    |       `rm` 删除文件<br />`rm -r` 删除非空目录        |
|    [`cp`](<shell.md#`cp`>)    |         `cp` 复制文件<br />`cp -R` 复制目录          |
|    [`mv`](<shell.md#`mv`>)    |                    移动文件或目录                    |
|  [`find`](<shell.md#`find`>)  |                       查找文件                       |
|   [`cat`](<shell.md#`cat`>)   |                  连接并打印文件内容                  |
|    [`vi`](<shell.md#`vi`>)    |                      vi 编辑器                       |
|  [`chown`](shell.md#`chown`)  |                   修改文件的归属权                   |
|  [`chmod`](shell.md#`chmod`)  | 修改文件的 [File Mode Bit](<shell.md#File Mode Bit>) |
|  [`umask`](shell.md#`umask`)  |          查看 / 设置当前进程的文件创建掩码           |
|      [`.`](shell.md#dot)      |           在当前 Shell 环境中执行指定文件            |

# 文本与数据

<!-- prettier-ignore -->

|           Utility           |           作用           |
| :-------------------------: | :----------------------: |
| [`echo`](<shell.md#`echo`>) | 将 string 打印到标准输出 |
| [`grep`](<shell.md#`grep`>) |         文本搜索         |
|  [`sed`](<shell.md#`sed`>)  |         流编辑器         |
|     [`curl`](<curl.md>)     | 与网络服务器进行数据交换 |

# 进程与任务

<!-- prettier-ignore -->

|          Utility          |             作用             |
| :-----------------------: | :--------------------------: |
|   [`bg`](shell.md#`bg`)   |    把作业放到后台继续运行    |
|   [`fg`](shell.md#`fg`)   |    把作业放到前台继续运行    |
| [`jobs`](shell.md#`jobs`) | 显示当前 shell 的 job status |
| [`kill`](shell.md#`kill`) |    发送信号给进程 / 作业     |
| [`wait`](shell.md#`wait`) |         等待进程完成         |

# 跳转

<!-- prettier-ignore -->

|              Utility              |                             作用                             |
| :-------------------------------: | :----------------------------------------------------------: |
| [`continue`](shell.md#`continue`) | 重新执行 [for](shell.md#The for Loop)、[while](shell.md#The while Loop) 和 [until](shell.md#The until Loop) 循环 |
|    [`break`](shell.md#`break`)    | 退出 [for](shell.md#The for Loop)、[while](shell.md#The while Loop) 和 [until](shell.md#The until Loop) 循环 |
|   [`return`](shell.md#`return`)   |             结束函数或 [`.`](shell.md#dot) 脚本              |
|  [`command`](shell.md#`command`)  |                      绕过同名函数或别名                      |
|     [`exit`](shell.md#`exit`)     |                 使 shell 退出其当前执行环境                  |
|     [`exec`](shell.md#`exec`)     | 重定向当前 shell 后续命令的标准输出<br />执行 utility 以后，关闭当前 shell |

# Utility

<!-- prettier-ignore -->

|              Utility              |                 作用                 |
| :-------------------------------: | :----------------------------------: |
|     [`man`](<shell.md#`man`>)     |             在线查看手册             |
|    [`type`](<shell.md#`type`>)    |          获取 utility 类型           |
|   [`alias`](<shell.md#`alias`>)   |                 别名                 |
| [`unalias`](<shell.md#`unalias`>) |               删除别名               |
|    [`hash`](<shell.md#`hash`>)    | 维护当前 shell 的 utility 位置缓存表 |
|  [`getopts`](shell.md#`getopts`)  |        解析 utility 的 option        |

# 命令

<!-- prettier-ignore -->

|          Utility          |         作用         |
| :-----------------------: | :------------------: |
|  [`fc`](<shell.md#`fc`>)  | 处理 shell 命令历史  |
| [`eval`](shell.md#`eval`) | 通过拼接参数构造命令 |

# 用户、系统状态与终端控制

<!-- prettier-ignore -->

|            Utility            |         作用         |
| :---------------------------: | :------------------: |
|   [`who`](<shell.md#`who`>)   | 显示当前登录用户信息 |
| [`uname`](<shell.md#`uname`>) |     显示系统信息     |

# 用户通信与 UUCP 工具

<!-- prettier-ignore -->

|           Utility           | 作用 |
| :-------------------------: | :--: |
| [`示例`](<shell.md#`示例`>) | 作用 |

# 软件开发工具

<!-- prettier-ignore -->

|           Utility           | 作用 |
| :-------------------------: | :--: |
| [`示例`](<shell.md#`示例`>) | 作用 |

# SCCS 版本控制系统工具

<!-- prettier-ignore -->

|           Utility           | 作用 |
| :-------------------------: | :--: |
| [`示例`](<shell.md#`示例`>) | 作用 |

# 打印与格式化输出

<!-- prettier-ignore -->

|           Utility           | 作用 |
| :-------------------------: | :--: |
| [`示例`](<shell.md#`示例`>) | 作用 |

# 压缩归档

<!-- prettier-ignore -->

|           Utility           | 作用 |
| :-------------------------: | :--: |
| [`示例`](<shell.md#`示例`>) | 作用 |

# 其它

<!-- prettier-ignore -->

|              Utility              |                             作用                             |
| :-------------------------------: | :----------------------------------------------------------: |
|       [`:`](shell.md#colon)       |                            空命令                            |
|  [`export`](<shell.md#`export`>)  |                     将变量导出为环境变量                     |
|    [`read`](<shell.md#`read`>)    |                     将标准输入赋值给变量                     |
| [`readonly`](shell.md#`readonly`) |                      给变量打上只读标记                      |
|      [`set`](shell.md#`set`)      | 设置当前 shell 的规则和 [Positional Parameter](<shell.md#Positional Parameter>) |
|    [`unset`](shell.md#`unset`)    | 取消 [Variable Assignment](shell.md#Variable Assignment) 和 [Function Definition](shell.md#Function Definition Command) |
|    [`shift`](shell.md#`shift`)    | 偏移当前 shell 的 [Positional Parameter](<shell.md#Positional Parameter>) |
|    [`times`](shell.md#`times`)    |    输出 shell 自身、以及它所创建子进程累计占用的 CPU 时间    |
|   [`ulimit`](shell.md#`ulimit`)   |             查看或设置当前 shell 进程的资源限制              |
|     [`trap`](shell.md#`trap`)     |                      修改捕获信号的动作                      |
