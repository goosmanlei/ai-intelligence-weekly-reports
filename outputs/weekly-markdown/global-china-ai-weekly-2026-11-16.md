# 全球与国内 AI 情报周报（2026-11-16）

## 统计窗口

2026-11-09 11:06:00.683 至 2026-11-16 11:06:00.683（北京时间，Asia/Shanghai）。

按本期实际触发时刻回溯七天，包含起点，截止时刻不计入。

## 30 秒总览

- 英伟达董事会接受黄仁勋辞任，由财务负责人 Colette Kress 兼任临时首席执行官。
- 谷歌扩大 Gemini 4 Carbon 的开放范围，Anthropic 发布 Claude Fable 5.2 和受限开放的 Mythos 5.2。
- ChatGPT Wallet 开始向符合条件的美国 Pro 用户开放，代理代购前须由用户逐笔确认。
- 阿里云限时开放 Qwen4-Max-Preview，百度千帆上线文心 5.5 Flash 的后训练预览版。
- MiniMax 公开 H3-Image 权重，图像团队可以自行测试原生 4K 生成与编辑。

## 全球动态

### 英伟达更换首席执行官

主题类别：芯片与算力、资本与组织变动

英伟达董事会 11 月 11 日接受黄仁勋辞去总裁、首席执行官及董事职务，12 日对外披露由财务负责人 Colette Kress 兼任临时首席执行官，并任命 Harvey C. Jones 为董事长。

数据中心客户可通过即将举行的财报会观察临时管理层是否调整产品路线或交付指引。

### Gemini 4 Carbon 扩大开放范围

主题类别：模型与研究

11 月 10 日，谷歌在 Gemini API 付费层和企业产品 Gemini for Business 中开放 Carbon，并面向 Google AI Ultra 订户在 Gemini 应用中逐步推出。

开发团队可以在自己的复杂任务上测试 Carbon，再比较它与现有模型的任务成功率、耗时和每次成功交付的成本。

### Anthropic 发布 Claude Fable 5.2 与 Mythos 5.2

主题类别：模型与研究

11 月 9 日，Anthropic 发布同一底座的两种版本，Fable 面向一般用户，Mythos 限于获批机构，标准接口按每百万输入和输出词元分别定价 8 美元和 40 美元。

高难度开发任务有了更低的单位输入和输出价格，长任务的实际成本还取决于推理用量与重试次数。

### ChatGPT Wallet 开始支持代理代购

主题类别：应用落地

11 月 13 日，OpenAI 开始向符合条件的美国成年 Pro 用户分批开放 Wallet，代理可代为完成付款，每笔须由用户检查商品、金额和卡片并进行身份确认。

这种做法把人工授权放在扣款前，初期覆盖取决于用户地区、套餐与银行卡资格。

### Anthropic 更新上市申报文件

主题类别：资本与组织变动

11 月 10 日，Anthropic 提交修订版美国上市注册文件，披露拟发行及出售合计 8.25 亿股 A 类普通股，初步估计发行价为每股 70 至 78 美元。

拟售股份中约 8.01 亿股为公司新股，实际融资额取决于最终定价与发行结果。

### 纽约州启动前沿 AI 独立评估中心

主题类别：政策治理、模型与研究

11 月 10 日，纽约州宣布在纽约州立大学宾汉姆顿分校设立评估中心，计划集合 80 多位研究人员使用 Empire AI 算力，同时开放大型前沿 AI 企业合规登记门户。

独立评估有望补充开发商的自评，实际影响取决于能取得的模型访问权限和公开发布的测试结果。

### IFM 开放世界模型 PAN 2

主题类别：模型与研究、开源生态

11 月 10 日，阿联酋穆罕默德·本·扎耶德人工智能大学旗下基础模型研究所 IFM 发布 PAN 2，将起始场景与文字动作转成后续视频，并以 Apache 2.0 许可发布视频模型权重及训练、推理代码。

研究者可以复现并调整模拟过程，长时序一致性和现实环境中的有效性仍需检验。

### Claude 将白板、表格和会议纳入协作流程

主题类别：Agent 与开发工具、应用落地

11 月 10 日，Claude 白板与表格进入测试，Claude Data 正式开放。11 月 12 日，Claude Meetings 开始向 Team 与 Enterprise 用户分批测试，首批支持 Google Meet。

团队可以在开会时共同编辑 Claude 生成的产物，接入范围由套餐、管理员配置和会议平台决定。

## 国内动态

### 阿里云限时开放 Qwen4-Max-Preview

主题类别：模型与研究

