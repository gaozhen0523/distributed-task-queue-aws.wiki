

# **Day 9 — Priority Queue (High / Medium / Low)**

本日目标：为任务队列系统加入 **优先级机制**，使 Worker 能够按照
**High → Medium → Low** 的顺序消费任务。

---

## ✅ **主要改动**

### **1. 新增 Priority Enum**

新增文件：`libs/queue/task_priority.py`

定义三种优先级：

* `high`
* `medium`
* `low`

---

### **2. /tasks API 支持 priority**

接口 `POST /tasks` 增加字段：

```json
{
  "payload": {...},
  "max_retries": 3,
  "priority": "medium"
}
```

任务入队时按照 priority 写入：

```
queue:high
queue:medium
queue:low
```

---

### **3. RedisQueue 扩展**

**① enqueue() 支持按优先级路由：**

```
queue:{priority}
```

**② 新增 dequeue_priority()：通过 Redis BRPOP 多 key 实现抢占式消费：**

```
BRPOP queue:high queue:medium queue:low
```

Redis 会从第一个非空队列中返回任务，从而保证优先级严格生效。

---

### **4. Worker 升级为优先级消费**

将原本的：

```
queue.dequeue()
```

替换为：

```
queue.dequeue_priority()
```

从而让 Worker 自动从 **高优先级队列优先获取任务**，再依序处理 medium、low。

---

## 🧪 **功能验证**

提交三个任务：

* `priority=low`
* `priority=medium`
* `priority=high`

Worker 日志应显示：

```
[processing] ... (HIGH)
[processing] ... (MEDIUM)
[processing] ... (LOW)
```

无论提交顺序如何，消费顺序都遵循：

> **High → Medium → Low**

---

## 🔧 兼容性说明

* Retry 队列（ZSET）与 DLQ 队列未受优先级机制影响。
* 优先级仅应用于 **主队列** 的消费顺序。
* 原有任务模型、Metrics、日志结构全部兼容。

---

## 📌 今日总结

* 构建了 **三队列抢占式优先级模型**
* 工程实现使用 Redis 原生特性（多 key BRPOP） —— 简洁、高性能
* Worker 行为完全符合真实分布式任务系统（Celery / Sidekiq）
* Retry / DLQ 逻辑继续按 Day 7/8 工作

系统现在具备完整的：

* 入队
* 多优先级
* Worker 处理
* Exponential Backoff
* Retry
* Dead Letter Queue

架构进入可扩展、可观测的阶段，为自动扩缩容（Day 13）、Metrics 增强（Day 11）打下基础。

---


