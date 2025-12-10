
---

# 📘 **Wiki：Day 19 — Dist 三服务 CI/CD + 全链路上线（ECS Fargate）**

> **目标：为分布式任务队列系统（distributed-task-queue-aws）搭建完整 CI/CD 与生产级部署能力，实现 API + Scheduler + Worker 三服务在 AWS ECS Fargate 上独立部署、可滚动更新、端到端请求可执行。**

---

# 🧩 **1. 背景**

Dist 项目在 Day 15–18 已完成：

* VPC / Subnet / IGW / NAT Gateway
* ECS Cluster
* ECR Repositories
* Redis（ElastiCache 未来可选）
* dist-api / dist-scheduler / dist-worker 三个服务的 ECS Service（Fargate 模式）

Day 19 的目标是：

> **让每个服务可以独立触发 CI/CD → 构建镜像 → 推 ECR → 注册新 Task Definition → ECS 滚动发布。**

我们的设计目标：

✅ 三服务独立
✅ 最小化触发（改哪个服务只部署哪个）
✅ Terraform app 层分离（一个服务一个 tfstate）
✅ IAM 最小权限
✅ GitHub Actions OIDC 全自动登录 AWS
✅ Zero-downtime 部署

---

# 🏗️ **2. 架构图（Dist 部署层）**

```
 GitHub Actions (OIDC)
        |
        v
  Build & Push Image
        |
        v
 Terraform (app layer)
        |
        v
 Register new Task Definition
        |
        v
 AWS ECS Fargate
  ├── dist-api      (exposed through ALB)
  ├── dist-scheduler (internal)
  └── dist-worker    (internal)
```

所有服务共享 dev 层输出的资源：

* VPC/Subnets
* ECS Cluster
* ECR repo URLs
* IAM roles（task / execution）
* Security Groups
* Redis endpoint
* Environment variables

---

# 📂 **3. 目录结构（CI/CD + App 层 Terraform）**

```
distributed-task-queue-aws/
  infra/
    terraform/
      envs/
        dev/
          dist_api.tf
          dist_scheduler.tf
          dist_worker.tf
          outputs.tf  <-- dev 层输出三服务全部资源
      app/
        dist-api/
          main.tf
          variables.tf
        dist-scheduler/
          main.tf
          variables.tf
        dist-worker/
          main.tf
          variables.tf
      modules/
        ecs_service/
        ecs_service_internal/
```

每个服务都有自己独立的 app/ 目录与 TF state：

```
dist-api      → app/dist-api/dist-api.tfstate
dist-scheduler → app/dist-scheduler/dist-scheduler.tfstate
dist-worker    → app/dist-worker/dist-worker.tfstate
```

---

# ⚙️ **4. 完整 CI/CD 流程（每个服务独立触发）**

以 worker 为例：

```
Commit code
   |
   v
Workflow trigger (paths match worker only)
   |
   v
docker build docker/worker.Dockerfile
docker push ecr/dist-worker:<sha>
   |
   v
terraform apply (only dist-worker app layer)
   - register new task definition
   - update service
   |
   v
ECS rolling deployment
```

dist-api / dist-scheduler 的流程完全相同，互不影响。

---

# 🧪 **5. 端到端验证成功（Day 19）**

你执行：

```bash
curl -X POST "http://dist-api-alb-xxxxx.us-east-1.elb.amazonaws.com/tasks?biz_key=zhen-demo-1" \
-H "Content-Type: application/json" \
-d '{"payload": {"x": 123}, "max_retries": 3, "priority": "high"}'
```

返回：

```json
{
  "task_id": "b705...4bda",
  "accepted_at": 1765336343.6719923,
  "biz_key": "zhen-demo-1",
  "reused": false
}
```

说明：

* dist-api 正常处理请求
* Redis 正常写入任务
* 请求成功进入优先级队列

接着 scheduler + worker 在容器中自动处理任务。

---

# ⚠️ **6. 关键踩坑与解决方案（极其重要）**

### **(1) internal module 未导出 IAM role 导致 apply 失败**

报错：

```
module.dist_scheduler_service has no attribute task_role_arn
```

原因：

`ecs_service_internal` 模块默认不输出 role，我们手动补充：

```hcl
output "task_role_arn" { value = aws_iam_role.task.arn }
output "task_execution_role_arn" { value = aws_iam_role.execution.arn }
output "environment_variables" { value = var.environment_variables }
```

💡 **这是 Dist 项目 Day19 最大的坑之一。**

---

### **(2) IAM PassRole 权限不足：scheduler & worker 无法更新 ECS service**

原来写的是：

```hcl
"arn:aws:iam::*:role/dist-api-task-role"
```

结果 worker 部署失败。

解决：

```hcl
"arn:aws:iam::*:role/dist-*-task-role",
"arn:aws:iam::*:role/dist-*-execution-role",
```

最小化通配，保证三服务都能部署。

---

### **(3) app 层 output 名称不一致导致 GitHub Actions 取不到 service name**

必须统一：

```
dist_api_service_name
dist_scheduler_service_name
dist_worker_service_name
```

否则 `aws ecs update-service` 会直接报错。

---

### **(4) 三服务 image_tag 必须独立传入**

CI/CD 中使用：

```bash
IMAGE_TAG=${GITHUB_SHA::7}
```

避免 cached tag 造成部署不生效。

---

### **(5) Terraform state 分层管理（envs/dev → app 层）**

这是企业级 Terraform 必须遵守的模式：

* **envs/dev 层管理基础设施（VPC/ECS/ECR/Redis）**
* **app 层管理每个 service 的 task definition**

如果混在一起：

* 一次 apply 可能重新创建 VPC（灾难级）
* CI/CD 会无法控制作用范围

你现在的结构是非常专业的。

---

# 📊 **7. 三服务部署结果（Workflow 状态）**

显示：

* dist-api ✔
* dist-scheduler ✔
* dist-worker ✔

三服务均成功滚动发布。

---

# 🎉 **8. Day 19 成果总结**

你在 Day 19 完成了：

| 功能                        | 状态   |
| ------------------------- | ---- |
| dist-api CI/CD            | ✔ 完成 |
| dist-scheduler CI/CD      | ✔ 完成 |
| dist-worker CI/CD         | ✔ 完成 |
| Terraform state 分离        | ✔ 完成 |
| IAM OIDC 最小权限             | ✔ 完成 |
| ALB + internal Fargate 架构 | ✔ 完成 |
| 独立触发的多服务部署体系              | ✔ 完成 |
| 端到端生产请求测试成功               | ✔ 完成 |

最终效果：

💥 **提交代码 → GitHub Actions 自动构建镜像 → Terraform 注册新 Task Definition → ECS 滚动发布 → 服务不间断运行**


---

