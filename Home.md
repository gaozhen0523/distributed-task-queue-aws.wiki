<html>
<body>
<!--StartFragment--><h1 data-start="320" data-end="363">Distributed Task Queue System (AWS Ready)</h1>
<p data-start="364" data-end="523"><strong data-start="364" data-end="419">High-Concurrency Distributed Task Scheduling System</strong><br data-start="419" data-end="422">
Python · FastAPI · Redis Queue · Async Workers · Retry &amp; Backoff · DLQ · Docker · AWS ECS · Terraform</p>
<hr data-start="525" data-end="528">
<h2 data-start="530" data-end="543">✅ Overview</h2>
<p data-start="545" data-end="631"><code data-start="545" data-end="573">distributed-task-queue-aws</code> 是一个从零构建的 <strong data-start="583" data-end="599">高并发分布式任务队列系统</strong>，类似 Celery / Sidekiq 的工程实践版本，覆盖：</p>
<ul data-start="633" data-end="903">
<li data-start="633" data-end="647">
<p data-start="635" data-end="647">✅ 任务提交 API</p>
</li>
<li data-start="648" data-end="670">
<p data-start="650" data-end="670">✅ 分布式工作进程（Workers）</p>
</li>
<li data-start="671" data-end="687">
<p data-start="673" data-end="687">✅ Redis 队列存储</p>
</li>
<li data-start="688" data-end="740">
<p data-start="690" data-end="740">✅ 状态机（PENDING / RUNNING / DONE / FAILED / RETRY）</p>
</li>
<li data-start="741" data-end="774">
<p data-start="743" data-end="774">✅ 指数退避重试（Exponential Backoff）</p>
</li>
<li data-start="775" data-end="803">
<p data-start="777" data-end="803">✅ Dead Letter Queue（DLQ）</p>
</li>
<li data-start="804" data-end="826">
<p data-start="806" data-end="826">✅ 指标暴露（Prometheus）</p>
</li>
<li data-start="827" data-end="859">
<p data-start="829" data-end="859">✅ 可水平扩容（Worker autoscale 策略）</p>
</li>
<li data-start="860" data-end="903">
<p data-start="862" data-end="903">✅ Docker + Compose + AWS ECS/Fargate 部署</p>
</li>
</ul>
<p data-start="905" data-end="912">项目适合展示：</p>
<ul data-start="914" data-end="972">
<li data-start="914" data-end="924">
<p data-start="916" data-end="924">后端工程能力</p>
</li>
<li data-start="925" data-end="936">
<p data-start="927" data-end="936">分布式系统设计</p>
</li>
<li data-start="937" data-end="952">
<p data-start="939" data-end="952">任务调度/队列架构理解</p>
</li>
<li data-start="953" data-end="972">
<p data-start="955" data-end="972">云上部署与 DevOps 技能</p>
</li>
</ul>
<hr data-start="974" data-end="977">
<h2 data-start="979" data-end="1004">✅ Repository Structure</h2>
<pre class="overflow-visible!" data-start="1006" data-end="1485"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>distributed-task-queue-aws/
  services/
    api/              </span><span><span class="hljs-comment"># FastAPI: /tasks 创建/查询</span></span><span>
    worker/           </span><span><span class="hljs-comment"># Worker 处理任务（Day 6 开始）</span></span><span>
    scheduler/        </span><span><span class="hljs-comment"># 延迟队列、周期任务（后续）</span></span><span>
  libs/
    queue/            </span><span><span class="hljs-comment"># Queue + backoff + DLQ + 适配层</span></span><span>
    metrics/          </span><span><span class="hljs-comment"># Prometheus 指标（后续）</span></span><span>
    logging/          </span><span><span class="hljs-comment"># 结构化日志（后续）</span></span><span>
  infra/
    terraform/        </span><span><span class="hljs-comment"># AWS VPC / ECS / Redis / ECR</span></span><span>
  docker/
    api.Dockerfile
    worker.Dockerfile
  tests/
  scripts/
    load_test.py      </span><span><span class="hljs-comment"># 压测、QPS 测试</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1487" data-end="1490">
