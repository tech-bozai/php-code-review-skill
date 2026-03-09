---
name: php-code-review
description: Use when completing PHP features, before committing, or before merging PRs - covers PHP, HTML, CSS, JavaScript, and Phalcon framework specifics
---

# PHP 全栈代码审核

审核 PHP 及其前端代码（HTML/CSS/JavaScript），包含 Phalcon 框架专项检查，输出教学风格报告。

## 使用时机

- 完成一个功能后提交前自检
- PR 合并前的代码审核
- 发现可疑代码需要快速评估

## 执行流程

**第一步：确认模式**

询问用户：
- A) 自检模式（审核当前改动）→ 执行 `git diff HEAD`
- B) PR 模式（审核完整分支）→ 请用户提供 base/head SHA

**第二步：收集上下文**

问用户："这次改动实现了什么？有无特殊背景或需要重点关注的部分？"

**第三步：派发子 agent**

使用 Task 工具，以 `php-code-reviewer` 类型派发子 agent，填写 `php-reviewer.md` 模板。

占位符：
- `{WHAT_WAS_IMPLEMENTED}` - 实现了什么功能
- `{CONTEXT}` - 用户提供的背景信息
- `{CODE_OR_DIFF}` - 代码内容或 git diff 输出
- `{FOCUS_AREAS}` - 用户指定的重点关注领域（可空）

**第四步：处理报告**

收到报告后，按优先级引导处理：

```
Critical  → 立即修复，不得提交
Important → 本次提交前修复
Minor     → 记录，后续处理
教学建议   → 学习参考，无需立即行动
```

对每个 Critical 问题，确认用户已理解后再继续。

## 自检模式快捷方式

```bash
git diff HEAD          # 查看未暂存的改动
git diff --cached      # 查看已暂存的改动
git diff HEAD~1        # 查看最后一次提交的改动
```

## 注意事项

- 不因"改动很小"而跳过 Critical 等级的检查
- 用户不认同某条建议时，鼓励技术讨论而非盲目修改
- 教学建议优先讲"为什么"，帮助团队成长

参见模板：php-code-review/php-reviewer.md
