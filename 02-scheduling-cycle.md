# 02 一个调度周期

默认调度器是逐个 Pod 处理队列；KAI 是**周期性地对整个集群做一次快照，再按 PodGroup 决策**。

## 主循环

`pkg/scheduler/scheduler.go`：

```go
func (s *Scheduler) Run(stopCh <-chan struct{}) {
    s.cache.Run(stopCh)
    s.cache.WaitForCacheSync(stopCh)
    go func() { wait.Until(s.runOnce, s.schedulePeriod, stopCh) }()
}
```

`runOnce` 精简后：

```go
ssn, _ := framework.OpenSession(s.cache, s.config, ...)
defer framework.CloseSession(ssn)
for _, action := range actions {
    action.Execute(ssn)
}
```

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant F as framework
    participant C as Cache
    participant P as Plugins
    participant A as Actions
    S->>F: OpenSession
    F->>C: Snapshot()
    F->>P: OnSessionOpen（注册回调）
    loop 每个 action
        S->>A: Execute(ssn)
        A->>P: 经 ssn 调用回调
        A->>C: Statement.Commit
    end
    S->>F: CloseSession
    F->>P: OnSessionClose（逆序）
```

## Session 与插件

插件接口只有三个方法（`framework/interface.go`）：`Name`、`OnSessionOpen`、`OnSessionClose`。
策略靠在 `OnSessionOpen` 里向 Session 注册回调实现（`framework/session_plugins.go`）：

| 回调 | 决定什么 |
|---|---|
| `AddQueueOrderFn` / `AddJobOrderFn` / `AddTaskOrderFn` | 处理顺序 |
| `AddPrePredicateFn` / `AddPredicateFn` | 节点能不能放 |
| `AddSubsetNodesFn` | 先把节点分组再尝试（如拓扑域） |
| `AddNodeOrderFn` / `AddGPUOrderFn` | 节点和 GPU 打分 |
| `AddIsJobOverCapacityFn` | 队列是否超限 |
| `AddReclaimVictimFilterFn` / `Add*ScenarioValidatorFn` | 能驱逐谁、方案是否合法 |

插件在 `plugins/factory.go` 的 `InitDefaultPlugins` 注册。**注册不等于启用**：
实际启用哪些由配置的 `tiers` 决定。operator 部署时，这份配置由 `SchedulingShard`
生成（`pkg/operator/operands/scheduler/resources_for_shard.go`），
`conf_util/scheduler_conf_util.go` 里的 `defaultSchedulerConf` 只是调度器自带的兜底。

## Action 顺序

默认值：`allocate, consolidation, reclaim, preempt, stalegangeviction`

| Action | 做什么 | 扰动 |
|---|---|---|
| allocate | 用空闲资源调度 pending 任务 | 无 |
| consolidation | 挪动任务腾出整块资源，被挪的要有去处 | 搬迁 |
| reclaim | 跨队列要回资源 | 驱逐 |
| preempt | 队列内高优先级抢低优先级 | 驱逐 |
| stalegangeviction | 清理已不满足 gang 下限的任务组 | 驱逐 |

顺序体现了原则：先做无损的，再做有损的。

## Statement：内存事务

Gang 调度需要“试着放，放不下就全部撤销”。`framework/statement.go` 提供：

| 方法 | 作用 |
|---|---|
| `Allocate` / `Pipeline` / `Evict` | 只改 Session 内存状态，并记录撤销函数 |
| `Checkpoint` / `Rollback(cp)` | 部分回滚 |
| `Discard` | 全部撤销 |
| `Commit` | 真正对外生效 |

- **Allocate**：资源现在就有，提交时创建 BindRequest。
- **Pipeline**：资源要等别的 Pod 退出才有，先占住，不创建 BindRequest。
- 一个 job 里有任务需要 pipeline 时，整个 job 都转成 pipeline（`ConvertAllAllocatedToPipelined`）。

## allocate 走读

`actions/allocate/allocate.go`：

```go
for !jobsOrderByQueues.IsEmpty() {
    job := jobsOrderByQueues.PopNextJob()        // 队列序 → 任务组序
    stmt := ssn.Statement()
    if ok, pipelined := attemptToAllocateJob(ssn, stmt, job); ok {
        stmt.Commit()
        // 还有剩余任务就放回队列
    } else {
        stmt.Discard()
    }
}
```

往下是递归结构（`actions/common/allocate.go`）：

```
AllocateJob                 先查队列容量
└─ allocateSubGroupSet      SubsetNodesFn 给出候选节点组，逐组试，失败 Rollback
   └─ allocatePodSet        同样按节点组试
      └─ allocateTasksOnNodeSet
         └─ allocateTask    PrePredicate → 节点打分排序 → FittingNode → 分配或 pipeline
```

节点打分是并行的（`OrderedNodesByTask` 用 goroutine 池）。

## 自测

1. 为什么 `Allocate` 修改内存后，后续任务能看到资源已被占用？
2. 一个 8 副本的 job 第 6 个放不下，前 5 个的状态怎么撤销？
3. 插件关闭为什么要逆序？（看 `closePlugins` 的注释）

## 延伸阅读

`docs/developer/action-framework.md`、`docs/developer/plugin-framework.md`、`pkg/scheduler/README.md`
