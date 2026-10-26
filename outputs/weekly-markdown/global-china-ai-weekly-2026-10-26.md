# 全球与国内 AI 情报周报（2026-10-26）

## 统计窗口

北京时间（Asia/Shanghai）：2026-10-19 10:57:20 至 2026-10-26 10:57:20，左闭右开。

## 30 秒总览

- Agent Skills 移交中立基金会，团队工作流程的跨 Agent 复用获得共同治理基础。
- OpenAI 将小型结构化决策接口正式商用；Uber 从千人试点扩大到全员可用的工作 Agent 部署。
- AI 发现 PHP 严重漏洞后的协同披露与修补，显示安全交付能力需要跟上漏洞发现能力。
- NVIDIA 补齐世界模型开发工具与算力集群运维平台；DeepSeek 开放推理引擎，但完整在线服务仍需额外组件。
- 国内重点转向交付渠道与部署方式：讯飞发布端云协同方案，可灵开放新一代视频模型 API 抢先接入。

## 全球动态

### 1. Agent Skills 正式移交 Agentic AI Foundation

主题类别：开源生态、Agent 与开发工具、治理
发生了什么：10 月 22 日，Anthropic 将封装任务指令与配套资源的 Agent Skills 标准移交 Agentic AI Foundation（AAIF，Linux 基金会旗下的 Agent 标准组织），由多家公司维护者共同治理。[G1][G2]
为什么重要：中立治理有助于团队跨工具复用流程、减少厂商依赖；实际执行效果仍取决于各 Agent。

### 2. Decisions API 正式可用，聚焦低延迟的有限选项决策

主题类别：模型与研究、Agent 与开发工具
发生了什么：10 月 22 日，OpenAI 宣布基于 GPT-6 Luna 的 Decisions API 正式可用，可从文本、图像及结构化输入返回概率、预设选项或评分，并新增实时语音集成、缓存和更大批量请求支持。[G3]
为什么重要：专用接口可减少分类、路由时生成长答案的开销；速度优势仍需按业务负载验证。

### 3. Uber 将 ChatGPT Work 从千人试点扩至全员

主题类别：应用落地
发生了什么：10 月 22 日，Uber 宣布启动面向超过 3 万名员工的 ChatGPT Work 部署，从约 1,000 人试点扩大到全公司，并配套内部技能库、获准集成和培训。[G4][G5]
为什么重要：Agent 部署扩至运营、财务、营销等岗位；全员可用尚不等于全员活跃或已取得生产率收益。

### 4. PHP2Shell 披露：AI 安全能力进入大规模补丁协同

主题类别：应用落地、开源生态、安全治理
发生了什么：10 月 21 日，OpenAI 与 Wiz 分别披露 AI 辅助发现的 PHP 严重漏洞及修补协作；PHP 维护者负责修复发布，合作方协调下游防护与升级指引。[G6][G7]
为什么重要：漏洞发现能力须配套下游修补协同；PHP 用户应按维护者和供应商公告核对修复落地。

### 5. NVIDIA 扩展 Cosmos 的数据、训练与仿真工具

主题类别：模型与研究、开源生态、应用落地
发生了什么：10 月 21 日，NVIDIA 为模拟和理解物理世界的 Cosmos 平台增加训练与优化工具、仿真模型检查点，以及覆盖驾驶、缺陷和视频增强的五类数据处理蓝图。[G8]
为什么重要：世界模型开发工具链更完整；合成数据和仿真结果对真实场景的有效性仍需验证。

### 6. Minerva 将算力基础设施与模型任务纳入统一运维

主题类别：芯片与算力、Agent 与开发工具
发生了什么：10 月 22 日，NVIDIA 发布 Minerva 运维平台，关联 GPU、网络、存储、调度器和任务遥测数据，用于异常检测、故障关联与处置建议；官方列出 IREN 为已使用伙伴。[G9]
为什么重要：算力优化延伸至有效运行时间与任务产出；伙伴计划部署尚不构成实际收益证据。

### 7. OpenAI 收购 Orchestra Bio，补充药物研发流程能力

