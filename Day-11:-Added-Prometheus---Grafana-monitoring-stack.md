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
