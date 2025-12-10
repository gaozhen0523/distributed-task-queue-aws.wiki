
---

# 📘 **Day 18 — Distributed Queue 上线（Redis + Dist Services 部署完成）**

本日目标：
将 **分布式任务队列系统（distributed-task-queue-aws）** 的核心三服务（API / Worker / Scheduler）正式部署到 **AWS ECS Fargate**，并引入 **ElastiCache Redis** 取代本地 Redis，实现生产级基础设施。

---

# ✅ **1. 核心成果（Summary）**

今日完成了分布式队列系统的整个基础设施上线流程：

### **✔ Redis（ElastiCache）上线并接入 VPC**

* 创建了 Redis Subnet Group
* 创建 Redis Security Group（仅允许 ECS Service SG 访问）
* 创建 Replication Group（单节点 dev 配置）
* 输出 redis_endpoint 给 ECS 服务使用

### **✔ Dist 三大服务成功跑在 ECS Fargate**

* dist-api
* dist-worker
* dist-scheduler

全部通过 Terraform 自动创建：

* 任务定义（Task Definition）
* CloudWatch 日志组
* IAM Role（Execution / Task）
* ECS Service
* 私网运行（Private Subnets）
* 与 Redis 的网络连通性验证完毕

### **✔ API 已全部连通外网（通过 ALB）**

成功访问：

```
http://dist-api-alb-xxxx.us-east-1.elb.amazonaws.com/health
→ {"status": "ok"}
```

说明：

* ALB → TargetGroup → ECS Service → FastAPI 完全稳定

### **✔ Worker / Scheduler 作为内部服务成功部署**

为 De-couple API-only 需求，新建模块 `ecs_service_internal`，支持：

* 无需 ALB
* 无需 public subnet
* 无需 container_port
* 无需 health check
* Worker/Scheduler 私有服务正确运行

（比直接改 ecs_service 更专业，可复用性更好）

---

# ✅ **2. 主要结构改动（Terraform）**

### **2.1 新建 Redis 模块**

```
infra/terraform/modules/redis/
  main.tf
  variables.tf
  outputs.tf
```

功能：创建：

* aws_elasticache_subnet_group
* aws_security_group（仅允许 ECS 访问）
* aws_elasticache_replication_group

### **2.2 新建内部 ECS 模块（纯后台服务）**

```
infra/terraform/modules/ecs_service_internal/
  main.tf
  variables.tf
  outputs.tf
```

区别于 API 模块（ecs_service）：

| 功能     | ecs_service(API) | ecs_service_internal(worker/scheduler) |
| ------ | ---------------- | -------------------------------------- |
| 需要 ALB | ✔ 是              | ❌ 否                                    |
| 需要公开端口 | ✔ 是              | ❌ 否                                    |
| 子网要求   | public + private | private only                           |
| 健康检查   | ✔                | ❌                                      |
| 用途     | API 服务           | Worker、Scheduler                       |

### **2.3 修改 dev 环境 main.tf**

增加：

```hcl
module "redis" {
  source = "../../modules/redis"
  ...
}
```

允许 dist services 使用 `module.redis.redis_endpoint`。

### **2.4 dist-api / worker / scheduler 更新 Redis 环境变量**

统一为：

```
REDIS_HOST = module.redis.redis_endpoint
REDIS_PORT = 6379
REDIS_DB   = 0
```

---

# ✅ **3. 端到端验证（E2E Smoke Test）**

### **3.1 API /health 成功返回**

```
{"status": "ok"}
```

### **3.2 POST /tasks 测试**

```bash
curl -X POST <ALB>/tasks \
  -H "Content-Type: application/json" \
  -d '{"payload": {"msg": "hello"}, "max_retries": 3, "priority": "medium"}'
```

验证：

* 返回 task_id
* reused 字段在幂等测试中正常工作

### **3.3 Worker / Scheduler**

通过 CloudWatch Logs：

```
/ecs/dist-worker
/ecs/dist-scheduler
```

确认：

* worker 能消费任务
* scheduler 能处理 retry queue

### **3.4 Redis 在 AWS 控制台状态正常**

Replication Group 处于 `available` 状态。

---

# ✅ **4. 今日踩坑与解决方案**

### **❌ 1. 使用 API 专用 ecs_service 模块部署 worker / scheduler 报错**

报错：

```
Missing required argument: alb_security_group_id
Missing required argument: public_subnet_ids
Missing required argument: container_port
```

原因：
API 模块固定要求：

* 托管 ALB
* 暴露 HTTP 端口
* public subnet

**不适用于后台服务**

✔ **解决：新建 ecs_service_internal 模块，移除所有 ALB 逻辑**

---

### **❌ 2. Redis 资源重复错误**

报错：

```
Duplicate resource "aws_elasticache_subnet_group"
```

原因：
用户误将资源写进 variables.tf

✔ **解决：清理 variables.tf，仅保留 variable block**

---

### **❌ 3. ALB 连通性 / 权限问题**

因为 dist-api 托管在 private subnet，需要：

* ALB 在 public subnet
* TargetGroup → private subnet
* ALB SG → ECS SG
* ECS SG → allow Redis SG

最终成功：

```
ALB → ECS → Redis → Worker → Scheduler
```

---

# ✅ **5. 今日交付成果（Deliverables）**

* Redis 模块上线并投入使用
* 三个 ECS 服务上线成功
* API 已可通过公网访问
* Worker 与 Scheduler 已可在 AWS 内部正常运行
* Terraform 结构更加工程化（API 与后台模块分离）

---

# ✅ **6. 下一步计划（Day 19）**

明天目标：

### **CI/CD 全自动化（GitHub Actions + Terraform App 层）**

* 为 dist-api / dist-worker / dist-scheduler 创建 app 层 Terraform
* 给 dist 项目加 S3 remote backend
* 配置 GitHub Actions：

  * build docker image
  * push ECR
  * terraform plan
  * terraform apply
* CloudWatch Log Filter + 基础报警（队列长度、失败率）

最终实现：

**git push → 自动构建 → 自动部署 → 自动滚动更新 ECS 服务**

---

