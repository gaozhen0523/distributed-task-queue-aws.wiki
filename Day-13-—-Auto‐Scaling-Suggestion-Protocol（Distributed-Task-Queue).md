

---

# 📝 **Wiki：Day 13 — Auto-Scaling Suggestion Protocol（Distributed Task Queue）**

## 🎯 Overview

Day 13 的目标是为 **分布式任务队列系统** 添加一个“协议级”的自动扩缩容能力。

> ⚠ 注意：此阶段不涉及真实的 ECS / K8s 扩容，仅仅是暴露一个 **伸缩建议接口**，供将来接入 AWS Fargate、CloudWatch Alarm、KEDA 等系统使用。

---

# 🚀 **1. Why Auto-Scaling Suggestion？**

在生产环境中，Worker 实例数量应与 backlog（队列积压量）动态匹配，否则：

* Worker 太少 → 积压不断增加，任务延迟变大
* Worker 太多 → 浪费成本

因此系统应该实时根据队列长度输出反应式建议：

```
需要增加到 2 个 worker
需要保持 1 个 worker
需要扩到 4 个 worker
…
```

Day 13 实现了这一层“协议”。

---

# 🔧 **2. AutoScaler 模块实现**

新增文件：

```
libs/queue/auto_scale.py
```

### **功能：**

* 读取三个优先级队列 backlog：

  * `tasks:default:high`
  * `tasks:default:medium`
  * `tasks:default:low`
* 计算总 backlog
* 根据固定规则映射到推荐 replicas

### **伸缩规则（固定版）：**

| total_backlog | desired_replicas |
| ------------- | ---------------- |
| ≤ 20          | 1                |
| ≤ 100         | 2                |
| ≤ 500         | 3                |
| ≤ 2000        | 4                |
| > 2000        | 6                |

未来 Day 18 之后可替换成：

* 指标配置
* 动态权重
* CloudWatch + KEDA 控制策略

---

# 🌐 **3. 新增 API：`GET /autoscale/suggest`**

文件修改位置：

```
services/api/main.py
```

新增端点：

```python
@app.get("/autoscale/suggest")
def autoscale_suggest():
    scaler = AutoScaler()
    return scaler.get_suggestion()
```

### **返回示例：**

```json
{
  "queues": {
    "high": 0,
    "medium": 5287,
    "low": 0
  },
  "total_backlog": 5287,
  "desired_replicas": 6,
  "rules": {
    "1": "total<=20",
    "2": "total<=100",
    "3": "total<=500",
    "4": "total<=2000",
    "6": "else"
  }
}
```

### **特点：**

* API 是纯 GET，无副作用
* 不需要 Worker/Scheduler 变更
* 可以被 Dashboard / 云服务直接消费

---

# 📈 **4. Value**

此功能对你的系统有以下工程价值：

### ✔ 可被 ECS/KEDA 自动扩容系统直接消费

无需 Worker 修改即可实现 **任务积压 → worker 数量调整**

### ✔ 提供 backlog 可视化

上层系统可以直接绘图展示：

* high/medium/low 三队列 backlog
* 变化趋势
* 建议扩容点

### ✔ 完全无侵入

Scheduler / Worker 无需改动，兼容原有逻辑。

---

# 🏁 **5. 今日 Dist 产出总结**

| 模块         | 完成内容                       | 价值                 |
| ---------- | -------------------------- | ------------------ |
| AutoScaler | 计算 backlog + 推荐 worker 副本数 | 为生产环境扩缩容能力打基础      |
| API        | `/autoscale/suggest`       | 将伸缩建议暴露为云平台可读的协议接口 |
| RedisQueue | 统一 queue 访问方式              | 支持 backlog 指标采集    |

---


