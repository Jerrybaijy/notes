# POSIX Shell 笔记目录详解

本文以 POSIX.1-2024（Issue 8）的 XCU Chapter 2 — Shell Command Language 为组织依据。

[11](shell-note-recommand.md)

## Shell Introduction（Shell 简介）

**主要讲什么：**

介绍 Shell 是什么，以及 Shell 如何解释和执行命令。

主要涉及：

- Shell 的作用和基本工作原理。
- Shell 命令语言的基本概念。
- Shell 如何读取、解析和执行输入。
- 交互式 Shell 与非交互式 Shell。
- Shell 脚本的基本执行方式。
- Shell 的环境和启动行为。

**建议记录：**

- Shell 的定义。
- Shell 与操作系统、终端、命令行解释器之间的关系。
- POSIX Shell 与 Bash、Zsh 的关系。
- 交互式 Shell 和非交互式 Shell 的区别。

## Quoting（引用）

**主要讲什么：**

控制 Shell 如何解释字符，避免某些字符被当作特殊语法处理。

主要涉及：

- Escape Character（转义字符）
- Single-Quotes（单引号）
- Double-Quotes（双引号）
- Dollar-Single-Quotes（美元单引号）

例如：

```sh
name="Jerry"

echo '$name'
echo "$name"
echo \$name
```

**建议记录：**

- 单引号的作用和规则。
- 双引号的作用和规则。
- 反斜杠的转义规则。
- 美元单引号的作用和规则。
- 引号对变量展开的影响。
- 引用与特殊字符的关系。

## Token Recognition（词法单元识别）

**主要讲什么：**

Shell 如何将输入的字符序列识别为不同的 Token（词法单元）。

例如：

```sh
echo "Hello World"
```

Shell 需要识别：

- `echo`：一个词法单元。
- `"Hello World"`：一个经过引用处理的词法单元。

主要涉及：

- Token 的识别规则。
- 操作符（Operator）。
- 保留字的识别条件。
- 引号与 Token 识别之间的关系。
- 注释的识别。
- Alias Substitution（别名替换）。
- Token Recognition 与后续语法分析的关系。

**建议记录：**

- Token 的定义。
- Word 与 Operator 的区别。
- Token Recognition 的基本过程。
- Shell 如何识别命令中的空格、换行和特殊符号。
- 别名替换的条件和规则。

## Reserved Words（保留字）

**主要讲什么：**

Shell 中具有特殊语法意义的单词。

例如：

```sh
if
then
else
elif
fi
for
while
do
done
case
esac
```

这些单词在特定语法位置具有特殊意义。

**建议记录：**

- POSIX 定义的保留字。
- 保留字与普通单词的区别。
- 保留字的识别条件。
- 保留字与引用的关系。
- 保留字在 Shell Grammar 中的作用。

## Parameters and Variables（参数与变量）

**主要讲什么：**

Shell 如何保存、访问和管理参数及变量。

主要涉及：

- Positional Parameters（位置参数）
- Special Parameters（特殊参数）
- Shell Variables（Shell 变量）

例如：

```sh
name="Jerry"

echo "$name"
echo "$1"
echo "$#"
echo "$@"
echo "$?"
```

**建议记录：**

- Parameter 与 Variable 的区别。
- 变量的赋值和引用。
- 位置参数：`$1`、`$2` 等。
- 特殊参数：`$#`、`$@`、`$?`、`$$` 等。
- Shell 变量的作用域和环境属性。
- `export` 的作用。
- 环境变量与 Shell 变量的关系。

## Word Expansions（词展开）

**主要讲什么：**

Shell 在执行命令之前，如何对命令中的 Word 进行展开和处理。

这是 Shell 最重要的章节之一。

主要涉及：

- Tilde Expansion（波浪号展开）
- Parameter Expansion（参数展开）
- Command Substitution（命令替换）
- Arithmetic Expansion（算术展开）
- Field Splitting（字段分割）
- Pathname Expansion（路径名展开）
- Quote Removal（引号移除）

例如：

```sh
name="Jerry"

echo "$name"
echo "$(date)"
echo "$((1 + 2))"
echo ~
echo *.txt
```

**建议记录：**

- 各种展开方式的语法。
- 各种展开方式的执行时机。
- 不同展开方式的执行顺序。
- 展开结果如何影响命令参数。
- 引号如何影响展开结果。
- Field Splitting 与 Pathname Expansion 的区别。

