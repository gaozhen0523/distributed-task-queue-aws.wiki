
---

# 📘 **Wiki：Day 27 — Failure Simulation & Alerting Strategy（故障演练与报警策略）**

> 所属仓库：`distributed-task-queue-aws`
> 更新时间：Day 27（Failure Mode Simulation + Alerting Thresholds）

---

# 1. 背景（Why Day 27 Matters）

分布式任务系统的核心挑战不是“功能是否能跑通”，而是：

* **Redis 抖动/重启对 worker 的影响是什么？**
* **Retry queue 延迟是否会累积（lag）？**
* **队列严重积压（backlog）时系统怎么报警？**
* **worker 真正遇到业务错误时是否会雪崩？**

Day 27 的目标是把这些“真实世界问题”全部工程化模拟出来，并构建可观测性指标与自动报警门槛。

这类内容在系统设计面试 & SRE 面试中是高频“加分项”。

---

# 2. 实现内容概述（Summary）

本日新增：

### ✅ Worker 失败模式演练（Failure Simulation）

* 支持环境变量 `FAIL_RATE`（如 `0.3` 表示 30% 随机失败）
* `payload.force_fail=True` 时强制失败
* 捕获 RedisError 并记录 redis_connection_errors_total
* 连续 10 次空轮询 → 判定异常空队列（redis_abnormal_empty_total）

### ✅ Scheduler 故障演练

* Scheduler 根据 `next_available_at` 计算 retry lag
* 若 lag 超过一定阈值可报警（retry_lag_seconds）
* 捕获 RedisError

### ✅ Retry Queue 增强

* now + delay 写入 `next_available_at`
* scheduler 可计算真实延迟

### ✅ Prometheus 指标新增

| 指标名                               | 含义                |
| --------------------------------- | ----------------- |
| **worker_forced_fail_total**      | 模拟失败注入计数          |
| **redis_connection_errors_total** | Redis 连接/命令异常     |
| **redis_abnormal_empty_total**    | 连续空轮询次数超阈值        |
| **retry_lag_seconds**             | 重试延迟（实际执行与计划执行的差） |

这些指标构成报警的基础。

---

# 3. Worker 故障注入机制（Failure Injection）

### 3.1 `FAIL_RATE`：随机故障注入

```bash
export FAIL_RATE=0.2   # 20% 随机失败
```

worker 启动后会呈现：

```
Worker started. (kind=medium, FAIL_RATE=0.20)
```

作用：

* 模拟业务不可控失败
* 测试 retry → exponential backoff → DLQ 全流程

---

### 3.2 强制失败（用于测试 DLQ）

POST `/tasks` 时 payload 带：

```json
{
  "payload": { "force_fail": true },
  "max_retries": 1
}
```

worker 会：

* 强制失败
* 立即进入 DLQ

---

### 3.3 Redis 故障模拟

关闭 Redis：

```
docker stop redis
```

worker 和 scheduler 会记录：

* `redis_connection_errors_total`
* 随后自动 sleep 重连
* 不会 crash

这模拟 Redis failover 和瞬时网络抖动。

---

### 3.4 异常空队列检测

如 worker 连续 10 次空轮询（没有任务），记录：

* `redis_abnormal_empty_total`

用于检测 Redis flush、Redis 重启导致 key 丢失等异常。

---

# 4. Scheduler 故障模拟

### 4.1 Retry Lag 计算

Retry 队列保存：

```json
{
  "next_available_at": 1734461234.0
}
```

scheduler 取出任务时计算：

```
lag = now - next_available_at
```

并记录：

```
retry_lag_seconds_bucket
retry_lag_seconds_sum
```

如果 lag 连续偏高 → 系统在 backlog 或 Redis 性能不稳定。

---

# 5. 新增 Prometheus 指标（完整列表）

| 指标                                | 类型        | 描述                  |
| --------------------------------- | --------- | ------------------- |
| **worker_forced_fail_total**      | Counter   | 模拟失败或 force_fail 计数 |
| **redis_connection_errors_total** | Counter   | RedisError 次数       |
| **redis_abnormal_empty_total**    | Counter   | 异常空队列               |
| **retry_lag_seconds**             | Histogram | retry 延迟（秒）         |
| **task_processing_seconds**       | Histogram | worker 执行耗时         |
| **task_failed_total**             | Counter   | 执行失败总数              |
| **task_retry_total**              | Counter   | retry 总数            |
| **queue_depth**                   | Gauge     | 主队列深度               |

非常适合用 Grafana 做仪表盘。

---

# 6. 报警规则（CloudWatch + Prometheus Alertmanager）

已生成在 `docs/thresholds.md`（下方附完整内容）。

---

# 7. Failure Plan（架构文档新增）

在 `ARCHITECTURE.md` 增加章节（文档在下方）。

---

# 8. 后续步骤

* Day 28：清理技术债 + README 增强
* Day 29：准备“面试 3 页讲解材料”
* Day 30：上线 Release v1.0.0

---

---

# 📄 **thresholds.md（报警阈值配置）**

文件路径：`docs/thresholds.md`

```markdown
# Alert Thresholds (CloudWatch + Prometheus)

This document defines alert thresholds for the distributed task queue system.
These thresholds reflect production-grade failure detection and scalability patterns.

---

## 1. Queue Backlog Alerts

### Metric
- `queue_depth`

### Rules
| Severity | Condition | Meaning |
|----------|-----------|---------|
| WARNING | `queue_depth > 200` for 2 minutes | Workers slightly overloaded |
| CRITICAL | `queue_depth > 500` for 1 minute | System is not keeping up → scale-out needed |

---

## 2. Task Failure Rate Alerts

### Metric
- `task_failed_total`
- Compare rate over 5 minutes vs `task_enqueued_total`

### Rules
| Severity | Condition |
|----------|-----------|
| WARNING | failure_rate > **5%** for 5 minutes |
| CRITICAL | failure_rate > **15%** for 2 minutes |

---

## 3. Retry Lag Alerts

### Metric
- `retry_lag_seconds`

### Rules
| Severity | Condition | Meaning |
|----------|-----------|---------|
| WARNING | p95(retry_lag_seconds) > **3s** for 5 minutes | retry queue falling behind |
| CRITICAL | p95(retry_lag_seconds) > **10s** for 2 minutes | delayed processing → may cause backlog explosion |

---

## 4. Redis Connectivity Alerts

### Metric
- `redis_connection_errors_total`

### Rules
| Severity | Condition |
|----------|-----------|
| WARNING | > 5 errors in 5 minutes |
| CRITICAL | > 20 errors in 2 minutes |

Meaning: Redis failover / network jitter / misconfiguration.

---

## 5. Abnormal Empty Queue Alerts

### Metric
- `redis_abnormal_empty_total`

### Rules
| Severity | Condition | Interpretation |
|----------|-----------|----------------|
| WARNING | > 3 abnormal-empty events in 5 minutes | Possible Redis FLUSH or key loss |
| CRITICAL | > 10 events in 2 minutes | Indicates Redis data loss / reset |

---

## 6. Worker Forced Failures (Simulation)

### Metric
- `worker_forced_fail_total`

### Rules
Used only in staging or load testing:
- WARNING if > 20/min (unexpected pattern)
- Disable in production.

---

## 7. Summary Table

| Category | Warning | Critical |
|---------|---------|----------|
| Queue Depth | >200 | >500 |
| Failure Rate | >5% | >15% |
| Retry Lag (p95) | >3s | >10s |
| Redis Errors | >5 | >20 |
| Abnormal Empty | >3 | >10 |

```

---




