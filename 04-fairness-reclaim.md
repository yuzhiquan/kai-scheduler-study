# 04 队列、公平份额与回收

## Queue 的三个数

每种资源（CPU、内存、GPU）各有一组（示例见 `docs/quickstart/default-queues.yaml`）：

| 字段 | 含义 |
|---|---|
| `quota`（代码里叫 deserved） | 保底份额 |
| `limit`（MaxAllowed） | 上限，`-1` 为不限 |
| `overQuotaWeight` | 分超额资源时的权重 |

队列还有 `priority`，并通过 `parentQueue` 组成层级。

## 公平份额怎么算

核心在 `pkg/fairshare/fairshare.go`，纯函数，适合第一个读。每种资源单独计算，逐层向下：

1. **保底**：每个队列先拿 `min(deserved, min(request, limit))`。
2. **超额**：剩余部分按 `priority` 从高到低逐档分；同档内按权重分。
3. 已满足需求的队列退出，它没用完的再分给别人。
4. 整数分配后的零头，按余数大小、创建时间、ID 依次给一个单位。

配置了历史用量时，权重会修正（用得多的降权）：

```
w = max(0, n + k * (n - usage))      n 为归一化后的 overQuotaWeight
```

**手算练习**：总 GPU 10。A：quota 2、权重 1、需求 8；B：quota 2、权重 3、需求 8；优先级相同。
保底各 2，剩 6，按 1:3 分得 1.5 和 4.5。整数部分 1 和 4，剩 1 个单位，
两者余数都是 0.5，给创建更早的那个。
可以写个小测试调用 `fairshare.Divide` 验证。

## 队列排序

`plugins/proportion/queue_order/queue_order.go` 的 `GetQueueOrderResult`，逐条比较，分出胜负即返回：

1. （开启 `queuePriorityInQuotaReclaim` 时）双方都在配额内，先比优先级
2. 低于公平份额的优先
3. 低于保底配额的优先
4. 队列优先级高的优先
5. 惩罚份额为零却占用资源的队列
6. 主导资源占比小的优先
7. 可分配份额等兜底规则
8. 创建时间早的优先

## 回收与抢占

| | reclaim | preempt |
|---|---|---|
| 范围 | 跨队列 | 队列内 |
| 依据 | 公平份额 / 配额 | 任务优先级 |

reclaim 主要保证：借用超额部分的队列才会被回收，默认情况下只用保底配额的队列不会成为受害者。
细则见 `docs/fairness/README.md`。

## 场景模拟（最值得细读的部分）

目标：找到一组可驱逐的任务，使 pending 任务组能放下。代码在 `actions/common/solvers/`。

```
JobSolver.SolveWithResult
├─ searchMaxSolvableK     先探测最多能放下几个任务：倍增 1,2,4… 再二分
└─ probeAtK(n)            尝试全部放下
   └─ solvePartialJob     场景生成器逐个给出“驱逐哪些任务”
      └─ byPodSolver.solve
           Checkpoint → 驱逐受害者 → 模拟分配 → ScenarioValidator 校验
           失败则 Rollback，换下一个场景
```

成功时返回未提交的 Statement，由 action 调 `Commit`。几个工程细节：

- 失败过的场景按指纹去重。
- 搜索有时间预算（`search_budget.go`），避免一个大任务拖垮整个周期。
- reclaim 中（启用调度签名时），如果同队列里比它更容易放下的任务已经失败，这个任务直接跳过。

## 实验

1. 建两个子队列 A、B，各 quota 一半。
2. A 提交任务占满整个集群（超额借用）。
3. B 提交任务，观察 A 的 Pod 被驱逐。
4. 把 scheduler 日志级别调到 5，搜索 `Trying to solve scenario`。

没有 GPU 时可以用 CPU 资源做同样的实验。

## 延伸阅读

`docs/fairness/README.md`、`docs/developer/designs/reclaim-generator-portfolio-design.md`、
`docs/developer/designs/priority-based-fair-share.md`、`examples/time-based-fairshare/`