11 月 11 日 10:00，阿里云百炼开放可理解图片和视频的 Qwen4-Max-Preview，仅限 Token Plan 套餐，按北京时间 11 月 25 日 24:00 结束预览并下线。

团队可以用真实任务测试新一代千问的多模态和工具调用能力，持续服务需要为预览结束预留模型切换空间。

### MiniMax 公开 H3-Image 图像模型权重

主题类别：模型与研究、开源生态

11 月 11 日，MiniMax 官宣开放 H3-Image 权重，并在自有平台提供调用，支持文生图、参考图生成和编辑。厂商称原生 4K 图像可在 10 秒内生成。

图像团队能用自有素材复测速度和质量，商业部署前应核对公开权重的许可条件。

### 文心 5.5 Flash 后训练预览版上线千帆

主题类别：模型与研究

11 月 11 日，百度发布文心 5.5 Flash Preview 并上线千帆接口。它基于此前公开的 Flash Base 做后训练，支持百万词元上下文，预览版权重将在后续公开。

团队可以通过接口验证代码、文档与三维工作流，私有部署仍须等对应权重交付。

### 百度智能云发布天池 1024 卡超节点

主题类别：芯片与算力

11 月 12 日，百度智能云在百度世界大会发布天池 1024 卡超节点，现场报道给出的上市计划为 2027 年。

千卡高速互联系统为大模型训练提供了新的国产系统选项，真实供给仍取决于上市后的交付和部署。

### 自然资源部与国家发展改革委明确行业 AI 示范方向

主题类别：政策治理、应用落地

11 月 10 日，两部门发布实施意见，提出到 2028 年在地理信息、国土空间治理、海洋、地质矿产和林草等方向建设行业数据集、模型与智能体并开展示范应用。

具体场景和中试方向有助于地方单位及供应商把项目落到数据治理、模型验证和应用标准上。

### 千问办公 2.0 引入多人协作与自动任务

主题类别：Agent 与开发工具、应用落地

11 月 9 日，千问办公发布 2.0，推出共享协作空间、可利用授权上下文的数字员工小Q，以及由业务变化触发的自动任务。

团队可以围绕同一份材料交接和推进工作，跨群使用需要明确资料访问和任务执行权限。

### Qwen Code 1.0 预览合并两套编码代理能力

主题类别：Agent 与开发工具、开源生态

11 月 11 日，Qwen Code 1.0 预览版整合 Qoder 和 Qwen Code 的编码代理执行能力，提供原生安装包、会话恢复和非交互执行。

开发团队可以用同一工具接入不同模型和自定义端点，预览期间应评估配置与接口变动对脚本的影响。

## 趋势与影响

- 高端模型的开放条件开始分化。Carbon 进入付费接口，Qwen4-Max-Preview 限时限套餐，Fable 与 Mythos 按风险分层开放。选型时可把可用地区、套餐和退场日期与任务评测放在同一张表里。
- 代理正在进入共享产物和真实交易。Claude 与千问办公承接多人任务，ChatGPT Wallet 允许代理经逐笔确认后付款。试点可先验证授权、执行记录和人工接管是否覆盖实际流程。
- 模型资料的可复现性取决于开放范围。PAN 2 同时提供训练与推理代码，H3-Image 已放出权重，文心 Flash Preview 先提供托管接口。这三种路径支持的独立核验和部署工作不同。

## 下周观察

- 11 月 17 日太平洋时间，英伟达将公布财报并召开电话会，关注管理层对供应和产品路线的更新。
- 依 Anthropic 欧洲招股文件预计日程，11 月 18 日美东时间拟定价，关注最终发行规模及实际定价。

## 来源索引

### 全球

