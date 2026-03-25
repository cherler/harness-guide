# Harness Engineering Guide

一份面向 AI Agent 工程实践的操作指南，帮助团队把 AI 开发从“能写点代码”推进到“能稳定交付任务”。

## Why

当 AI Agent 开始接手真实项目时，常见问题通常不是“模型不够聪明”，而是缺少一套可靠的执行框架。

典型症状包括：

- 上下文越积越多，任务越做越偏
- 相同错误反复重试，陷入死循环
- 自称完成，但实际没通过验证
- 没搞清边界，误改不该改的内容

这份指南的目标，就是为这些问题提供一套通用的 Harness：

- 有流程
- 有护栏
- 有验证
- 有回退

## What Is Inside

这不是一本偏理论的 AI 讨论文档，而是一份偏工程落地的手册，核心内容包括：

- 从零开始做项目时的需求澄清和 Spec 驱动流程
- 接手已有项目时的初始化检查清单
- Agent 在执行任务时必须遵守的核心原则
- 上下文管理和 SmartZone 控制方法
- 标准执行流程：Research -> Plan -> Implement -> Verify
- 质量门控设计：lint、test、build、类型检查
- Doom Loop、上下文耗尽、环境启动失败等常见故障处理
- AGENTS.md、progress.md、init.sh、Spec 模板等配套规范

## Who This Is For

适合以下角色：

- 直接让 AI Agent 参与研发的人
- 负责设计 AI 工作流和工程规范的团队
- 想把 AI 从“聊天助手”升级为“工程执行者”的项目负责人

如果你的场景包括这些内容，这份指南会比较有用：

- 让 AI 改一个已有仓库
- 让 AI 从 PRD 或想法开始做 MVP
- 给 AI 明确职责边界和执行流程
- 为团队沉淀一套可复用的 Agent 开发规范

## Core Ideas

整份指南的核心思想可以概括成 4 点：

### 1. Validate Before Moving On

每推进一步，都要尽快验证一步。没有通过验证的修改，不应该继续累积。

### 2. Keep Context Under Control

上下文不是越多越好。超过一定体量后，模型遵循指令和保持推理质量的能力会明显下降。

### 3. Use a Structured Workflow

任务执行应拆成固定阶段，而不是直接跳到写代码：

```text
Research -> Plan -> Implement -> Verify
```

### 4. Stop on Unknowns

需求矛盾、边界不清、连续失败、未知错误，不应该靠“多试几次”解决，而应该停止、记录、报告。

## Quick Start

根据你的场景，直接从对应章节开始：

### 已有项目

从“项目启动标准流程”开始，先完成：

1. 阅读关键文件，例如 AGENTS.md、README、progress.md
2. 检查环境、依赖、构建和测试是否正常
3. 确认架构约束、工具边界和资源限制
4. 再进入正式任务执行

### 从零开始

从“从零开始协议”开始，先完成：

1. 明确核心目标和验收标准
2. 写声明式 Spec，而不是直接指定实现细节
3. 收敛 MVP 范围，避免一开始做得过大
4. 再拆任务、排里程碑、进入开发

## Document Map

整份指南可以按下面的方式理解：

- 第 0 节：从零开始协议
- 第 1-3 节：背景、原则、四大实践支柱
- 第 4-5 节：AGENTS.md 编写与项目启动流程
- 第 6-8 节：防崩溃、熵管理、质量门控
- 第 9-10 节：成熟度模型与快速参考卡片
- 附录：模板、决策树、故障处理和项目类型检测参考

## Included Templates

指南里不仅有原则，也提供了能直接落地的模板和规范：

- AGENTS.md：定义 Agent 的职责、边界、禁区和升级规则
- progress.md：记录当前任务状态、阻塞、决策和上下文使用量
- init.sh：自动检测项目类型并执行基础环境验证
- Spec 模板：帮助从需求走到可执行方案

这些内容组合起来，目的是让 AI Agent 的工作过程变得：

- 可观察
- 可验证
- 可协作
- 可回退

## Recommended Reading Order

第一次阅读建议按这个顺序：

1. 先看完整文档，建立整体框架
2. 再重点阅读与你当前场景对应的章节
3. 最后把附录里的模板落到实际项目里

## Full Guide

完整文档见 [harness_guide_full.md](/Volumes/E/github/harness-guide/harness_guide_full.md)。
