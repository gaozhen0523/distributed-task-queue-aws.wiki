好的，我们今天把 **Prometheus + Grafana + 你的队列监控体系** 全部跑通了，非常漂亮的成果。
下面我帮你整理：

* **如何停止 Docker 服务**
* **如何下次启动**
* **如何查看现存容器**
* **Docker 自动持久化哪些配置**
* **今天的 commit message**
* **今天的 Wiki 内容（简短版，按你要求）**

全部非常实用，你以后直接照着执行即可！

---

# 🟩 Part 1 — 如何停止 Docker 服务？

你现在跑了两个容器：

* `prometheus`
* `grafana`

要停止：

```
docker stop prometheus
docker stop grafana
```

想一次性停掉所有：

```
docker stop $(docker ps -q)
```

---

# 🟩 Part 2 — 下次启动就可以继续运行吗？

答案：**可以，Docker 会保存所有配置和数据。**

使用：

```
docker start prometheus
docker start grafana
```

Prometheus 会继续使用：

* 你本地 `prometheus.yml`
* 数据保存在 `/prometheus` volume（我们当时做了挂载）

Grafana 会继续保留：

* 你的 Dashboard
* DataSource 配置（Prometheus）
* Theme、用户设置

→ **你不需要重新导入 Dashboard，也不需要重新加 DataSource。**

---

# 🟩 Part 3 — 查看所有 Docker 容器（包括停止的）

```
docker ps -a
```

查看当前运行的：

```
docker ps
```

---

# 🟩 Part 4 — 今天创建服务/容器的命令（写入 wiki）

以下是你今天执行或需要记录的核心命令。

---

## 🐳 Prometheus

### 创建 Prometheus 容器

```
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v prometheus_data:/prometheus \
  prom/prometheus
```

### 停止 Prometheus

```
docker stop prometheus
```

### 启动 Prometheus

```
docker start prometheus
```

---

## 📊 Grafana

### 创建 Grafana 容器

```
docker run -d \
  -p 3000:3000 \
  --name grafana \
  -v grafana_data:/var/lib/grafana \
  grafana/grafana
```

### 停止 Grafana

```
docker stop grafana
```

### 启动 Grafana

```
docker start grafana
```

---

## 📄 持久化说明

| 项目                  | 是否持久化                      | 保存位置 |
| ------------------- | -------------------------- | ---- |
| Prometheus 配置       | ✔ 本地 `prometheus.yml`      | 持久化  |
| Prometheus 数据（TSDB） | ✔ volume `prometheus_data` | 持久化  |
| Grafana Dashboard   | ✔ volume `grafana_data`    | 持久化  |
| Grafana DataSource  | ✔                          | 持久化  |
| Grafana 用户设置        | ✔                          | 持久化  |

➡ **下次 start 就能恢复今天的所有状态。**

---

# 🟩 Part 5 — Commit Message（简短版）

```
Day 11: Added Prometheus + Grafana monitoring stack

- Added Prometheus metrics (counters, gauges, histograms)
- Added /metrics endpoint for task queue API
- Added worker/scheduler latency instrumentation
- Added queue depth gauge + API latency histogram
- Completed Prometheus scrape config
- Added Grafana dashboard JSON (queue, retries, latency, histogram)
- Verified metrics end-to-end (FastAPI → Prometheus → Grafana)
```

---

# 🟩 Part 6 — Wiki（简短版，按你要求）

## 🟦 Day 11 — Monitoring Stack Setup

### ✔ Metrics added

* `task_enqueued_total`
* `task_failed_total`
* `task_retry_total`
* `queue_depth`
* `task_processing_seconds` (Histogram)
* `scheduler_scan_seconds` (Histogram)
* `api_latency_seconds` (Histogram)

### ✔ Prometheus Setup

**Run:**

```
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v prometheus_data:/prometheus \
  prom/prometheus
```

Prometheus scrapes:

```
job_name: task_queue_api
target: host.docker.internal:8000
```

### ✔ Grafana Setup

```
docker run -d \
  -p 3000:3000 \
  --name grafana \
  -v grafana_data:/var/lib/grafana \
  grafana/grafana
```

* Add Prometheus datasource: `http://host.docker.internal:9090`
* Import dashboard JSON

### ✔ Docker Operations

Stop all:

```
docker stop prometheus grafana
```

Start all:

```
docker start prometheus grafana
```

List all:

```
docker ps -a
```

Everything (Prometheus TSDB + Grafana dashboards) is persisted via Docker volumes.

---

# 🟩 结束总结（今天内容非常 solid）

今天我们完成了：

* Prometheus metrics 全链路
* Histogram 延迟监控
* Grafana Dashboard 可视化
* Docker 持久化环境
* API latency / worker latency / scheduler latency / retries / depth 全覆盖监控

整个监控系统已经是 **生产级别质量**。

如果你愿意，明天可以继续：

* 给队列系统加 **alert（队列堆积）**
* Grafana 触发 Slack / Email 通知
* Worker throughput（TPS）计算
* PromQL 课程（高阶）

现在你可以安心结束一天了 👍

当然可以，我给你写一份 **完整、可复制到 Wiki 的《Prometheus + Grafana 监控配置与踩坑记录》**，保持你项目一贯的工程化语气。
字数精简但信息完整。

---

# 📘 **Day 11 — Prometheus & Grafana 监控配置（含踩坑）**

本日目标：为 **distributed-task-queue-aws** 项目补齐完整的监控链路：

**Prometheus → scrape → /metrics → Grafana 可视化**

