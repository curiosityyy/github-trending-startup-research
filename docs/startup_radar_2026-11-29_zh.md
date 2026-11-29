# Startup Radar 创业机会日报｜2026-11-29

> UTC快照日：2026-11-29。公开证据整理截止：2026-11-29T01:21:01Z。
> GitHub窗口值采于01:17:31Z；Show HN查询与互动值采于01:17:30Z。其他snapshotAt表示整理截止，不表示各站同步更新，网页缓存可能滞后。
> 5款当前发布、5个七日内社区项目、10个Trending仓库、5条市场信号、7条反馈或功能边界，共32条结构化记录；6个跨源主题、6个未验证机会。记录数不代表独立公司或客户数。

本期先验证**订阅减量后的运费差异核对（68分）**和**订阅商品多入口加购回归（67分）**。前者只有一家商户的损失自述，后者只有一个主题入口故障主诉；均未复现、未取得账单或付款承诺。[商户原始反馈](https://apps.shopify.com/shopify-subscriptions/reviews)。

重要反证是：Shopify当前文档已经支持调整合同商品和扣款日期，但合同API存在应用归属边界。因此不推荐再做一个改扣款日按钮，也不承诺第三方应用能自动读取原生订阅合同。先做客户提供材料的有限交付。[原生管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)、[当前API](https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract)、[官方人员的归属说明](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15)。

## 1. 方法与时间口径

研究前读取[研究方法](startup_radar_method_zh.md)、当前[结构化数据](../src/data/radar.json)和[上一期11-28报告](startup_radar_2026-11-28_zh.md)。按发布、技术、资本、需求四层重新取样，并用一手说明检查已有替代。只读公开授权页面，遇到站点限制即停止；没有登录操作、验证码绕过或凭证读取。

评分沿用100分：需求证据30、买家清晰度20、跨源共振15、两周可验证性15、分发路径10、防御性10。分数仅安排验证顺序。Stars、票数、融资、整体评级和评论数量均不证明采购、留存或收入。买家、样本量、分发路径和实验均为研究设计。

证据区分为商户主诉、能力诉求、作者自建负担、厂商自述、官方功能边界、媒体融资报道、平台估值模型及研究推断。同一产品的PH、官网和YC页面不是独立客户；T3与P5来自同一作者。未将PH标记Likely AI的留言用于需求计分。

Product Hunt“当前”指11-29 UTC取读时的Launching Today批次，排除Promoted，并包含更新发布。Dex页面徽章写11-28，作者留言还可能更早，不据此推算精确UTC首发时间。[当前列表](https://www.producthunt.com/)、[Dex发布页](https://www.producthunt.com/products/dex-by-exmergo)。

Show HN固定窗口为**2026-11-22T01:17:30Z至2026-11-29T01:17:30Z**。Algolia返回1,026个匹配，本期检视最新100条并选取5个11-28投稿；不是完整七日热度榜。互动数仅保留本次快照，项目展示时间不等于创立日。[可复核查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795310250%2Ccreated_at_i%3C%3D1795915050&hitsPerPage=100)。

市场样本采用近30日可核查报道及本次复核的官方目录与RFS。Crunchbase文章发表于11-23，仓潮报道11-28，大衍列表11-27；YC RFS仍为Winter 2027。本期新增纳入不代表这些事件今天发生。[Crunchbase](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/)、[仓潮](https://www.36kr.com/p/4081887385817988)、[中国列表](https://pitchhub.36kr.com/financing-flash)、[RFS](https://www.ycombinator.com/rfs)。

## 2. 相比11-28的实质变化

- **发布5款全部换选**：新增续费决策、动作前确认、分析可观测性、多产品客服和数据库客户端。RetainIQ、Dex包含更新发布；不将其既有功能全部称为今日新增。[当前批次](https://www.producthunt.com/)。
- **社区5项全部换选**，均为11-28投稿，晚于上期整理截止；从观察代理转向流程回放、判题器、配置预览、数据库锁与本地表格处理。所选只有1—2 points，且评论均为0，不称为高热度或共识。[固定查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795310250%2Ccreated_at_i%3C%3D1795915050&hitsPerPage=100)。
- **Trending换入9个、保留cursor/plugins 1个**，重新读取全部窗口值。三窗仍为16/15/19条、去重44个，数量相同不代表内容相同；日周月滚动值不能相加，也不能把窗口下降解释成流失。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
- **市场换入4条，复核同版本RFS**：全球部分转向模型估值与真实融资价格的区别，中国加入仓潮和大衍，YC换为GrayPass。PH与YC对GrayPass的描述仍归为同一家公司。[模型研究](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/)、[仓潮](https://www.36kr.com/p/4081887385817988)、[大衍所在列表](https://pitchhub.36kr.com/financing-flash)、[GrayPass](https://www.ycombinator.com/companies/graypass)。
- **7条精选反馈均不同于上期**：3条商城主诉、2条PH个人诉求、1条HN作者自建负担、1条PH厂商边界。评论原日期保留，不称为今日新增投诉。
- **六项机会重新评分**，最高需求分只有18/30。上期旧CRM、Inbox交接、公告脱敏、代理授权与GPU预检没有新的买家验证，未进入本期精选；这不代表已经解决。
- **新增原生反证**：11-13的订阅扣款日与换商品主诉不能继续被解释为当前绝对缺功能。文档只证明现在列出能力，未确认何时上线，也未替商户复现其具体配置。[原始主诉](https://apps.shopify.com/shopify-subscriptions/reviews)、[现有合同管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。

## 3. 来源覆盖与访问限制

| 来源 | 本期覆盖 | 观察与边界 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 16 / weekly 15 / monthly 19 | 三窗均为Language Any / Spoken Language Any；50条窗口记录、44个去重仓库，精选10个。普通匿名HTTPS 200；网页工具restricted URL是工具路径限制。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly) |
| [Product Hunt](https://www.producthunt.com/) | 当前20项自然发布 / 精选5款并读产品页 | 读取Launching Today并排除Promoted；Dex徽章为11-28，读取日为11-29 UTC。纳入产品更新，不把作者留言的相对时间当发布时间。 [RetainIQ](https://www.producthunt.com/products/retainiq-2)、[GrayPass](https://www.producthunt.com/products/graypass)、[Dex Telemetry](https://www.producthunt.com/products/dex-by-exmergo)、[Superrelay](https://www.producthunt.com/products/superrelay)、[Tallhorn](https://www.producthunt.com/products/tallhorn) |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795310250%2Ccreated_at_i%3C%3D1795915050&hitsPerPage=100) | 1026匹配 / 最新100条 / 精选5个 | 固定七日11-22T01:17:30Z至11-29T01:17:30Z；精选均为11-28投稿。仅检视最新100条，非全周热度榜；互动值均1—2 points。  |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 官方分类目录 + GrayPass公司页 | 总目录无可读正文；分类目录与公司页可读。Fall 2026 / Active是目录字段，不表示今天融资。 [总目录](https://www.ycombinator.com/companies)、[GrayPass](https://www.ycombinator.com/companies/graypass) |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027 / 同版本复核 | 关注业务评估、企业自有模型与实体建设融资；保持观点标签，不采用法规或回报预测作已证事实。  |
| [Crunchbase News](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/) | 11-23模型估值研究 / 1条全球市场样本 | 使用公开News；自有估值模型是市场估计，不是成交或新增融资。未访问付费数据库。  |
| [36氪 / 硬氪](https://pitchhub.36kr.com/financing-flash) | 2条中国融资样本 | 仓潮11-28原始报道正文可读；大衍11-27采用融资列表，详情页面壳、微信原文不可达。没有交割核验。 [仓潮原始报道](https://www.36kr.com/p/4081887385817988)、[大衍详情（页面壳）](https://36kr.com/newsflashes/4087357918788233) |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 无记录纳入 | 首页返回412后停止；未登录或绕过验证，改用可读的36氪公开报道。  |
| [Shopify App Store](https://apps.shopify.com/shopify-subscriptions/reviews) | 4个可读评论页 / 精选3条主诉 | 读取Subscriptions、Search & Discovery、Bundles、Forms；Flow在网页工具不可达。默认页混合新旧评论，应用整体评级不是单条星级。 [Search & Discovery](https://apps.shopify.com/search-and-discovery/reviews)、[Bundles](https://apps.shopify.com/shopify-bundles/reviews)、[Forms](https://apps.shopify.com/shopify-forms/reviews)、[Flow（工具不可达）](https://apps.shopify.com/shopify-flow/reviews) |
| [PH讨论 / HN作者原文](https://www.producthunt.com/products/retainiq-2) | 3条PH反馈或边界 + 1条作者自建负担 | 保留相对时间；PH能力提问、厂商答复与作者经历分别标注。T3与P5不算两份独立证据；Likely AI留言不用于需求分。 [客服成本](https://www.producthunt.com/products/superrelay)、[旧SQL边界](https://www.producthunt.com/products/dex-by-exmergo)、[作者工作负担](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795310250%2Ccreated_at_i%3C%3D1795915050&hitsPerPage=100) |
| [官方文档与项目说明](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts) | 订阅合同、主题入口、原生dry run及工具边界复核 | Shopify已能改扣款日与商品；合同API有归属边界。Renovate已有dry run但本地模式有限；Aethens没有发现不等于测试完备。 [合同归属](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15)、[当前API](https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract)、[主题集成](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/add-subscriptions-to-your-theme)、[原生dry run](https://docs.renovatebot.com/modules/platform/local/)、[判题器边界](https://github.com/beastrog/aethens/blob/main/README.md) |

GitHub网页工具返回restricted URL；普通匿名HTTPS读取三窗均200，并确认Language Any / Spoken Language Any及各日期窗口。后者是环境允许的公开读取，没有身份切换或绕过站点控制。仓库文档通过GitHub公开文件读取能力核查。

IT桔子412后停止。大衍[微信原文](https://mp.weixin.qq.com/s/Jm29TURvA_3DoPC8bxl52A)不可达，36氪部分快讯详情仅有页面壳，因此该条以可读列表为准。YC总目录无正文，改读官方分类及公司页。

Shopify Flow在网页工具不可达；其他评论页默认排序含旧评价，不宣称采到了全部最新差评。Subscriptions初次页面标记昨日缓存，后续标记today；这不证明两次值有实时变化。

HN单帖页面在网页工具不可达，但公开Algolia API返回了所选帖子及互动数据，renovate-preview的作者说明也包含在响应中。UnplugFlow和Locksmith网页工具不可达，普通匿名读取均200；前者有可读产品说明，后者仅标题。[Dex文档入口](https://docs.exmergo.com/dex)未得到可读正文；尝试的[Pipedream文档路径](https://pipedream.com/docs/workflows/projects/export)也不可读，尚未确认该路径是否有效。相应能力只采用已读PH答复或UnplugFlow作者自述，未确认所有导出版本。

## 4. 来源快照

以下编号与JSON一致。描述中的工具能力、客户反馈和资金用途均保留来源身份，未安装项目、执行迁移或核验交割。

### 4.1 当前产品发布

| 编号 / 产品 | 时间口径 | 观察及证据身份 |
| --- | --- | --- |
| [L1 RetainIQ](https://www.producthunt.com/products/retainiq-2) | 11-29 UTC所见Launching Today；作者称为既有产品更新 | 按风险、证据和置信度安排账户行动；作者已称支持结果追踪，不能把新增机会定义为从零补一个结果日志。尚未验证留存改善。 当前更新发布；厂商自述。 [默认人工控制与示例数据](https://www.retainiqplatform.com/) |
| [L2 GrayPass](https://www.producthunt.com/products/graypass) | 11-29 UTC所见Launching Today；目录Fall 2026 / Active | 以身份、设备和会话行为返回允许、复核、等待或拒绝；YC说明最终由接入应用执行决策，产品展示不是安全效果认证。 当前发布；公司自述及官方目录字段。 [执行责任边界](https://www.ycombinator.com/companies/graypass) |
| [L3 Dex Telemetry](https://www.producthunt.com/products/dex-by-exmergo) | 11-29 UTC读取；徽章11-28；Dex第3次发布 | 本次更新在dbt与Elementary之上提供声明驱动检查、跨次运行事件及影响范围；作者区分未观察到检查与已经修复。未复跑其基准。 当前更新发布；厂商答复。  |
| [L4 Superrelay](https://www.producthunt.com/products/superrelay) | 11-29 UTC所见Launching Today；包含既有产品本次发布 | 聚合多渠道支持并向编码工具提供对话；作者已提供迁移服务和草稿模式。撤回窗口是发送前暂存，不代表发出后仍能撤回。 当前发布；厂商说明与答复。 [官网](https://superrelay.com/) |
| [L5 Tallhorn](https://www.producthunt.com/products/tallhorn) | 11-29 UTC所见Launching Today | 提供文档浏览、查询和逐阶段管线预览；代理写入默认等待批准。批准界面与数据变更正确性仍需分别验证，未安装或连接数据库。 当前发布；厂商自述。  |

### 4.2 最近七日内Show HN

points/comments统一采于**2026-11-29T01:17:30Z**；之后可能变化。只检视最新100条，下面项目的文档不是独立性能测试。

| 编号 / 项目 | 投稿UTC / points / comments | 一手说明与边界 |
| --- | --- | --- |
| [T1 UnplugFlow](https://news.ycombinator.com/item?id=50681408) | 2026-11-28T19:55:02Z / 2 / 0 | 浏览器本地检查Pipedream导出中的依赖，并展示输入与效果对比。页面明示静态检查不执行流程、不验证实时凭证；示例仅覆盖所测场景，报告没有签名认证。 [项目说明](https://unplugflow.vercel.app/) |
| [T2 Aethens](https://news.ycombinator.com/item?id=50680863) | 2026-11-28T18:59:21Z / 2 / 0 | 在容器中探查测试误接收、误拒绝、顺序和波动问题。首版面向Python；作者明示无发现不证明判题完备，本期未独立复跑公开结果。 [项目说明](https://github.com/beastrog/aethens/blob/main/README.md) |
| [T3 renovate-preview](https://news.ycombinator.com/item?id=50678418) | 2026-11-28T15:06:45Z / 1 / 0 | 把Renovate dry run整理为表格、JSON或HTML；作者描述自己反复调配置和读日志的负担。已有官方dry run；本地模式不能承诺远程分支及PR行为完全等价。 [项目说明](https://github.com/kwentine/renovate-preview/blob/main/README.md)、[官方本地模式边界](https://docs.renovatebot.com/modules/platform/local/) |
| [T4 Locksmith](https://news.ycombinator.com/item?id=50678252) | 2026-11-28T14:50:12Z / 1 / 0 | 近期HN展示浏览器锁检查器；公开页面可读标题为WASM版，既有CLI文档列锁、表重写与对象变更。未运行浏览器，锁类型不等于生产阻塞时长。 [项目说明](https://github.com/orf/locksmith/blob/main/README.md)、[浏览器展示](https://orf.github.io/locksmith/) |
| [T5 PDF & Image to CSV Table Extractor](https://news.ycombinator.com/item?id=50676555) | 2026-11-28T11:12:16Z / 1 / 0 | 原生文本与OCR两路处理并按结构合并表格；离线使用以事先缓存语言模型为前提。本期未测试漏行、列错配或作者速度数字。 [项目说明](https://github.com/vitali84/pdf-to-csv-table-extactor/blob/master/README.md) |

Locksmith的既有CLI README含较早示例，本期只确认11-28的浏览器展示投稿，不称整个项目新建。PDF工具的离线条件是模型已缓存，不将托管网页版本等同本地处理。Aethens作者区分自编缺陷集与外部数据，未复跑的准确率数字不进入本期评分。[Locksmith文档](https://github.com/orf/locksmith/blob/main/README.md)、[PDF工具](https://github.com/vitali84/pdf-to-csv-table-extactor/blob/master/README.md)、[Aethens限制](https://github.com/beastrog/aethens/blob/main/README.md)。

### 4.3 GitHub Trending三窗

以下为**2026-11-29T01:17:31Z**所见窗口新增Stars，非总Stars。日、周、月相互重叠，不能相加。只采用榜单描述，不认证项目性能、合规性或授权范围。

| 编号 / 仓库 | 窗口增量 | 观察与边界 |
| --- | --- | --- |
| [G1 Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | daily +272 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为CI/CD可靠性代理；可作配置验收的相邻供给，不代表事故减少已获验证。 |
| [G2 nginx/nginx](https://github.com/nginx/nginx) | daily +135 stars；[daily榜](https://github.com/trending?since=daily) | 官方NGINX开源仓库进入日榜；关注基础服务仍有采用热度，不从单日Stars推导新市场。 |
| [G3 mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | daily +908 stars；[daily榜](https://github.com/trending?since=daily) | 项目描述提供商店拒绝模式与提交前检查；未验证条目适用性，不采用其法规数字作法律结论。 |
| [G4 cursor/plugins](https://github.com/cursor/plugins) | daily +215 stars；[daily榜](https://github.com/trending?since=daily) | 保留上期仓库并重读日榜，项目定位仍为Cursor插件规范与官方插件；Stars是滚动窗口指标。 |
| [G5 n8n-io/nod](https://github.com/n8n-io/nod) | weekly +1695 stars；[weekly榜](https://github.com/trending?since=weekly) | 项目自述在用户机器上运行、使用自选模型并在行动前询问；不把介绍等同可靠执行或供应商迁移能力。 |
| [G6 alibaba/open-code-review](https://github.com/alibaba/open-code-review) | weekly +2117 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述组合确定性管线与模型审阅；未验证宣传中的规模、安全性或误报率。 |
| [G7 ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | weekly +1105 stars；[weekly榜](https://github.com/trending?since=weekly) | 项目定位为给编码工具接入Chrome DevTools；能检查页面不证明订阅路径已经通过业务验收。 |
| [G8 kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | weekly +3065 stars；monthly +9025 stars；[weekly榜](https://github.com/trending?since=weekly)、[monthly榜](https://github.com/trending?since=monthly) | 周月均入榜，描述以FFmpeg工具和MCP提供本地编辑；不累加两个窗口，不据此认定用户拒绝付费。 |
| [G9 anthropics/skills](https://github.com/anthropics/skills) | monthly +17984 stars；[monthly榜](https://github.com/trending?since=monthly) | 官方公共技能仓库进入月榜；说明通用集成供给成熟，具体行业流程仍需单独取证。 |
| [G10 vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | monthly +9856 stars；[monthly榜](https://github.com/trending?since=monthly) | 月榜项目定位为代理浏览器CLI；可作为测试工具候选，未运行、不推断业务流程成功率。 |

### 4.4 投资与市场信号

| 编号 / 事件 | 日期及口径 | 证据、推断边界与资本门槛 |
| --- | --- | --- |
| [M1 Crunchbase：模型估值与融资价格的差异](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/) | 2026-11-23研究；上一轮估值合计约$9T，模型估算约$11T | 报道比较独角兽榜单的上一轮融资估值与自有模型估值。差额来自估算，不是新融资流入、可成交价格或已实现回报。 资本门槛：市场背景；不能作为小团队采购需求或估值依据。  |
| [M2 仓潮科技：近海无人作业融资](https://www.36kr.com/p/4081887385817988) | 报道2026-11-28；数千万元天使++轮；沿用原文金额 | 报道指兴证资本与高华科技联合投资，资金投向近海场景、技术研发和认证等。未取得交割材料，客户数及技术效果宣传未作独立事实采用。 资本门槛：高；船舶、海试、认证和长期部署。 [36氪融资列表](https://pitchhub.36kr.com/financing-flash) |
| [M3 大衍科技：触觉数据与产线建设](https://pitchhub.36kr.com/financing-flash) | 列表2026-11-27；数千万元Pre-A轮；未补写币种 | 列表称赛智伯乐领投，资金用于数据中心及触觉手套产线。详情页仅有页面壳，微信原文不可达；保留为媒体列表证据。 资本门槛：高；采集硬件、产线与数据中心。 [详情页（页面壳）](https://36kr.com/newsflashes/4087357918788233) |
| [M4 GrayPass：动作前确认已有企业供给](https://www.ycombinator.com/companies/graypass) | 11-29复核；Fall 2026 / Active | 目录说明短期签名证明绑定具体动作和应用，接入方负责执行决策。PH与YC介绍属于同一公司，不算两份独立需求。 资本门槛：中；企业权限集成与采购周期；通用身份平台竞争较强。 [发布页](https://www.producthunt.com/products/graypass)、[公司目录](https://www.ycombinator.com/companies) |
| [M5 YC Winter 2027：业务评估与实体投入](https://www.ycombinator.com/rfs) | 11-29复核；最新可见仍为Winter 2027 | 本期侧读Own Your Intelligence与实体建设融资命题：业务评估、数据与持续改进可作为工具服务切口；没有新版本证据，也没有客户订单。 资本门槛：评估服务可低资本起步；基础模型、融资资产、机器人及机群属高资本。  |

Crunchbase的估值差额不是新增资金，也不是投资者已经愿意成交的价格。中国两条均无交割核验；大衍保留36氪列表的金额和轮次口径，未用转载增加独立来源数。重资本方向只作供给背景，不转成两周造整机的建议。[估值口径](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/)、[仓潮报道](https://www.36kr.com/p/4081887385817988)、[大衍列表](https://pitchhub.36kr.com/financing-flash)。

### 4.5 具体主诉、使用条件与功能边界

| 编号 / 反馈 | 日期及指标 | 主诉或边界 / 证据身份 |
| --- | --- | --- |
| [P1 Totem Eco：订阅减量后仍沿用免运费](https://apps.shopify.com/shopify-subscriptions/reviews) | 评论2026-11-04；Subscriptions整体3.8 / 929评 | 商户称订阅减量跌破门槛后仍免运费，差异到扣款后才被发现。是损失自述，未核验账单；现行运费规则不自动等于既有合同可改价。 近期具名商户主诉；未复现。 [首单与续订运费规则](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/considerations)、[合同访问归属](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15) |
| [P2 Creativity for Hope：主题精选商品区块不能加购订阅](https://apps.shopify.com/shopify-subscriptions/reviews) | 评论2026-11-05；Subscriptions整体3.8 / 929评 | 商户报告Archer Commerce主题的Featured Product区块提示缺selling plan，而独立商品页正常。未复现；官方要求各商品表单正确传递所选计划。 近期具名故障主诉 + 官方实现要求。 [订阅主题集成](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/add-subscriptions-to-your-theme)、[多入口UX](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/subscription-ux-guidelines) |
| [P3 Van Der Schueren - Bouwen & Wonen：搜索返回无关商品](https://apps.shopify.com/search-and-discovery/reviews) | 评论2026-11-21；Search & Discovery整体2.6 / 520评 | 商户称此前可用、现在出现大量无关结果。没有具体查询、商品目录或配置样本，不能归因于某次算法更新，也不能认定需要替换搜索引擎。 近期具名主诉；未复现。  |
| [P4 Agshin Rajabov：挽留建议缺相似历史结果的可见对照](https://www.producthunt.com/products/retainiq-2) | 留言显示16h ago；保留相对时间 | 留言者希望在行动旁看到相似账户及干预结果，避免重复无效折扣。属于使用条件诉求，不是已证明的损失；作者已称追踪证据与结果。 具名能力诉求 + 厂商现成能力；非付费承诺。 [现有决策产品](https://www.retainiqplatform.com/) |
| [P5 renovate-preview作者：调配置要反复运行容器并读日志](https://news.ycombinator.com/item?id=50678418) | 投稿2026-11-28T15:06:45Z；作者描述工作负担 | 作者维护多份Renovate配置，描述容器命令和JSON日志的调试负担，并已提供自己的预览工具。官方已有dry run；尚无独立客户采购证据。 作者自建需求；与T3是同一主体。 [作者原文（Algolia）](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795310250%2Ccreated_at_i%3C%3D1795915050&hitsPerPage=100)、[现有工具](https://github.com/kwentine/renovate-preview/blob/main/README.md)、[原生模式](https://docs.renovatebot.com/modules/platform/local/) |
| [P6 JC：多款小应用的按工单计费压力](https://www.producthunt.com/products/superrelay) | 留言显示3h ago；保留相对时间 | 留言者称独自维护多款应用，支持高峰令按工单计费更难承担。无账单和金额；Superrelay已提供按产品与席位计费及免费迁移，不能据此另造低价客服台。 个人费用负担自述；有现成替代。  |
| [P7 Dex：旧SQL到dbt缺专门迁移命令的作者答复](https://www.producthunt.com/products/dex-by-exmergo) | 厂商答复显示12h ago；问题不是已发生事故 | 作者面对旧SQL问题表示可能尚无专门迁移命令；同页已提供连接推断、语义声明和维护能力。保留作者不确定口径，未独立检验全部命令或客户付费意愿。 厂商答复；提问不算需求验证。  |

P1—P3是商城商户主诉；P4为希望具备的决策信息，P5为工具作者自建需求，P6为费用负担自述，P7为厂商对能力边界的答复，不能统一统计为七起已复现故障。评级是应用整体值，非单条星级。没有把商城自动生成的评论摘要作为独立客户证据。[Subscriptions](https://apps.shopify.com/shopify-subscriptions/reviews)、[Search & Discovery](https://apps.shopify.com/search-and-discovery/reviews)。

## 5. 反证与实现边界

- **订阅管理已有原生能力。** 当前文档列出换商品、编辑扣款日及改期，并有账期和已跳过订单等条件。先核对配置，不能仅根据旧评论开发替代按钮。[官方管理说明](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。
- **原生订阅合同不能假定由任意应用读取。** 当前API需要own scopes，官方人员解释了合同归属。现有合同计算API还提供预览后提交流程，但这没有授予第三方跨应用访问权。因此运费方向限定为人工样本核对。[当前API](https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract)、[归属答复](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15)、[计算与提交](https://shopify.dev/docs/apps/build/purchase-options/subscriptions/contracts)。
- **主题缺陷可能是现成集成未完成。** 官方要求各相关商品表单传递计划，并覆盖多入口。先做预览环境检查，再决定是否有持续验收预算。[主题集成](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/add-subscriptions-to-your-theme)、[入口要求](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/subscription-ux-guidelines)。
- **Renovate已有dry run。** 本地模式是实验功能，有预设及分支限制，不直接给前后比较。新增交付只能围绕客户自己的预期规则，不能复制一个日志展示页就声称有壁垒。[官方本地模式](https://docs.renovatebot.com/modules/platform/local/)、[dry run](https://docs.renovatebot.com/self-hosted-configuration/#dryrun)。
- **客服和续费工具已经包含不少候选功能。** Superrelay提供迁移，RetainIQ已跟踪结果，Dex建立在现有数据测试之上；普通迁移、结果日志和遥测看板都面临直接替代。[Superrelay](https://www.producthunt.com/products/superrelay)、[RetainIQ](https://www.producthunt.com/products/retainiq-2)、[Dex](https://www.producthunt.com/products/dex-by-exmergo)。
- **授权、观察和正确性不同。** GrayPass返回策略决策，由应用执行；Tallhorn默认批准写操作；UnplugFlow只证明已测场景；Aethens明确不证明判题完备。都需要客户自己的预期结果。[YC说明](https://www.ycombinator.com/companies/graypass)、[Tallhorn](https://www.producthunt.com/products/tallhorn)、[UnplugFlow](https://unplugflow.vercel.app/)、[Aethens](https://github.com/beastrog/aethens/blob/main/README.md)。

## 6. 跨源主题

| 主题 | 证据身份 / 来源 | 观察与推断 |
| --- | --- | --- |
| 订阅经济性先核对合同、规则和实际扣款 | 一位商户损失自述 + 原生边界 + 相邻产品供给；Shopify App Store、Shopify官方文档、Product Hunt | P1报告续订运费差异；L1强调风险账户与结果；官方合同与运费文档区分已有合同、首单和续订。 推断：可先做商户批准的差异清单。当前店铺规则未必能追溯改变已承诺价格；没有可读合同就不承诺扣款前自动监控。 [原始主诉](https://apps.shopify.com/shopify-subscriptions/reviews)、[合同归属](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15)、[首单与续订](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/considerations)、[相邻决策供给](https://www.producthunt.com/products/retainiq-2) |
| 同一商品在不同入口要有一致的购买计划 | 具名故障主诉 + 官方实现要求 + 调试供给；Shopify App Store、Shopify开发文档、GitHub Trending | P2区分精选区块与商品页；官方要求表单传递selling plan；G7、G10提供浏览器检查工具。 推断：一个主题的入口回归服务比重新做订阅引擎更容易验收。先排查已有主题修复，单店错误不能推出全平台故障。 [商户主诉](https://apps.shopify.com/shopify-subscriptions/reviews)、[主题要求](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/add-subscriptions-to-your-theme)、[浏览器调试](https://github.com/ChromeDevTools/chrome-devtools-mcp)、[自动化工具](https://github.com/vercel-labs/agent-browser) |
| 变更预览已有工具，客户特定规则仍要验收 | 作者自建负担 + 多类技术供给；无独立付款；Show HN、Product Hunt、GitHub Trending、Renovate官方文档 | T3/P5是同一作者；T4显示数据库变更检查，L5默认写入批准，G1关注CI/CD可靠性。 推断：只验证一份配置或一次迁移的预期结果。看到日志、批准按钮或锁类型，都不证明远程PR行为、数据结果和生产耗时正确。 [配置预览](https://github.com/kwentine/renovate-preview/blob/main/README.md)、[本地模式限制](https://docs.renovatebot.com/modules/platform/local/)、[数据库影响](https://github.com/orf/locksmith/blob/main/README.md)、[写入批准](https://www.producthunt.com/products/tallhorn)、[可靠性供给](https://github.com/Tracer-Cloud/opensre) |
| 行动建议需要可追溯的结果和缺失信息 | 一人能力诉求 + 厂商已有能力 + 相邻技术供给；Product Hunt、Show HN、项目README | P4希望比较历史干预；L1已跟踪结果；L3区分未观察与已修复，T2说明测试通过不等于正确。 推断：验证客户自己的历史决策账是否能减少重复试错。各工具关注不同问题，并非多个客户共同验证同一种损失。 [历史对照诉求](https://www.producthunt.com/products/retainiq-2)、[数据观察边界](https://www.producthunt.com/products/dex-by-exmergo)、[测试判定边界](https://github.com/beastrog/aethens/blob/main/README.md) |
| 迁移费用与行为一致性应分别核算 | 一人客服费用主诉 + 现成迁移服务 + 新工具供给；Product Hunt、Show HN、GitHub Trending | P6抱怨按工单计费；L4已提供迁移；T1只检查导出与已录制场景，G5是本地工作流的相邻供给。 推断：仅在客户已经决定迁移时验证一个关键流程的行为。不把客服计费压力等同Pipedream流失，也不把静态导出当作迁移完成。 [费用与免费迁移反证](https://www.producthunt.com/products/superrelay)、[导出与回放边界](https://unplugflow.vercel.app/)、[本地执行供给](https://github.com/n8n-io/nod) |
| 可验证样本比通用生成能力更稀缺 | 一条搜索主诉 + 评测和数据工具供给 + 投资命题；Shopify App Store、Show HN、YC Requests for Startups、36氪 | P3缺真实查询样本；T2审查判题器、T5提供本地表格提取；M5关注把业务工作流变成评估。 推断：先获取授权样本与业务裁决规则，再谈工具。中国数据与硬件融资显示资本投入，不证明小团队已拿到可售数据或评测预算。 [搜索主诉](https://apps.shopify.com/search-and-discovery/reviews)、[评测工具](https://github.com/beastrog/aethens/blob/main/README.md)、[本地抽取](https://github.com/vitali84/pdf-to-csv-table-extactor/blob/master/README.md)、[投资命题](https://www.ycombinator.com/rfs)、[中国资本背景](https://pitchhub.36kr.com/financing-flash) |

“跨源”只表示不同证据类型相互补充。技术可行性、投资观点及竞争产品不能替代独立客户访谈，客服费用抱怨也不能自动推广到其他工作流平台。

## 7. 六项机会与100分评分

全部是**未验证假设**，没有已确认采购、实验结果或营收。前两项优先找授权样本，后两项只作低需求分的访谈候补。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 订阅减量后的运费差异核对单 | 18 | 18 | 9 | 12 | 7 | 4 | 68 |
| 02 订阅商品多入口加购回归包 | 17 | 18 | 10 | 12 | 6 | 4 | 67 |
| 03 Renovate共享配置的变更前后对照报告 | 13 | 17 | 9 | 13 | 6 | 3 | 61 |
| 04 续费干预的历史结果对照卡 | 11 | 16 | 10 | 12 | 5 | 4 | 58 |
| 05 已决定迁移的单条Pipedream流程验收包 | 7 | 15 | 10 | 11 | 5 | 5 | 53 |
| 06 小批编码任务的判题器独立复核 | 5 | 14 | 11 | 11 | 4 | 5 | 50 |

### 01 订阅减量后的运费差异核对单 — 68分

在续订前核对客户已承诺价格、当前合同和店铺政策，先确认哪些差异真会形成商户损失。

**买家假设：** 使用者为订阅运营；拟付款人为使用Shopify原生订阅、近期频繁改数量的小型实物品牌负责人。尚未访谈。

**窄MVP：** 一店、20份由商户主动整理并脱敏的合同与续订记录；对照原承诺、商品金额、运费与下次日期，交付差异及unknown清单，由商户裁决。先用表格，不依赖第三方跨应用读取合同。

**证据与推断：** P1是一家商户的重复费用损失主诉，尚无账单或独立复现；不把其声称的支持答复当官方确认。 官方合同权限限于所属应用，且已有合同管理与计算能力；L1仅提供相邻的风险排序思路，不证明电商运费需求。 [商户主诉](https://apps.shopify.com/shopify-subscriptions/reviews)、[续订规则](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/considerations)、[合同归属答复](https://community.shopify.dev/t/subscription-contracts-create-webhook-not-triggered-for-checkout-created-subscriptions/28167/15)、[当前合同API](https://shopify.dev/docs/api/admin-graphql/latest/objects/SubscriptionContract)、[已有计算与提交能力](https://shopify.dev/docs/apps/build/purchase-options/subscriptions/contracts)、[相邻风险排序供给](https://www.producthunt.com/products/retainiq-2)。

**评分理由：** 有具体触发点和损失主诉，但仅一位商户且存在价格解释及接口约束，需求18/30；跨源主要约束实现。

**主要风险：** 现行免运费门槛未必适用于已有承诺；可能是合理的合同价格而非可追回漏收。样本难以持续取得、平台原生修复或人工成本都可能消灭价值。

**两周实验：** 两周拟访谈3家订阅品牌；先对一家20份历史样本核对，再由其在下一次续订前手工提供一次样本。衡量可解释差异、漏报、复核分钟和一次付费试交付。

**停止条件：** 没有合法且稳定的样本、差异均为已承诺价格，或核对服务费用高于商户认可的可避免损失时停止。

**前20位潜客路径：** 从公开Shopify订阅品牌及实施服务商案例筛前20家，先找实际改量且愿展示一次账单核对的团队。

**可积累资产：** 经商户确认的合同例外、变化时间线和验收样本；通用阈值报警器容易替代。

**资本门槛：** 低；人工核对起步。支付接管与完整订阅平台不在两周范围。

### 02 订阅商品多入口加购回归包 — 67分

把一个主题中商品页、精选区块和快速查看的订阅行为做成可复验的交付标准。

**买家假设：** 使用者为主题实施人员；拟付款人为维护多个Shopify订阅店铺的小型建站服务商负责人。

**窄MVP：** 一个已获客户授权的预览主题、两个变体、三个购买入口；核对计划选择、购物车中的计划与费用展示，交付失败步骤和复测记录。使用测试环境，由现有主题维护方处理修复。

**证据与推断：** P2指出同一商品在不同入口表现不同，但尚未复现，不能断定是Shopify后台故障。 官方已有selling plan集成教程，G7/G10提供调试和浏览器工具；机会只在服务商的客户特定验收，不是再造订阅组件。 [具体入口主诉](https://apps.shopify.com/shopify-subscriptions/reviews)、[官方集成](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/add-subscriptions-to-your-theme)、[多入口设计要求](https://shopify.dev/docs/storefronts/themes/pricing-payments/subscriptions/subscription-ux-guidelines)、[调试供给](https://github.com/ChromeDevTools/chrome-devtools-mcp)、[自动化供给](https://github.com/vercel-labs/agent-browser)。

**评分理由：** 故障触发与付款角色清晰、两周可交付，但一条主诉和现成教程限制需求与防御分。

**主要风险：** 单次修复可能很容易，持续购买回归服务的意愿未知；预览环境与实际结账配置差异可能造成漏报。

**两周实验：** 拟访谈3家主题服务商，选一家预览店完成2变体×3入口矩阵，记录人工耗时、阻断错误和修复后复测；要求为验收包付费，而非只接受免费排错。

**停止条件：** 原主题升级即解决且无反复改版、商户不愿提供预览环境，或验收不比其现有检查更省时则停止。

**前20位潜客路径：** 从公开主题定制与订阅商城案例筛前20家服务商，优先有维护合同者。

**可积累资产：** 主题版本、组件组合及真实变更的回归案例；浏览器脚本本身不构成壁垒。

**资本门槛：** 低；测试与实施服务，无需接管商户支付。

### 03 Renovate共享配置的变更前后对照报告 — 61分

帮助维护多仓库配置的人确认一次规则调整到底改变了哪些候选升级与预期分组。

**买家假设：** 使用者为依赖维护工程师；拟付款人为维护共享Renovate预设的小型软件团队技术负责人或外包运维负责人。

**窄MVP：** 一个预设、三个客户授权的仓库快照，对照调整前后的依赖发现、候选版本和分组；明确哪些结果只来自本地lookup、哪些需要客户授权的远程dry run。

**证据与推断：** T3与P5来自同一位作者，已经自行解决命令和日志整理负担，不能算两位付费买家。 官方本地模式已有dry run，但不做前后比较且有预设与分支限制；G1是CI可靠性的相邻供给，不是此服务采购证明。 [作者负担与现成工具](https://github.com/kwentine/renovate-preview/blob/main/README.md)、[官方本地边界](https://docs.renovatebot.com/modules/platform/local/)、[官方dry run](https://docs.renovatebot.com/self-hosted-configuration/#dryrun)、[相邻可靠性供给](https://github.com/Tracer-Cloud/opensre)。

**评分理由：** 工作负担具体、买家可定位，但只有作者自述；工具供给成熟，防御性仅3/10。

**主要风险：** 现有工具加一段diff可能足够；本地模式与远程平台语义不同，错误展示PR效果反而误导客户。

**两周实验：** 拟访谈3个维护共享预设的团队，对一家最近一次真实配置变更做三个仓库的离线对照，由维护者标注误差与节省分钟，争取一次付费交付。

**停止条件：** 只需安装免费预览工具、没有跨仓库规则复用，或无法区分本地与远程模式的结论时停止。

**前20位潜客路径：** 从公开共享Renovate配置及依赖维护案例筛前20个团队，联系已有维护职责的负责人。

**可积累资产：** 客户自己的期望升级集合、例外与历史配置回归样本；输出表格本身易复制。

**资本门槛：** 低；配置检查服务，不代合并依赖更新。

### 04 续费干预的历史结果对照卡 — 58分

在再次给折扣前，让负责人看清相似账户过去做过什么、后来是否付款，以及哪些结果仍未知。

**买家假设：** 使用者为客户成功或RevOps人员；拟付款人为已有续费跟进流程的小型B2B SaaS负责人。

**窄MVP：** 一家团队、20次已结束续费跟进、一个动作类型；用客户授权的CRM与付款摘录形成事实卡，人工复核账户关联，区分付款、退款、未到期和未知。

**证据与推断：** P4只是使用条件诉求；L1作者明确已追踪结果，因此不能声称市场缺少结果记录。 L3和T2分别展示数据观察与判定的边界；它们只能启发证据格式，未独立证实折扣无效或改善留存。 [历史结果诉求及厂商回应](https://www.producthunt.com/products/retainiq-2)、[现有产品与示例边界](https://www.retainiqplatform.com/)、[数据观察供给](https://www.producthunt.com/products/dex-by-exmergo)、[判定限制](https://github.com/beastrog/aethens/blob/main/README.md)。

**评分理由：** 只有一项能力诉求，没有客户损失或付款；需求11/30。先卖一次整理，不开发新推荐模型。

**主要风险：** 原有CRM或RetainIQ配置可能已足够；相似账户选择有偏差，历史相关性不能证明干预的因果效果，少量样本尤其容易误导。

**两周实验：** 拟访谈3个有现成续费流程的团队；对一家整理20次历史行动，由客户成功与财务共同抽查身份、动作和结果，检验是否改变下一次人工决策并愿意付费。

**停止条件：** 没有可靠账户映射、原产品已能直接导出满意的对照，或团队要求以20条样本证明收入提升时停止。

**前20位潜客路径：** 从公开SaaS客户成功、续费运营案例筛前20家，优先已有CRM和付款记录者。

**可积累资产：** 客户确认的动作分类、结果口径与例外记录；不以通用模型调用作为防御性。

**资本门槛：** 低；授权材料整理与复核服务。

### 05 已决定迁移的单条Pipedream流程验收包 — 53分

在客户已有迁移计划时，把一条关键流程的输入、依赖和效果做成双方可签收的对照材料。

**买家假设：** 使用者为集成工程师；拟付款人为承担客户工作流迁移的小型实施服务商项目负责人。没有直接需求访谈。

**窄MVP：** 一个客户合法导出、一个触发器、一个目标运行环境；先列缺失依赖，再用十个合成或脱敏事件和HTTP fixtures离线比较业务效果，不调用真实支付或生产API。

**证据与推断：** T1提供新发布的静态审计与回放展示，但仅覆盖录制场景；没有独立迁移客户证据，也未确认所有Pipedream导出版本。 P6是客服费用压力，L4已有免费客服迁移；它们只说明迁移动机与竞争背景，不能当作Pipedream客户流失证据。 [静态审计与回放边界](https://unplugflow.vercel.app/)、[相邻费用与免费迁移反证](https://www.producthunt.com/products/superrelay)、[本地工作流供给](https://github.com/n8n-io/nod)。

**评分理由：** 主要是供给共振，需求仅7/30；只有客户已批准迁移且愿付验收费用才进入实验。

**主要风险：** 客户未必有迁移预算；导出省略依赖、异步副作用或未覆盖路径会令有限回放产生错觉。供应商或原实施方可能免费完成。

**两周实验：** 拟访谈3家集成服务商，须先拿到一家真实迁移任务；用10个离线场景比较重复请求、错误返回和缺字段，客户逐项签收，记录仍未覆盖的行为。

**停止条件：** 没有已经决定的迁移、拿不到授权导出与预期结果、现成迁移服务足够，或需要触达真实资金才可验证时停止。

**前20位潜客路径：** 从公开Pipedream与工作流迁移案例筛前20家服务商，不从客服价格抱怨推算潜客规模。

**可积累资产：** 客户确认的事件、效果约束和版本变化记录；静态ZIP分析器已有现成供给。

**资本门槛：** 低至中；离线验收可轻起步，完整多平台迁移产品范围过大。

### 06 小批编码任务的判题器独立复核 — 50分

在客户花费评测或训练预算前，先核对小批任务的测试是否能区分已知正确与错误结果。

**买家假设：** 使用者为评测工程师；拟付款人为已维护私有Python编码任务集的小型模型或代理团队技术负责人。当前没有直接买家证据。

**窄MVP：** 十个授权Python任务、人工确认的正反例；在客户许可环境中借助现成工具检查基准解、顺序依赖及弱断言，交付复现记录和需人工裁决项。

**证据与推断：** T2明确只覆盖部分任务类型且发现依赖预算与标注；工具发布不等于企业愿意外包审核。 L3展示语义与运行证据工具，M5主张把工作流变成评估，属于相邻供给和投资命题；P3搜索抱怨也不是Python评测采购证据。 [工具与限制](https://github.com/beastrog/aethens/blob/main/README.md)、[语义检查供给](https://www.producthunt.com/products/dex-by-exmergo)、[投资命题](https://www.ycombinator.com/rfs)。

**评分理由：** 供给与投资观点较强、直接需求缺失，需求仅5/30，排在访谈候补末位。

**主要风险：** 客户任务保密、标签本身可能错误，且现成工具可自行运行；无发现不能保证评测完备或没有作弊路径。

**两周实验：** 只访谈已有任务集和预算负责人的3个团队；一家愿意提供授权样本后，复核10题，记录可复现误判、人工裁决时间和付费意愿，不扩大到完整安全认证。

**停止条件：** 客户只需要免费安装、无法提供人工裁决标签，或两周内不能获得合法任务样本时停止。

**前20位潜客路径：** 从公开评测基础设施和任务数据集维护案例筛前20个团队；优先实际拥有任务集者。

**可积累资产：** 客户批准的正反例、判题差异和跨版本回归集；通用扫描器已有竞争。

**资本门槛：** 低至中；小批审阅服务。自建大规模训练数据工厂与算力平台属高资本。

## 8. 拒绝、拥挤与高资本方向

- **通用AI客服、续费助手或数据库聊天客户端。** 本期发布已有直接供给和人工控制，未证明小团队另做整个平台有优势。[Superrelay](https://www.producthunt.com/products/superrelay)、[RetainIQ](https://www.producthunt.com/products/retainiq-2)、[Tallhorn](https://www.producthunt.com/products/tallhorn)。
- **仅靠单次批准的“全面安全”产品。** 身份判断、应用执行和数据结果分别有责任边界；不能用一次演示承诺完整保护。[GrayPass目录](https://www.ycombinator.com/companies/graypass)。
- **统一扣款日、换商品或日志表格的简单复制品。** 原生管理和现有预览工具已经覆盖基础能力。保留实施验收，淘汰缺少客户规则资产的复制方向。[Shopify管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)、[renovate-preview](https://github.com/kwentine/renovate-preview/blob/main/README.md)。
- **无真实查询样本就重造商品搜索。** P3提示问题仍值得收集，但没有配置和查询对照；先取证，不能把搜索抱怨归因于特定模型。[原始评价](https://apps.shopify.com/search-and-discovery/reviews)。
- **仅凭导出文件提供完整迁移或评测认证。** UnplugFlow静态分析不验证实时依赖；Aethens不证明测试完备。允许有限交付，但必须列未覆盖场景。[UnplugFlow](https://unplugflow.vercel.app/)、[Aethens](https://github.com/beastrog/aethens/blob/main/README.md)。
- **无人船、触觉手套产线、数据中心、机器人资产融资和基础模型训练。** 标记为高资本方向；本期未发现适合小团队两周验证的直接采购楔子，不因融资热度排到机会榜前列。[仓潮](https://www.36kr.com/p/4081887385817988)、[大衍所在列表](https://pitchhub.36kr.com/financing-flash)、[YC RFS](https://www.ycombinator.com/rfs)。
- **把模型估值上调视为可实现收益。** 没有成交验证，不能据此安排产品预算或推算市场回报。[Crunchbase方法与限制](https://news.crunchbase.com/venture/unicorn-startup-current-valuations-thinking-machines-sierra-crunchbase/)。

## 9. 下一步实验

1. 先对机会01、02各筛3家有具体触发点的团队，要求展示一次真实差异或失败入口及已有工具。检查原生配置足够也是有效停止结果。
2. 对一家愿意提供授权样本的团队完成一次有限交付；运费核对先使用20份脱敏记录，主题回归先用2变体×3入口。样本量是实验设计，不是本期已完成工作。
3. Renovate方向先让客户确认预期分组和运行模式；续费结果方向先确认账户关联及付款口径。均衡量人工分钟、错漏与付费意愿，不以相关性声称因果改善。
4. 工作流迁移必须先有已批准的迁移任务；判题复核必须先有人工标签和预算负责人。没有这些条件时只做访谈，不为低分供给主题先建平台。
5. 两周后按实际付费、重复需求和原生替代重新排序。本期未联系评论者、未发送消息、未取得客户私有材料，也未运行这些实验。

## 10. 局限

- 公开榜单与默认评论页存在排名、缓存和选择偏差；未覆盖全部七日HN帖子、付费数据库、完整YC目录或全部差评。
- PH站点日界与UTC不同，投稿、作者留言、徽章和产品创立日期不能互换。所有互动数字仅是带时间戳的快照。
- IT桔子受阻，部分36氪详情仅有页面壳，微信不可达；中国融资未核验交割，全球估值研究属于模型而非成交。
- 商户主诉未复现；P4和P7分别是能力诉求与厂商答复，P5为作者自建需求。没有独立付款或留存证明。
- Subscriptions的接口归属使自动化MVP受限。商城投诉并不能证明当前合同可按新规则追溯改价；本报告不裁决客户合同。
- 未确认Pipedream全部导出格式；Locksmith浏览器端只读到标题。文档缺失不能当作平台缺功能，有限回放与锁检查不能替代生产效果验证。
- 没有安装或运行候选工具，也没有处理真实订单、交易、数据库变更或安全测试。工具性能与厂商安全、客户规模宣传未进入验证结论。
- 结构校验只能验证报告和数据格式；不能验证市场需求、第三方产品能力或融资真实性。

## 11. 本地验证

已执行指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 6 opportunities, 6 themes, 32 dataset rows`。

补充核对通过：六维评分上限、加总及降序；32个唯一条目编号；报告与JSON对应；UTC日期和秒精度采样时间；Show HN固定七日边界；GitHub三窗覆盖；市场报道日期。README仅在报告列表顶部增加今日链接，原内容完整保留。文件范围检查与`git diff --check`通过，新增报告也检查了行尾空白。

本次仅修改`src/data/radar.json`、本报告及`README.md`。未提交、推送、部署或启动服务。
