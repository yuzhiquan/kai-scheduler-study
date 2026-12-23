# KAI-Scheduler 学习笔记

> 基于本地代码 `~/source/KAI-Scheduler` 的 `bd46a3e1`。代码变动后，函数名比行号更可靠。
> 本目录只放学习笔记，不修改 KAI-Scheduler 仓库。

## KAI 是什么

面向 GPU / AI 负载的 Kubernetes 调度器，基于 kube-batch 演进而来，采用插件架构。
它解决默认调度器不擅长的几件事：

| 需求 | KAI 的做法 |
|---|---|
| 分布式训练要么全部启动、要么都不启动 | PodGroup + gang scheduling，支持层级 SubGroup |
| 多团队共享 GPU | 层级 Queue：保底配额（deserved）+ 超额按优先级和权重分配 |
| 资源被借走后要能要回来 | `reclaim` / `preempt` 动作驱逐任务 |
| 碎片化 | `consolidation` 动作挪动可抢占任务 |
| 单卡多任务 | GPU sharing（资源预留 + Binder） |

## 阅读顺序

| 篇 | 回答的问题 |
|---|---|
| [01 整体架构](01-architecture.md) | 有哪些组件，代码在哪，怎么跑起来 |
| [02 一个调度周期](02-scheduling-cycle.md) | Session / Action / Plugin / Statement 如何配合 |
| [03 一个 Pod 的一生](03-pod-lifecycle.md) | 从 `kubectl apply` 到绑定到节点 |
| [04 队列、公平份额与回收](04-fairness-reclaim.md) | 谁先调度，资源不够时驱逐谁 |

## 配合知识图谱使用

`~/source/KAI-Scheduler/.understand-anything/knowledge-graph.json` 里有 10 个分层和 14 步导览，
用 `/understand-dashboard` 打开。图谱不含测试文件，`calls` 边也不完整，
“谁调用了它”请以 `rg` 或 IDE 的结果为准。

## 建议节奏

1. 跑起来，提交一个示例 Pod（01 篇末尾）。
2. 读 02 篇，同时打开 `pkg/scheduler/scheduler.go` 的 `runOnce`。
3. 读 03 篇，对着 `kubectl get podgroups,bindrequests -A -w` 观察。
4. 读 04 篇，造两个队列，让一个队列借资源、另一个队列要回来。
