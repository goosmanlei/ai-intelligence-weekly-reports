# 全球与国内 AI 情报周报（2026-11-02）

## 统计窗口

2026-10-26 10:57:50 至 2026-11-02 10:57:50（Asia/Shanghai，北京时间，左闭右开；本次运行开始时的时间快照）。

## 30 秒总览

- OpenAI 推出 GPT-6.1 Terra，Google 向部分网络防御人员开放 Carbon，通用效率与受限专业能力沿两条路径推进。
- Mistral Large 4 权重正式落地，但向外提供模型服务的企业仍需另取商业许可。
- GitHub Copilot Fusion 正式可用，把逐任务选择模型改为自动路由和多模型编排。
- AMD 确认 Meta 已安装并测试 Helios 初始系统；Anthropic 提交公开上市注册文件，融资与算力投入继续相互牵引。
- 国内新增集中在混元同传、千问实时语音与代码自动化，以及风云卫星极端天气模型。

## 全球动态

### G1. GPT-6.1 Terra 上线，聚焦视觉与电脑操作

主题类别：模型与研究、Agent 与开发工具｜10 月 26 日

发生了什么：OpenAI 在 API、ChatGPT Work 和 Codex 推出 Terra，标准 API 每百万输入／输出词元分别为 1／5 美元，另有缓存输入价。
为什么重要：判断：桌面操作和视觉任务多了成本较低的候选；Artificial Analysis 已独立评测，但企业仍应按任务成功率与总成本选择。

### G2. Gemini 4 Carbon 开始受限开放

主题类别：模型与研究、政策治理｜10 月 28 日

发生了什么：Google 发布 Carbon，并宣布本周先向部分网络防御人员开放，再经 Fairwind 项目逐步扩展；编程与安全能力提升为厂商报告，Vals 已收录独立评测。
为什么重要：判断：更强的网络能力伴随更严格的访问边界，普通开发者不能把发布公告等同于已经获得可用接口。

### G3. Mistral Large 4 发布改进权重

主题类别：开源生态、模型与研究｜10 月 29 日

发生了什么：Mistral 发布万亿参数多模态模型的改进权重，提供三档推理强度；采用修改版 MIT 许可，经营模型即服务业务须另获商业许可。
为什么重要：判断：企业获得自主部署与微调选择，但模型托管转售的许可成本必须单独核算；本条记录本周权重交付，不重复计算月初预览。

### G4. Copilot Fusion 正式提供多模型编排

主题类别：Agent 与开发工具｜10 月 28 日

发生了什么：GitHub 将 Fusion 向全部 Copilot 套餐开放，支持按任务路由模型、先用低成本模型再升级，以及生成后交叉复核；管理员可限制参与模型。
为什么重要：判断：编程助手的竞争开始包含整个执行系统的质量与成本；官方给出的省时、省钱结果不能直接视为用户项目的收益。

### G5. AMD Helios 在 Meta 进入安装测试阶段

主题类别：芯片与算力、资本与组织变动｜10 月 27 日

发生了什么：AMD 公告确认 Meta 已安装并测试首批 Helios 机架系统、EPYC 支持 Muse 智能体，并宣布将投资 Meta 股权发行 10 亿美元。
为什么重要：判断：替代算力供应已有部署证据；更大规模 Helios 部署仍属后续计划，不能把现有测试写成全面投产。

### G6. Anthropic 提交公开上市注册文件

主题类别：资本与组织变动｜10 月 26 日

发生了什么：Anthropic 向美国证券交易委员会提交 S-1，拟以 ANT 在纳斯达克上市；发行股数与价格区间尚未确定，注册当时尚未生效。
为什么重要：判断：公开申报增加了审视经营与算力承诺的依据；市场流传的估值、募资额与上市日期均不等于确定发行条件。

### G7. NVIDIA 开放长录音转写模型

主题类别：开源生态、应用落地｜10 月 28 日

