<html>
<body>
<!--StartFragment--><html><head></head><body>

<h1>✅ <strong>Day 6 — Worker Pipeline（Redis Queue → Retry → DLQ）</strong></h1>

项目：<code inline="">distributed-task-queue-aws</code><br>
目标：实现完整的任务队列执行链路：<br>
<strong>API → Redis → Worker → Retry → DLQ</strong></p>
<hr>
<h1>✅ 1. 今日目标（Overview）</h1>
<p>Day 6 是分布式项目中最关键的一天，我们首次让系统“真正跑起来”。</p>
<p>今日完成内容：</p>
<ul>
<li>
<p>✅ 阻塞式队列（Redis BRPOP）</p>
</li>
<li>
<p>✅ Retry Queue（sorted set，到期任务）</p>
</li>
<li>
<p>✅ Exponential Backoff（指数退避 2^n）</p>
</li>
<li>
<p>✅ Worker 主循环</p>
</li>
<li>
<p>✅ 死信队列（DLQ）</p>
</li>
<li>
<p>✅ <code inline="">/tasks</code>（提交任务）</p>
</li>
<li>
<p>✅ <code inline="">/dlq</code>（查看死信队列）</p>
</li>
<li>
<p>✅ 全链路验证完成</p>
</li>
</ul>
<hr>
<h1>✅ 2. RedisQueue（队列模块）</h1>
<p>目录：</p>
<pre><code>libs/queue/redis_queue.py
</code></pre>
<p>RedisQueue 提供三类队列能力：</p>
<hr>
<h3>✅ A. 主队列（LPUSH + BRPOP）</h3>
<ul>
<li>
<p><code inline="">enqueue(task)</code> → LPUSH</p>
</li>
<li>
<p><code inline="">dequeue()</code> → BRPOP 阻塞式取任务（无 busy-spin）</p>
</li>
</ul>
<p>BRPOP 的好处：</p>
<ul>
<li>
<p>无任务时 <strong>不占 CPU</strong></p>
</li>
<li>
<p>直到有任务才返回</p>
</li>
<li>
<p>类似 MESSAGE QUEUE 的 long polling</p>
</li>
</ul>
<hr>
<h3>✅ B. Retry Queue（排序队列）</h3>
<p>使用 Redis Sorted Set：</p>
<ul>
<li>
<p>key：<code inline="">tasks:retry</code></p>
</li>
<li>
<p>score：<code inline="">available_at = now + delay_seconds</code></p>
</li>
<li>
<p>Worker 使用：</p>
</li>
</ul>
<pre><code>ZRANGEBYSCORE retry &lt;= now LIMIT 1
</code></pre>
<p>来取 <strong>到期任务</strong>。</p>
<p>用于重试/延迟任务。</p>
<hr>
<h3>✅ C. Dead Letter Queue（DLQ）</h3>
<ul>
<li>
<p>key：<code inline="">tasks:dlq</code></p>
</li>
<li>
<p>超过 <code inline="">max_retries</code> 的任务写入 DLQ</p>
</li>
<li>
<p>提供 <code inline="">/dlq</code> 接口查看</p>
</li>
</ul>
<hr>
<h1>✅ 3. Worker 主循环（核心执行引擎）</h1>
<p>目录：</p>
<pre><code>services/worker/main.py
</code></pre>
<p>Worker 执行流程：</p>
<hr>
<h3>✅ Step 1：检查 retry queue（到期任务）</h3>
<pre><code>task = queue.pop_due_retry()
if task:
    execute_task(task)
</code></pre>
<hr>
<h3>✅ Step 2：BRPOP 主队列</h3>
<pre><code>task = queue.dequeue(block=True, timeout=5)
</code></pre>
<ul>
<li>
<p>没任务 → 等待 5 秒 → 再循环（不占 CPU）</p>
</li>
<li>
<p>有任务 → 立即执行</p>
</li>
</ul>
<hr>
<h3>✅ 重试 &amp; 指数退避</h3>
<p>失败：</p>
<pre><code>delay = 2 ** retry_count
queue.push_retry(task, delay)
</code></pre>
<p>最终效果：</p>

retry_count | delay
-- | --
1 | 2s
2 | 4s
3 | 8s


