# 全球与国内 AI 情报周报（2026-11-09）

## 统计窗口

2026-11-02 10:58:21.603 至 2026-11-09 10:58:21.603，北京时间（Asia/Shanghai），含起点、截至终点前。

## 30 秒总览

- GPT-6 Cyber 开始向获批防御团队开放，Claude Enterprise 则把组织安全检查接到提示和工具调用环节。
- AMD 确认五家客户已在首批 Helios 机柜上运行模型或其他工作负载。
- 腾讯 Hy4 正式版已上线，加入视觉理解和电脑操作，正式版权重仍待公开。
- 月之暗面公开 Kimi K3.1 Pro 权重，百度发布可用于再训练的文心 5.5 Flash 基座权重，两者各有许可条件。
- 英伟达公开交互仿真技术报告，百度披露 Apollo World 已用于萝卜快跑测试，两者都让被测系统的动作改变后续场景。

## 全球动态

### GPT-6 Cyber 向获批防御团队开放

主题类别：模型与研究、网络安全

11 月 5 日，OpenAI 向部分获批的 Daybreak Red 客户开放 API 和 Codex 访问，用于授权范围内的漏洞发现、验证与修复，并在自家风险框架中将其网络安全能力评为最高档 Critical。

模型可协助把漏洞发现和验证连成工作流，部署时仍需明确授权范围、隔离运行环境并审查修复结果。

### Images 2.6 上线并支持 GIF

主题类别：模型与研究、应用落地

11 月 4 日，OpenAI 在 ChatGPT 和 Codex 上线 Images 2.6，API 提供 Sunburst 和 Flare 两个版本，产品支持生成 GIF，官方还报告多轮编辑的一致性有所改善。

营销和设计团队可以在同一流程里制作静态素材和短动效，并用已有产品图、角色和品牌细节检查多轮编辑是否保留了关键元素。

### AMD 披露五家客户已在首批 Helios 上运行负载

主题类别：芯片与算力

11 月 3 日，AMD 在季报中披露 Anthropic、Meta、微软、OpenAI 和甲骨文云基础设施已在首批采用 MI450 系列加速器的 Helios 整机柜系统上运行模型或工作负载。

五家客户的早期运行情况为评估 AMD 机柜进入主流模型供应链提供了新证据，公开披露仍只覆盖首批系统。

### Claude Enterprise 正式开放推理钩子

主题类别：智能体与开发工具、企业安全

11 月 5 日，Anthropic 宣布提示检查和工具调用前检查正式可用，企业可将请求送入自己的数据安全服务进行判断，统一查看配置的安全中心则处于测试阶段。

企业可沿用现有数据防泄漏规则，在受支持的智能体动作执行前拦截不符合策略的请求。

### OpenAI 宣布拟收购 Pierre

主题类别：资本与组织变动、开发工具

11 月 4 日，OpenAI 宣布拟收购代码托管服务 Code Storage 及开源工具 Trees、Diffs 背后的 Pierre，交易交割仍需满足包括监管批准在内的条件。

Codex 已采用 Pierre 的代码浏览和差异审阅组件，拟议交易可能将代码存储与审查进一步整合进智能体开发流程。

### 英伟达公开 Cosmos 交互仿真方法

主题类别：模型与研究、开源生态

11 月 4 日发布的技术报告介绍了如何对 Cosmos 世界模型做后训练，使驾驶和机器人动作能改变下一步模拟画面，并提供示例权重与训练方案。

开发者可以反复测试不同策略对同一初始场景的影响，仿真结论仍需结合真实环境验证。

### Anthropic 公开 FlashProve 推理验证原型

主题类别：模型与研究、开源生态

Anthropic 11 月 2 日发布技术说明，用零知识证明核验回答是否来自约定模型，同时保护权重内容。

这给模型来源审计提供了可验证的技术路径，但作者在量化版 Llama 4 Maverick 上报告的生成证明的 GPU 用时约为同任务推理的 70 至 95 倍，现阶段更适合原型验证。

### 美国 NIST 发布高能力 AI 事故管理研讨报告

主题类别：政策治理

11 月 2 日，美国国家标准与技术研究院（NIST）发布 IR 8621，汇总研讨会对高能力 AI 系统事故预防、发现、响应与恢复的意见。

报告为后续指南和应急手册提供参考，包括如何划分模型供应商与运营方的响应职责。

## 国内动态

### 腾讯混元 Hy4 正式版上线

主题类别：模型与研究、智能体与开发工具

11 月 4 日，腾讯在云端接口、WorkBuddy 和 CodeBuddy 等产品上线 Hy4，新增视觉理解与电脑操作能力，正式版权重和系统卡计划后续发布。

这扩大了腾讯工具可处理的跨应用任务范围，现阶段可通过托管服务验证图表分析、专业软件操作等场景。

### 月之暗面公开 Kimi K3.1 Pro 权重

主题类别：模型与研究、开源生态

11 月 4 日，月之暗面将原生多模态模型 Kimi K3.1 Pro 的完整权重向公众开放，模型有约 2.8 万亿总参数，每个词元激活约 1040 亿参数。

