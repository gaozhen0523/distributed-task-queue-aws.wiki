
---

# **Day 14 — Lint/Format + Pre-commit + Architecture Docs**

本日目标：为两个项目（AI RAG / Distributed Task Queue）补齐工程化基础，与团队级别一致的代码规范与架构文档。

---

## ✅ 1. 统一 Lint & Format（ruff + black）

新增：

* `pyproject.toml`
* `ruff` lint 规则
* `black` 格式化规则（与 ruff 配合）

统一行宽、导入顺序、字符串规范、缩进风格。

---

## ✅ 2. 启用 pre-commit（本地自动代码检查）

新增：

* `.pre-commit-config.yaml`

包含 Hook：

* ruff（lint + fix）
* black（format）
* end-of-file-fixer
* trailing-whitespace
* debug-statements
* check-merge-conflict

执行：

```
pre-commit install
pre-commit run --all-files
```

完成全仓库格式化后，未来每次 commit 会自动检查并阻止不规范代码。

---

## ✅ 3. ARCHITECTURE.md（两个仓库）

新增架构文档，包括：

### **AI（rag-milvus-enterprise）**

* Ingest Flow（chunk → embed → batch insert → Milvus）
* Query Flow（vector + BM25 → RRF → rerank）
* 服务划分：api_gateway / embedding_worker / retriever
* Mermaid 图：数据流 + 时序图
* 后续扩展：OpenTelemetry、Kafka ingestion、分布式 Embedding Worker

### **Dist（distributed-task-queue-aws）**

* Priority queues（high/medium/low）
* Worker Pool（BRPOP）
* Retry ZSET（exponential backoff）
* DLQ
* Scheduler（due scanning）
* Metrics（Prometheus）
* Autoscale Suggestion Protocol

架构文档完全可用于面试讲解。

---

## 🔥 4. 产出总结

| 项目   | 产出                                         |
| ---- | ------------------------------------------ |
| AI   | lint/format + pre-commit + ARCHITECTURE.md |
| Dist | lint/format + pre-commit + ARCHITECTURE.md |
| 统一   | 全仓库格式化，统一工程风格                              |

本日完成后，代码风格统一、结构可读、可协作性提升，为后续 CI/CD、云部署打下扎实基础。

---