主题类别：资本与组织变动、应用落地
发生了什么：10 月 20 日，OpenAI 宣布已收购 Orchestra Bio，计划将其团队与药物研发项目协同平台结合进 Rosalind 生命科学模型及工具体系。[G10]
为什么重要：收购补充研发协同能力；缩短药物上市周期仍是目标，尚无已验证的临床或审批提速成果。

## 国内动态

### 1. DeepSeek 开源 DeepInfer，开放生产推理引擎核心

主题类别：开源生态、芯片与算力、Agent 与开发工具
发生了什么：10 月 20 日，DeepSeek 公开采用 Apache 2.0 许可的 DeepInfer；官方仓库首次提交在当日，当前支持 DeepSeek-V4.1-Flash、NVIDIA SM100 和昇腾 950，开放离线推理与主要引擎能力。[C1][C2]
为什么重要：可复用推理核心，但仍需补齐保存已计算上下文的 KV 缓存系统、计算阶段分离及负载均衡，才能形成完整在线服务。

### 2. 讯飞发布端云一体星火 X2.6 与语音基座模型

主题类别：模型与研究、应用落地、芯片与算力
发生了什么：10 月 22 日，科大讯飞在开发者节发布端云一体星火 X2.6、端侧 X2.6-4B、SparkAudio 1.0 等产品，展示本地处理、按任务分工及脱敏后云端协作。[C3][C4]
为什么重要：本地与云端可按隐私、成本和难度分工；性能与路由效果属厂商自报，本期未复现。

### 3. 可灵 4.0 的本周新增是 API 抢先接入

主题类别：应用落地、Agent 与开发工具
发生了什么：可灵官方 API 更新索引确认 Kling 4.0 已开放抢先接入，财闻 10 月 22 日报道其于 21 日晚上线并逐步面向企业和开发者开放；本条不重复计算 15 日已上线的创作端。[C5][C6]
为什么重要：企业视频集成获得新渠道；抢先接入不代表全账户可用，Flash API 和各项功能仍须单独核对。

### 4. 北京启动 AI 颠覆性技术课题征集

主题类别：政策治理、模型与研究、芯片与算力
发生了什么：10 月 23 日，北京市科委、中关村管委会发布正式征集通知，覆盖新型芯片、有别于主流 Transformer 架构的算法及大模型前沿技术，要求形成产品或工具并开展应用验证，申报截止为 11 月 2 日 18:00。[C7]
为什么重要：符合条件的团队可评估申报；须满足技术、用户验证和配套经费要求，征集并不等于已获资助。

## 趋势与影响

- 判断：从 Skills 移交、Decisions 接口到 Uber 部署，竞争焦点正扩展到可复用流程与组织级接入；开发者应同时检查兼容性、权限和业务完成率，不能只比较模型榜单。
- 判断：DeepInfer 与 Minerva 分别开放推理实现、加强集群运维，说明成本优化需要覆盖从计算内核到长期运行的整条链路；峰值吞吐不能直接折算为生产成本收益。
- 判断：PHP 修补协同与讯飞端云分工都把“能执行”推进到“可控制、可验证地执行”；企业采用 Agent 时，应把数据流向和运行结果纳入交付验收。

## 下周观察

- Agent Skills 的共同治理将如何推进版本发布、提案流程与技能安全指南；这些是 Anthropic 已提出的路线方向，尚未全部落地。[G1]
- 观察 Uber 全员部署后的实际使用与可量化结果；双方明确表示会随部署推进分享后续信息。[G4][G5]
- 有申报意向的团队应在 11 月 2 日 18:00 前核对北京课题资格、指标和经费要求，避免把征集通知理解为直接拨款。[C7]

## 来源索引

