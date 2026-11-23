# 全球与国内 AI 情报周报（2026-11-23）

## 统计窗口

2026-11-16 10:57:33 至 2026-11-23 10:57:33（Asia/Shanghai，左闭右开）。按本次启动时取得的时间向前回溯 7 天；与上期窗口重叠约 8 分 28 秒，交界内容按事件去重。

## 30 秒总览

- OpenAI 发布 GPT-6.2 Astra/Sol，Google 发布 Gemini 4 Neon，竞争重点转向专业任务的完成质量、速度与成本。
- 微软在 Ignite 推出 Agent 使用分析等能力，企业开始把 AI 支出与业务结果放到同一管理体系。
- NVIDIA 季度营收同比增长 103%，Anthropic 完成上市交割，算力需求与融资规模继续扩大。
- Qwen4-Max 正式上线，腾讯扩大 Hy4 系列权重开放，国内部署选择继续增加。
- 视频鉴伪 Agent 和多方言语音接口落地，应用侧更值得关注可复核的效果及具体计费条件。

## 全球动态

### 1. GPT-6.2 Astra 与 Sol 发布，专业工作强调任务效率
主题类别：模型与研究、Agent 与开发工具｜11 月 17 日
发生了什么：OpenAI 开放两款模型；Astra 标准 API 每百万 token（模型处理的文本单位）输入 8 美元、缓存输入 0.40 美元、输出 40 美元，输入与输出单价较上一代各降 20%，Sol 延续 2/0.10/10 美元价格。
为什么重要：开发者可重新评估长程工作流的质量与成本；官方宣称的单任务大幅降本含 token 效率收益，不能直接当作所有业务的费用降幅。[G1]

### 2. Gemini 4 Neon 上线，增加前沿能力与速度之间的选项
主题类别：模型与研究｜11 月 18 日
发生了什么：Google 推出面向软件工程、知识工作和科学任务的 Neon，支持 100 万 token 上下文，API 每百万输入/缓存输入/输出分别为 3/0.15/15 美元，并向指定产品和订阅档位开放。
为什么重要：企业有了新的质量、延迟和价格组合；厂商引用的榜单成绩及客户早期评价仍需用自身任务验证。[G2]

### 3. 微软 Ignite 将 Agent 治理与使用价值分析整合
主题类别：Agent 与开发工具、应用落地｜11 月 17 日
发生了什么：微软宣布 Agent 365 Business Analytics，用于关联 AI 支出与结果；同时宣布 Code 2/Flash 在 GitHub Copilot 和 Foundry 正式可用，Perception 智能体安全系统正式可用。
为什么重要：企业采购与部署开始同时考虑身份权限、行为可见性和投入产出；使用分析功能为本周宣布事项，不能据此推断所有租户已经开通。[G3]

### 4. NVIDIA 财报显示算力需求仍在扩张
主题类别：芯片与算力｜11 月 17 日
发生了什么：NVIDIA 披露截至 10 月 25 日的 2027 财年第三季度营收 1,158 亿美元，环比增长 20%、同比增长 103%；下一季度营收指引为 1,300 亿美元、上下浮动 3%。
为什么重要：已实现收入支持算力需求增长的判断，但指引属于公司预测，不能视为已交付订单或未来收入。[G4]

### 5. Anthropic 完成 IPO 交割及同步私募
主题类别：资本与组织变动｜11 月 19—20 日
发生了什么：Anthropic 以每股 83 美元完成首次公开发行（IPO），含超额配售合计 11.27 亿股，发行毛募资约 935 亿美元，其中约 916 亿美元归公司；另完成约 260 亿美元伙伴私募。
为什么重要：融资为模型研发和算力投入提供资金，也使产业伙伴联系更紧密；合计约 1,195 亿美元含老股出售且未扣费用，不能全算作公司的净到账资金。[G5]

### 6. Inkling 2 Mini 开放权重，循环计算进入本地推理
主题类别：开源生态、模型与研究｜11 月 20 日
发生了什么：Thinking Machines 发布总参数 264 亿、每 token 激活参数 34 亿的 Inkling 2 Mini，中间层循环三次，官方给出的低精度内存占用约 20GB，支持至少 32GB 内存的 Mac 本地运行。
为什么重要：这是研究“在模型内部增加计算、减少外显推理文字”的可用样本；本地速度、任务表现和推理可监测性仍受设备与任务影响。[G6]

