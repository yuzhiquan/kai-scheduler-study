# 01 整体架构

## 组件

```mermaid
flowchart LR
    U[kubectl apply] --> API[(API Server)]
    API <--> ADM[admission]
    API <--> PG[podgrouper]
    API <--> PGC[podgroupcontroller]
    API <--> QC[queuecontroller]
    API <--> S[scheduler]
    API <--> B[binder]
    OP[operator] --> API
```

组件之间不直接互相调用，都通过 API 对象协作：`PodGroup`、`Queue`、`BindRequest`。

| 组件 | 入口 | 主体代码 | 职责 |
|---|---|---|---|
| scheduler | `cmd/scheduler` | `pkg/scheduler` | 决定 Pod 放哪、驱逐谁 |
| podgrouper | `cmd/podgrouper` | `pkg/podgrouper` | 按工作负载类型生成 PodGroup |
| binder | `cmd/binder` | `pkg/binder` | 执行绑定（含 GPU 预留、卷、DRA） |
| admission | `cmd/admission` | `pkg/admission` | 改写和校验 Pod、Queue |
| queuecontroller | `cmd/queuecontroller` | `pkg/queuecontroller` | 维护 Queue 状态 |
| podgroupcontroller | `cmd/podgroupcontroller` | `pkg/podgroupcontroller` | 维护 PodGroup 状态 |
| operator | `cmd/operator` | `pkg/operator` | 按 `Config` / `SchedulingShard` 部署各组件 |

辅助程序：`resourcereservation`、`nodescaleadjuster`、`scalingpod`、`numa-placement-exporter`、
`snapshot-tool`（回放调度现场）、两个 fairshare 模拟器。

API 类型在独立模块 `github.com/kai-scheduler/api`，不要只在本仓库改。

## scheduler 内部目录

```
pkg/scheduler/
├── scheduler.go     周期驱动
├── cache/           informer + Snapshot + 写回（BindRequest、驱逐）
├── api/             领域模型：PodInfo / PodGroupInfo / NodeInfo / QueueInfo
├── framework/       Session、Statement、扩展点
├── actions/         allocate / consolidation / reclaim / preempt / stalegangeviction
├── plugins/         策略：proportion、predicates、nodeplacement、topology ...
└── conf*/           配置加载
```

记住一句话：**action 决定流程，plugin 决定策略，framework 连接两者。**

## 跑起来

```bash
# 本地 kind 集群（先读脚本开头的参数，它默认为 e2e 测试准备环境）
./hack/setup-e2e-cluster.sh

# 或装发布版
helm upgrade -i kai-scheduler oci://ghcr.io/kai-scheduler/kai-scheduler/kai-scheduler \
  -n kai-scheduler --create-namespace --version <VERSION>

kubectl apply -f docs/quickstart/default-queues.yaml
kubectl apply -f docs/quickstart/pods/cpu-only-pod.yaml
```

示例 Pod 里只有两处和 KAI 有关：

```yaml
metadata:
  labels:
    kai.scheduler/queue: default-queue   # 进哪个队列
spec:
  schedulerName: kai-scheduler           # 交给谁调度
```

## 延伸阅读

- `docs/developer/scheduler-concepts.md`
- `docs/developer/building-from-source.md`