发生了什么：NVIDIA 发布 Nemotron 3.5 Transcribe 权重与工具，支持 40 种语言及最长一小时录音，以文本指令控制转写和部分音频理解任务。
为什么重要：判断：会议、媒体和企业录音可评估自托管处理；这是离线处理模型，不能据此推断具有实时对话体验，效果仍需按语言和噪声场景测试。

### G8. GPT-6 Rosalind 向获批研究机构开放

主题类别：模型与研究、应用落地｜10 月 30 日

发生了什么：OpenAI 更新日志确认 GPT-6 Rosalind 发布，面向已获 Rosalind Research 批准的机构及授权用户，提供生命科学推理与科学工具使用能力。
为什么重要：判断：专业科研工作流继续走专用能力与访问审批相结合的路径；本周事实是受控研究入口开放，不代表科研结论或临床效果已经获验证。

## 国内动态

### C1. 腾讯混元开放实时同传模型

主题类别：模型与研究、开源生态｜10 月 26 日

发生了什么：混元发布 Hy-SimulMT，支持中英双向流式同传，开放模型资源、推理服务与训练工具；语音输出和音色克隆需要配置文本转语音服务。
为什么重要：判断：开发者可自建字幕和翻译链路，但应分别评估翻译质量、等待时间与语音合成，不能把配套语音能力全归于模型本身。

### C2. 千问新增实时双向语音模型

主题类别：模型与研究、应用落地｜10 月 27 日

发生了什么：QwenCloud 上线 qwen-audio-3.1-realtime-flash，支持实时双向语音、工具调用、搜索与音色克隆；同日为 Qwen3.8-Flash 增加法兰克福和香港部署范围。
为什么重要：判断：语音智能体的交互与工具链进一步合并，区域选择也增加；新增地区属于供给扩展，不是另一次基础模型发布。

### C3. Qwen Code 增加自动跟进代码审查

主题类别：Agent 与开发工具、开源生态｜10 月 29 日

发生了什么：官方周更列出 v0.26.1 至 v0.26.3，新增自动跟进代码变更请求、定时任务运行前检查，以及终端重新接入后台会话等能力。
为什么重要：判断：工具开始覆盖提交后的持续维护；运行前先检查是否有新变化，有助于减少空跑，自动修复仍受用户批准设置和仓库检查约束。

### C4. 风云卫星发布极端天气 AI 模型

主题类别：应用落地、模型与研究｜10 月 29 日

发生了什么：风云卫星用户大会发布台风智能云图解译与强对流短临预警模型；政务发布稿介绍了台风辅助分析和未来四小时云图预测用途。
为什么重要：判断：卫星观测开始与可解释的预报辅助流程结合；公开稿的时效指标尚缺跨天气事件独立评估，不宜等同于普遍预警准确率。

## 趋势与影响

- 事实：Terra、Fusion 和 Qwen Code 分别改进模型效率、编排和持续执行。判断：企业选型应比较完成一个真实任务的成本、耗时和返工量，而不只比较词元单价。
- 事实：Carbon、Rosalind 采用受限准入，Mistral 则附带模型服务商业许可条件。判断：模型能力、访问资格和商业使用权正在成为三项需要分别核对的条件。
- 事实：离线转写、流式同传、双向语音对话本周各有新增供给。判断：语音产品应先确定是否要求实时交互，再选择模型与部署组合，避免用单项榜单代替端到端验收。

## 下周观察

- 跟踪 Carbon 是否实际扩展到更多 Fairwind 合作方；当前公告未给普通用户全面开放日期。
- 跟踪 Helios 从首批测试到更大规模部署的明确证据，以及 AMD 对 Meta 投资的后续披露。
- 跟踪 Mistral 承诺补充的完整技术报告，核对公开权重在用户环境中的效果与许可适用范围。

## 来源索引

全球：