### 7. Gemini API 预览工具按需加载
主题类别：Agent 与开发工具｜11 月 19 日
发生了什么：Google 在 Interactions API 预览 Tool Retrieval：添加 tool_search，并为工具设置 defer_loading，可让模型按需获取完整参数定义，远程 MCP 工具服务器也支持该方式。
为什么重要：工具多的 Agent 可减少每次请求携带的参数说明；该功能无单独收费，但检索提示与已加载定义仍按 token 计费，节省幅度取决于真实调用分布。[G7]

## 国内动态

### 1. Qwen4-Max 从限时预览走向正式型号
主题类别：模型与研究、Agent 与开发工具｜11 月 16 日
发生了什么：阿里云百炼更新记录上架正式型号 qwen4-max，支持文本、图片和视频理解、百万上下文、工具调用及结构化输出；北京区域文档列示每百万输入/输出 10/30 元。
为什么重要：可按正式型号接入和评估生产任务；上周 Token Plan 专用预览与本周正式服务是不同开放阶段，迁移需核对区域、限流和计费。[C1]

### 2. 腾讯发布 Hy4 flash，并扩大 Hy4 系列权重开放
主题类别：模型与研究、开源生态｜11 月 16—20 日
发生了什么：腾讯推出面向日常任务的 Hy4 flash，本周官方仓库已提供该分支及 Hy4、FP8 量化版、预训练基座等权重，当前模型卡列示 Tencent Hy License。
为什么重要：API 与自行部署都有更多选择；开放权重不等于采用 Apache/MIT 等宽松许可，部署前应核对腾讯许可证及各型号资源需求。[C2]

### 3. GLM-5.3-Flash 披露新基座与国产芯片服务优化
主题类别：模型与研究、芯片与算力｜11 月 19 日
发生了什么：智谱 AutoClaw 官方说明称，既有 GLM-5.3-Flash 改用新基座，采用稀疏与线性混合注意力，总参数 3,200 亿、激活 180 亿，并报告在同硬件上较初始服务基线实现三倍端到端性能。
为什么重要：模型结构与推理引擎协同可能改善国产算力利用；三倍为厂商自身基线比较，不能用于推算对其他模型或芯片的优势，本期也不将它写成首次发布新型号。[C3]

### 4. 百度升级语音识别，覆盖方言与多语种接口
主题类别：应用落地｜11 月 20 日
发生了什么：百度智能云上线语音识别升级版，公布国内方言及 22 种外语支持，提供实时流、短语音和文件转写等接口；文件转写后付费 0.70 元/小时，最低 0.56 元/小时对应 50 万小时预付包。
为什么重要：客服、字幕与出海业务可复用明确接口；选型应比较自身口音、噪声与时间戳效果，大包折合价不能当作日常按量价格。[C4]

### 5. 腾讯开放 WeVisForensics 视频鉴伪 Agent
主题类别：开源生态、应用落地｜11 月 19 日
发生了什么：腾讯公开视频鉴伪推理代码、演示及基于 Qwen3.5-4B 的 LoRA 适配器；系统按片段调用外观、物理、文字和音频等检查工具，输出调查过程。
为什么重要：内容平台可尝试带检查依据的鉴伪流程；适配器仍依赖基座模型，厂商自报准确率不能代表真实内容分布下的误报与漏报。[C5]

### 6. 网信办公布新一批生成式 AI 备案与登记结果
主题类别：政策治理｜11 月 20 日
发生了什么：国家网信办公告，9—10 月新增 133 款服务备案、224 款应用或功能登记；截至 10 月 31 日累计分别为 1,245 款和 955 款，并重申上线产品应公示所用服务的备案或登记信息。
为什么重要：公告更新了服务与应用两类清单，可用于核对供应商和产品公示；这些是前两个月的新增数量，本期事件是公告发布，不能解释为本周新增。[C6]

## 趋势与影响

- 判断：模型竞争正在从单项分数延伸至完整任务的质量、速度与成本。GPT-6.2、Neon 和国内 Flash 路线都支持这一观察，但厂商基准、API 单价与业务总成本应分别计算。
- 判断：企业 Agent 需要同时回答“做了什么、花了多少、结果如何”。微软的管理分析与 Google 的工具按需加载，分别针对治理和上下文开销；接入不自动等于业务收益。
- 判断：开放权重和垂直工具继续扩展可部署范围。腾讯权重、Inkling 本地模型与鉴伪系统提供了入口，许可条件、设备容量和真实误差仍决定实际可用性。

## 下周观察

- Qwen4-Max-Preview 文档列示 11 月 25 日结束预览：观察向正式型号迁移时的价格、区域与配额变化。[C1]
- 腾讯 Hy4/flash 已提供权重：观察推理框架适配和独立实测，重点核对真实长任务效果与硬件成本。[C2]
- Google Tool Retrieval 尚处预览：观察大工具库的真实 token 节省及选错工具的比例，不预设统一收益。[G7]

