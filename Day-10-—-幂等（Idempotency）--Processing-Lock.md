
# 📘 **Wiki：《Day 10 — 幂等（Idempotency）+ Processing Lock》**

## 🎯 今日目标

为分布式任务系统增加：

1. **幂等（Idempotency）** — 多次相同业务请求（biz_key）不会重复入队
2. **Processing Lock** — worker 确保任务不被重复执行
3. **重构 Worker** — 去除重复逻辑，统一失败、重试、DLQ 分支

---

# 🧩 1. 幂等（Idempotency）

## ❓为什么需要幂等？

如果用户不断重试请求：

```
POST /tasks?biz_key=order_123
```

默认会创建 **多个任务**，造成：

* 同一订单被重复处理（支付两次等）
* worker 并发执行同一个业务事件
* 业务逻辑出现脏写

因此我们实现：

```
tasks:idempotency:{biz_key} -> task_id
TTL = 24h
```

### ✔️ 业务逻辑

* 若 key 不存在 → 创建任务，保存 key → **首次执行**
* 若 key 存在 → 返回同一个 task_id → **复用**

API 返回：

```json
{
  "task_id": "c4458e2f-a4af-123...",
  "biz_key": "order_123",
  "reused": true
}
```

### ✔️ 竞态处理

`SETNX` 保证只有一个请求能创建 idempotency key
其他请求返回已存在的 task_id（避免重复入队）

---

# 🧩 2. Processing Lock（任务执行互斥）

✔️ 功能：确保 worker 不会对同一 task_id 重复执行

场景：

* worker A 执行到一半崩了
* worker B 重启，重新拉到相同任务
* 没有 lock 会导致任务被执行两遍

### ✔️ 实现方式

```
tasks:processing:{task_id}
TTL = 10s
```

在 worker：

```
try acquire lock:
  if fail → skip (another worker is executing)
execute task
finally release lock
```

---

# 🧩 3. Worker 逻辑重构

为减少重复代码：

* 正常队列 & 重试队列 → 合并执行路径
* 统一封装：

  * acquire_processing_lock
  * release_processing_lock
  * handle_retry_or_dlq(task)

现在 worker 日志更清晰：

```
[normal] task_id=xxx
[retry] task_id=xxx retry_count=1
[retry-again] task_id=xxx delay=4
[dlq] task_id=xxx
[idempotent-hit] biz_key=...
[processing-lock-skipped] task_id=...
```

---

# 🧪 Day 10 测试项

## ① 幂等测试（并发）

Terminal A：

```
curl -X POST "http://localhost:8000/tasks?biz_key=lock_test" \
  -H "Content-Type: application/json" \
  -d '{"payload":{"seq":1}}'
```

Terminal B 同时发送：

```
curl -X POST "http://localhost:8000/tasks?biz_key=lock_test" \
  -H "Content-Type: application/json" \
  -d '{"payload":{"seq":2}}'
```

**预期结果**：

* 两个请求返回 **同一个 task_id**
* 第二个请求 `reused = true`
* Worker 执行一次

---

## ② Processing Lock 测试

先在 worker 增加测试：

```python
time.sleep(3)
```

同时开启多个 worker 进程：

```
python -m services.worker.main
python -m services.worker.main
```

发送一个任务：

```
curl -X POST "http://localhost:8000/tasks" -H "Content-Type: application/json" -d '{"payload":{"slow":true}}'
```

日志预期：

```
[processing] task_id=xxx from=normal
[processing-lock-skipped] task_id=xxx
```

---

# 🧰 今日产出

* 完整幂等（biz_key）
* processing lock
* Worker 重构（统一逻辑）
* 新的 API 返回字段（biz_key, reused）
* 并发测试脚本
* 更清晰可观测日志流

---

# 👍 明天 Day 11（AI 顺位任务）

AI 侧：

* Query Logging（结构化日志）
* 缓存框架占位（Redis）

Dist 侧：

* 继续增强 metrics（直方图）

---