10 月上线的托管模型由此增加了自部署选项，但约 1.56 TB 的权重文件对部署资源要求较高，部分规模化商业使用须核对专用许可。

### 百度发布文心 5.5 Flash 基座权重

主题类别：模型与研究、开源生态

11 月 5 日，百度发布 ERNIE-5.5-Flash-Base 预训练权重，模型有 2800 亿总参数，每个词元激活 140 亿参数，官方给出的微调和推理上下文上限为约 100 万词元。

基座权重供领域适配和后训练使用，部署仍需核对专用许可的地域和商用条款。

### 蚂蚁百灵上线 Ling-3.2-flash

主题类别：模型与研究、智能体与开发工具

蚂蚁百灵 11 月 5 日上线 Ling-3.2-flash，支持文本、图片、视频输入及约 100 万词元上下文，接口兼容 OpenAI 和 Anthropic 协议。

开发者可把长文档与视觉材料交给同一套流程处理，判断收益时仍需按素材类型测量准确率和处理时延。

### 百度披露萝卜快跑使用 Apollo World 仿真

主题类别：模型与研究、应用落地

11 月 3 日，百度披露世界模型 Apollo World 已用于萝卜快跑测试，可在虚拟城市模拟车辆、行人与无人车的交互，并串起接单到送达的连续场景。

研发团队可以复测跨路段和少见交通场景，实际道路安全仍要靠实车验证。

### 商汤 SenseNova 6.8 Flash 提供接口试用

主题类别：智能体与开发工具、应用落地

商汤 11 月 5 日的官方公告确认 SenseNova 6.8 Flash 正式版已提供接口试用，支持跨任务记忆及动态演示文稿、网页、三维场景等输出。

对办公和设计团队，判断价值的直接依据是成品可编辑性、返工量和跨会话任务的连续性。

### 游族网络披露 42.25 亿元 GPU 采购合同

主题类别：芯片与算力、资本与组织变动

游族网络在 11 月 4 日刊载的公告中披露，全资子公司签订总金额 42.25 亿元人民币的含税 GPU 采购合同，按批交付，价格可能随上游调整。

合同反映了游戏公司向算力业务投入的计划，实际形成的供给取决于到货、验收与上架。

### 乌镇峰会发布开放 AI 与智能互联网合作倡议

主题类别：政策治理、开源生态

11 月 4 日，乌镇峰会对外发布全球开放人工智能行动倡议，国家网信办会同有关方面同期提出智能互联网合作倡议，涉及算力与数据共享、标准协同和风险治理。

两项倡议为跨机构合作提供议程，实际采用仍取决于后续标准、资源开放机制和落地项目。

## 趋势与影响

- 安全控制开始覆盖执行过程。GPT-6 Cyber 把能力开放与授权范围绑定，Claude Enterprise 在调用工具前接入组织策略，企业比较智能体时可以把动作审查与任务通过率放在一起看。
- 可调用与可自部署的时间开始分开。Hy4 正式版先开放产品和 API，Kimi 本周补齐权重，文心则公开预训练版本。部署选择由交付版本、许可条件和硬件负担共同决定。
- 世界模型的实用性开始用可重复的闭环任务衡量。Cosmos 与 Apollo World 都让后续场景响应被测系统的动作，下一步要看仿真失效场景能否预测现实中的问题。

## 下周观察

- 北京时间 11 月 13 日 02:00，OpenAI 举行网络安全主题活动，关注 GPT-6 Cyber 的获批范围和接入条件是否扩大。
- 腾讯公告的 WorkBuddy 和 CodeBuddy 限时体验期至 11 月 15 日，关注体验额度结束后的可用范围，以及 Hy4 正式版权重、系统卡是否公布。

## 来源索引

### 全球

