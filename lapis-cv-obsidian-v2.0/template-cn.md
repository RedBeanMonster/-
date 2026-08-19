# 万柯睿

> <span class="icon">&#xe60f;</span> `15217766015` <span>&emsp;</span> <span class="icon">&#xe7ca;</span> `15217766015@163.com` <span>&emsp;</span> <span class="icon">&#xe600;</span> [RedBeanMonster](https://github.com/RedBeanMonster)

<img class="avatar" src="C:\Users\Wkr21\Desktop\简历材料\lapis-cv-obsidian-v2.0\resource\d63a80f9f6536bd0ccd89f557b694e8f.jpg">

## <span>&#xe80c;</span> 教育经历

<div class="entry-title">
    <h3>香港大学 - 硕士 - 数据科学专业</h3> 
    <p>2025.09 - 2026.12</p>
</div>
<div class="entry-title">
    <h3>香港中文大学（深圳） - 本科 - 计算机科学与技术专业</h3> 
    <p>2021.09 - 2025.06</p>
</div>



## <span>&#xe618;</span> 实习经历

<div alt="entry-title">
    <h3>华为科技有限公司·信令开发部门·AI应用工程师</h3> 
    <p>2026.06 - 2026.09</p>
</div>

作为核心开发成员，参与AI驱动的信令网络安全检测管线搭建

- **“以白检黑”管线与数据清洗**：基于“以白检黑”理念参与搭建检测管线，针对一亿条信令样本，利用迭代算法清洗噪音数据，构建纯净的正常行为基线。

- **算法选型与特征工程**：对比IForest、DeepSVDD 等多种算法，最终选型 **Autoencoder** 与 **LUNAR**，结合高维信令特征与重构误差（Reconstruction Error）精准捕捉未知攻击。

- **模型调参与训练策略**：采用网格搜索（Grid Search）**进行超参调优，引入**早停机制（Early Stopping）与 DeepSVDD 训练策略优化边界收敛，防止模型过拟合。
- **核心成果**：实现模型工业级落地，在海量真实流量下，将未知恶意信令的**检出率提升至 98% 以上**，正常业务**误报率控制在 0.5% 以下**。



作为核心开发成员，负责分布式通信核心信令模块的研发，参与信令报文的解析与重构
- **C++ 通信协议解析与路由优化**：深入 SIP 等核心通信协议栈，负责高并发场景下信令报文的高效解析与重构；设计并实现 Via 头域中 FQDN（完全限定域名）的动态解析与改写逻辑，保障底层通信链路的精准路由与高可用性。

- **研发测试全流程 SOP 抽象**：为彻底解决 C++ 信令模块编译与测试流程繁琐的问题，深入剖析交付链条，将涉及“代码提交 ➡️ PipelineX 编译 ➡️ PaaS 镜像发布/地址替换 ➡️ 远程机脚本调度”等 **5+ 个跨平台的繁琐手工步骤**进行标准化与 SOP 抽象。    
- **端到端 Agent Skill 研发**：基于平台 API 与 SSH/HTTP 通信协议，封装单指令驱动的端到端 Skill 自动化模块，打通异构平台间的依赖关系与状态自动校验，实现 C++ 代码构建与测试的“一键闭环”。    
- **研发效能提升（核心成果）**：**将原本人工模式下耗时 2–8 小时的 C++ 代码跨平台编译、部署与测试全流程，大幅缩短至 Agent 自动化模式下的 30–90 分钟**，极大加速了 C++ 核心信令代码的迭代与上线效率。



















<div class="entry-title">
    <h3>联想 Lenovo · Agentic AI 团队 · 算法开发</h3> 
    <p>2026.04 - 2026.06</p>
</div>

**项目背景：** Edison（爱迪生）是面向大模型与 Agent 的 AI 评测平台，一期已具备基础任务调度与 SWE-bench / Hermes 等 Agent 评测能力。二期目标是在不重构底层调度系统的前提下，快速补齐纯模型能力评测与Agent 执行可观测性，支撑 MMLU、GSM8K 等主流题库的规模化接入，并提升 Agent 任务失败后的离线排查效率。

**我的责任：** 作为项目核心开发人员，负责 Edison 1.0 到 2.0 的升级与迭代，重点负责 纯模型评测接入 与 Agent Tracing 可观测性 两大能力建设。

- **纯模型评测接入：** 设计并实现 Inspect CLI 与 Edison 平台的统一执行链路，基于 Celery 异步调度复用现有任务系统，将 MMLU、GSM8K、Math、SimpleQA 等 Inspect 内置题库接入平台；构建 `exec_mode=inspect` 执行模式与前端评测任务模板，支持模型、题库、`limit` / `sample` 等参数配置及 `model_identifier` 映射；完成评测结果回写与全链路展示（样本输入、模型输出、标准答案、分数、日志跳转），实现创建、执行、查看结果的完整闭环，首批覆盖 3+ 类主流纯模型题库。

- **Agent Tracing 可观测性：** 制定 Agent Tracing 标准化规范，统一归档 Inspect log path、`trace.jsonl`、`stdout` / `stderr` 等多源执行日志，并在结果层结构化存储追踪数据；在评测结果页增加日志路径展示与下载入口，使每个 Agent 任务具备基础可追踪能力，任务失败后可直接定位执行阶段与错误片段，无需人工复现环境即可完成离线排查。






