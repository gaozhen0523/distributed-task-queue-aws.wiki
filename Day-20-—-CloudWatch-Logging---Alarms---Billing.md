

---

## 📘 Day 20 — CloudWatch Logging + Alarms + Billing（Dist 项目）

> 状态：已完成
> 主要变化集中在：`distributed-task-queue-aws`
> AI 项目只做了 `terraform apply`，没有新增监控逻辑。
> HTTPS/域名 方案先搁置（域名注册审核中），相关 Terraform 文件暂时禁用。

---

### 1️⃣ 今日目标

* 继续沿用「每个对外服务一个 ALB」的原始架构，不做合并。
* 在 Dist 项目上补齐最小可用的 Observability 能力：

  * CloudWatch Logs → Metric Filter → Metric → Alarm → SNS → Email 全链路打通
  * 账单 Billing 告警，防止 AWS 费用失控
* 不依赖 ACM / Route53 / 自定义域名（域名还在审核）。

---

## 2️⃣ 代码改动总览（真实路径）

### 🔹 仓库：`distributed-task-queue-aws`

#### （1）模块输出补充

**文件：** `infra/terraform/modules/ecs_service/outputs.tf`

> 目的：后面如果要给单个 ALB 加 HTTPS 或做更复杂的监控时，可以拿到 ALB ARN。今天的监控逻辑还没用到这个输出，但先补上。

新增：

```hcl
output "alb_arn" {
  description = "ARN of the ALB"
  value       = aws_lb.this.arn
}
```

> 其他输出保持不变：`service_name / service_arn / task_definition_arn / target_group_arn / task_role_arn / task_execution_role_arn / environment_variables`。

---

#### （2）环境变量扩展（告警用）

**文件：** `infra/terraform/envs/dev/variables.tf`

新增变量（其中 `root_domain / dist_api_subdomain` 目前只预留，HTTPS 暂未启用）：

```hcl
variable "alert_email" {
  description = "Email address to receive CloudWatch and billing alerts"
  type        = string
  default     = "your-email@example.com"   # 已改成自己的邮箱
}

variable "billing_threshold_usd" {
  description = "Billing alarm threshold in USD"
  type        = number
  default     = 5
}

variable "root_domain" {
  description = "Root domain name managed in Route53 (预留，域名没通过审核暂时不用)"
  type        = string
  default     = "zhencloud.com"
}

variable "dist_api_subdomain" {
  description = "Subdomain for dist-api (预留)"
  type        = string
  default     = "dist"
}
```

> 当前实际使用的只有：`alert_email / billing_threshold_usd`。
> 域名相关变量将在以后 HTTPS/ACM/Route53 打开时用到。

---

#### （3）CloudWatch Logs + Metric Filter + Alarms + SNS

**新文件：** `infra/terraform/envs/dev/logging.tf`

> 目的：对 Dist 项目的三个服务 `/ecs/dist-*` 做统一的告警配置。

核心内容：

1. **SNS Topic + Email Subscription**

```hcl
resource "aws_sns_topic" "alerts" {
  name = "${var.project_name}-${var.environment}-alerts"
}

resource "aws_sns_topic_subscription" "alerts_email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}
```

> 实际效果：`terraform apply` 后，邮箱收到一封 SNS 订阅确认，手动点了 *Confirm subscription*。

2. **Log Metric Filters**

当前只对日志中的 `"ERROR"`、`"task_failed"`、`"retry"` 做简单计数：

```hcl
# dist-api ERROR 计数
resource "aws_cloudwatch_log_metric_filter" "dist_api_error" {
  name           = "dist-api-error-count"
  log_group_name = "/ecs/dist-api"
  pattern        = "\"ERROR\""

  metric_transformation {
    name      = "dist-api-error-count"
    namespace = "DistributedTaskQueue"
    value     = "1"
  }
}

# dist-worker 失败计数
resource "aws_cloudwatch_log_metric_filter" "dist_worker_failed" {
  name           = "dist-worker-failed-count"
  log_group_name = "/ecs/dist-worker"
  pattern        = "\"task_failed\""

  metric_transformation {
    name      = "dist-worker-failed-count"
    namespace = "DistributedTaskQueue"
    value     = "1"
  }
}

# dist-scheduler 重试计数
resource "aws_cloudwatch_log_metric_filter" "dist_scheduler_retry" {
  name           = "dist-scheduler-retry-count"
  log_group_name = "/ecs/dist-scheduler"
  pattern        = "\"retry\""

  metric_transformation {
    name      = "dist-scheduler-retry-count"
    namespace = "DistributedTaskQueue"
    value     = "1"
  }
}
```

