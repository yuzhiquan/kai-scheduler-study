# 03 一个 Pod 的一生

```mermaid
sequenceDiagram
    participant U as 用户
    participant API as API Server
    participant AD as admission
    participant PG as podgrouper
    participant S as scheduler
    participant B as binder
    U->>API: 创建工作负载
    API->>AD: webhook 改写与校验
    PG->>API: 创建 PodGroup，给 Pod 打标记
    S->>API: 创建 BindRequest
    B->>API: 预留资源，绑定 Pod
```

## 1. admission

`pkg/admission/webhook/v1alpha2/`：`podhooks` 是入口，按功能分 `gpusharing`、`nvfractions`、
`hamicore`、`runtimeenforcement`、`deviceaccess`。队列层级的校验在 `webhook/queuehooks`。

## 2. podgrouper

`pkg/podgrouper/pod_controller.go` 的 `Reconcile`：

1. `schedulerName` 不匹配，忽略。
2. 带 `kai.scheduler/skip-podgrouper`（Pod 或任一 owner），忽略。
3. `GetPodOwners` 沿 ownerReference 找到最顶层 owner。
4. `GetPGMetadata` 按 owner 类型选插件，得出 minMember、队列、优先级。
5. `ApplyToCluster` 创建或更新 PodGroup。
6. `assignPodToGroupAndSubGroup` 把归属写回 Pod。

新增工作负载类型看 `docs/developer/pod-grouper.md`。

## 3. scheduler

见 [02 篇](02-scheduling-cycle.md)。提交时的调用链：

```
Statement.Commit → commitAllocate → Session.BindPod → SchedulerCache.Bind → createBindRequest
```

调度器**不直接调用 Kubernetes 的 binding 接口**。

## 4. binder

`pkg/binder/controllers/bindrequest_controller.go` 读取 BindRequest，调用 `binding/binder.go` 的 `Bind`：

1. 同步节点上的 GPU 预留状态。
2. 如果是共享 GPU，预留 GPU。
3. 执行插件 `PreBind`（卷、DRA 等）。
4. 把绑定信息写到 Pod。
5. 调 `pods/binding` 子资源。返回错误时会直接读 API Server 确认是否其实已经成功。
6. 执行插件 `PostBind`。

失败时 `Rollback`：回滚插件、移除 GPU group 标签、重新同步预留。

**为什么拆出 binder**：绑定慢且容易失败，不应阻塞调度周期，重试和退避也在这里处理
（`docs/developer/binder.md`）。

## 观察实验

```bash
kubectl get pods,podgroups,bindrequests -w
kubectl get podgroup <name> -o yaml          # 看调度结论和原因
kubectl logs -n kai-scheduler deploy/binder
```

Pod 一直 Pending 时，按这个顺序查：

| 现象 | 查哪里 |
|---|---|
| 没有 PodGroup | podgrouper 日志、`schedulerName`、队列标签 |
| 有 PodGroup、没有 BindRequest | PodGroup 的事件和状态、scheduler 日志 |
| 有 BindRequest、没绑定 | BindRequest 状态、binder 日志 |

仓库里的 `.agents/skills/kai-pending` 是专门的排查手册。