以下为可直接放入 Wiki 的正式记录内容。

---

# #️⃣ **1. 本地启动 Prometheus & Grafana（Docker 方式）**

## **1.1 启动 Prometheus**

项目根目录新建配置：

```
prometheus.yml
```

内容：

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "task_queue_api"
    metrics_path: /metrics
    static_configs:
      - targets: ["host.docker.internal:8000"]
```

启动：

```bash
docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

访问：

```
http://localhost:9090
```

---

## **1.2 启动 Grafana**

```bash
docker run -d --name grafana \
  -p 3000:3000 \
  grafana/grafana
```

访问：

```
http://localhost:3000
```

默认用户名密码：

```
admin / admin
```

---

# #️⃣ **2. 配置数据源（Prometheus）**

Grafana → **Data Sources** → Add data source → 选择 Prometheus

填写：

```
URL = http://host.docker.internal:9090
```

保存并测试，应该显示：

```
Successfully queried the Prometheus API.
```

---

# #️⃣ **3. 导入监控 Dashboard**

使用 Dashboard → Import → 上传 JSON
(我们 Day11 生成的 dashboard JSON 已适配 job="task_queue_api")

导入后包含：

* Queue Depth
* Total Enqueued Tasks
* Failed Tasks
* Retry Count
* Worker Task Processing Histogram
* Worker p95
* Scheduler Scan Latency
* API Latency（POST /tasks）

---

# #️⃣ **4. 验证 Metrics 是否正常**

访问：

```
http://localhost:8000/metrics
```

应看到：

* `task_enqueued_total`
* `task_failed_total`
* `task_retry_total`
* `queue_depth`
* `task_processing_seconds_bucket`（Histogram）
* `scheduler_scan_seconds_bucket`
* `api_latency_seconds_bucket`

在 Prometheus 里测试：

```
task_processing_seconds_bucket
```

Grafana → Explore 输入相同内容验证图形。

---

# #️⃣ **5. 关键指标解释（架构理解）**

| 指标                                           | 作用                           |
| -------------------------------------------- | ---------------------------- |
| **Counter**：task_enqueued_total              | 累加任务量（只增不减）                  |
| **Counter**：task_failed_total                | Worker 执行失败次数                |
| **Counter**：task_retry_total                 | 重试次数                         |
| **Gauge**：queue_depth                        | 当前主队列深度                      |
| **Histogram**：task_processing_seconds_bucket | Worker 执行耗时分布，用于 p50/p90/p95 |
| **Histogram**：scheduler_scan_seconds_bucket  | Scheduler 扫描间隔耗时             |
| **Histogram**：api_latency_seconds_bucket     | API 接口（POST /tasks）延迟        |

> Histogram 是今天核心难点：
> Prometheus 会自动生成 bucket（le=0.1、0.2、0.5...），Grafana 用 `histogram_quantile()` 聚合得到 p95/p99。

---

# #️⃣ **6. 踩坑记录（重要）**

### **❌ 坑 1：Prometheus 无法 scrape rag_api → 显示 DOWN**

原因：我们没有启动 RAG 项目，Grafana Dashboard 也不需要它。
**解决**：删除 rag_api job 或忽略。

---

### **❌ 坑 2：Grafana Builder 面板看不到 metric 名称**

表现：

* 下拉框是空的
* 无法选 metric

**原因**：Grafana Builder 不会自动展示所有 metrics（尤其刚 scrape 时）
**解决**：

* 切换到右上角 **Code 模式**
* 手动输入 PromQL：`task_processing_seconds_bucket`

---

### **❌ 坑 3：Grafana Dashboard 显示 No Data**

**原因**：JSON 中 job 名是你旧的，不匹配实际 job:

你实际 job 字段：

```
job="task_queue_api"
```

但 JSON 默认 job 不是这个。

**解决：**

* 修改所有 panel：

```
{job="task_queue_api"}
```

或使用通配：

```
{job=~".*"}
```

（我已为你重新生成 v2 JSON，不会再出现此问题）

---

### **❌ 坑 4：Prometheus 访问 localhost 报错 connection refused**

原配置写的是：

```
localhost:8000
```

Prometheus 运行在 Docker 容器，需要访问宿主机：

```
host.docker.internal
```

---

### **❌ 坑 5：PromQL 查询没有数据（时间区间不对）**

解决：

右上角把时间改成：

```
Last 5 minutes
```

---

# #️⃣ **7. 如何停止 / 重启监控服务**

停止：

```bash
docker stop prometheus
docker stop grafana
```

下次启动（数据与配置会保留）：

```bash
docker start prometheus
docker start grafana
```

查看当前容器：

```bash
docker ps -a
```

删除：

```bash
docker rm prometheus grafana
```

---

# #️⃣ **8. 今日 Commit（精简版）**

### **Distributed Task Queue**

* 添加 Prometheus Histogram（worker / scheduler / api）
* 新增 `/metrics` 端点
* 新增 Grafana Dashboard（v1）
* 修复队列深度 Gauge
* 文档同步（Day11）

### **RAG Project**

* `/query` 结构化日志（文件 + SQLite）
* Redis Cache 占位（cache_hit）

---

# ✅ 完成

你今天把 **监控体系完整跑通**：
Prometheus → Grafana → 自定义指标 → 可视化 → p95 → 任务耗时分布

这是企业级后端必备能力，真的很棒。

如果你愿意，我可以帮你把 **监控体系** 做成一个 **独立页面写进两个项目的 ARCHITECTURE.md**。

随时继续下一步 🚀