- 英伟达换帅 · NVIDIA 2026-11-12 [首席执行官交接公告](https://nvidianews.nvidia.com/news/nvidia-announces-ceo-transition) · SEC 2026-11-12 [8-K 公司披露](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000082/nvda-20261111.htm) · 美联社 2026-11-12（二手）[临时首席执行官报道](https://apnews.com/article/39ea208c040539166e10d8c6f473bc57)
- Gemini 4 Carbon 扩大开放 · Google 2026-11-10 [开放范围与接口](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/?linkId=64368843)
- Fable 与 Mythos 更新 · Anthropic 2026-11-09 [发布公告](https://www.anthropic.com/claude-fable-and-mythos-5-2) · Tom’s Guide 2026-11-10（二手）[版本和开放范围报道](https://www.tomsguide.com/ai/anthropic-just-launched-its-most-powerful-claude-ahead-of-its-ipo-heres-why-its-telling-users-to-stick-with-opus)
- ChatGPT Wallet 开放 · OpenAI 2026-11-13 [发布公告](https://openai.com/index/introducing-chatgpt-wallet/?trk=article-ssr-frontend-pulse_little-text-block) · OpenAI 帮助中心（配套说明）[购买条件与流程](https://help.openai.com/en/articles/20001654-making-purchases-with-chatgpt-wallet)
- Anthropic 更新上市申请 · SEC 2026-11-10 [修订版注册文件](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm) · SEC 2026-11-11 [欧洲招股文件](https://www.sec.gov/Archives/edgar/data/2130357/000162828026073040/anthropicpbc-fwpxeeaprospea.htm) · 美联社 2026-11-10（二手）[发行区间报道](https://apnews.com/article/8cf2319c870322019712ab658f71ec55)
- 纽约州 AI 独立评估中心 · 纽约州州长办公室 2026-11-10 [中心与登记门户公告](https://www.suny.edu/suny-news/press-releases/11-26/11-10-26-2/)
- PAN 2 开放 · IFM 2026-11-10 [发布公告](https://ifm.ai/pan2/press-release/) · MBZUAI 2026-11-11 [校方公告](https://mbzuai.ac.ae/news-events/news/the-institute-foundation-models-unveils-pan-2-open-world-model-physical) · IFM（配套仓库）[代码库](https://github.com/ifm-ai/PAN2)
- Claude 协作更新 · Anthropic 2026-11-10 [白板、表格和数据](https://claude.com/resources/articles/sheets-whiteboards-data?trk=public_post_comment-text) · Anthropic 2026-11-12 [会议测试公告](https://claude.com/resources/articles/claude-meetings?_bhlid=3a753c32cd957f78b039e016c212f6d28028f545)

### 国内

- Qwen4-Max-Preview 开放 · 阿里云 2026-11-11 [预览规格和可用期](https://help.aliyun.com/zh/model-studio/qwen4-max-preview)
- H3-Image 权重公开 · MiniMax 2026-11-11 [官方公告](https://www.minimax.io/blog/minimax-h3-image) · MiniMax（配套权重）[模型卡和权重](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) · 上海纽约大学研究支持团队 2026-11-11（二手）[发布时点与许可解读](https://rits.shanghai.nyu.edu/ai/minimax-opens-h3-image-weights-with-a-1m-license-threshold/)
- 文心 5.5 Flash Preview 上线 · 百度 2026-11-11 [模型公告](https://ernie.baidu.com/release/ernie-5-5-flash-preview/)
- 天池 1024 卡超节点发布 · 上海证券报 2026-11-12（二手）[发布与上市计划现场报道](https://www.cnstock.com/commonDetail/827611) · 人民日报 2026-11-13（广告版）[大会发布信息](https://paper.people.com.cn/rmrb/pc/attachement/202611/13/7a72920f-904c-4dd3-a044-30f014d8a60d.pdf)
- 人工智能与自然资源 · 自然资源部、国家发展改革委（上海普陀规划资源局 2026-11-11 转载）[实施意见全文](https://www.shpt.gov.cn/gtj-zfbm/tpxinwen-gtj/20261111/974368.html) · 数字中国建设峰会 2026-11-11（二手）[对外发布日核对](https://www.digitalchina.gov.cn/2026/xwzx/szkx/)
- 千问办公 2.0 · 千问办公（功能页未标日期）[官方功能说明](https://docs.qwenwork.cn/podcasts/qwenwork-2-team-agent) · 量子位 2026-11-10（二手）[发布与体验](https://hub.baai.ac.cn/view/59532)
- Qwen Code 1.0 预览 · QwenLM 2026-11-11 [版本记录与安装包](https://github.com/QwenLM/qwen-code/releases/tag/v1.0.0-preview)

## 采集说明

- 去重前登记网页材料 41 份，另有 42 条窗口内 X 帖，合计 83 份候选材料，包含同一事件的多源线索。最终入选全球 8 条、国内 7 条。
- X List 官方接口单页上限 20 条。本期抓取 3 页，扫描 58 条，在上期已见边界停止。窗口按本期触发时刻回溯，与上期窗口之间相隔约 7 分 39 秒，公开来源用于补查该交界。
- 天池超节点使用现场报道及大会材料核对，未取得百度独立产品公告及量产交付记录。未独立复测模型性能、生成耗时和单任务成本。来源仅标日期且位于窗口边界时，须有其他证据确认时点才纳入。