- GPT-6 Cyber · OpenAI，11 月 5 日 [发布公告](https://openai.com/index/introducing-gpt-6-cyber/)及[系统卡](https://deploymentsafety.openai.com/gpt-6-cyber) ｜ Axios，11 月 5 日（二手）[受限发布核对](https://www.axios.com/2026/11/05/openai-linux-cyber-model)
- Images 2.6 · OpenAI，11 月 4 日 [产品与 API 发布公告](https://openai.com/index/introducing-images-2-6/) ｜ Picsart，11 月 4 日（上线合作方）[集成说明](https://picsart.com/blog/gpt-image-2-6-picsart-integration/)
- Helios 首批运行 · AMD，11 月 3 日 [季报披露](https://ir.amd.com/news-events/press-releases/detail/1303/amd-reports-third-quarter-2026-financial-results) ｜ Tom's Hardware，11 月 4 日（二手）[客户运行情况核对](https://www.tomshardware.com/pc-components/cpus/amd-expects-to-outsell-intel-in-q4-for-the-first-time-in-history-usd17b-guidance-would-exceed-intels-projections)
- Claude Enterprise 推理钩子 · Anthropic，11 月 5 日 [功能与开放状态](https://claude.com/resources/articles/claude-enterprise-security-updates)
- 拟收购 Pierre · OpenAI，11 月 4 日 [交易公告](https://openai.com/index/openai-to-acquire-pierre/) ｜ Axios，11 月 4 日（二手）[收购与产品整合报道](https://www.axios.com/2026/11/04/openai-pierre-computer-github)
- Cosmos 交互仿真 · 英伟达，11 月 4 日 [技术报告](https://arxiv.org/abs/2611.06627)及[配套权重](https://huggingface.co/collections/nvidia/cosmos3-examples)
- FlashProve · Anthropic，11 月 2 日 [技术说明](https://www.anthropic.com/research/provable-inference)及[原型代码](https://github.com/anthropics/FlashProve)
- AI 事故管理 · NIST，11 月 2 日 [发布通知](https://www.nist.gov/news-events/news/2026/11/workshop-si-incident-management-nist-publishes-ir-8621)及[IR 8621 报告](https://csrc.nist.gov/pubs/ir/8621/final)
- 下周网络安全活动 · OpenAI [官方日程（11 月 12 日，太平洋时间）](https://openai.com/cyber-at-the-frontier/)

### 国内

- Hy4 正式版 · 腾讯，11 月 4 日 [正式发布与开放范围](https://www.tencent.com/zh-cn/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/)及[腾讯云接入说明](https://adp.tencent.com/zh/blog/tencent-cloud-adp-hunyuan-hy4-release)
- Kimi K3.1 Pro 权重 · 月之暗面，11 月 4 日公开 [权重文件](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/tree/main)及[专用许可](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/blob/main/LICENSE) ｜ CellCog，11 月 4 日更新（二手）[公开时间核对](https://cellcog.ai/blog/kimi-k3-1-release-date/)
- 文心 5.5 Flash 基座 · 百度，11 月 5 日 [发布说明](https://ernie.baidu.com/release/ernie-5-5-flash-base/)及[权重许可](https://huggingface.co/baidu/ERNIE-5.5-Flash-Base/blob/main/LICENSE)
- Ling-3.2-flash · 蚂蚁百灵，11 月 5 日 [平台更新日志](https://developer.ant-ling.com/zh-CN/docs/getting-started/changelog/) ｜ 动点科技，11 月 6 日（二手）[接口与规格核对](https://cn.technode.com/post/2026-11-06/ant-ling-3-2-flash-multimodal-million-token-context/)
- Apollo World · 萝卜快跑，11 月 3 日 [官方发布索引](https://apollogo.com/ch/news) ｜ 新华网，11 月 4 日（二手）[应用范围与仿真细节](https://www3.xinhuanet.com/tech/20261104/38e7bae3b4094da796b3f51e2252cefe/c.html)
- SenseNova 6.8 Flash · 商汤，11 月 5 日 [正式版与接口试用公告](https://sensetime.com/en/news/sensenova-6-8-flash-release-20261103-1421) ｜ 证券日报，11 月 3 日（二手）[正式版报道](https://finance.eastmoney.com/a/202611033920432291.html)
- GPU 采购 · 游族网络，11 月 4 日刊载 [交易所披露公告](https://static.cninfo.com.cn/finalpage/2026-11-04/1225656231.PDF) ｜ 中国基金报，11 月 4 日（二手）[金额及履约核对](https://finance.eastmoney.com/a/202611033920571923.html)
- 乌镇合作倡议 · 世界互联网大会，11 月 2 日上网 [开放 AI 行动倡议](https://cn.wicinternet.org/2026-11/02/content_39081991.htm) ｜ 中国网信网，11 月 4 日 [智能互联网合作倡议](https://www.cac.gov.cn/2026-11/04/c_1795548985565845.htm) ｜ 央视新闻，11 月 5 日（二手）[主论坛发布核对](https://www.digitalchina.gov.cn/2026/xwzx/spbb/202611/t20261105_5389902.htm)

## 采集说明

- 官方 X List API 拉取 3 页，单页最多 20 条，扫描 57 条，窗口内新增 43 条，在上期已见帖子处停止。X 线索集中于少数机构及人员，另查中外官方公告、技术报告、代码仓库、交易所和监管网站。
- 筛选前登记网页候选 34 项（全球 18、国内 16），加上 X 新增帖共 77 份候选材料。材料含同一事件的重复线索，按事件合并后保留 16 条（全球 8、国内 8）。日期按来源披露口径列示，入选以窗口内的发布或事件为准。
- 萝卜快跑详情页和商汤中文公告直读失败，前者以官方索引和新华网报道核对，后者以可读的官方英文公告交叉核对。Kimi 的 X 原帖直读失败，以公开权重和独立记录核对交付日期。厂商性能与仿真指标未做同条件独立复测。
- 排除窗口外首发的 MiniMax M3.1 Flash、Genie 4 和 DeepSeek V4.1 Flash-1017，以及尚处预告的 Hy4 Flash、Box Context Retrieval。所核对国内治理事件为合作倡议，国产芯片新增量产交付资料有限。
