
redis 用完队列就删key了
---

# 📘 **Wiki：Task Queue（Day X）进度总结 + 踩坑记录（详细版）**

## #️⃣ **今日目标**

* 加入 **Priority Queue（高/中/低优先级）**
* 修复 load test 触发的幂等问题
* 排查 Redis 多实例冲突问题
* 解决队列积压、worker 不消费问题
* 优化调试工具（查看队列、DLQ、retry）

---

# 1️⃣ Priority Queue 完整实现

### ✔️ 1. API 传入 priority 参数

`TaskCreate.priority` 默认值是：

```python
priority: str = Priority.MEDIUM
```

你可以传：`high | medium | low`

---

### ✔️ 2. Redis 入队：写入不同队列 key

```python
key = f"{self.queue_key}:{priority}"    # tasks:default:medium
self.r.lpush(key, payload)
```

最终 Redis 中队列：

* `tasks:default:high`
* `tasks:default:medium`
* `tasks:default:low`

---

### ✔️ 3. Worker 消费 Priority 队列

```python
queues = [
    "tasks:default:high",
    "tasks:default:medium",
    "tasks:default:low",
]
task = BRPOP(queues)
```

实现真正优先级消费顺序：

```
HIGH → MEDIUM → LOW
```

---

# 2️⃣ load_test.py 的关键修复

### 🐛 **大问题：所有任务用同一个 biz_key → 全量幂等 → 全部被跳过！！！**

你的原脚本是这样：

```python
params={"biz_key": biz_key}
```

每次都用同一个 biz_key，比如 `load_test_1234`。

导致行为：

* 第一个任务被创建
* 后面所有任务 → 命中幂等 → 全部被吞掉（不排队、不执行）

### ✔️ 修复：每个请求自动生成独立 biz_key

```python
biz_key = f"{base_key}_{uuid.uuid4().hex[:8]}"
```

验证后 worker 能消费所有任务。

---

# 3️⃣ Redis 连接问题（最阴间的坑）

### 🐛 你系统中竟然存在 **3 个 Redis 实例：**

| 来源                    | 端口   | 是否在用          |
| --------------------- | ---- | ------------- |
| docker 的 redis-local  | 6379 | 你以为你在用（实际没连上） |
| Windows system redis? | 6379 | 可能自动开过        |
| WSL “僵尸 redis relay”  | 6379 | 更混乱           |

结果：

* API 和 worker 实际连接的 Redis 不是你想象的那一个
* KEYS 看不到 priority 队列（因为看错 Redis）

### ✔️ 修复方式（最终成功）

* 强制 RedisQueue 指向 docker 容器：

```python
host="redis-local", port=6379
```

* worker + api 重启后，所有队列 keys 正确出现：

```
tasks:default:medium
tasks:default
processing:xxx
idempotency:xxx
```

---

# 4️⃣ Worker 不消费任务（超级坑）

### 🐛 现象：

* load_test 打了一堆任务
* `tasks:default:medium` 积压 16000 条
* worker 日志只显示执行 1 条

### 🔍 根因：

你调试时加入了：

```python
time.sleep(300)
```

放在 dequeue_priority 里，导致 worker 无限睡觉。

你删了，但是：

❗ **没有重启 worker**

所以 worker 一直跑旧代码。

### ✔️ 重启 worker 后：

队列瞬间被消费：

```
[execute] ...
[success] ...
[retry] ...
```

---

# 5️⃣ Redis 队列积压调试手法（很有用）

查看队列长度：

```
LLEN tasks:default:medium
```

看数据：

```
LRANGE tasks:default:medium 0 10
```

查看 retry：

```
ZRANGE tasks:retry 0 -1 WITHSCORES
```

查看 DLQ：

```
LRANGE tasks:dlq 0 -1
```

**你今天用这些方法终于看到 priority 队列真实存在了**

---

# 6️⃣ 最终系统状态（今日完成度）

| 模块                 | 状态             |
| ------------------ | -------------- |
| Priority Queue     | ✅ 完整实现         |
| Worker 多优先级消费      | ✅ 正常           |
| Retry + Backoff    | ✅ 正常           |
| DLQ                | ✅ 正常           |
| Prometheus Metrics | ✅ 正常更新         |
| load_test          | ✅ 修复幂等问题，能压满队列 |
| Redis 连接统一         | ✅ 完全解决         |

---

# 🔥 总结：今天踩到的坑（非常经典）

### 🟥 1. load_test 使用相同 biz_key → 全量幂等（最隐蔽）

### 🟥 2. 系统中存在多个 Redis → API / worker 连错 Redis

### 🟥 3. worker 代码没重启 → sleep(300) 阻塞队列消费

### 🟥 4. Priority 队列被创建但 BRPOP 没监听 → worker 永远不消费

### 🟥 5. 大量积压任务没看见 → 因为一直看错 Redis 实例

---


