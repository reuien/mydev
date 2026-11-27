---
type: project
slug: aetherflow
name: AetherFlow
summary: 基于 Go 的 AI 工作流执行平台，围绕 DAG 调度、有界并发与执行恢复构建可视化工作流。
techStack: [Go, PostgreSQL, pgx, sqlc, React, TypeScript]
codeUrl: https://github.com/reuien/aetherflow
demoUrl: null
coverImageUrl: null
sortOrder: 1
---
## 项目介绍

AetherFlow 是一个 AI 工作流执行平台。用户通过可视化工作台编排节点，系统校验工作流定义并编译为有向无环图（DAG），按照依赖关系调度 HTTP 请求与模型调用。

## 关键设计

### 依赖调度与并发控制

前置依赖满足后，节点进入可执行状态。通过有界工作池和队列控制并发与排队，并支持节点超时、重试和取消。

### 执行记录与恢复

使用 PostgreSQL 保存执行记录和节点检查点。恢复前生成恢复计划，结合节点状态、执行策略与幂等条件判断是否重新执行，避免盲目重跑可能产生副作用的任务。

### 模型接入与工作台

通过 AI Gateway 和 Provider 抽象组织模型调用，当前标准部署使用 DeepSeek。工作台支持编辑和校验工作流，查看执行历史、节点结果与实时事件。

## 当前状态

项目处于开发和验证阶段，采用单进程执行模型；真实模型端到端验收尚未完成。