全球：
- [G1] [Agent Skills 治理移交](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)｜Anthropic｜2026-10-22｜一手。
- [G2] [AAIF 接收 Agent Skills](https://aaif.io/blog/agent-skills-sharing-team-expertise-across-ai-agents)｜Agentic AI Foundation｜2026-10-22｜接收方一手。
- [G3] [Decisions API 正式可用](https://openai.com/index/decisions-api/)｜OpenAI｜2026-10-22｜一手；性能描述为厂商口径。
- [G4] [Uber 全员部署 ChatGPT Work](https://www.uber.com/gp/en/blog/uber-announce-work/)｜Uber｜2026-10-22｜客户一手。
- [G5] [Uber 部署及配套支持](https://openai.com/index/uber-chatgpt-work-rollout/)｜OpenAI｜2026-10-22｜供应方一手。
- [G6] [关键漏洞的协调披露与响应](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/)｜OpenAI｜2026-10-21｜一手。
- [G7] [PHP2Shell 技术披露](https://www.wiz.io/blog/php2shell-php-rce)｜Wiz Research｜2026-10-21｜另一研究团队一手；与 G6 同属协作响应，不能视为完全独立评估。
- [G8] [Cosmos 数据与世界模型开发工具更新](https://blogs.nvidia.com/blog/cosmos-open-train-evaluate-deploy-world-models/)｜NVIDIA｜2026-10-21｜一手。
- [G9] [Minerva 算力集群运维平台](https://blogs.nvidia.com/blog/minerva-platform-infrastructure/)｜NVIDIA｜2026-10-22｜一手。
- [G10] [收购 Orchestra Bio](https://openai.com/index/openai-to-acquire-orchestra-bio/)｜OpenAI｜2026-10-20｜一手。

国内：
- [C1] [DeepInfer 代码、许可与服务边界](https://github.com/deepseek-ai/DeepInfer)｜DeepSeek 官方仓库｜首次提交 2026-10-20｜一手。
- [C2] [DeepInfer 开源项目收录](https://www.oschina.net/p/DeepInfer)｜OSCHINA｜2026-10-20｜二手；交叉核对公开时间。
- [C3] [端云一体星火 X2.6 发布全文](https://stock.10jqka.com.cn/20261023/c680997436.shtml)｜科大讯飞官微，经同花顺转载｜2026-10-23；事件 10-22｜厂商一手稿的转载入口。
- [C4] [讯飞星火 X2.6 发布报道](https://www.jjckb.cn/20261023/72dbb147a6ad433db1c5205d1f8a53e2/c.html)｜经济参考网｜2026-10-23；事件 10-22｜二手。
- [C5] [Kling API 更新公告](https://kling.ai/document-api/updates/api)｜可灵官方｜动态页；抢先接入公告由官方域名索引核对，日期见 C6｜一手索引，正文直读受限。
- [C6] [可灵 4.0 API 上线报道](https://finance.sina.com.cn/jjxw/2026-10-22/doc-iniwamir5886623.shtml)｜财闻，经新浪转载｜2026-10-22；事件 10-21｜二手。
- [C7] [AI 颠覆性技术方向储备课题征集通知](https://kw.beijing.gov.cn/zwgk/zwgksbrl/202610/t20261023_4916719.html)｜北京市科委、中关村管委会｜2026-10-23｜政府一手。

## 采集说明

- 分全球、国内检索模型、Agent 工具、算力、应用、开源、治理、资本组织七类主题；中国公司海外发布归国内。
- 登记网页事件候选 22 个、X 帖子 39 条，合计 61 份材料（未去重，不含无关搜索结果）；最终全球 7 条、国内 4 条，共 11 个事件。
- 官方 X List API 每页最多 20 条：读取 2 页、扫描 40 条，窗口内新增 39 条，停止于上期已见边界；回复、观点和重复转发不单列事件。
- 排除窗口前的 DeepSeek 1017、Step 5 权重、可灵创作端和出口目录草案；Duet 候补名单、OpenAI 接入 Google Cloud 的未来计划及首次公开日期存疑的 EdenLive 均未计入。
- 可灵正文直读受限，以官方索引与财闻核对公告和日期，未验证调用资格。讯飞官微读取失败，改用厂商稿转载与经济参考网；北京文件主入口失败，由同部门申报日历全文核对。
- 部分收购报道读取失败，Orchestra 仅报官方确认事实。国内重大资本事件及新增全国性正式治理规则证据不足；多数性能、业务收益未获同条件独立复现。