- G1｜OpenAI，2026-10-26：[API 发布日志](https://developers.openai.com/api/docs/changelog)；[Terra 模型与价格](https://developers.openai.com/api/docs/models/gpt-6.1-terra)；Artificial Analysis 独立评测，2026-10 发布、11-02 回读：[Terra 评测](https://artificialanalysis.ai/models/releases/gpt-6-1-terra)。
- G2｜Google，2026-10-28：[Carbon 发布与准入说明](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)；Vals 独立评测，标注发布于 2026-10-28：[Carbon 评测](https://www.vals.ai/models/google_gemini-4-carbon)。
- G3｜Mistral，2026-10-29（日期由 Vals 发布记录交叉核对）：[权重发布](https://mistral.ai/news/mistral-large-4-oss/)；[官方权重仓库与许可](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B)；Vals 独立评测：[Large 4 OSS 记录](https://www.vals.ai/models/mistralai_mistral-large-4-oss)。
- G4｜GitHub，2026-10-28：[Fusion 正式可用](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/)。
- G5｜AMD，2026-10-27：[Meta 合作、测试与投资公告](https://ir.amd.com/news-events/press-releases/detail/1302/amd-and-meta-advance-strategic-partnership-to-power-metas-superintelligence-infrastructure)。
- G6｜Anthropic，2026-10-26：[公开申报公告](https://www.anthropic.com/news/s1-sec)；SEC，同日申报：[S-1 监管登记](https://www.sec.gov/Archives/edgar/data/2130357/000162828026067168/0001628280-26-067168-index.htm)。
- G7｜NVIDIA，2026-10-28：[技术发布](https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Transcribe/)；[官方模型卡](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)。
- G8｜OpenAI，2026-10-30：[Rosalind 发布与受控访问](https://developers.openai.com/api/docs/changelog)。

国内：

- C1｜腾讯混元，2026-10-26：[Hy-SimulMT 官方代码与发布记录](https://github.com/Tencent-Hunyuan/Hy-SimulMT)。
- C2｜QwenCloud，2026-10-27：[模型更新与部署范围](https://docs.qwencloud.com/changelog/models)。
- C3｜Qwen 团队，2026-10-29：[代码工具周更](https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-10-29/)。
- C4｜澎湃号·政务，2026-10-29（机构供稿转引，二手载体）：[风云卫星模型发布全文](https://www.thepaper.cn/newsDetail_forward_34358174)；新华社，2026-10-30：[发布消息](https://www3.xinhuanet.com/tech/20261030/8805d900190741bdba1c089c176c7d34/c.html)（仅检索索引可读）。

## 采集说明

- 本期登记网页事件候选 24 个，另获 X 窗口内帖子 33 条，共 57 份候选材料；网页和 X 存在交叉，57 不是独立事件数。按事件合并、核验和筛选，最终保留全球 8 条、国内 4 条，共 12 个事件。
- 官方 GET /2/lists/2068180761916977611/tweets 单页上限 20，实际 2 页、扫描 40 条帖子；窗口内新增 33 条，到达上期已见帖子后停止，增量游标推进至 2116977363728867664。
- 七类主题均作定向检索。未选入例行备案、低信号套餐调整或无新增事实的转发；就业政策转载与 GLM Flash 旧发布不作为本周新增，Kimi 10-23 发布在窗口外，Qwen4 预告及 DeepSeek Cyber 测试线索不计正式发布。
- 风云模型微信原文读取失败，改用可读的政务发布全文；新华社视频页直读失败，只核对官方域名索引中的标题和日期。Qwen 博客首页无可读正文，改用官方产品日志与代码文档。国内重大资本事件及新增全国性正式治理规则，本次未取得足够的窗口内证据。
- Terra、Carbon 和 Mistral 已查独立评测页面，但本文未复现任何基准；各家实用收益、语音效果与天气预报指标缺少同条件独立验证。SEC 登记证实申报发生，未把拟上市写成已完成融资；硬件测试与后续部署同样分开报告。