<h2 data-start="1492" data-end="1516">✅ Development Roadmap</h2>
<h3 data-start="1518" data-end="1544"><strong data-start="1522" data-end="1544">Week 1 — Local MVP</strong></h3>
<ul data-start="1545" data-end="1648">
<li data-start="1545" data-end="1573">
<p data-start="1547" data-end="1573">Day 5：项目初始化（API + Task 模型）</p>
</li>
<li data-start="1574" data-end="1615">
<p data-start="1576" data-end="1615">Day 6：Worker 原型 + Redis + Backoff + DLQ</p>
</li>
<li data-start="1616" data-end="1648">
<p data-start="1618" data-end="1648">Day 7：Scheduler + Metrics + 压测</p>
</li>
</ul>
<h3 data-start="1650" data-end="1671"><strong data-start="1654" data-end="1671">Week 2 — 完整功能</strong></h3>
<ul data-start="1672" data-end="1752">
<li data-start="1672" data-end="1700">
<p data-start="1674" data-end="1700">优先级队列（High / Normal / Low）</p>
</li>
<li data-start="1701" data-end="1720">
<p data-start="1703" data-end="1720">幂等性（business key）</p>
</li>
<li data-start="1721" data-end="1739">
<p data-start="1723" data-end="1739">Query API + 调试模式</p>
</li>
<li data-start="1740" data-end="1752">
<p data-start="1742" data-end="1752">Worker 池扩展</p>
</li>
</ul>
<h3 data-start="1754" data-end="1783"><strong data-start="1758" data-end="1783">Week 3 — Docker &amp; AWS</strong></h3>
<ul data-start="1784" data-end="1870">
<li data-start="1784" data-end="1810">
<p data-start="1786" data-end="1810">Dockerfile（API / Worker）</p>
</li>
<li data-start="1811" data-end="1827">
<p data-start="1813" data-end="1827">ECS Fargate 部署</p>
</li>
<li data-start="1828" data-end="1850">
<p data-start="1830" data-end="1850">GitHub Actions CI/CD</p>
</li>
<li data-start="1851" data-end="1870">
<p data-start="1853" data-end="1870">日志聚合 &amp; CloudWatch</p>
</li>
</ul>
<h3 data-start="1872" data-end="1899"><strong data-start="1876" data-end="1899">Week 4 — 稳定性 &amp; 面试材料</strong></h3>
<ul data-start="1900" data-end="1989">
<li data-start="1900" data-end="1912">
<p data-start="1902" data-end="1912">SLO、性能压测曲线</p>
</li>
<li data-start="1913" data-end="1946">
<p data-start="1915" data-end="1946">故障演练（Redis Down / Worker Crash）</p>
</li>
<li data-start="1947" data-end="1974">
<p data-start="1949" data-end="1974">Auto-scale 策略（队列长度 / CPU）</p>
</li>
<li data-start="1975" data-end="1989">
<p data-start="1977" data-end="1989">最终文档与候选人面试材料</p>
</li>
</ul>
<hr data-start="1991" data-end="1994">
<h2 data-start="1996" data-end="2007">✅ Status</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Component | Status
-- | --
API Service | ✅ 基础任务提交/查询已完成
Worker Service | 🔄 Day 6 开发中
Retry & Backoff | 🔄 Day 6
DLQ | 🔄 Day 6
Redis Integration | 🔄 Day 6
Scheduler | ⏳ Week 1 - Day 7
Metrics | ⏳ Week 1 - Day 7
AWS Infra | ⏳ Week 3

</div></div>
<hr data-start="2293" data-end="2296">
<h2 data-start="2298" data-end="2309">✅ Author</h2>
<p data-start="2310" data-end="2436">Zhen Gao — Software Engineer @ Paycom<br data-start="2347" data-end="2350">
Deep-focus engineering portfolio project with a real-world distributed systems design.</p>
<!--EndFragment-->
</body>
</html>