> 注意：LogGroup 本身不是今天创建的，它们是之前 `ecs_service` / `ecs_service_internal` 模块里的 `aws_cloudwatch_log_group` 自动生成的：
> `/ecs/dist-api`、`/ecs/dist-worker`、`/ecs/dist-scheduler`。

3. **CloudWatch Metric Alarms**

以 `dist-api` 为例：

```hcl
resource "aws_cloudwatch_metric_alarm" "dist_api_error_high" {
  alarm_name          = "${var.project_name}-${var.environment}-dist-api-error-high"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1
  metric_name         = aws_cloudwatch_log_metric_filter.dist_api_error.metric_transformation[0].name
  namespace           = aws_cloudwatch_log_metric_filter.dist_api_error.metric_transformation[0].namespace
  period              = 300
  statistic           = "Sum"
  threshold           = 5

  alarm_description = "dist-api has >=5 ERROR logs in 5 minutes"
  alarm_actions     = [aws_sns_topic.alerts.arn]
}
```

同理还有：

* `dist_worker_failed_high`（5 分钟内失败任务数 ≥ 5）
* `dist_scheduler_retry_high`（5 分钟内 retry ≥ 20，示例阈值）

---

#### （4）Billing 成本告警

**新文件：** `infra/terraform/envs/dev/billing.tf`

```hcl
resource "aws_cloudwatch_metric_alarm" "billing_high" {
  alarm_name          = "${var.project_name}-${var.environment}-billing-high"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 1

  metric_name = "EstimatedCharges"
  namespace   = "AWS/Billing"
  period      = 21600           # 6 小时
  statistic   = "Maximum"
  threshold   = var.billing_threshold_usd

  alarm_description = "AWS estimated charges exceed threshold in USD"
  alarm_actions     = [aws_sns_topic.alerts.arn]

  dimensions = {
    Currency = "USD"
  }
}
```

> 功能：当账单预估金额 ≥ 5 USD 时，通过同一个 SNS topic 发送邮件。
> 目前账单金额很低，尚未刻意触发，只是确认资源创建成功。

---

#### （5）测试路由：用于制造 ERROR 日志

**文件：** `services/api/main.py`（dist-api 服务）

新增一个用于 Observability 验证的测试接口：

```python
@app.get("/test/error")
def test_error():
    raise RuntimeError("Intentional test error for CloudWatch logging")
```

---

### 🔹 仓库：`rag-milvus-enterprise`

AI 项目这边今天的动作只有：

* 在 `infra/terraform/envs/dev/` 下重新 `terraform init && terraform plan && apply`，让最新的 pipeline 改动都落地。
* 没有新增 `logging.tf` / `billing.tf`，监控目前只在 Dist 项目做了 MVP 版本。

此外，两边项目之前曾试着加 `https.tf`（ACM + Route53 + 443 Listener），但由于：

* 域名注册失败，AWS 还在人工审核
* ACM DNS 验证 + Route53 无法顺利通过

**最终处理：**

* `infra/terraform/envs/dev/https.tf` → 重命名为 `https.tf.disabled`
* Terraform apply 过程中完全忽略 HTTPS/域名相关资源
* 目前仍然是纯 HTTP(80) 访问 ALB。

Wiki 里直接记为：

> 👉 域名 + HTTPS 方案已有 Terraform 雏形，但因域名审核未通过，先整体禁用，等待后续 Day X 再启用。

---

## 3️⃣ 测试流程与结果

### ✅ 1. 基础健康检查

