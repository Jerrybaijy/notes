# POSIX Shell 笔记目录详解

本文以 POSIX.1-2024（Issue 8）的 XCU Chapter 2 — Shell Command Language 为组织依据。

## Shell Introduction

## Quoting

## Token Recognition

## Reserved Words

## Parameters and Variables

## Word Expansions

## Redirection

## Exit Status and Errors

## Shell Commands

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

## Pattern Matching Notation

## Special Built-In Utilities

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

保留 POSIX 官方的 15 个章节作为一级目录，在每个章节下面再根据 POSIX 的具体小节建立二级目录。这样笔记既能与标准原文对应，也方便以后查找 Bash、Dash、Zsh 的实现差异。