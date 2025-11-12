

---

## 🧩 Day 7 回顾：分布式任务队列 (Dist)

### 📌 本日目标

| 模块        | 任务                                  | 状态 |
| --------- | ----------------------------------- | -- |
| Scheduler | 实现延迟队列扫描、到期任务迁移                     | ✅  |
| Metrics   | 集成 Prometheus 指标（入队、失败、重试、队列长度）     | ✅  |
| 测试        | 手动写入 retry 任务 + Scheduler 验证 + 指标验证 | ✅  |

---

## ⚙️ 主要代码更新

### **`libs/queue/redis_queue.py`**

* 新增 `push_retry()` 与 `pop_due_retry()` 操作；
* 支持 ZSET 存储延迟任务（score = available_at）；
* Dead-letter queue 接口 (`push_dlq` / `list_dlq`) 已保留。

---

### **`services/scheduler/main.py`**

* 启动定时扫描协程：`scan_interval=2s`；
* 使用 `zrangebyscore` 批量取出到期任务；
* 将任务迁回 `tasks:default` 主队列；
* 输出日志 `⏰ N tasks ready for retry...`；
* 后续可在 Day 8 替换为 `pop_due_retry()` + Task 对象处理。

---

### **`libs/metrics/prom_metrics.py`**

定义 Prometheus 指标注册中心与核心计数器：

```python
from prometheus_client import Counter, Gauge, CollectorRegistry
registry = CollectorRegistry()

task_enqueued = Counter("task_enqueued_total", "Total number of tasks enqueued", registry=registry)
task_failed   = Counter("task_failed_total", "Total number of failed tasks", registry=registry)
task_retry    = Counter("task_retry_total", "Total number of retried tasks", registry=registry)
queue_depth   = Gauge("queue_depth", "Current number of tasks in main queue", registry=registry)
```

提供 API：

```python
record_enqueue() / record_fail() / record_retry() / update_queue_depth(count)
```

---

### **`services/api/main.py`**

新增两个端点：

```python
@app.get("/metrics")
def metrics():
    data = generate_latest(registry)
    return Response(content=data, media_type=CONTENT_TYPE_LATEST)

@app.get("/metrics/test")
def metrics_test():
    record_enqueue(); record_enqueue()
    record_fail(); record_retry()
    update_queue_depth(3)
    return {"message": "Metrics updated"}
```

---

## 🧪 测试验证

### ✅ 1️⃣ Redis 延迟任务

```bash
python -c "from libs.queue.redis_queue import RedisQueue; import time; q=RedisQueue(); [q.push_retry({'id':i,'payload':'test','ts':time.time()},3) for i in range(3)]"
python -m services.scheduler.main
```

输出：

```
⏰ 3 tasks ready for retry, moving to main queue...
```

→ `ZRANGE tasks:retry` 为空，`LRANGE tasks:default` 显示 3 条任务。

---

### ✅ 2️⃣ Metrics 监控

访问：

```
http://127.0.0.1:8002/metrics/test
http://127.0.0.1:8002/metrics
```

输出：

```
task_enqueued_total 2.0
task_failed_total   1.0
task_retry_total    1.0
queue_depth         3.0
```

完全正确 ✅

---

## 🧱 Day 7 产出

* **PR：**《Scheduler + Metrics 基础版》
* **已测试：**

  * 延迟队列迁移；
  * Prometheus 指标更新；
  * Redis 容器复用 (`redis-local`);
  * `/metrics` 监控接口。

---

## 🪶 后续 Day 8 展望

| 模块               | 目标                                               |
| ---------------- | ------------------------------------------------ |
| **Worker**       | 消费 `tasks:default` 队列并执行任务                       |
| **Task 对象状态机**   | 使用 `Task` 类更新 `retry_count` / `mark_failed()` 逻辑 |
| **Scheduler 增强** | 改为 `pop_due_retry()` + 批量 Task 状态更新              |
| **Metrics 深化**   | 在 Worker 端自动调用计数器（入队、失败、重试）                      |

---