* `terraform apply` 完成后，Dist 项目：

  * `dist-api` ALB `/health` 返回 `200 OK`（截图已留）
  * `dist-worker`、`dist-scheduler` 在 ECS 控制台显示 Running
* AI 项目：

  * `rag-api-gateway` 通过自己的 ALB `/health` 正常返回。

---

### ✅ 2. CloudWatch Logs

AWS Console → CloudWatch → Log groups：

* `/ecs/dist-api`
* `/ecs/dist-worker`
* `/ecs/dist-scheduler`

确认：

* dist-api 有访问日志 + ERROR 堆栈（来自 `/test/error`）
* worker / scheduler 有任务处理日志（用于后续扩展 metric filter）。

---

### ✅ 3. Metric Filter & Metrics

**路径：**

CloudWatch → Metrics → `DistributedTaskQueue` namespace

可以看到 metric：

* `dist-api-error-count`

  * 对应 Log Metric Filter：`aws_cloudwatch_log_metric_filter.dist_api_error`
  * 访问 `/test/error` 后，图表上出现 datapoint。

截图中已经显示：

* metric 名称 `dist-api-error-count`
* 关联 alarm：`distributed-task-queue-aws-dev-dist-api-error-high`

---

### ✅ 4. Alarm + SNS 邮件验证

* 连续多次调用：`/test/error`
* Alarm `dist-api-error-high` 从 `INSUFFICIENT_DATA` → `ALARM`
* 收到 SNS 邮件，内容是 CloudWatch 告警：

  * 提示：`ALARM: distributed-task-queue-aws-dev-dist-api-error-high`
  * 链接可直接跳到 CloudWatch 查看详情

> 说明：**日志 → metric filter → metric → alarm → SNS → email** 全链路已验证成功。

---

## 4️⃣ 踩坑记录

| 场景            | 问题                                                         | 解决方案                                                                                        |
| ------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 域名注册失败        | 原本计划 Day 20 同时做 ACM + Route53 + HTTPS，但域名申请被 AWS 拒绝，等待人工审核 | 暂停所有 HTTPS 相关 Terraform，`https.tf` 改名为 `https.tf.disabled`，保证 infra 其他部分可以安全 `apply`        |
| 404 不触发 ERROR | 最初认为访问不存在 URL 会自动生成 `"ERROR"` 日志，结果只是 INFO 级别              | 在 dist-api 手工加 `/test/error` 路由，抛 `RuntimeError`，强制触发 uvicorn 的 ERROR 日志                    |
| Metric 没数据    | Metric Filter 新建后，图表一开始是空的                                 | 需要等几分钟 + 确认 ERROR 日志确实包含 `"ERROR"` 字符串，之后在 `DistributedTaskQueue` namespace 中才能看到 datapoint |
| SNS 没邮件       | 刚创建 subscription 后，没有任何提示                                  | 必须到邮箱点击 SNS 的 *Confirm subscription*，否则 alarm 虽然触发，但不会发通知                                   |

---

## 5️⃣ 今日小结（可放在总进度页）

**Day 20（≈2.5h）**

* **Dist（Logging/Alerting）**

  * 新增 `logging.tf`：为 `/ecs/dist-api / ecs/dist-worker / ecs/dist-scheduler` 配置 Metric Filter + CloudWatch Alarm
  * 新增 `billing.tf`：基于 `AWS/Billing EstimatedCharges` 的成本告警（SNS 通知）
  * `variables.tf` 增加 `alert_email / billing_threshold_usd` 变量
  * `ecs_service/outputs.tf` 补充 `alb_arn` 输出（预留给未来 HTTPS / 高级监控）
  * 在 dist-api 增加 `/test/error` 路由，用于验证 ERROR 日志和告警链路
  * 实测：Metric `dist-api-error-count` 正常累积，Alarm 触发并收到邮件

* **AI**

  * 重新 `terraform apply`，保持 infra 与代码同步（rag-api-gateway 线上健康）

* **域名 / HTTPS**

  * 因域名申请失败，ACM + Route53 + 443 Listener 暂未启用；相关配置保存在 `https.tf.disabled`，等待日后继续 Day X 完成。

---
