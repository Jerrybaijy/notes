---
title: shell-command-language
author: Jerry.Baijy
tags:
  - dev
  - code-language
  - shell
---

# Overview

[**Shell Command Language**](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)（Shell 命令语言），是用于编写 Shell 脚本的命令语言。

> [Shell Command Language - POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/idx/shell.html)

# 变量

## 赋值

变量名和等号之间不能有空格。

```bash
NAME="World"
AGE=30
```

## 引用变量

使用 `$` 符号来引用变量的值。

```bash
NAME="World"
echo "Hello, $NAME"
```

使用 `{}` 可规定变量的边界

```bash
NAME="World"

echo "Hello, $NAME!" # 此种写法也可以运行，容易产生歧义，但不易维护。
echo "Hello, ${NAME}!" # 使用花括号使变量名更清晰
```

## 环境变量

> [`export`](<shell-commands.md#`export`>)

# 数据类型

## String

### 边界标记

Shell 中的[字符串边界标记](code-general.md#边界标记)可以用单引号，也可以用双引号，也可以不用引号。

- **双引号**：优先使用 `"`，可以对字符串中的字符进行**特殊处理**，如引用变量、转义等。

    ```bash
    # 引用变量
    NAME="World"
    echo "Hello, ${NAME}!" # Hello, World!
    
    # 转义
    echo "Hello, \"World\"!" # Hello, "World"!
    ```

- **单引号**：会**完全保留**其中的字符，不进行任何特殊的处理。

    ```bash
    NAME="World"
    echo 'Hello, ${NAME}!' # Hello, ${NAME}!
    ```

### 转义

在 Shell 中可以使用转义字符 `\` 对**不以单引号为边界标记**的字符串中的内容进行转义。

```sh
# 转义双引号字符串中的双引号
echo "Hello, \"World\"!" # Hello, "World"!

# 转义无边界标记字符串中的双引号
echo Hello, \"World\"! # Hello, "World"!

# 不能转义单引号字符串中的双引号
echo 'Hello, \"World\"!' # Hello, \"World\"!
```

## Array

> [Shell 数组](https://www.runoob.com/linux/linux-shell-array.html)

# 运算符

> [Shell 运算符](https://www.runoob.com/linux/linux-shell-basic-operators.html)

# 管道符

**`|`**：管道符，命令输出传递；e.g.：打开 `tmp` 目录中的 `html.py` 文件，然后找出字符串 `jquery-1.11.3.min.js`

```bash
cat /tmp/html.py | grep jquery-1.11.3.min.js
```

# 控制结构

## 选择结构

使用方括号 `[ ... ]` 或双层方括号 `[[ ... ]]` 进行条件测试。

```bash
if [ -f "venv/bin/activate" ]; then
    # Linux/macOS/Git Bash
    source venv/bin/activate
elif [ -f "venv/Scripts/activate" ]; then
    # Windows (WSL 或部分环境可能需要)
    source venv/Scripts/activate
else
    echo "错误：无法找到虚拟环境激活脚本。"
    exit 1
fi
```

## 循环结构

```bash
for file in *.log; do
    echo "Processing $file"
done

i=0
while [ $i -lt 5 ]; do
    echo $i
    i=$((i + 1)) # Bash 算术扩展
done
```

# 函数

```bash
my_function() {
    echo "Executing function with argument: $1"
    return 0
}

my_function "test_value"
```

# Shell 花括号扩展

**花括号扩展**是 Shell 语言（特指 Bash、Zsh 等）提供的一种**字符串生成机制**，它主要用于方便地创建文件列表、路径或一系列命令参数。它在 Shell **解析命令行时**发生在变量替换和命令执行**之前**。

**注意**：花括号内的元素间不能有空格，否则 Shell 会视为普通字符（例：`{a, b}` 会被解析为 `{a,` 和 `b}` 两个错误字符串）。

## 基本语法

```bash
# 花括号扩展
前缀{项1,项2,项3...}后缀

# 扩展之后
前缀项1后缀 前缀项2后缀 前缀项3后缀 ...
```

## 创建多个同级目录/文件

```bash
# 目录：等价于 mkdir -p a b c（生成3个同级目录）
mkdir -p {a,b,c}

# 文件：等价于 touch file1.txt file2.txt file3.txt（生成3个文件）
touch file{1,2,3}.txt
```

## 共享前缀/后缀

```bash
# 目录：等价于 mkdir -p a/b a/c a/d（a下创建b、c、d子目录）
mkdir -p a/{b,c,d}

# 文件：等价于 touch src/index.js src/app.js src/utils.js（src目录下生成3个JS文件）
touch src/{index,app,utils}.js
```

## 嵌套扩展

```bash
# 目录：生成 a/b/x、a/b/y、a/c（嵌套+平级结合）
mkdir -p a/{b/{x,y},c}

# 最终结构：
a/
├── b/
│   ├── x/
│   └── y/
└── c/

# 扩展为: a1 a2 b1 b2
echo {a,b}{1,2}
```

## 范围扩展

```bash
# 数字范围：生成 dir1~dir5（5个目录）
mkdir -p dir{1..5}

# 字母范围：生成 file_a~file_e（5个文件）
touch file_{a..e}.txt

# 逆序范围：生成10~6（倒序目录）
mkdir -p num{10..6}

# 步长扩展（Bash 4.0+支持）：生成2、4、6（步长为2）
mkdir -p step{2..6..2}
```

## 综合示例

```bash
# 前端（React）+ 后端（Flask）+ 数据库（MySQL）目录一次性创建
mkdir -p \
frontend/{public/{static/{css,js,images},favicon.ico},src/{components,hooks,pages,utils}} \
backend/{app/{api,models,config,logs},src,requirements.txt} \
db/{sql,migrations,backup}
```
