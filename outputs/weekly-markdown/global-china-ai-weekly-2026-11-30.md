# 全球与国内 AI 情报周报（2026-11-30）

## 统计窗口

北京时间（Asia/Shanghai）2026-11-23 11:08:52.763 至 2026-11-30 11:08:52.763，含起点、不含终点。按调度器登记的实际触发时间回溯七天；与上期末尾相隔约 11 分 20 秒。

## 30 秒总览

- Claude Ship 开放代码修复和审批测试，团队可先观察哪些变更会获批。
- 智谱向订阅用户开放 GLM-5.4，中国电信与百度开放权重，阿里云结束 Qwen4-Max 预览价。
- Sand.ai 的 MAGI-2 可用图片、视频和音频共同指定素材，一次生成最长 30 秒的有声视频。

## 全球动态

### Claude Ship 可按团队规则批准代码变更
主题类别：Agent 与开发工具｜11 月 23 日
发生了什么：Anthropic 向 Team 和 Enterprise 客户的 GitHub 仓库开放 Claude Ship 测试。已有的代码审查工具之外，新增一个处理反馈和修复的助手，以及按团队规则决定是否批准合并请求的助手。
为什么重要：团队可以先在观察模式查看哪些变更会获批，再决定哪些交给自动审批、哪些保留人工审查。

### Google 用日常问题测模型能否反复答对
主题类别：模型与研究｜11 月 24 日
发生了什么：Google DeepMind 发布 Humanity’s First Exam，用 544 道文字和图文题测试 18 款模型，任务包括识别招牌中特定字母的颜色。论文报告，前五款模型单次作答正确率为 96% 至 98%。
为什么重要：将相近问题编成四题一组，每题抽取四次回答，前五款模型整组 16 次全对的平均估计概率为 85.8%。对需要反复运行的流程，单次答对率会高估稳定性。

### OpenAI 开始小范围测试推理期间的数据保护
主题类别：应用落地｜11 月 25 日（美国）
发生了什么：OpenAI 开始与少量客户测试 Private Inference，以机密计算保护模型正在处理的提示和回答，产品页将其列为 Alpha。
为什么重要：企业可在约定数据保留期限之外，核验敏感内容在计算期间受何种保护。

### Claude 的外部工具可随附用法，并接手长任务
主题类别：Agent 与开发工具｜11 月 24 日
发生了什么：Anthropic 将通过模型上下文协议（MCP）分发技能说明的功能开放公测，并正式支持后台任务及执行中向用户补问信息。
为什么重要：数据服务可随工具提供指标定义，并在耗时查询完成后返回结果。

### OpenAI 公布矩阵乘法运算次数下界的证明稿
主题类别：模型与研究｜11 月 24 日
发生了什么：OpenAI 发布预印本，主张在论文规定的算术计算模型中，方阵乘法的复杂度指数恰为 9/4，并公开了可由 Lean 证明助手检查的部分及其适用范围。
为什么重要：指数描述矩阵变大时所需运算次数如何增长。若新下界成立，它将与已有上界吻合；本期核实到论文公开，完整结论仍待独立审查。

### 欧委会提议以股权资金支持 AI 和芯片企业
主题类别：资本与组织、政策治理｜11 月 25 日
发生了什么：欧委会提交《量子法案》提案，拟设主权科技股权基金，由欧盟、成员国及其他投资者参与，投资范围包括人工智能和芯片。
为什么重要：基金若获设立，可为扩产和研发提供股权融资；提案尚未划定固定预算。

## 国内动态

### 星辰 4.1 公开国产算力训练得到的模型权重
主题类别：芯片与算力、开源生态｜11 月 23 日至 25 日
发生了什么：中国电信星辰团队开放 Xing4.1-Preview 权重，提供昇思和 PyTorch 格式。团队披露使用 8,192 颗昇腾 910C 和昇思框架训练，模型总参数为 2,850 亿，每生成一个词元（模型处理文本的单位）激活约 170 亿。
为什么重要：外部团队可以用同一组权重，在不同推理框架上实测延迟和成本。

### 智谱 GLM-5.4 进入编程订阅和 ZCode
主题类别：模型与研究、开发工具｜11 月 23 日
发生了什么：智谱向 Coding Plan 用户开放 GLM-5.4，并在 ZCode 4.0 中预置。新型号支持视觉输入，采用重复运行部分网络层的架构来增加计算深度。
为什么重要：开发者已可在编程工具里把界面图和代码交给同一模型。发布时明确开放的是订阅入口，通用 API 和模型权重另行发布。

### Sand.ai 的 MAGI-2 支持最长 30 秒同步声画
主题类别：模型与研究、应用落地｜11 月 24 日
发生了什么：Sand.ai 发布完整版 MAGI-2，可生成最长 30 秒、1080p、每秒 25 帧的有声视频，单次原生请求最多可引用 20 项图片、视频或音频素材。
为什么重要：创作者能在一次生成中指定角色参考、镜头节奏和音轨，跨镜头一致性仍需实测。

### 阿里云 Qwen4-Max 预览入口切到正式版计费
主题类别：开发者平台｜11 月 25 日
发生了什么：阿里云百炼的北京地域更新记录确认，qwen4-max-preview 下线，发往旧标识的请求自动转到 qwen4-max，预览期折扣结束。
为什么重要：沿用旧标识的业务即使请求成功，账单也会按正式价计算。