## 来源索引

### 全球

- [G1] [GPT-6.2 Astra 与 Sol 发布](https://openai.com/index/introducing-gpt-6-2-astra-sol/)｜OpenAI｜2026-11-17；[API 更新记录](https://developers.openai.com/api/docs/changelog)｜OpenAI｜2026-11-17。价格与效率描述为厂商披露。
- [G2] [Gemini 4 Neon 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)｜Google｜2026-11-18。
- [G3] [Ignite：构建前沿生态](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)｜Microsoft｜2026-11-17。
- [G4] [2027 财年第三季度业绩](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/default.aspx)｜NVIDIA｜2026-11-17；[收入指引报道](https://www.investing.com/news/stock-market-news/nvidia-forecasts-quarterly-revenue-above-estimates-in-first-report-since-huangs-exit-as-ceo-5034097)｜Reuters，经 Investing.com 转载，二手｜2026-11-17。
- [G5] [IPO 及同步私募交割公告](https://www.anthropic.com/news/ipo-close)｜Anthropic｜2026-11-20；[每股 83 美元定价报道](https://apnews.com/article/70b660ddf900d90bbf484ecdf1fb441c)｜AP，二手｜2026-11-18。
- [G6] [Inkling 2 Mini 发布](https://thinkingmachines.ai/news/inkling-2-mini/)｜Thinking Machines Lab｜2026-11-20。
- [G7] [工具按需加载预览](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)｜Google｜2026-11-19。

### 国内

- [C1] [模型发布记录](https://docs.bailian.console.aliyun.com/en/model-studio/newly-released-models)｜阿里云百炼｜2026-11-16；[Qwen4-Max 型号与价格](https://docs.bailian.console.aliyun.com/en/model-studio/qwen4-max)｜阿里云百炼，动态文档，本次核验 2026-11-23；[预览下线说明](https://docs.bailian.console.aliyun.com/en/model-studio/qwen4-max-preview)｜阿里云百炼，本次核验 2026-11-23。
- [C2] [Hy4 flash 发布公告](https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/)｜腾讯｜2026-11-16；[Hy4 flash 模型卡](https://huggingface.co/tencent/Hy4-flash)、[Hy4 模型卡](https://huggingface.co/tencent/Hy4)｜腾讯，权重本周开放，当前模型卡核验 2026-11-23。
- [C3] [GLM-5.3-Flash 架构与服务更新](https://autoclaw.z.ai/en/blog/model/glm-5.3-flash/)｜智谱 AutoClaw｜2026-11-19。性能为厂商自报。
- [C4] [语音识别多方言与多语种升级](https://cloud.baidu.com/support/news?action=detail&id=3292)｜百度智能云｜2026-11-20。
- [C5] [WeVisForensics 代码与部署说明](https://github.com/Tencent/WeVisForensics)｜腾讯｜2026-11；[适配器发布提交](https://huggingface.co/tencent/WeVisForensics/commit/9fa025a02dde4f7f7de8883fe17b6f251f39098e)｜腾讯｜2026-11-19。
- [C6] [9—10 月生成式 AI 备案公告](https://www.cac.gov.cn/2026-11/20/c_1796918603542950.htm)｜国家网信办｜2026-11-20。

## 采集说明

- 官方博客、型号文档、模型仓库、财报和政府公告为事实依据；聚合时间线仅发现线索，媒体交叉验证已在索引标明。按事件合并重复发布与渠道报道。
- 本期登记网页候选材料 30 份，加上窗口内 X 新增 46 条，共 76 份去重前候选材料；该数是登记并进入筛选的材料数，不是搜索命中总数。最终全球 7 条、国内 6 条，共 13 个事件。
- 官方 X List API：3 页，单页上限 20 条，扫描 59 条，窗口内新增 46 条，停止于上期已见帖子；游标推进至 2124592748099665943。转发、观点与缺原始验证的线索未直接入选。
- 缺口：腾讯英文发布页及 Qwen 博客未返回可提取正文，分别用官方模型卡、权重记录和百炼发布记录核对；未独立复测模型榜单、芯片服务性能或真实业务成本。黎曼猜想相关社交线索未取得足够独立验证，本期不作成果结论。
- 已检索七类主题；未为各主题强行凑数。历史模型权重的回顾、尚无实质发布的产品预告，以及本窗口外事件均未作为新增事件纳入。
