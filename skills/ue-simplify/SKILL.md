---
name: ue-simplify
description: 用 ue-simplifier 代理简化 UE 项目中指定分支或未提交改动的代码，不改变行为。用户说"简化一下""simplify 这个分支""ue-simplify"时使用。
argument-hint: "[基准分支]，省略则只处理当前未提交的改动"
---

# UE 代码简化

参数：$ARGUMENTS（可选的基准分支）

1. 确定 `<WT>`：当前目录所在仓库的根目录（`git rev-parse --show-toplevel`）。如果当前目录不在 git 仓库里，或用户说的是另一个工作区，先问用户要处理哪个目录。
2. 确定范围命令：
   - 给了基准分支：`git -C <WT> diff <基准>...HEAD`，加上 `git -C <WT> diff HEAD` 和 `git -C <WT> ls-files --others --exclude-standard`（未提交和未跟踪的改动）。先确认基准分支存在（`git -C <WT> rev-parse --verify <基准>`）。
   - 没给：只用 `git -C <WT> diff HEAD` 和未跟踪文件清单。
   - 范围为空就告诉用户，不派代理。
3. 用 Agent 工具派出 `ue-simplifier`（subagent_type: `ue-simplifier`），提示中写明 `<WT>` 的绝对路径、范围命令，以及从对话中能看出的改动意图。
4. 把代理的报告转给用户，并附上 `git -C <WT> diff --stat` 显示它改了哪些文件。不编译、不提交；简化结果是否保留由用户决定。