### 百度开放文心 5.5 Flash Preview 权重
主题类别：开源生态｜11 月 24 日
发生了什么：百度按 Apache 2.0 许可发布 ERNIE 5.5 Flash Preview 权重，提供不同精度版本。该许可覆盖这次的预览权重，基础模型 Base 另用自己的许可。
为什么重要：有自建算力的团队可以在本地微调并评测这个训练快照；复用基础模型时，仍需单独核对许可条件。

### 腾讯开源三个尺寸的 Hy-MT3 翻译模型
主题类别：开源生态、应用落地｜11 月 24 日
发生了什么：腾讯将混元翻译支持范围从 38 种语言扩至 102 种，开放 18 亿、70 亿和 300 亿参数三个版本，同时发布翻译评估工具 TransRubric。
为什么重要：部署方可用同一批原文比较三个尺寸的漏译和错译，再按语种权衡质量与成本。

### 市场监管总局披露 78 项 AI 国际标准研制进展
主题类别：政策治理｜11 月 24 日
发生了什么：市场监管总局披露，中国在国际标准化组织和国际电工委员会牵头研制 29 项基础共性标准、49 项行业应用标准。预测性维护系列第 1 部分已发布，智慧仓储指南已立项。
为什么重要：工业运维已有正式文本可供对照，仓储项目仍处于制定阶段。

## 趋势与影响

- Claude Ship 可以先模拟审批，Google 的评测则揭示了重复执行中的失误。两者提示，决定哪些任务可自动放行时，值得看同类案例多次运行的表现。
- 国内模型的可用性开始具体影响部署和预算。本周能下载的权重、仅向订阅用户开放的型号，以及沿用旧调用标识却改变的价格，分别改变了本地部署、接入和计费条件。

## 下周观察

- 智谱是否发布 GLM-5.4 通用 API 文档或可下载权重，以确认编程订阅以外的接入条件。
- Google 的日常问题征集开放至 12 月 15 日，关注新增案例是否补充了读图、定位和计数等失败场景。

## 来源索引

### 全球

- [Claude Ship 发布说明](https://claude.com/resources/articles/introducing-claude-ship) · Anthropic，11-23。交叉核对：[上线报道](https://www.techradar.com/pro/good-news-for-ai-coders-anthropics-claude-ship-is-now-able-to-review-pull-requests-and-even-ship-code-fixes-all-on-its-own) · TechRadar，11-24，二手。
- [日常任务可靠性评测](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)及[方法与结果](https://storage.googleapis.com/deepmind-media/papers/hfe_tech_paper.pdf) · Google、Google DeepMind，11-24。
- [Private Inference 产品说明](https://openai.com/business/private-intelligence/)及[开始测试的说明](https://x.com/gdb/status/2125824585027272727) · OpenAI、Greg Brockman，测试于美国时间 11-25 披露。
- [MCP 技能分发与任务支持](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · Anthropic，11-24。
- [矩阵乘法预印本及形式化范围](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md) · OpenAI，11-24。
- [主权科技股权基金提案](https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_2567/IP_26_2567_EN.pdf)及[预算与投资范围问答](https://digital-strategy.ec.europa.eu/en/faqs/quantum-act-explained) · 欧委会，提案发布于 11-25。

### 国内

- [星辰 4.1 发布记录](https://github.com/XingChen-AGI/Xing4.1-Preview)及[权重与部署条件](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) · 中国电信星辰团队，发布记录 11-23。
- [GLM-5.4 技术公告](https://z.ai/blog/glm-5.4?lang=en)及[ZCode 更新记录](https://zcode.z.ai/en/changelog) · 智谱，11-23。交叉核对：[订阅开放时间](https://m.thepaper.cn/newsDetail_forward_34539134) · 澎湃新闻，11-23，二手。
- [MAGI-2 规格与技术报告](https://sand.ai/blog/magi-2/) · Sand.ai，11-24。
- [Qwen4-Max 预览模型下线记录](https://help.aliyun.com/zh/model-studio/newly-released-models) · 阿里云百炼，事件日期 11-25，见北京地域预览型号条目。
- [文心预览版权重与许可](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) · 百度，权重于 11-24 公开。[发布时间核对](https://neuralbrew.ai/en/articles/2026/11/baidu-ernie-5-5-flash-preview-weights-apache-2-0/) · Neural Brew，11-24，二手。
- [Hy-MT3 权重与评估工具](https://github.com/Tencent-Hunyuan/Hy-MT3) · 腾讯混元，11-24。
- [国际标准化发布会实录](https://www.samr.gov.cn/xw/xwfbt/art/2026/art_7aa3b165c4114ac1ac910a34f8fca79e.html) · 市场监管总局，11-24。[标准数量与分类](https://www.samr.gov.cn/xw/mtjj/art/2026/art_9aa9d1e23509420b9ac5328ac30aa6b4.html) · 新华社，11-25，二手。

## 采集说明

- 纳入筛选的网页候选材料 27 份，官方 X List 窗口内新增 54 条，合计 81 份去重前材料。同一事件的公告、论文、模型卡和帖子合并后，选入全球 6 条、国内 7 条。
- X 接口每页最多 20 条，成功抓取 3 页、扫描 58 条，至上期游标停止。已采集帖子按实际窗口起点复筛；11 月 30 日 11:00 至 11:08:52.763 的增量复抓未获响应，该段 X 信号缺失。
- 厂商公开规格与授权条件可查，未独立复测视频生成质量、模型部署成本或评测分数。星辰权重以发布仓库和模型卡核对，未取得逐个分片的上传时间；欧盟基金预算和未发布模型传闻未作已落实事项计入。