<p>超过 <code inline="">max_retries</code> → 进入 DLQ。</p>
<hr>
<h3>✅ 日志示例</h3>
<pre><code>[processing] task_id=... retry_count=0
[retry] task_id=... delay=2s
[retry] task_id=... retry_count=1
[success-after-retry] ...
</code></pre>
<hr>
<h1>✅ 4. API 层（任务提交 &amp; DLQ 查询）</h1>
<p>目录：</p>
<pre><code>services/api/main.py
</code></pre>
<hr>
<h3>✅ POST /tasks</h3>
<p>提交一个任务 → 入 Redis 主队列</p>
<p>返回：</p>
<pre><code>task_id, accepted_at
</code></pre>
<hr>
<h3>✅ GET /dlq</h3>
<p>查询死信队列，默认返回前 50 条。</p>
<hr>
<h1>✅ 5. 今日产出（Deliverables）</h1>
<h3>✅ 文件新增/更新</h3>
<ul>
<li>
<p><code inline="">libs/queue/redis_queue.py</code></p>
</li>
<li>
<p><code inline="">services/worker/main.py</code></p>
</li>
<li>
<p><code inline="">services/api/main.py</code></p>
</li>
</ul>
<hr>
<h3>✅ 功能完成</h3>
<ul>
<li>
<p>RedisQueue：enqueue / dequeue / retry queue / DLQ</p>
</li>
<li>
<p>Worker 主循环：BRPOP + retry/backoff + DLQ</p>
</li>
<li>
<p>API：<code inline="">POST /tasks</code>, <code inline="">GET /dlq</code></p>
</li>
<li>
<p>本地 Redis 环境可运行</p>
</li>
<li>
<p>全链路成功打通</p>
</li>
</ul>
<hr>
<h1>✅ 6. Redis 本地运行方式（Docker）</h1>
<p>今天使用 Docker 来启动 Redis（最轻量 &amp; 快速）：</p>
<hr>
<h2>✅ 启动 Redis（推荐）</h2>
<pre><code class="language-bash">docker run -d \
  --name redis-local \
  -p 6379:6379 \
  redis:7

#if already exists
docker start redis-local

</code></pre>
<p>检查是否存活：</p>
<pre><code class="language-bash">redis-cli ping
</code></pre>
<p>应返回：</p>
<pre><code>PONG
</code></pre>
<p>检查端口：</p>
<pre><code class="language-bash">ss -tln | grep 6379
</code></pre>
<hr>
<h2>✅ 停止 Redis</h2>
<pre><code class="language-bash">docker stop redis-local
</code></pre>
<h2>✅ 删除容器（可选）</h2>
<pre><code class="language-bash">docker rm redis-local
</code></pre>
<h2>✅ 删除镜像（可选）</h2>
<pre><code class="language-bash">docker rmi redis:7
</code></pre>
<blockquote>
<p>⚠️ 注：正式的 docker-compose / Redis 容器会在 <strong>Week 3（部署阶段）</strong> 完成。</p>
</blockquote>
<hr>
<h1>✅ 7. 今日验收清单（Checklist）</h1>
<p>✅ Worker 能够启动且日志正常<br>
✅ <code inline="">POST /tasks</code> 能成功入队<br>
✅ Worker 处理任务<br>
✅ 随机失败 → 进入 retry queue<br>
✅ retry 队列按 2^n 正常延迟<br>
✅ 重试成功 → success-after-retry<br>
✅ 超过 max_retries → 进入 DLQ<br>
✅ <code inline="">/dlq</code> 能看到死信任务<br>
✅ Redis docker 工作正常</p>
<hr>
<h1>✅ 8. 下一步（Day 7 Preview）</h1>
<p>下一步将做：</p>
<ul>
<li>
<p>✅ Scheduler（延迟任务/周期任务雏形）</p>
</li>
<li>
<p>✅ Worker Metrics（任务速率/失败率）</p>
</li>
<li>
<p>✅ Prometheus 指标端点</p>
</li>
<li>
<p>✅ <code inline="">/tasks/bulk</code>（批量任务）</p>
</li>
<li>
<p>✅ 优先级队列（高/中/低队列）</p>
</li>
</ul>

</body>
</html>