<div class="entry-title">
    <h3>迷你玩科技有限公司 · 公共技术团队 · AI Agent 开发工程师</h3>
     <a href="https://github.com/RedBeanMonster/minipal-mc">修改版源码开源地址</a> 
    <p>2026.01 - 2026.03</p>
</div>
作为核心开发成员及技术负责人，参与开发自主决策的游戏 AI NPC 系统. 该系统解耦了游戏引擎与 AI 逻辑, 使 NPC 具备长期记忆, 反思能力及复杂行为交互能力(如采集, 制作, 建造), 实现从"**指令式脚本**"到"**生成式智能体**"的转型

- 设计并实现 Master-Executor 双 Agent 架构，Master 侧接入「关键词优先 + 小模型 JSON」意图识别路由，覆盖 chat / task / urgent / cancel 等 7 类意图；闲聊走轻量 LLM 直出、长任务下沉 Executor LangGraph 状态机，并支持 urgent 抢占与任务队列恢复，使玩家对话响应与复杂任务执行彻底解耦，避免秒级推理阻塞交互链路。
- 落地 LangGraph 工具调用闭环，通过 `asyncio.Future` + `job_id` 将 WebSocket 异步动作回传封装为同步 ToolMessage 语义，配合软/硬超时（60s / 300s）与 PROGRESS 续期机制，并引入反思节点与循环检测，解决 1–5 秒 LLM 推理与 50ms 游戏 Tick 的时间尺度错位，支撑 25+ 游戏工具的可靠编排。
- 搭建 Seed / Chroma 双后端 RAG 知识增强体系，覆盖游戏内部结构化知识，采用阈值拒答策略。在 Master 闲聊与 Executor 首轮推理两路注入【参考资料】上下文，支撑合成表查询与生存攻略问答，降低 LLM 对游戏领域知识的幻觉率。
- 设计 WebSocket + JSON 跨语言通信协议（Protocol v1），定义四段命令码与 `job_id` 请求-响应关联，对接 Python Agent Server 与 Java Forge Client；Java 侧通过 `ActionScheduler` 主线程编组将 LLM 抽象指令拆解为寻路、破坏、合成等原子/复合动作，打通「自然语言 → 工具调用 → 游戏内执行」全链路。
## <span>&#xecfa;</span> 项目经历

<div class="entry-title">
    <h3>豆拼 零代码生成平台</h3>
    <a href="http://106.53.71.221/">项目入口</a>
    <a href="https://github.com/RedBeanMonster/wkr-ai-code-agent">源码开源地址</a>
</div>

作为核心开发成员及技术负责人，主导 AI 零代码生成平台（wkr-ai-code-agent）的全栈开发与架构设计，基于 Spring Boot 3 + Java 21 + LangChain4j 构建「对话即建站」的智能代码生成引擎。

- **设计模式驱动的多模式代码生成体系：** 设计并实现 HTML 单页、多文件工程、Vue 完整项目三种生成模式；以 **门面模式** 统一 AI 调用入口，**策略模式** 处理差异化解析与流式响应，**模板方法模式** 规范代码落盘流程，新增生成模式无需改动核心链路，显著降低扩展成本。

- **Nginx 多站点托管与反向代理：** 基于 OpenResty 实现 Vue 前端静态托管（`try_files` SPA 路由）、`/api` 接口反代及 `/dist` AI 生成站点代理；本机压测（200 并发，ApacheBench / wrk），13KB CSS 静态资源 **QPS 25,506**（p99 12ms），首页 **QPS 23,060**，单机静态吞吐过万。
- **Redis 分布式对话记忆：** 整合 Redis 与 LangChain4j 的记忆实现多用户、多应用会话隔离；MySQL 持久化 + Redis 热缓存双写，支持 20 轮上下文的多轮对话迭代优化生成结果，用户可通过连续对话+选定页面元素精准编辑网站，无需重复描述需求。

- **Java 21 虚拟线程异步优化：** 将 Vue 工程构建、应用封面截图、LangGraph 工作流等 I/O 密集型任务迁移至虚拟线程（`Thread.ofVirtual()`），请求线程 19ms 内完成 500 任务提交（有界线程池饱和场景下达 2,637ms）；I/O 模拟压测总耗时**由 3.3s 降至 0.24s**，吞吐 2,066 tasks/s，相比固定 32 线程池提升 92.6%，避免线程池饱和导致的请求阻塞。    
- **Redisson 令牌桶接口限流：** 基于 Redisson `RRateLimiter` 与 Spring AOP 自定义 `@RateLimit` 注解，实现用户 / IP / 接口三级令牌桶限流（如 AI 对话 5 次/分钟/用户），在流量洪峰下保障大模型接口稳定性与 Token 成本可控，有效防止恶意刷量。

- **Prometheus + Grafana 全链路可观测性：** 基于 Micrometer 自定义 AI 业务指标，按 userId / appId / modelName 多维打标；配合 Spring Actuator 暴露 `/actuator/prometheus` 端点，Grafana 可视化 Token 用量、响应耗时与错误率，结合 ARMS 系统级监控告警，实现从基础设施到 AI 业务的全方位可观测，便于成本分析与性能调优。



## <span>&#xecfa;</span> 专业技能

- 熟练掌握多种编程语言，包括 Python，Java 等。
- 出色的沟通和语言能力，无论八爪生物抑或来自不同地区的猫，都能进行有效的团队合作和清晰技术概念沟通。
- 扎实的软件开发原理，数据结构和算法理解，熟悉计算机底层原理。
- 在版本控制方面有丰富的经验，熟练管理代码库、解决合并冲突，并促进代码审议。