尤其要理解：Shell 中的变量展开、命令替换和算术展开，并不是同一回事。

## Redirection（重定向）

**主要讲什么：**

控制命令从哪里读取输入，以及将输出发送到哪里。

主要涉及：

- Input Redirection（输入重定向）
- Output Redirection（输出重定向）
- Appending Output（追加输出）
- Here-Document（Here 文档）
- File Descriptor（文件描述符）
- Duplicating File Descriptors（复制文件描述符）
- 读写文件描述符

例如：

```sh
# 输入重定向
cat < input.txt

# 输出重定向
echo "Hello" > output.txt

# 追加输出
echo "World" >> output.txt

# Here-Document
cat << EOF
Hello
World
EOF
```

**建议记录：**

- 文件描述符的概念。
- 标准输入、标准输出、标准错误。
- `>`、`<`、`>>` 等重定向操作符。
- `2>`、`2>&1` 等用法。
- Here-Document 的语法和引用规则。
- 重定向的处理顺序。

## Exit Status and Errors（退出状态与错误）

**主要讲什么：**

Shell 如何判断命令执行成功还是失败，以及发生错误时应该如何处理。

主要涉及：

- Shell Errors（Shell 错误）
- Exit Status（退出状态）
- 命令执行结果的状态传递。
- 不同错误对 Shell 执行的影响。

例如：

```sh
ls
echo $?
```

`$?` 表示最近执行的命令的退出状态。

通常：

- `0`：成功。
- 非 `0`：失败或其他非成功状态。

**建议记录：**

- Exit Status 的定义。
- 命令退出状态的获取。
- Shell 自身错误与命令执行失败的区别。
- 不同错误发生时 Shell 的处理方式。

## Shell Commands（Shell 命令）

**主要讲什么：**

定义 Shell 命令的组成形式，以及不同命令之间如何组合执行。

主要涉及：

- Simple Commands（简单命令）
- Pipelines（管道）
- Lists（命令列表）
- Compound Commands（复合命令）
- Function Definition（函数定义）

例如：

```sh
# Simple Command
echo "Hello"

# Pipeline
cat file.txt | grep "Hello"

# AND-OR List
mkdir test && cd test

# Compound Command
if [ -f file.txt ]; then
    echo "Found"
fi

# Function
hello() {
    echo "Hello"
}
```

**建议记录：**

- Simple Command 的组成结构。
- 命令执行与参数传递。
- Pipeline 的执行规则。
- `;`、`&`、`&&`、`||` 的区别。
- 子 Shell 与命令分组。
- `if`、`for`、`while`、`case` 等复合命令。
- 函数的定义和调用。

## Shell Grammar（Shell 语法）

**主要讲什么：**

用形式化语法描述 POSIX Shell 命令语言的结构。

与 Token Recognition 不同：

- Token Recognition 研究如何识别词法单元。
- Shell Grammar 研究这些词法单元如何组成合法的 Shell 命令。

例如：

```sh
if [ "$value" = "yes" ]; then
    echo "Yes"
fi
```

Shell Grammar 规定 `if`、条件命令、`then`、命令列表和 `fi` 如何组合。

**建议记录：**

- Shell Grammar 的基本概念。
- Grammar 中使用的语法符号。
- Simple Command 的语法结构。
- Compound Command 的语法结构。
- Pipeline 和 List 的语法结构。
- 函数定义的语法结构。

## Job Control（作业控制）

**主要讲什么：**

Shell 如何管理和控制正在运行的作业（Job）。

主要涉及：

- Jobs（作业）
- Job Control（作业控制）
- Foreground Jobs（前台作业）
- Background Jobs（后台作业）
- Job Identifiers（作业标识符）
- Job Suspension（作业挂起）
- Job Resumption（作业恢复）

例如：

```sh
# 后台执行
sleep 100 &

# 查看作业
jobs

# 将作业恢复到前台
fg
```

**建议记录：**

- Job 与 Process 的区别。
- 前台作业与后台作业。
- 作业标识符。
- `jobs`、`fg`、`bg` 的作用。
- 作业挂起和恢复。
- 作业控制与终端之间的关系。

## Signals and Error Handling（信号与错误处理）

**主要讲什么：**

Shell 如何处理操作系统发送的信号，以及如何处理执行过程中发生的错误。

主要涉及：

- Signals（信号）
- Signal Handling（信号处理）
- Trap Actions（信号捕获动作）
- Shell 在不同执行环境中的错误处理。

