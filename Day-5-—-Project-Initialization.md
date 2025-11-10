

本日目标：为分布式任务队列系统建立可运行的最小骨架（API + 模型 + 测试）。

✅ 1. 创建仓库与工程结构

初始化目录：

services/api/
libs/queue/
tests/
infra/terraform/
requirements.txt
.gitignore


IDE 环境：

配置 WSL 项目环境

创建独立 Python 3.10 虚拟环境 .venv/

将 PyCharm 绑定到该 venv

.idea/ 写入 .gitignore 避免提交 IDE 文件

✅ 2. FastAPI API Skeleton

路径：

services/api/main.py


功能：

POST /tasks → 创建任务

GET /tasks/{id} → 查询任务状态

使用 FastAPI 默认的 Swagger UI /docs

当前使用本地内存字典存储任务（Day 6 替换为 Redis）。

✅ 3. Task 模型（状态机 + 重试）

路径：

libs/queue/models.py


支持：

✅ PENDING

✅ RUNNING

✅ DONE

✅ RETRY（支持指数退避）

✅ FAILED（超过最大重试次数）

实现了指数退避：

retry_after = now + 2 ** retry_count  秒

✅ 4. 单元测试

路径：

tests/test_task_model.py


覆盖：

初始状态

连续失败 → RETRY

超过最大重试次数 → FAILED

测试通过：

1 passed

✅ 5. 依赖文件

requirements.txt：

fastapi
uvicorn
redis
pytest
pydantic

✅ 6. 提交记录（Commit）
Day5: init distributed task queue project skeleton (API + Task model + tests)

✅ 今日成果（Day 5 完成）

✔ 完整可运行 API 服务

✔ Swagger UI 自动生成

✔ 可提交任务与查询状态

✔ 任务模型完整（状态机 + 重试）

✔ 单元测试全通过

✔ 工程骨架全部搭建完成

✔ 下一步（Day 6）即可添加 Redis + Worker + Backoff 实现