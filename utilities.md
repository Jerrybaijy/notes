---
title: utilities
author: Jerry.Baijy
tags:
  - dev
  - utility
  - shell
  - bash
  - linux
---

# Overview

此条目中的 [Utility](shell.md#Utility)：

- 以 [Debian](debian.md) 发行版和 [Bash](bash.md) shell 为例，其它应记录在相关笔记中（如 Dash）。
- 有独立项目的 Utility（如 [`curl`](curl.md)），记录在独立笔记中。
- 所有 Utility 的定义链接均指向 Debian [Manpages](https://manpages.debian.org/)，不同来源的链接均在引用中体现。

> [Debian Utilities](<debian.md#Debian Utilities>)
>
> - [Manpages](https://manpages.debian.org/)
> - [Bash Built-In Utilities on Debian](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)
>
> [GNU Utilities](<debian.md#Debian Utilities>)
>
> - [Bash Built-In Utilities](https://www.gnu.org/software/bash/manual/html_node/Builtin-Index.html)
> - [GNU core utilities](https://www.gnu.org/software/coreutils/manual/html_node/)
> - [GNU Softwares](https://www.gnu.org/software/)
>
> [POSIX Standard Utilities](<shell.md#Standard Utility>)
>
> - [Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/utilities.html)
> - [2.15 Special Built-In Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

# Utility Index

## 目录与文件

<!-- prettier-ignore -->
|              Utility              |                         作用                         |
| :-------------------------------: | :--------------------------------------------------: |
|     [`cd`](utilities.md#`cd`)     |                       切换目录                       |
|    [`pwd`](utilities.md#`pwd`)    |              返回当前工作目录的绝对路径              |
|  [`mkdir`](utilities.md#`mkdir`)  |                       创建目录                       |
|  [`rmdir`](utilities.md#`rmdir`)  |                      删除空目录                      |
|     [`ls`](utilities.md#`ls`)     |                     列出目录内容                     |
|   [`stat`](utilities.md#`stat`)   |                  显示指定文件的信息                  |
|   [`file`](utilities.md`file`)    |                     获取文件类型                     |
|  [`touch`](utilities.md#`touch`)  |                    创建或修改文件                    |
|     [`rm`](utilities.md#`rm`)     |       `rm` 删除文件<br />`rm -r` 删除非空目录        |
|     [`cp`](utilities.md#`cp`)     |         `cp` 复制文件<br />`cp -R` 复制目录          |
|     [`mv`](utilities.md#`mv`)     |                    移动文件或目录                    |
|   [`find`](utilities.md#`find`)   |                       查找文件                       |
|    [`cat`](utilities.md#`cat`)    |                  连接并打印文件内容                  |
|   [`more`](utilities.md#`more`)   |                  早期交互式分页查看                  |
|   [`less`](utilities.md#`less`)   |                    交互式分页查看                    |
|   [`head`](utilities.md#`head`)   |                   输出文件开头部分                   |
|   [`tail`](utilities.md#`tail`)   |                   输出文件结尾部分                   |
|     [`vi`](utilities.md#`vi`)     |                    vi 文本编辑器                     |
|         [`nano`](nano.md)         |                   nano 文本编辑器                    |
|     [`wc`](utilities.md#`wc`)     |            统计文件的行数、单词数、字节数            |
|   [`diff`](utilities.md#`diff`)   |                  对比两个文件的差异                  |
|   [`sort`](utilities.md#`sort`)   |                   对文本行进行排序                   |
|   [`uniq`](utilities.md#`uniq`)   |                    去除相邻重复行                    |
|  [`chown`](utilities.md#`chown`)  |                   修改文件的归属权                   |
|  [`chmod`](utilities.md#`chmod`)  | 修改文件的 [File Mode Bit](<shell.md#File Mode Bit>) |
|  [`umask`](utilities.md#`umask`)  |          查看 / 设置当前进程的文件创建掩码           |
|      [`.`](utilities.md#dot)      |           在当前 Shell 环境中执行指定文件            |
| [`source`](utilities.md#`source`) |           在当前 Shell 环境中执行指定文件            |
|     [`ln`](utilities.md#`ln`)     |                   创建软 / 硬链接                    |
|     [`du`](utilities.md#`du`)     |             统计文件或目录占用的磁盘空间             |

## 压缩归档

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`tar`](utilities.md#`tar`) | 打包、解包归档文件 |
| [`gzip`](utilities.md#`gzip`) | 压缩或解压文件 |
| [`zip`](utilities.md#`zip`) | 压缩 |
| [`unzip`](utilities.md#`unzip`) | 解压 |

## 文本与数据

<!-- prettier-ignore -->
|            Utility            |           作用           |
| :---------------------------: | :----------------------: |
| [`echo`](utilities.md#`echo`) | 将 string 打印到标准输出 |
| [`grep`](utilities.md#`grep`) |         文本搜索         |
|  [`sed`](utilities.md#`sed`)  |         流编辑器         |

## 进程与任务

<!-- prettier-ignore -->
|            Utility            |             作用             |
| :---------------------------: | :--------------------------: |
|   [`bg`](utilities.md#`bg`)   |    把作业放到后台继续运行    |
|   [`fg`](utilities.md#`fg`)   |    把作业放到前台继续运行    |
| [`jobs`](utilities.md#`jobs`) | 显示当前 shell 的 job status |
| [`kill`](utilities.md#`kill`) |    发送信号给进程 / 作业     |
| [`wait`](utilities.md#`wait`) |         等待进程完成         |

## 跳转

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`continue`](utilities.md#`continue`) | 重新执行 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环 |
| [`break`](utilities.md#`break`) | 退出 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环 |
| [`return`](utilities.md#`return`) | 结束函数或 [`.`](shell.md#dot) 脚本 |
| [`command`](utilities.md#`command`) | 绕过同名函数或别名 |
| [`exit`](utilities.md#`exit`) | 使 shell 退出其当前执行环境 |
| [`exec`](utilities.md#`exec`) | 重定向当前 shell 后续命令的标准输出<br />执行 utility 以后，关闭当前 shell |

## Utility

<!-- prettier-ignore -->
|                Utility                |                 作用                 |
| :-----------------------------------: | :----------------------------------: |
| [`dpkg`](dpkg.md) | 包管理底层工具 |
| [`apt`](apt.md) | 包管理器 |
|     [`man`](utilities.md#`man`)     |             在线查看手册             |
| [`tldr`](tldr-pages.md) | 更简洁的 [`man`](utilities.md#`man`) |
|     [`help`](utilities.md#`help`)     |          Shell 内置命令帮助          |
|    [`type`](utilities.md#`type`)    |          获取 utility 类型           |
|   [`alias`](utilities.md#`alias`)   |                 别名                 |
| [`unalias`](utilities.md#`unalias`) |               删除别名               |
|    [`hash`](utilities.md#`hash`)    | 维护当前 shell 的 utility 位置缓存表 |
|  [`getopts`](utilities.md#`getopts`)  |        解析 utility 的 option        |

## 命令

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`fc`](utilities.md#`fc`) | 处理 shell 命令历史 |
| [`eval`](utilities.md#`eval`) | 通过拼接参数构造命令 |

## 网络

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`ping`](utilities.md#`ping`) | 网络连通性测试 |
| [`curl`](curl.md) | HTTP 请求 |
| [`ip`](utilities.md#`ip`) | 显示或操作路由、网络设备、接口和隧道 |
| [`ssh`](openssh.md) | 远程登录 |

## 用户、系统状态与终端控制

<!-- prettier-ignore -->
|                 Utility                 |                             作用                             |
| :-------------------------------------: | :----------------------------------------------------------: |
|       [`who`](utilities.md#`who`)       |                     显示当前登录用户信息                     |
|    [`whoami`](utilities.md#`whoami`)    |                        打印当前用户名                        |
|      [`last`](utilities.md#`last`)      |                     显示最近登录用户信息                     |
|   [`useradd`](utilities.md#`useradd`)   |                           添加用户                           |
|   [`adduser`](utilities.md#`adduser`)   |                   添加用户（utilities 系）                   |
|    [`passwd`](utilities.md#`passwd`)    |                           修改密码                           |
|        [`su`](utilities.md#`su`)        |                       切换用户或组 ID                        |
|      [`sudo`](utilities.md#`sudo`)      |                    以其他用户身份执行命令                    |
|   [`usermod`](utilities.md#`usermod`)   |                       修改用户账户文件                       |
|    [`getent`](utilities.md#`getent`)    |                         获取 entries                         |
| [`systemctl`](utilities.md#`systemctl`) | 检查和控制 [systemd(1)](https://manpages.debian.org/trixie/manpages-zh/systemd.1.zh_CN.html) 系统与服务管理器的状态 |
|     [`uname`](utilities.md#`uname`)     |                         显示系统信息                         |
|  [`hostname`](utilities.md#`hostname`)  |                       查看或设置主机名                       |
|    [`uptime`](utilities.md#`uptime`)    |                       显示系统运行时长                       |

## 用户通信与 UUCP 工具

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`示例`](utilities.md#`示例`) | 作用 |

## 软件开发工具

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`示例`](utilities.md#`示例`) | 作用 |

## SCCS 版本控制系统工具

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`示例`](utilities.md#`示例`) | 作用 |

## 打印与格式化输出

<!-- prettier-ignore -->
| Utility | 作用 |
| :---: | :---: |
| [`示例`](utilities.md#`示例`) | 作用 |

## 其它

<!-- prettier-ignore -->
|                Utility                |                             作用                             |
| :-----------------------------------: | :----------------------------------------------------------: |
|       [`:`](utilities.md#colon)       |                            空命令                            |
|   [`export`](utilities.md#`export`)   |                     将变量导出为环境变量                     |
|     [`read`](utilities.md#`read`)     |                     将标准输入赋值给变量                     |
| [`readonly`](utilities.md#`readonly`) |                      给变量打上只读标记                      |
|      [`set`](utilities.md#`set`)      | 设置当前 shell 的规则和 [Positional Parameter](<shell.md#Positional Parameter>) |
|    [`unset`](utilities.md#`unset`)    | 取消 [Variable Assignment](<shell.md#Variable Assignment>) 和 [Function Definition](<shell.md#Function Definition Command>) |
|    [`shift`](utilities.md#`shift`)    | 偏移当前 shell 的 [Positional Parameter](<shell.md#Positional Parameter>) |
|    [`times`](utilities.md#`times`)    |    输出 shell 自身、以及它所创建子进程累计占用的 CPU 时间    |
|   [`ulimit`](utilities.md#`ulimit`)   |             查看或设置当前 shell 进程的资源限制              |
|     [`trap`](utilities.md#`trap`)     |                      修改捕获信号的动作                      |

# `:`<a id="colon"></a>

[`:`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html)（colon），是一个 null utility（空命令），除了返回 0 退出状态外，无其它语义。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`:` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_17)

```sh
: [argument...]
```

```sh
if false
then
    :   # 这里必须放一条命令，用 colon 占位
else
    echo ok
fi
```

# `.`<a id="dot"></a>

[`.`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#source)（dot）用于在当前 Shell 环境中执行指定文件中的命令，在 Bash 等 shell 中被也称为 [`source`](utilities.md#`source`)。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`.` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_19)

```bash
. <file>
# e.g.
. ~/.bashrc
# 让 .bashrc 文件中的内容在当前 Shell 环境中立即生效
```

# `adduser`

[`adduser`](https://manpages.debian.org/trixie/adduser/adduser.8.en.html) 用于添加或操作用户。

> [!CAUTION]
>
> `adduser` 只适用于 Debian 系
>
> [`useradd`](utilities.md#`useradd`) 更通用

```bash
sudo adduser jerry
```

# `addgroup`

[`addgroup`](https://manpages.debian.org/trixie/adduser/addgroup.8.en.html) 用于添加或操作组，与 [`adduser`](utilities.md#`adduser`) 用法相同。

# `alias`

[`alias`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html) 用于创建、重定义、打印别名；别名会在 shell 解析阶段替换命令词。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)。

> [`alias` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/alias.html)

```sh
alias [alias-name[=string]...]
```

```sh
alias ll='ls -l'
alias          # 列出全部别名
alias ll       # 只看 ll 的定义
```

# `bg`

[`bg`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#bg) 用于把暂停（stopped）的作业放到后台继续运行。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)。

> [`bg` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/bg.html)

```sh
bg [job-id...]
```

```sh
# 先按 Ctrl+Z 暂停前台任务
bg %1
```

# `break`

[`break`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#break) 用于退出 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环，用法同[编程语言中的 `break`](code-general.md#跳转结构)。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`break` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_16)

# `cat`

[`cat`](https://manpages.debian.org/trixie/coreutils/cat.1.en.html) 用于链接并打印文件内容。

> [`cat` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cat.html)

```sh
cat [option...] [file...]
# e.g.
cat my-file.txt # 在终端打印 my-file.txt 的内容
```

```bash
cat                      # 不传 `<file...>` 时，从标准输入读取
cat my-file.txt          # 输出文件内容
cat -n my-file.txt       # 给所有行编号
cat -b my-file.txt       # 仅给非空行编号
cat -s my-file.txt       # 压缩连续空行，只保留一行
```

# `cd`

## `cd`

[`cd`](https://manpages.debian.org/trixie/coreutils/cat.1.en.html) 用于切换工作目录。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`cat` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cd.html)

```sh
cd [option...] [dir]
```

```sh
cd my-dir
```

## `cd` 技巧

不指定 `<dir>` 时将进入当前用户的 home 目录，等同于 `cd ~`。

# `chsh`

[`chsh`](https://manpages.debian.org/trixie/passwd/chsh.1.en.html)（change login shell），用于[修改 login shell](<unix.md#修改 Login Shell>)。

```sh
chsh [options] [login]
```

```sh
chsh -s /bin/bash
# 修改 login shell 为 bash
```

# `command`

## 基础实现

[`command`](https://manpages.debian.org/trixie/ivtools-dev/Command.3u.en.html) 用于绕过同名函数或别名。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时在特定条件下也是一个 [Declaration Utility](<shell.md#Declaration Utility>)。

> [`command` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/command.html)

```sh
command [option] utility-name [argument...]
```

```sh
command ls
```

## `command -option`

<!-- prettier-ignore -->

| Option |                             作用                             |
| :----: | :----------------------------------------------------------: |
|  `-v`  | 输出 utility 的解析结果；如果是 builtin、函数等，输出命令名；如果是可执行文件，输出路径 |
|  `-V`  |                   输出更详细的命令类型信息                   |
|  `-p`  |   使用默认的 `PATH` 搜索，忽略当前 Shell 中的 `PATH` 修改    |

# `continue`

[`continue`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#continue) 用于重新执行 [for](<shell.md#The for Loop>)、[while](<shell.md#The while Loop>) 和 [until](<shell.md#The until Loop>) 循环，用法同[编程语言中的 `continue`](code-general.md#跳转结构)。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`continue` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_18)

# `cp`

## `cp`

[`cp`](https://manpages.debian.org/trixie/coreutils/cp.1.en.html) 用于复制文件或目录。

> [`cp` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cp.html)

```sh
cp <file> <target-dir>
# e.g.
cp my-file.txt my-dir
```

## `cp -R`

`cp -R` 用于复制目录

```sh
cp -R <dir> <target-dir>
# e.g.
cp -R my-dir my-dir2
```

# `chmod`

## `chmod`

[`chmod`](https://manpages.debian.org/trixie/coreutils/chmod.1.en.html)（change mode）用于修改文件的 [File Mode Bit](<shell.md#File Mode Bit>)。

> [`chmod` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html)

```sh
chmod [-R] <mode> <file...>

# e.g.
chmod u+x my-sh.sh
# 为当前用户添加 my-sh.sh 的执行权限
```

- `mode`：要切换到的 [File Mode Bit](<shell.md#File Mode Bit>)，可以是 [_Symbolic Mode Expression_](<shell.md#Symbolic Mode Expression>) 或*非负八进制整数*。

## Symbolic Mode Expression

**Symbolic Mode Expression**（符号模式表达式），是 [`chmod`](utilities.md#`chmod`) 的一种 [operand](shell.md#Operand)，`chmod` 页面的 [Grammar for chmod](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html#tag_20_17_13_01) 详细说明了它的语法。

> [Symbolic Mode Expression Symbol](<shell.md#Symbolic Mode Expression Symbol>)

```sh
[who...][operator][permission...]
# e.g.
u+x
```

## Symbolic Mode Expression Symbol

**Symbolic Mode Expression Symbols**（符号模式表达式符号），这是自己创建的概念，是 [Symbolic Mode Expression](<shell.md#Symbolic Mode Expression>) 的各部分的符号，在 `chmod` 页面的 [EXTENDED DESCRIPTION](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html#tag_20_17_13) 中有详细说明。

### Who Symbols

<!-- prettier-ignore -->
| Who  |   含义   |
| :--: | :------: |
| `u`  |  所有者  |
| `g`  |  所属组  |
| `o`  | 其他用户 |
| `a`  | 所有用户 |

### Operator Symbols

<!-- prettier-ignore -->
| Operator |      含义      |
| :------: | :------------: |
|   `+`    |    添加权限    |
|   `-`    |    删除权限    |
|   `=`    | 覆盖为指定权限 |

### Permission Symbols

<!-- prettier-ignore -->

| Permission |            含义             |
| :--------: | :-------------------------: |
|    `r`     |             读              |
|    `w`     |             写              |
|    `x`     | 执行；目录中表示进入 / 查找 |
|    `-`     |           无权限            |

# `chown`

[`chown`](https://manpages.debian.org/trixie/coreutils/chown.1.en.html)（change ownnership）用于修改某个文件的归属权。

> [`chown` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chown.html)

# `diff`

[`diff`](https://manpages.debian.org/unstable/diffutils/diff.1.en.html) 用于对比两个文件的差异。

```sh
diff [option...] <file1> <file2>
```

```sh
diff my-file.txt another.txt
diff -u my-file.txt another.txt    # 输出 unified 格式（常用在补丁）
diff -c my-file.txt another.txt    # 输出 context 格式
diff -r dir1 dir2                  # 递归对比目录
diff -i my-file.txt another.txt    # 忽略大小写差异
```

# `du`

[`du`](https://manpages.debian.org/unstable/coreutils/du.1.en.html) 用于统计文件或目录占用的磁盘空间。

```sh
du [option...] [file...]
```

```sh
du                # 默认统计当前目录中的目录
du my-file.txt    # 列出某个文件
du -a             # 同时列出文件，不只统计目录
du -h             # 以易读单位展示（KB、MB、GB）
```

# `echo`

## `echo`

[`echo`](https://manpages.debian.org/trixie/coreutils/echo.1.en.html) 用于将 string 打印到标准输出。

> [`echo` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html)

```sh
echo [string...]
```

```sh
echo "输出文本" # 输出文本
```

## `echo -e`

`-e` 选项用于启用 `echo` 命令的**转义功能**。以下是改变输出文本样式的示例：

```sh
echo -e "\033[1;32m输出文本\033[0m"
```

![image-20261113205258042](assets/image-20261113205258042.png)

# `eval`

[`eval`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#eval) 用于通过拼接参数构造命令。即把传给它的参数拼接成一条命令，再交给 shell 重新解析、执行一次。相当于多一轮 shell 解析。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`eval` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_20)

```sh
eval [argument...]
```

```sh
arg1="echo"
arg2="hello"
eval $arg1 $arg2 # hello
```

# `exec`

## `exec`

[`exec`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#exec) 是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)，用于：

- [Redirection](shell.md#Redirection) 当前 shell 后续命令的标准输出。
- 执行 utility 以后，关闭当前 shell。

> [`exec` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_21)

```sh
exec [utility [argument...]] [redirection...]
```

```sh
exec > my-file.txt
# 当前 shell 中，所有后续标准输出被修改到 my-file.txt。

exec echo "hello"
# 执行完 echo "hello" 之后，当前 shell 会关闭。
```

## `exec $SHELL`

`$SHELL` 展开后得到一个可执行文件路径，作为 `utility`，这将关闭当前 shell，同时拉起一个新 shell。

如 `git-push.sh` 示例：

```sh
git add .
git commit -m "Daily preservation"
git push
exec $SHELL
```

如果没有 `exec $SHELL`，脚本结束后会直接关闭当前 shell 窗口。

# `exit`

[`exit`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#exit) 用于使 shell 退出其当前执行环境。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`exit` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_22)

# `export`

[`export`](https://manpages.debian.org/trixie/libafterimage-dev/export.3x.en.html) 用于设置变量的导出属性。它是一个 [Bash Built-In Utility](<bash.md#Bash Built-In Utility>)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>) 和 [Declaration Utility](<shell.md#Declaration Utility>)。

> [`export` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_23)

## 基础实现

使用 `export` 关键字将变量提升为环境变量。仅在当前的 **Shell 会话**（或当前终端窗口）及其派生出的子进程中有效。

```sh
export PATH="/usr/local/bin:$PATH"
```

## 用户名和密码

避免在历史记录 (Shell History) 或脚本中直接暴露敏感的用户名和 Token。虽然它们不是永久的，但对于单次会话中的多次操作非常实用。

以下是一个 Helm 登录 GitLab Container Registry 的示例：

**慎用！！！第一次用就导致网页端无法登录！！！**

- 设置环境变量

    ```sh
    export GL_USERNAME="<Your_GitLab_Username>"
    export GL_TOKEN="<Your_Personal_Access_Token>"
    ```

- 使用环境变量

    ```sh
    helm registry login registry.gitlab.com \
      --username "${GL_USERNAME}" \
      --password-stdin <<< "${GL_TOKEN}"
    # 如果您没有使用环境变量，您可以直接输入：
    # helm registry login registry.gitlab.com -u <Your_GitLab_Username>
    # (然后会提示您输入密码/PAT)
    ```

# `fc`

[`fc`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#fc) 用于处理 shell 命令历史。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`fc` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/fc.html)

```sh
fc [-r] [-e editor] [first [last]]

fc -l [-nr] [first [last]]

fc -s [old=new] [first]
```

```sh
fc -l        # 列出历史
fc 10        # 编辑第 10 条历史命令，保存后自动执行
fc -e - 10   # 直接执行第 10 条（不打开编辑器）
```

# `fg`

[`fg`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#fg) 用于把已暂停的后台作业调到前台继续运行。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`fg` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/fg.html)

```sh
fg [job-id]
```

```sh
fg %1
fg   # 不带参数，取默认作业
```

# `file`

[`file`](https://manpages.debian.org/unstable/file/file.1.en.html) 用于获取文件类型。

```bash
file [option...] <file...>
# e.g.
file my-file.txt # my-file.txt: ASCII text
```

# `find`

[`find`](https://manpages.debian.org/trixie/findutils/find.1.en.html) 用于查找文件。

> [`find` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html)
>
> [`find` on GNU Software](https://www.gnu.org/software/findutils/manual/html_node)

## 基础实现

```sh
find <dir> <option> <matching-text> <action>
# e.g.
find . -name jquery* -print # 查找当前目录下所有文件名以jquery开头的文件，并打印路径
```

# `getent`

[`getent`](https://manpages.debian.org/trixie/manpages/getent.1.en.html) 用于从 Name Service Switch libraries 获取 entries。

```bash
getent [option...] <database-key...>
# e.g.
getent group sudo
# 查看 sudo 组的用户
```

# `getopts`

[`getopts`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#getopts) 用于解析 utility 的 option。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`getopts` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/getopts.html)

```sh
getopts <optstring-name> [param...]
```

```sh
while getopts ab: opt; do
    case "$opt" in
        a) echo "option a" ;;
        b) echo "option b, arg: $OPTARG" ;;
    esac
done
```

# `grep`

[`grep`](https://manpages.debian.org/trixie/grep/grep.1.en.html) 用于在文件中搜索文本，默认情况下会输出文本所在的行。

> [`grep` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/grep.html)
>
> [`grep` on GNU Software](https://www.gnu.org/software/grep/)

```sh
grep "Hello" test.txt

# 忽略大小写
grep -i "hello" test.txt

# 反向搜索
grep -v "hello" test.txt

# 显示行号
grep -n "hello" test.txt

# 结合管道符使用，过滤其他命令的输出。
netstat -an | grep "LISTEN"

# 结合正则表达式，搜索以 "I" 开头的行
grep "^I" test.txt
```

# `gzip`

[`gzip`](https://manpages.debian.org/unstable/gzip/gzip.1.en.html) 用于压缩或解压文件。

```bash
gzip [option...] <file...>
```

```bash
gzip my-file.txt          # 默认压缩后原文件会被替换成 `.gz` 文件
gzip -k my-file.txt       # 压缩后保留原文件
gzip -d my-file.txt.gz    # 解压，等价于 gunzip
gzip -l my-file.txt.gz    # 查看压缩包信息
```

# `hash`

[`hash`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#hash) 用于维护当前 shell 的 utility 位置缓存表：记住外部 utility 在 PATH 里找到的路径，避免每次都扫描 PATH。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`hash` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/hash.html)

```sh
hash [utility...]
```

```sh
hash          # 列出已经缓存的外部命令路径
hash ls       # 主动搜索 ls 并加入缓存
hash -r       # 清空全部缓存
```

# `head`

[`head`](https://manpages.debian.org/unstable/coreutils/head.1.en.html) 用于输出文件开头部分。

```bash
head [option...] <file...>
```

```bash
head my-file.txt         # 默认输出前 10 行
head -n 5 my-file.txt    # 输出前 5 行
head -c 20 my-file.txt   # 输出前 20 字节
```

# `help`

[`help`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#help) 用于显示有关内置命令的有用信息。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)。

> [`help` on POSIX](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-help)

```bash
help [-dms] [pattern]
```

- `pattern`：模式匹配符，[Pattern Matching - Bash](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html) | [Pattern Matching Notation - POSIX](<shell.md#Pattern Matching Notation>)

```bash
help cd
# 在终端打印 cd 的帮助信息
```

# `hostname`

[`hostname`](https://manpages.debian.org/unstable/hostname/hostname.1.en.html) 用于查看或设置主机名。

```bash
hostname [option...] [name]
```

```bash
hostname # vm-debian-server
sudo hostname new-hostname # 修改 hostname
```

# `ip`

[`ip`](https://manpages.debian.org/unstable/iproute2/ip.8.en.html) 用于显示或操作路由、网络设备、接口和隧道。

```bash
ip [options] <object> { command | help }
```

```bash
# 查看或管理本机网卡上的 IP 地址
ip addr     # 完整输出
ip -br addr # 简洁输出
ip -4 addr  # 只看 IPv4
ip -6 addr  # 只看 IPv6
ip -j addr  # 以 JSON 格式输出
```

# `jobs`

[`jobs`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#jobs) 用于显示当前 shell 的 job status。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`jobs` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/jobs.html)

```sh
jobs [-l|-p] [job-id...]
```

```sh
jobs
jobs -l   # 附带 PID
```

# `kill`

[`kill`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#kill) 用于发送信号给进程 / 作业；默认发送 `TERM`（终止信号）。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`kill` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/kill.html)

```sh
kill [-s signal-name] <pid...>
kill -l [exit-status]
kill [-signal-name] <pid...>
kill [-signal-number] <pid...>
```

```sh
kill 1234
kill -INT 1234
kill %1
```

# `last`

[`last`](https://manpages.debian.org/unstable/util-linux/last.1.en.html) 用于显示最近登录用户信息。

```sh
last [options] [username...] [tty...]

lastb [options] [username...] [tty...]
```

# `less`

[`less`](https://manpages.debian.org/unstable/less/less.1.en.html) 用于交互式分页查看。

```bash
less [option...] <file...>
```

常用选项：

```bash
less my-file.txt
less -N my-file.txt      # 显示行号
less -i my-file.txt      # 搜索忽略大小写
less -S my-file.txt      # 不自动折行，横向滚动
```

常用交互按键：

- `j` / `Enter`：向下一行
- `k`：向上一行
- `Space`：向下翻页
- `b`：向上翻页
- `/pattern`：向下搜索
- `?pattern`：向上搜索
- `n`：跳到下一个匹配
- `N`：跳到上一个匹配
- `g`：跳到文件开头
- `G`：跳到文件末尾
- `q`：退出

# `ln`

[`ln`](https://manpages.debian.org/unstable/coreutils/ln.1.en.html) 用于创建软 / 硬链接。

```bash
ln [option...] <target...> <link>
```

```bash
ln <target...> <link>    # 硬链接
ln -s <target...> <link> # 软链接（符号链接）
```

# `ls`

[`ls`](https://manpages.debian.org/trixie/coreutils/ls.1.en.html) 用于列出目录中的内容。

> [`ls` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html)

## 基础实现

`ls` 用于列出目录中的非隐藏内容

```sh
ls <dir>
# e.g.
ls my-dir
```

## `ls -a`

`ls -a` 用于列出目录中的全部内容（含隐藏）

```sh
ls -a <dir>
```

```sh
ls -a my-dir
# .  ..  my-file.txt
```

## `ls -l`

`ls -l` 用于以详细长格式列出目录或文件的元数据。

> [File Mode Bit](<shell.md#File Mode Bit>)
>
> [Symbolic Mode Expression Symbol](<shell.md#Symbolic Mode Expression Symbol>)

```sh
ls -l [operand...]
```

```sh
ls -l
# total 4
# drwxr-xr-x 2 jerry jerry 4096 Dec 22 00:25 muy-dir
# -rw-r--r-- 1 jerry jerry    0 Dec 22 00:25 my-file.txt
```

<!-- prettier-ignore -->
| 列号          | 1               | 2        | 3       | 4       | 5           | 6              | 7             |
| :------------ | :-------------- | :------- | :------ | :------ | :---------- | :------------- | :------------ |
| 字段          | 文件类型 + 权限 | 硬链接数 | 所有者  | 所属组  | 大小        | 最后修改时间   | 文件名        |
| `muy-dir`     | `drwxr-xr-x`    | `2`      | `jerry` | `jerry` | `4096` 字节 | `Dec 22 00:25` | `muy-dir`     |
| `my-file.txt` | `-rw-r--r--`    | `1`      | `jerry` | `jerry` | `0` 字节    | `Dec 22 00:25` | `my-file.txt` |

`muy-dir` 详解：

```
d  rwx  r-x  r-x
│  │    │    └── 其他用户权限
│  │    └──────── 组用户权限
│  └───────────── 文件所有者权限
└──────────────── 文件类型
```

<!-- prettier-ignore -->
| 位置     | 字符 | 含义                                                         |
| :------- | :--- | :----------------------------------------------------------- |
| 第 1 位  | `d`  | **文件类型**：目录。`d` 表示目录，`-` 表示普通文件，`l` 表示符号链接，`b` 表示块设备，`c` 表示字符设备，`p` 表示管道，`s` 表示套接字 |
| 第 2 位  | `r`  | 所有者读权限：允许读取目录内容                               |
| 第 3 位  | `w`  | 所有者写权限：允许在目录中新建、删除、重命名文件             |
| 第 4 位  | `x`  | 所有者执行权限：对目录来说，表示允许进入目录、访问其中的文件 |
| 第 5 位  | `r`  | 用户组读权限                                                 |
| 第 6 位  | `-`  | 用户组没有写权限                                             |
| 第 7 位  | `x`  | 用户组可进入 / 访问目录                                      |
| 第 8 位  | `r`  | 其他用户读权限                                               |
| 第 9 位  | `-`  | 其他用户没有写权限                                           |
| 第 10 位 | `x`  | 其他用户可进入 / 访问目录                                    |

`my-file.txt` 详解：

```
-  rw-  r--  r--
│  │    │    └── 其他用户权限
│  │    └──────── 组用户权限
│  └───────────── 文件所有者权限
└──────────────── 文件类型
```

<!-- prettier-ignore -->

| 位置     | 字符 | 含义                                                         |
| :------- | :--- | :----------------------------------------------------------- |
| 第 1 位  | `-`  | **文件类型**：普通文件。`d` 表示目录，`-` 表示普通文件，`l` 表示符号链接，`b` 表示块设备，`c` 表示字符设备，`p` 表示管道，`s` 表示套接字 |
| 第 2 位  | `r`  | 所有者读权限：允许读取文件内容                               |
| 第 3 位  | `w`  | 所有者写权限：允许修改文件内容                               |
| 第 4 位  | `-`  | 所有者没有执行权限                                           |
| 第 5 位  | `r`  | 用户组读权限：允许读取文件内容                               |
| 第 6 位  | `-`  | 用户组没有写权限                                             |
| 第 7 位  | `-`  | 用户组没有执行权限                                           |
| 第 8 位  | `r`  | 其他用户读权限：允许读取文件内容                             |
| 第 9 位  | `-`  | 其他用户没有写权限                                           |
| 第 10 位 | `-`  | 其他用户没有执行权限                                         |

# `man`

[`man`](https://manpages.debian.org/trixie/man-db/man.1.en.html)（manual），用于在线查看手册。各平台的具体实现见 [man-db](man-db.md#`man`)。

> [`man` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/man.html)

```sh
man [option] name...
```

```sh
man man
```

# `mkdir`

[`mkdir`](https://manpages.debian.org/trixie/coreutils/mkdir.1.en.html) 用于创建目录。

> [`mkdir` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html)

## 基础实现

```sh
mkdir <dir...>
# e.g.
mkdir my-dir
```

## `mkdir -p`

`mkdir -p`，创建目录时，如果父目录不存在，就一并创建；目录已存在也不会报错。

```sh
mkdir -p <dir>[/<parent-dir>...]
```

```sh
mkdir -p my-dir/my-dir1/my-dir2
```

# `more`

[`more`](https://manpages.debian.org/unstable/util-linux/more.1.en.html) 用于交互式分页查看，早期工具，现在一般优先使用 [`less`](utilities.md#`less`)。

```bash
more [option...] <file...>
```

常用选项：

```bash
more file.txt
more -10 file.txt     # 每次显示 10 行
more +5 file.txt      # 从第 5 行开始显示
```

常用交互按键：

- `Space`：向下翻一整页
- `Enter`：向下一行
- `b`：向上翻页（部分实现支持）
- `q`：退出
- `/pattern`：向下搜索

# `mv`

[`mv`](https://manpages.debian.org/trixie/coreutils/mv.1.en.html) 用于移动文件或目录。

> [`mv` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mv.html)

## 基础实现

**跨文件系统**：`mv` 用于**移动**文件或目录

```sh
mv <file> <target-dir>
# e.g.
mv my-file.txt my-dir
```

**同文件系统**：`mv` 用于**重命名**文件或目录

```sh
mv <file> <file1>
# e.g.
mv my-file.txt my-file1.txt
```

## `cp -R`

`cp -R` 用于复制目录

```sh
cp -R <dir> <target-dir>
# e.g.
cp -R my-dir my-dir2
```

# `passwd`

[`passwd`](https://manpages.debian.org/trixie/passwd/passwd.1.en.html) 用于修改用户密码。

```bash
passwd [option] [login]
# e.g.
sudo passwd jerry
```

# `ping`

[`ping`](https://manpages.debian.org/unstable/inetutils-ping/ping.1.en.html) 用于网络连通性测试，即向网络主机发送 ICMP ECHO_REQUEST 包，等待返回 ICMP ECHO_RESPONSE。

```bash
ping [option ...] <host ...>
# e.g.
ping www.google.com # 注意：不带 https:// 协议前缀
```

```bash
ping -4 <host>     # 仅 IPv4
ping -6 <host>     # 仅 IPv6
ping -c 4 <host>   # 发送 4 个包后停止
ping -i 0.5 <host> # 发包间隔 0.5 秒
ping -W 3 <host>   # 等待回复超时 3 秒
```

# `pwd`

[`pwd`](https://manpages.debian.org/trixie/coreutils/pwd.1.en.html) 用于返回当前工作目录的绝对路径。

> [`pwd` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pwd.html)

## 基础实现

```sh
pwd
# /home/jerry
```

# `read`

[`read`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#read) 用于从标准输入读取一行，拆分后赋值给变量。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](<shell.md#Intrinsic Utility)。

> [`read` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/read.html)

```sh
read [-r] [-d delim] <var...>
```

```sh
# 赋值给单个变量
read my_var # 执行此命令，然后手动输入 my_var 的值为 hello
echo "$my_var" # hello

# 将标准输入按 IFS 拆分，赋值给单个变量
read my_var_1 my_var_2 my_var_3  # 执行此命令，然后手动输入 apple orange banana
echo "$my_var_1" # apple
echo "$my_var_2" # orange
echo "$my_var_3" # banana
```

# `readonly`

[`readonly`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#readonly) 用于给变量打上只读标记：之后不能再 [Variable Assignment](<shell.md#Variable Assignment>)、也不能 [`unset`](utilities.md#`unset`) 删除。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>) 和 [Declaration Utility](shell.md#Declaration Utility)。

> [`readonly` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_24)

```sh
readonly <name>[=word]...

readonly -p
```

```sh
# 声明只读变量
readonly my_var=10

# 也可以分开声明
my_var=10
readonly my_var

my_var=20   # 报错，不能修改
unset my_var # 报错，不能删除
```

# `return`

[`return`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#return) 用于结束函数或 [`.`](shell.md#dot) 脚本，用法同[编程语言中的 `return`](code-general.md#跳转结构)。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`return` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_25)

# `rm`

[`rm`](https://manpages.debian.org/trixie/coreutils/rm.1.en.html) 用于删除文件或非空目录。

> [`rm` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html)

## 基础实现

`rm` 用于删除文件

```sh
rm <file>
# e.g.
rmdir my-file.txt
```

## `rm -r`

`rm -r` 用于删除非空目录

```sh
rm -r <dir>
# e.g.
rmdir -r my-dir # 删除非空目录 my-dir
```

# `rmdir`

[`rmdir`](https://manpages.debian.org/trixie/coreutils/rmdir.1.en.html) 用于删除**空目录**。

> [`rmdir` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rmdir.html)

## 基础实现

```sh
rmdir <dir>
# e.g.
rmdir my-dir
```

# `sed`

[`sed`](https://manpages.debian.org/trixie/sed/sed.1.en.html) 命令是一个流编辑器，用于对文本进行流式处理。

> [`sed` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html)

```bash
sed [option...] <script> [file...]
```

`-i`：在原文件修改；`s`：替换；`g` ：全局替换

```bash
sed 's/old/new/' my-file.txt        # 替换每行第一个匹配
sed 's/old/new/g' my-file.txt       # 全局替换（一行内全部）
sed -i 's/old/new/g' my-file.txt    # 直接修改原文件
```

# `set`

## `set`

[`set`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#set) 用于设置当前 shell 的规则和 [Positional Parameter](<shell.md#Positional Parameter>)。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`set` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_26)

```sh
set [-abCefhmnuvx] [-o option] [argument...]

set [+abCefhmnuvx] [+o option] [argument...]

set -- [argument...]

set -o

set +o
```

```sh
set # 打印 shell 变量
```

## 设置 shell 的规则

```sh
set -u
echo "$not_exist"
# 展开未定义的参数时会报错

set +u
# 关闭这个规则
```

## 设置 shell 的 Positional Parameter

```sh
set -- [positional-parameter...]

set -- orange grape
echo "$1" # orange
echo "$2" # grape

set --    # 清空全部位置参数
echo "$1" # 空
```

# `shift`

[`shift`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#shift) 用于偏移当前 shell 的 [Positional Parameter](<shell.md#Positional Parameter>)。即把位置参数 `$1, $2, $3 …` 整体往前挪。`shift n` 丢弃前 `n` 个位置参数；不带 `n` 等价 `shift 1`。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`shift` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_27)

```sh
shift [n]
```

```sh
set -- a b c d
echo "$1 $2 $3" # a b c

shift
echo "$1 $2 $3" # b c d

shift 2
echo "$1" # d
```

# `source`

[`source`](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html#index-source) 用法同 [`.`](utilities.md#dot)。

# `stat`

## `stat`

[`stat`](https://manpages.debian.org/trixie/coreutils/stat.1.en.html) 用于显示指定文件的信息。

> [`stat` on POSIX](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html)

```bash
stat [option]... [file]..
```

## `stat -c`

`-c` 选项，是 `--format` 的简写，用于格式化 [`stat`](utilities.md#`stat`) 显示的信息。

```sh
stat -c <format-directive...> <file>
```

```bash
stat -c %w my-file.txt
# 2026-12-22 00:25:52.130289474 +0800
```

- `%w`：格式符，创建时间

# `sort`

[`sort`](https://manpages.debian.org/unstable/coreutils/sort.1.en.html) 用于对文本行进行排序。

```bash
sort [option...] <file...>
```

```bash
sort my-file.txt           # 默认按字典序排序
sort -r my-file.txt        # 逆序排序
sort -n my-file.txt        # 按数值排序
sort -k2 my-file.txt       # 以第 2 个字段作为排序键
sort -u my-file.txt        # 排序同时去重
```

# `su`

[`su`](https://manpages.debian.org/trixie/util-linux/su.1.en.html) 用于切换用户或组 ID。

```bash
su [option...] [user [argument...]]
# e.g.
su - jerry
```

- `-`：即 `--login`，将 shell 作为登录 shell 启动。
- `user`：欲切换到的用户，缺省时为 `root`。

# `sudo`

## `sudo`

[`sudo`](https://manpages.debian.org/trixie/sudo/sudo.8.en.html)（/ˈsuːduː/）用于以其他用户身份执行命令。当未指定 user 的时候，默认以 root 用户执行命令。

```bash
sudo [-u user] <command>
# e.g.
sudo apt update
```

## 将普通用户加入 sudo 组

```bash
# 将 jerry 加入 sudo 组
sudo usermod -aG sudo jerry
# 查看 sudo 组的用户
getent group sudo
# 重新登录生效
logout
```

# `systemctl`

## `systemctl`

[`systemctl`](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html) 用于检查和控制 [systemd(1)](https://manpages.debian.org/trixie/manpages-zh/systemd.1.zh_CN.html) 系统与服务管理器的状态。

```bash
systemctl [option...] <command> [unit...]
```

- [option](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#OPTIONS)
- [command](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#COMMANDS)
    - [Parameter Syntax](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Parameter_Syntax)
    - [Unit Commands](<utilities.md#`systemctl` Unit Commands>)
    - [Unit File Commands](<utilities.md#`systemctl` Unit File Commands>)
    - [Machine Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Machine_Commands)
    - [Job Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Job_Commands)
    - [Environment Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Environment_Commands)
    - [Manager State Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Manager_State_Commands)
    - [System Commands](<utilities.md#`systemctl` System Commands>)

## `systemctl` Unit Commands

`systemctl` [Unit Commands](<https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Unit_Commands_(Introspection_and_Modification)>)（单元命令）

```bash
# 查看状态
sudo systemctl status [pattern...|pid...]
# 启动
sudo systemctl start <pattern...>
# 停止
sudo systemctl stop <pattern...>
# 重启
sudo systemctl restart <pattern...>
```

## `systemctl` Unit File Commands

`systemctl` [Unit File Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#Unit_File_Commands)（单元文件命令）

```bash
# 查看开机启动
sudo systemctl is-enabled <unit...>
# 设置开机启动
sudo systemctl enable <unit...|path...>
# 禁用开机启动
sudo systemctl disable <unit...>
```

## `systemctl` System Commands

[System Commands](https://manpages.debian.org/trixie/systemd/systemctl.1.en.html#System_Commands)（系统命令）

```bash
# 关机
sudo systemctl poweroff
# 重启
sudo systemctl reboot
```

# `tail`

[`tail`](https://manpages.debian.org/unstable/coreutils/tail.1.en.html) 用于输出文件结尾部分。用法同 [`head`](utilities.md#`head`)。

```bash
tail [option...] <file...>
```

# `tar`

[`tar`](https://manpages.debian.org/unstable/tar/tar.1.en.html) 用来打包、解包归档文件（本身不自带压缩，压缩是附加功能）。

```bash
tar [option...] <file...>
```

```bash
tar -cvf archive.tar my-file.txt          # 打包
tar -xvf archive.tar                      # 解包
tar -czvf archive.tar.gz my-file.txt      # 打包 + gzip 压缩
tar -xzvf archive.tar.gz                 # 解压 tar.gz
tar -cjvf archive.tar.bz2 my-file.txt     # 打包 + bzip2 压缩
tar -xjvf archive.tar.bz2                # 解压 tar.bz2
tar -tvf archive.tar                      # 查看归档内文件列表
```

- `-c`：create，创建归档；
- `-x`：extract，提取；
- `-t`：list，查看；
- `-v`：verbose，显示过程；
- `-z` 对应 gzip，`-j` 对应 bzip2；
- `-f`：指定归档文件，必须放在选项最后。

# `times`

[`times`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#times) 用于输出 shell 自身、以及它所创建子进程累计占用的 CPU 时间。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`times` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_28)

```sh
times
```

```sh
times
# 0m0.026s 0m0.009s
# 0m0.003s 0m0.002s
```

# `touch`

[`touch`](https://manpages.debian.org/trixie/coreutils/touch.1.en.html) 用于创建或修改文件。

> [`touch` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/touch.html)

## 基础实现

1. **文件不存在**：新建一个空文件，同时设置时间戳。
2. **文件已存在**：更新它的时间戳（默认同时更新访问时间 `atime`、修改时间 `mtime`；注意一般不能直接改 `ctime`）。

```sh
touch <file...>
# e.g.
touch my-file.txt
```

# `trap`

[`trap`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#trap) 用于修改捕获信号的动作；当收到信号，执行预设动作。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`trap` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_29)

```sh
trap n [condition...]

trap -p [condition...]

trap [action condition...]
```

```sh
# INT 即按下 Ctrl+C 信号

# 修改 INT 信号的预设动作为 echo "got ctrl+c"
trap 'echo "got ctrl+c"' INT
Ctrl + C # 按 Ctrl+C 时打印 got ctrl+c，而不是直接退出

# 恢复 INT 默认行为
trap - INT
# 忽略 INT
trap '' INT
```

# `type`

[`type`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#type) 用于获取一个 utility 的类型。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`type` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/type.html)

## 基础实现

```sh
type <command-name>
# e.g.
type echo
# echo is a shell builtin
```

## `type -a`

`-a` 选项可列出全部定义

```sh
type grep
# grep is aliased to `grep --color=auto'

type -a grep
# grep is aliased to `grep --color=auto'
# grep is /usr/bin/grep
# grep is /bin/grep
```

# `ulimit`

[`ulimit`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#ulimit) 用于查看或设置当前 shell 进程的资源限制。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`ulimit` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ulimit.html)

```sh
ulimit [-H|-S] -a

ulimit [-H|-S] [-c|-d|-f|-n|-s|-t|-v] [newlimit]
```

```sh
ulimit -a       # 查看全部限制
ulimit -f 1024  # 设置文件大小上限
```

# `umask`

[`umask`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#umask) 用于查看 / 设置当前进程的文件创建掩码，决定新建文件、目录默认要关掉哪些权限。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`umask` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/umask.html)

```sh
umask [-S] [mask]
```

```sh
umask          # 输出掩码
umask -S       # 符号形式输出
umask 022      # 设置掩码
```

# `unalias`

[`unalias`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#unalias) 用于删除别名。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`unalias` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/unalias.html)

```sh
unalias <alias-name...>
unalias -a
```

```sh
unalias ll          # 删除 ll 别名
unalias -a          # 删除全部别名
```

# `uname`

[`uname`](https://manpages.debian.org/trixie/coreutils/uname.1.en.html) 用于显示系统信息。

> [`uname` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/uname.html)

```sh
uname [option...]
```

```sh
uname          # 内核名
uname -s       # 内核名
uname -a       # 全部信息
uname -r       # 内核版本
uname -m       # 机器硬件名
```

# `uniq`

[`uniq`](https://manpages.debian.org/unstable/coreutils/uniq.1.en.html) 用于去除相邻重复行。

```bash
uniq [option...] <file...>
```

```bash
uniq my-file.txt
uniq -c my-file.txt    # 统计每行重复次数
uniq -d my-file.txt    # 只输出重复过的行
uniq -u my-file.txt    # 只输出唯一、没有重复的行
```

# `unset`

[`unset`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#unset) 用于取消 [Variable Assignment](<shell.md#Variable Assignment>) 和 [Function Definition](<shell.md#Function Definition Command>)。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Special Built-In Utility](<shell.md#Special Built-In Utility>)。

> [`unset` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_30)

```sh
unset [-fv] <name...>
```

```sh
# 变量
var=hello
unset var
echo "$var" # 空

# 函数
foo() { echo hi; }
unset foo
foo # 找不到命令
```

# `useradd`

[`useradd`](https://manpages.debian.org/trixie/passwd/useradd.8.en.html) 用于创建新用户或更新默认新用户信息。它是一个通用的低级实用程序。在 Debian 系上，管理员通常使用 [`adduser`](utilities.md#`adduser`) 来替代。

```bash
useradd [option] <login>
# e.g.
sudo useradd -m jerry
# 创建 jerry 用户
```

# `usermod`

[`usermod`](https://manpages.debian.org/trixie/passwd/usermod.8.en.html) 用于修改用户账户文件。

```bash
usermod [option...] <login>
```

```bash
sudo usermod -aG sudo jerry
# 将 jerry 加入 sudo 组（重新登录生效）
```

```bash
sudo usermod -aG docker jerry
# 将 jerry 加入 docker 组（重新登录生效）
```

- 默认情况下，只有 `root` 用户或使用 `sudo` 前缀才能运行某些命令，如 `docker`。将当前用户加入 `docker` 组以后，可以不使用 `sudo` 来执行 `docker` 命令。
- 修改用户组以后，需重新登录，使用户组生效。

# `unzip`

[`unzip`](https://manpages.debian.org/unstable/unzip/unzip.1.en.html) 用于解压 zip 压缩包。

- 压缩配套命令是 [`zip`](utilities.md#`zip`)；

```bash
zip [option...] <zipfile> <file...>
```

```bash
unzip out.zip                 # 默认解压到当前目录
unzip -d ./dest out.zip       # 解压到指定目录
unzip -l out.zip              # 列出压缩包内文件，不解压
unzip -q out.zip              # 静默解压，不输出过程
unzip -o out.zip              # 覆盖已有文件，不提示
```

# `uptime`

[`uptime`](https://manpages.debian.org/unstable/procps/uptime.1.en.html) 用于显示系统运行时长。

```bash
uptime [option...]
```

```bash
uptime
uptime -p    # 以友好格式展示运行时长
uptime -s    # 输出系统启动时间
```

# `vi`

[`vi`](https://manpages.debian.org/trixie/vim/vi.1.en.html) 用于启动 vi 文本编辑器。

> [`vi` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/vi.html)

## 基础实现

```sh
vi <file>
# e.g.
vi my-file.txt # 启动 vi 文本编辑器编辑 my-file.txt
```

## Basics

```sh
# show version
vi
# open / create file
vi <file>
# into insert mode
i
# back to command mode
`Esc`
# exit
:q
# save and exit
:wq
```

## Command mode

- Default enter into command mode.

    ![image-20240406160608629](assets/image-20240406160608629.png)

- `Esc`: Back to command mode

- `dd`: Cut cursor line. `2dd`: Cut cursor and next line

- `yy`: Copy cursor line. `2yy`: Copy cursor and next line

- `p`: Paste at next line of cursor. `2p`: Paste at next line of cursor 2 times

- `Ctrl + F`: Page Up. `Ctrl + U`: Page Up Half.

- `Ctrl + B`: Page Down. `Ctrl + D`: Page Down Half.

## Insert mode

- Into insert mode
    - `i`: before cursor
    - `I`: line beginning
    - `a`: after cursor
    - `A`: line end
    - `o`: next new line
    - `O`: previous new line

- Edit
    - `^`: jump to line beginning
    - `$`: jump to line end

## Last line mode

- `:`: Into last line mode
- `:q`: exit
- `:wq`: save and exit
- `:set nu`: show line number
- `:set nonu`: close line number

# `wait`

[`wait`](https://manpages.debian.org/trixie/bash/bash-builtins.7.en.html#wait) 用于等待进程完成。它是一个 [Bash Built-In Utility](bash.md#Bash Built-In Utility)，同时也是一个 [Intrinsic Utility](shell.md#Intrinsic Utility)。

> [`wait` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/wait.html)

```sh
wait [pid...]
```

```sh
sleep 5 & # [1] 3292，休眠5秒，放到后台执行
wait "$!" # [1]+  Done  sleep 5，等待上一个后台进程完成
echo $?   # 0，打印最后一条命令的退出状态
```

# `wc`

[`wc`](https://manpages.debian.org/unstable/coreutils/wc.1.en.html) 用于统计文件的行数、单词数、字节数。

```bash
wc [option...] <file...>
```

```bash
wc my-file.txt       # 默认同时输出 行数、单词数、字节数
wc -l my-file.txt    # 只统计行数
wc -w my-file.txt    # 只统计单词数
wc -c my-file.txt    # 只统计字节数
wc -m my-file.txt    # 只统计字符数
```

# `which`

[`which`](https://manpages.debian.org/trixie/gnu-which/which.1.en.html) 用于定位 [utility](shell.md#Utility) 的路径。

```bash
which [option...] <utility>
```

```bash
which ls     # /usr/bin/ls
which -a ls  # 输出全部匹配路径，不只第一个
```

# `who`

[`who`](https://manpages.debian.org/trixie/coreutils/who.1.en.html) 用于显示当前登录到系统的用户信息。

> [`who` on POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/who.html)

```sh
who [option...] [file | arg1 arg2]
```

```sh
who      # 列出系统上所有登录会话
who am i # 只看自己当前终端登录会话，等价 who -m
who -a   # 等价于 who -b -d --login -p -r -t -T -u
```

# `whoami`

[`whoami`](https://manpages.debian.org/trixie/coreutils/whoami.1.en.html) 用于打印当前用户名。

```sh
whoami [option...]
```

```bash
# 查看当前用户名
whoami
```

# `zip`

[`zip`](https://manpages.debian.org/unstable/zip/zip.1.en.html) 用于创建 zip 压缩包。

- 它同时完成打包 + 压缩，不需要搭配 tar；
- 解压配套命令是 [`unzip`](utilities.md#`unzip`)；

```bash
zip [option...] <zipfile> <file...>
```

```bash
zip out.zip my-file.txt
zip -r out.zip dir/        # 递归打包目录
zip -q out.zip my-file.txt # 静默模式，不输出过程
```