例如：

```sh
trap 'echo "Interrupted"' INT

while :
do
    sleep 1
done
```

这里通过 `trap` 设置对 `INT` 信号的处理动作。

**建议记录：**

- 信号的基本概念。
- 常见信号及其作用。
- `trap` 命令。
- 信号默认处理行为。
- Shell 收到信号后的处理规则。
- 不同类型 Shell 错误的处理方式。

## Shell Execution Environment（Shell 执行环境）

**主要讲什么：**

定义 Shell 执行命令时所处的环境，以及不同执行环境之间的关系。

主要涉及：

- Shell Environment（Shell 环境）
- Subshell Environment（子 Shell 环境）
- Working Directory（工作目录）
- Environment Variables（环境变量）
- Shell Options（Shell 选项）
- Shell Functions（Shell 函数）
- File Descriptors（文件描述符）
- Traps（信号捕获设置）

例如：

```sh
name="Jerry"

(
    name="Tom"
    echo "$name"
)

echo "$name"
```

输出：

```text
Tom
Jerry
```

括号中的命令在子 Shell 环境中执行，对变量的修改不会影响外部 Shell。

**建议记录：**

- Shell 执行环境的组成。
- 当前 Shell 与 Subshell 的区别。
- 子 Shell 的创建条件。
- 环境变量的继承。
- 工作目录的继承。
- Shell 变量和函数的继承规则。

## Pattern Matching Notation（模式匹配表示法）

**主要讲什么：**

定义 Shell 如何使用模式（Pattern）匹配字符串。

注意：这里的 Pattern Matching 与正则表达式（Regular Expressions）不是同一个概念。

主要涉及：

- 普通字符匹配。
- 特殊模式字符。
- 单字符匹配。
- 字符集合匹配。
- 字符范围匹配。
- 字符类。

例如：

```sh
ls *.txt
```

这里的 `*.txt` 就是 Shell 的模式匹配表达式。

其他示例：

```sh
case "$name" in
    J*) echo "Starts with J" ;;
    *)  echo "Other" ;;
esac
```

**建议记录：**

- Pattern 的定义。
- `*`、`?`、`[...]` 的作用。
- 字符范围与字符类。
- Pattern Matching 与 Regular Expressions 的区别。
- 模式匹配在路径名展开、`case` 和参数展开中的应用。

## Special Built-In Utilities（特殊内建实用程序）

**主要讲什么：**

定义 POSIX Shell 中具有特殊地位的一类内建实用程序。

例如：

```sh
export PATH="/usr/local/bin:$PATH"

readonly name="Jerry"

set -- one two three

. ./config.sh

eval 'echo Hello'
```

这些命令并非普通的外部可执行程序，而是由 Shell 自身实现的特殊内建实用程序。

主要涉及：

- 特殊内建实用程序的定义。
- 特殊内建实用程序的执行规则。
- 命令搜索与执行时的特殊处理。
- 错误发生时的特殊行为。

**建议记录：**

- Built-In Utility 的定义。
- Special Built-In Utility 的定义。
- POSIX 规定的特殊内建实用程序列表。
- 特殊内建与普通内建的区别。
- 特殊内建与外部实用程序的区别。

## 章节之间的学习关系

虽然官方按照规范结构排列，但从学习角度看，可以分成五个知识阶段：

### 基础语法

理解 Shell 如何识别和解释输入：

- Shell Introduction
- Quoting
- Token Recognition
- Reserved Words

### 数据与展开

理解 Shell 如何保存和处理数据：

- Parameters and Variables
- Word Expansions
- Pattern Matching Notation

### 命令执行

理解命令如何组织、执行和控制输入输出：

- Redirection
- Shell Commands
- Shell Grammar
- Special Built-In Utilities

### 执行控制

理解命令执行结果、作业和信号处理：

- Exit Status and Errors
- Job Control
- Signals and Error Handling

### 执行环境

理解 Shell 运行时的环境和状态：

- Shell Execution Environment

## 官方参考文档

- [XCU Chapter 2 — Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)
- [XCU Chapter 3 — Utilities](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/contents.html)
- [XBD — Base Definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/contents.html)

**笔记组织建议：**

保留 POSIX 官方的 15 个章节作为一级目录，在每个章节下面再根据 POSIX 的具体小节建立二级目录。这样笔记既能与标准原文对应，也方便以后查找 Bash、Dash、Zsh 的实现差异。