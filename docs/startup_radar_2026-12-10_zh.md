# Startup Radar 创业机会日报｜2026-12-10

> UTC快照日：**2026-12-10**；公开证据整理截止：**2026-12-10T01:23:37Z**。
> GitHub三窗采于01:21:07Z；Show HN互动采于01:22:04Z；入选Shopify整体评级采于01:21:39Z。其他记录的snapshotAt使用整理截止，不代表内容发布日期，网页可能缓存。
> 本期5款当前产品发布、5个七日内技术项目、10个Trending仓库、5条市场信号、7条需求记录，共32条结构化记录；6个跨源主题、6个未验证机会。

本期优先验证**零件目录搜索回归（71分）**与**库存Flow配置交接（65分）**。研究依据是可以定位的商户主诉及平台边界；没有客户访谈、授权账户样本、订单、收入或付费承诺。库存方向已有原生模板，搜索方向也已有预览与调节能力，必须先确认这些工具之后还剩多少重复工作。[商户搜索主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[库存主诉](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest)、[搜索预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[库存模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)。

## 1. 方法与证据口径

研究前已读取[研究方法](startup_radar_method_zh.md)、原有结构化数据及[12-09报告](startup_radar_2026-12-09_zh.md)。所有机会按照以下100分框架排序，分数用于安排验证，不表示成功率、市场规模或投资回报。拟定的买家、实验规模与验收门槛均是本期提案。

| 维度 | 上限 | 本期使用方式 |
| --- | --- | --- |
| 需求证据 | 30 | 具体、重复、近期且可量化的工作损失；用户提问和作者自述降低评分 |
| 买家清晰度 | 20 | 明确使用者、责任人与拟付款人，仍需实际确认 |
| 跨源共振 | 15 | 区分需求、技术供给、投资观点；同一产品多个页面不算多位客户 |
| 两周可验证性 | 15 | 先人工交付一个有限范围，受环境与样本约束时扣分 |
| 分发路径 | 10 | 可定位前20位潜客的渠道；本期没有外发招募 |
| 防御性 | 10 | 客户签认的规则、样本与版本历史，而非通用模型调用 |

- **观察与推断分开。** 页面列出的产品、窗口值和评论属于观察；产品效果、商户损失和融资完成情况是来源陈述，未被本期独立验证。以下每个主题另列推断，所有机会均为假设。
- **GitHub覆盖Any / Any三窗。** 直接读取页面并确认两个语言标签，得到12/18/17条窗口记录，合计47条、45个去重仓库。窗口Stars不是总Stars，日周月不可相加，也不将与昨日的差值称为净增长。[daily](https://github.com/trending?since=daily)、[weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。
- **PH当前发布不等于UTC当天首次上线。** 五款都出现在本轮首页与产品页的Launching Today；Lenz与Switch本次奖牌标12-09，其余不强加绝对日期。保留功能更新身份，排除Promoted和没有实际内容的祝贺，不保存票数或名次。[当前首页](https://www.producthunt.com/)、[Lenz](https://www.producthunt.com/products/lenz-2)、[Switch](https://www.producthunt.com/products/switch-11)。
- **HN固定七日、选择性采样。** 窗口为2026-12-03T01:21:06Z至2026-12-10T01:21:06Z，API返回1206条匹配，本轮只读取最新100条再选五条；不是完整七日热榜。互动重读于01:22:04Z，投稿时间不等于项目首次发布。[固定七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796260866%2Ccreated_at_i%3C%3D1796865666&hitsPerPage=100)。
- **评论与评级时间分开。** 五条商城记录涉及六名商户，原评论为10-23至11-21；今天采集的整体评级不能把这些主诉变成今日新增事故。另两条PH记录是讨论，未经身份、耗时或经济损失核验。
- **投资与市场口径。** 报道日不等于交割日；Crunchbase为未完结的年内统计，交叠类别不相加；同一中国事件的轮次命名差异保留，不重复计数。YC目录和RFS是供给与观点，未转换成已确认采购。
- **公开只读。** 使用普通公开网页、公共API与公开仓库文件；未登录客户系统、运行项目、访问付费数据库、处理验证码或站点挑战。没有私有客户实验。

## 2. 相比12-09的实质变化

比较基线为[上一期报告](startup_radar_2026-12-09_zh.md)，仅比较两期精选，不宣称所有项目均为首次被本系列发现。

1. **发布5款全部换选。** 由上一期的评测、数据目录和回调等产品，转向引用核查、团队代理协作、流程规则、工作流运行与依赖情报。当前页仍可能处于12-09站点批次，日期口径没有强行对齐UTC。[当前发布榜](https://www.producthunt.com/)。
2. **技术5个全部换选。** 五条投稿从12-09T14:39:19Z至12-10T00:59:23Z，全部晚于上一期01:24:16Z证据截止。新增只读账簿、磁盘消息、Electron分叉、密码清单和CI选择，互动仍只是时点信号。[七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796260866%2Ccreated_at_i%3C%3D1796865666&hitsPerPage=100)。
3. **Trending十选七换。** 保留并重采magnitude、elasticsearch、plannotator；新增7个精选。总窗口记录从昨日53条变为47条，去重从48变为45，是榜单组成变化。逐项仓库和窗口来源见4.3节。
4. **市场4条换选、RFS同版复核。** 全球单笔融资改为12-09行业融资分析，中国换成俐玛精测与默达生物，YC公司换成SPITA Labs；RFS仍为Winter 2027，改看隔离环境AI与实体建设融资。[全球分析](https://news.crunchbase.com/venture/fastest-growing-startup-sectors-funding-frontier-labs-physical-ai-robotics-semiconductors-data/)、[中国工业CT](https://eu.36kr.com/zh/newsflashes/4104863523554825)、[中国药研](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[YC公司](https://www.ycombinator.com/companies/spita-labs)、[RFS](https://www.ycombinator.com/rfs)。
5. **需求7条均重新选取。** 今日聚焦搜索、询价商品与Flow配置，另纳入依赖情报和统计来源讨论；商城主诉并非今天发表。上一期Walmart、套装和订阅等假设没有本轮新增证据，退出今日优先队列，不代表问题已解决。
6. **六个机会按新证据评分。** 最高需求分仍只有18/30；Electron方向仅7/30。没有用资本热度、开源关注或作者演示补足需求缺口。

## 3. 来源覆盖与访问结果

| 来源 | 本期覆盖 | 结果与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 12 / weekly 18 / monthly 17 | 三窗均直接确认Language Any / Spoken Language Any；47条窗口记录、45个去重仓库，精选10个。窗口Stars不能相加，榜单出现不代表采购。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。 |
| [Product Hunt](https://www.producthunt.com/) | 5款当前发布 + 2条讨论记录 | 首页与五个产品页均显示当前发布；Lenz、Switch本次奖牌标12-09。其余不强加绝对日期，排除Promoted，不保存票数排名。与昨日精选五款全部不同。 [Lenz：聊天内核对事实与引文](https://www.producthunt.com/products/lenz-2)、[Switch AI：团队聊天中的代理协作](https://www.producthunt.com/products/switch-11)、[Vevos：流程规则与执行记录](https://www.producthunt.com/products/vevos-ai)、[Whalesync Workflows](https://www.producthunt.com/products/whalesync)、[Fencer Intel](https://www.producthunt.com/products/fencer-intel)。 |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796260866%2Ccreated_at_i%3C%3D1796865666&hitsPerPage=100) | 1206匹配 / 最新100条 / 精选5条 | 固定七日窗口12-03T01:21:06Z至12-10T01:21:06Z。互动重采于01:22:04Z；五条投稿均晚于上一期截止。只读最新100条，不是完整七日热榜。 |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 开发工具分类 + SPITA Labs | 总目录无可读正文；采用官方分类及公司页，确认Winter 2027 / Active。没有遍历全部公司或验证公司客户声明。 [总目录](https://www.ycombinator.com/companies)、[公司页](https://www.ycombinator.com/companies/spita-labs)。 |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027 / 同版复核 | 最新可见版本仍相同，本期换选隔离环境AI及实体建设融资；未当作今天新增或客户预算。 |
| [Crunchbase News](https://news.crunchbase.com/venture/fastest-growing-startup-sectors-funding-frontier-labs-physical-ai-robotics-semiconductors-data/) | 12-09全球行业融资分析 | 读取数据方公开分析；实物AI和基础设施增长为其统计口径，类别交叠、不相加，年内数据非全年终值。未访问付费数据库。 |
| [36氪 / 36氪欧洲站](https://pitchhub.36kr.com/financing-flash) | 12-09两条中国融资 | 俐玛精测与默达生物均为新选；主站快讯仅返回极短不可用正文，欧洲站匿名HTTPS可读。默达轮次存在二手命名差异；分站不是第二独立证据。 [俐玛精测](https://eu.36kr.com/zh/newsflashes/4104863523554825)、[默达生物](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[不同轮次命名](https://www.kangtan.com/company/202612/9890.html)。 |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 无事件纳入 | 网页工具不可读，普通匿名HTTPS一次返回412后停止。没有登录、处理挑战或更换身份，以36氪公开内容补充中国覆盖。 |
| [Shopify App Store](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 4页检查 / 5条精选 / 6名商户 | 检查Flow、Search & Discovery、Translate & Adapt及POS。精选评论原日期10-23至11-21；今天重采评级，未称今日新增投诉。低分筛选不代表总体故障率。 [Flow](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest)、[Translate & Adapt（未选）](https://apps.shopify.com/translate-and-adapt/reviews?ratings%5B%5D=1&sort_by=newest)、[POS（未选）](https://apps.shopify.com/shopify-pos/reviews?ratings%5B%5D=1&sort_by=newest)。 |
| [一手帮助与项目文档](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search) | 搜索、推荐、库存、变量和项目边界 | Shopify已有搜索预览、上下架模板及Sidekick变量能力，推荐条件明确价格门槛。项目README中的未覆盖项与候补状态均保留，未安装执行项目。 [搜索行为](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)、[库存模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)、[变量助手](https://help.shopify.com/en/manual/shopify-flow/getting-started/concepts/variables)、[Electron安全指南](https://www.electronjs.org/docs/latest/tutorial/security)。 |

网页工具无法读取Trending和所试商城页，受限shell最初也无法解析域名。环境允许普通匿名HTTPS后成功读取，这是工具与网络可达性差异；没有更换身份或处理站点挑战。GitHub仓库文件通过连接器的公开路径读取。

IT桔子一次匿名HTTPS返回412后停止。36氪主站两条快讯只给极短、不可用的正文，本期没有将原因推断为某种具体反爬机制；改读同媒体欧洲站现成公开正文，不能算成第二个独立来源。[IT桔子](https://www.itjuzi.com/)、[主站工业CT](https://36kr.com/newsflashes/4104863523554825)、[主站默达](https://36kr.com/newsflashes/4104303873656581)。

YC总目录无可读行，改读官方开发工具分类及公司页。商城另检查Translate & Adapt和POS，但可用候选较旧或近期描述不够具体，未纳入机会评分；商城自动生成的评论摘要未当作用户证据。[分类](https://www.ycombinator.com/companies/industry/developer-tools)、[Translate & Adapt](https://apps.shopify.com/translate-and-adapt/reviews?ratings%5B%5D=1&sort_by=newest)、[POS](https://apps.shopify.com/shopify-pos/reviews?ratings%5B%5D=1&sort_by=newest)。

## 4. 来源快照

编号与JSON一致。项目功能来自一手说明，未安装、运行或复现实验。

### 4.1 当前产品发布

| 记录与直接来源 | 发布口径 | 观察与边界 |
| --- | --- | --- |
| [L1 Lenz：聊天内核对事实与引文](https://www.producthunt.com/products/lenz-2) | 12-10 UTC所见Launching Today；本次奖牌标12-09；第3次发布 | 发布将核查嵌入ChatGPT与Claude；作者区分检查所引页面和另行寻找原始研究。属于厂商能力声明，未验证准确率或原始来源召回率。 |
| [L2 Switch AI：团队聊天中的代理协作](https://www.producthunt.com/products/switch-11) | 12-10 UTC所见Launching Today；本次奖牌标12-09；第2次发布 | 发布将不同代理放入Slack、Teams等共享房间，并提供自托管选项。组织接入、成本和保护能力是供给定位，不代表已验证的权限隔离或采购。 |
| [L3 Vevos：流程规则与执行记录](https://www.producthunt.com/products/vevos-ai) | 12-10 UTC所见Launching Today；第2次发布，未独立确认绝对发布日期 | 作者称先生成流程手册，再供代理执行前检查，并记录检查与人工批准。可导出记录不等于审计认证，仍需确认哪些动作实际经过检查。 |
| [L4 Whalesync Workflows](https://www.producthunt.com/products/whalesync) | 12-10 UTC所见Launching Today；第5次发布，非公司首次上线 | 发布描述代理创建流程、平台按时间或Webhook运行并展示各步骤。原产品另有只读数据副本；建成流程、步骤成功和目标系统状态需要分别验收。 |
| [L5 Fencer Intel](https://www.producthunt.com/products/fencer-intel) | 12-10 UTC首页及产品页均列Launching Today；不保存票数或排名 | 提供按lockfile或SBOM匹配漏洞及利用信息的免费服务。作者确认文本bun.lock和传递依赖支持；重复扫描与订阅是否仍覆盖当前依赖需另行核对。 |

### 4.2 七日内Show HN项目

points/comments统一采于**2026-12-10T01:22:04Z**。帖子与一手项目分别链接，避免把作者定位当作独立社区验证。

| 项目与一手说明 | 投稿UTC；points / comments | 观察与边界 |
| --- | --- | --- |
| [T1 BizBooks Pro MCP](https://news.ycombinator.com/item?id=50831799)；[项目说明](https://github.com/bizbooks-pro/bizbooks-pro-mcp)、[互动API](https://hn.algolia.com/api/v1/items/50831799) | 2026-12-10T00:59:23Z；1 / 0 | README称工具读取一家公司账簿且不写入；读取结果仍进入模型对话。HN标题提到OAuth，而所读README展示API key设置，不据标题认定该鉴权路径已核实。 |
| [T2 Plasmite 2.0](https://news.ycombinator.com/item?id=50830951)；[项目说明](https://github.com/sandover/plasmite)、[互动API](https://hn.algolia.com/api/v1/items/50830951) | 2026-12-09T23:38:48Z；2 / 0 | README描述固定容量的磁盘JSON消息池；满后覆盖旧消息，不提供exactly-once工作队列。UDP可能丢消息且无认证；未采用作者性能数字作实测结论。 |
| [T3 Orbital](https://news.ycombinator.com/item?id=50823913)；[项目说明](https://orbital.ooo/)、[互动API](https://hn.algolia.com/api/v1/items/50823913) | 2026-12-09T15:37:18Z；2 / 0 | 作者描述维护Electron分叉的跨平台构建和上游合并成本；官网仍为Join waitlist。页面构建时长及示例成功状态是演示，不是本期交付或GA证明。 |
| [T4 Torvon/Scan](https://news.ycombinator.com/item?id=50823448)；[项目说明](https://github.com/TorvonHQ/torvon)、[互动API](https://hn.algolia.com/api/v1/items/50823448) | 2026-12-09T15:05:38Z；1 / 0 | README列出支持的源码与密码依赖格式，也明确不分析npm锁文件、运行时等；默认退出0可伴随跳过或部分分析。无发现不能表述为安全或迁移完成。 |
| [T5 Trunk Dynamic CI](https://news.ycombinator.com/item?id=50823127)；[项目说明](https://trunk.io/dynamic-ci)、[互动API](https://hn.algolia.com/api/v1/items/50823127) | 2026-12-09T14:39:19Z；11 / 2 | 作者说明先用Learning模式观察，启用跳过需合并队列在合并前跑全检查。预测节省与实际账单不同；本期不采纳厂商客户节省额或准确率作独立结果。 |

T1所读README展示的鉴权设置与投稿标题并不完全相同，因此本期只确认文档中的只读设计，不确认OAuth上线。T2的持久消息不能当永久归档或恰好一次执行；T4的退出码也不能单独证明覆盖完整。T3仍为候补供给。以上边界影响能否将工具放入客户流程。[T1文档](https://github.com/bizbooks-pro/bizbooks-pro-mcp)、[T2文档](https://github.com/sandover/plasmite)、[T4文档](https://github.com/TorvonHQ/torvon)、[T3官网](https://orbital.ooo/)。

### 4.3 GitHub Trending三窗

以下均为**2026-12-10T01:21:07Z**的窗口Stars，同仓库跨窗只占一条记录。

| 仓库 | 窗口与榜单 | 供给定位及边界 |
| --- | --- | --- |
| [G1 magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | daily +1598 stars；weekly +4609 stars；[daily榜](https://github.com/trending?since=daily)、[weekly榜](https://github.com/trending?since=weekly) | 榜单描述将模型分布于GPU、内存与SSD；日周均出现。硬件适配、速度和实际成本未经本期验证。 |
| [G2 unslothai/unsloth](https://github.com/unslothai/unsloth) | daily +344 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为本地模型运行与训练界面；只表明工具供给，不据此推算付费采用。 |
| [G3 langbot-app/LangBot](https://github.com/langbot-app/LangBot) | daily +265 stars；[daily榜](https://github.com/trending?since=daily) | 榜单列多种即时通信平台及知识库、插件编排；团队聊天接入已有供给，权限控制需单独验证。 |
| [G4 elastic/elasticsearch](https://github.com/elastic/elasticsearch) | daily +202 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为分布式搜索引擎；成熟基础设施受关注不等于商户应更换搜索系统。 |
| [G5 thesysdev/openui](https://github.com/thesysdev/openui) | weekly +6157 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单定位为生成式UI标准；界面生成能力不证明报价流程或商品推荐可以正确成交。 |
| [G6 Infisical/infisical](https://github.com/Infisical/infisical) | weekly +2562 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单定位涵盖密钥、证书、访问和AI代理；属于安全供给，不是漏洞情报订阅有效性的证明。 |
| [G7 jesdga95/basalt](https://github.com/jesdga95/basalt) | weekly +2308 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述针对NVIDIA Blackwell优化；厂商定位不等于本期性能比较，硬件采购不列入低资本MVP。 |
| [G8 backnotprop/plannotator](https://github.com/backnotprop/plannotator) | monthly +7184 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单列计划、批注、审阅与反馈；审阅工具已有供给，仍需业务负责人定义验收标准。 |
| [G9 nightly-labs/openbot](https://github.com/nightly-labs/openbot) | monthly +9066 stars；[monthly榜](https://github.com/trending?since=monthly)、[技术栈文件](https://github.com/nightly-labs/openbot/blob/main/package.json) | 榜单列持久工作区、队列和浏览器控制；公开package.json含Electron及打包工具。未发现其需要维护Electron分叉的证据。 |
| [G10 obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | monthly +6518 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述对Markdown、Bases、JSON Canvas等格式的代理支持；可读取知识库不自动保证数字来源正确。 |

### 4.4 市场与投资

| 记录与来源 | 时间与口径 | 观察及资本门槛 |
| --- | --- | --- |
| [M1 Crunchbase：实物AI与基础设施投资扩张](https://news.crunchbase.com/venture/fastest-growing-startup-sectors-funding-frontier-labs-physical-ai-robotics-semiconductors-data/) | 2026-12-09报道；文中实物AI及AI基础设施融资增幅均超过100% | 这是Crunchbase年内数据的报道口径；行业分类有交叠，不能相加。用于判断资本门槛与供给拥挤，不推导软件小团队已有订单。 **资本门槛：**高；硬件、数据中心和训练资产需要资金与长期交付 |
| [M2 俐玛精测：工业CT融资](https://eu.36kr.com/zh/newsflashes/4104863523554825) | 报道2026-12-09；新一轮数亿元融资 | 正文称相关股权变更已完成工商登记，并有上市公司关联方参与。保留媒体口径；未查验登记原件、客户订单或设备交付。 **资本门槛：**高；设备研发、制造、验证与售后 |
| [M3 默达生物：融资轮次口径需区分](https://eu.36kr.com/zh/newsflashes/4104303873656581) | 报道2026-12-09；36氪称超8000万元A2轮 | 36氪称资金拟用于核心管线申报、临床推进和团队建设。另一个公开媒体称A+，本期按36氪保留A2并标注差异，不拆成两笔融资，也不认定拟开展工作已经完成。 **资本门槛：**高；研发、临床和专业团队超出两周软件验证 |
| [M4 SPITA Labs：可配置的电源与数据背板](https://www.ycombinator.com/companies/spita-labs) | 12-10复核；Winter 2027 / Active | 公司页称通过插卡与软件配置减少机器人原型反复布线、改板，并计划延伸至服务器。公司自述不是独立客户证据，也不是今日新融资。 **资本门槛：**高；硬件试制、兼容验证与量产 |
| [M5 YC Winter 2027：隔离环境AI与实体建设融资](https://www.ycombinator.com/rfs) | 12-10复核；最新可见Winter 2027，同版换选主题 | 本期选AI for the Air-Gapped Economy及Wall Street for the Physical Buildout，分别关注本地部署与硬件建设融资。投资偏好不能替代采购预算，未将其中收益或政策数字作为事实采用。 **资本门槛：**本地部署需专业交付；持有设备、放贷或垫付算力属高资本 |

默达生物的金额、轮次与拟定用途以36氪公开正文为主；另一个公开媒体标A+，保留不同命名而不判断它们是两轮。融资原始法律文件、实际交割及用途执行均未取得。[36氪A2口径](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[另一媒体A+口径](https://www.kangtan.com/company/202612/9890.html)。

### 4.5 具体主诉与市场缺口

| 记录与原始页面 | 原评论及评级口径 | 证据身份与内容 |
| --- | --- | --- |
| [P1 两名商户：搜索返回大量不相关商品](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-21、11-20；Search & Discovery整体2.6 / 518评 | **同平台两名商户具体主诉；未复现。**Van Der Schueren - Bouwen & Wonen与ARTemberaubend.de分别报告不相关结果。官方说明语义理解会扩展匹配且提供预览；没有查询样本，不能认定同一根因或已影响收入。 [原生预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[搜索行为](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)。 |
| [P2 Headset World USA：按零件号搜不到现有商品](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-03；Search & Discovery整体2.6 / 518评 | **单商户重复性自述；实际查询与字段未知。**商户自述多次按零件号搜索无结果。官方支持完整SKU及有限前缀匹配，但零件号是否存在SKU字段未知；不能把任意子串匹配当作原生承诺。 [SKU搜索边界](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)。 |
| [P3 Oceanform：无线上价格的询价商品不能被推荐](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-18；Search & Discovery整体2.6 / 518评 | **单商户主诉 + 官方资格要求。**商户称request-to-quote配置与推荐不兼容。官方明确推荐商品价格须大于零；这是支持范围线索，不等于所有询价应用或其他展示方式都不可用。 [商品推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)。 |
| [P4 Mustard Cats Sports：希望库存归零即可隐藏商品](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-18；Flow整体4.8 / 16176评 | **单商户功能诉求 + 明确原生替代。**商户要求简单开关。官方已有集合条件和库存上下架Flow模板；缺口是配置理解与边界验收的假设，不能写成平台没有功能。 [原生库存隐藏与模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)。 |
| [P5 Baxter Quick Ship：Flow变量难找](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-10-23；Flow整体4.8 / 16176评 | **较旧单商户配置主诉；与P4是相邻问题。**商户具体抱怨变量查找困难，未说明所做流程。官方有变量选择器和Sidekick写Liquid；不能推定其问题来自库存，也不能把生成表达式称为无人覆盖能力。 [变量与Sidekick](https://help.shopify.com/en/manual/shopify-flow/getting-started/concepts/variables)。 |
| [P6 依赖检查的人工成本与情报订阅时效](https://www.producthunt.com/products/fencer-intel) | Daniel显示12h ago；Bruno显示13h ago；保留页面相对时间 | **一条工作成本自述 + 一条边界提问；无账单或事故日志。**Daniel Kapitany自述查lockfile耗时半天；Bruno Bueno询问90天后静默如何辨别。作者说明已有传递依赖检查并建议经常重扫；问题和自述不是已核实的过期事故。 |
| [P7 Artem Fedorovich：报告数字在博客间转载后难找原研究](https://www.producthunt.com/products/lenz-2) | 用户显示6h ago；作者回复3h ago；不换算绝对发布日期 | **具名工作流描述 + 厂商能力回复。**用户描述编写AI搜索统计汇总时的来源风险；作者称引用检查与独立寻找原始研究分开。没有误报率或采购承诺，已有工具可能足够。 |

商城评级是整个应用的本轮显示值，不是筛选后的一星平均分；未从评价分布反算，也未以评论总数计算问题比例。动态评论页没有固定永久归档，用商户名与原日期定位。P6中的90天是用户提问语境，本期没有验证服务的实际过期机制；P7是工作流风险描述，未测出返工率或错误率。

## 5. 六个跨源主题

| 主题 | 证据标签与来源 | 推断 |
| --- | --- | --- |
| 搜索扩展与准确找货是不同验收目标 | **重复商户主诉 + 官方规则 + 技术供给。**P1/P2涉及多余结果和零件号漏召回；G4是现成检索基础设施。商户没有提供原始查询，基础设施热度不验证其根因。 来源：Shopify App Store / Shopify Help Center / GitHub Trending。 | 推断：先建立由商户签认的查询与目标商品样本，分别检查整号、部分号、普通词及前台与预览差异，再决定是否需要替换工具。 [商户主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[搜索边界](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[原生预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[检索供给](https://github.com/elastic/elasticsearch)。 |
| 工作流生成之后仍有配置与交接工作 | **商户配置诉求 + 原生替代 + 新发布。**P4/P5分别是库存操作和变量查找；L3/L4已有流程生成与运行能力。P5并未说自己在做库存，不能将两人当同一故障复现。 来源：Shopify App Store / Shopify Help Center / Product Hunt。 | 推断：机会在一条有边界的流程验收，先试模板和变量助手；记录触发条件、责任人及异常后的处理方法。 [配置主诉](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest)、[模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)、[变量助手](https://help.shopify.com/en/manual/shopify-flow/getting-started/concepts/variables)、[流程规则](https://www.producthunt.com/products/vevos-ai)、[运行供给](https://www.producthunt.com/products/whalesync)。 |
| 安全检查需要报告范围、时效和未检查项 | **用户自述与提问 + 两类技术文档；未复现事故。**P6关心依赖检查和情报静默；T4明确覆盖限制，T5区分暂不运行与合并前检查。密码清单、漏洞情报和CI是不同检查，不能互相替代。 来源：Product Hunt / Show HN / 项目README。 | 推断：有价值的交付可能是一次依赖变更后的可追溯检查回执；无结果、未运行和资料过期应能区分。 [依赖讨论](https://www.producthunt.com/products/fencer-intel)、[扫描范围](https://github.com/TorvonHQ/torvon)、[CI策略](https://trunk.io/dynamic-ci)。 |
| 只读数据、原始引文和结论正确性要分别确认 | **具名工作流描述 + 两类产品供给；需求偏弱。**P7描述数字来源风险，L1提供核查，T1提供账簿读取；L4也有只读副本。公共研究与私有账簿并非同一证据域。 来源：Product Hunt / Show HN。 | 推断：先做公开统计数字的来源卡片；未获得私有数据授权时不能用网上资料确认企业账目，也不把只读能力当准确性保证。 [引文讨论](https://www.producthunt.com/products/lenz-2)、[账簿接口](https://github.com/bizbooks-pro/bizbooks-pro-mcp)、[同步供给](https://www.producthunt.com/products/whalesync)。 |
| 桌面代理供给增加，但升级验收仍需具体补丁 | **作者痛点自述 + Trending源码 + 官方维护要求。**T3面向Electron定制分叉且仍候补；G9确认使用Electron，未确认维护分叉。它是相邻供给样本，不是Orbital客户或外包需求证明。 来源：Show HN / GitHub Trending / Electron官方文档。 | 推断：只为确实持有定制补丁的团队验证一次升级；两周范围必须限于已有构建环境和一个平台。 [作者说明](https://news.ycombinator.com/item?id=50823913)、[候补页](https://orbital.ooo/)、[桌面技术栈](https://github.com/nightly-labs/openbot/blob/main/package.json)、[维护要求](https://www.electronjs.org/docs/latest/tutorial/security)。 |
| 资本向实体研发扩张，小团队应先验证交付环节 | **全球统计 + 中国融资 + YC供给与观点；无采购证据。**M1/M2/M3体现资金进入实体研发，M4/M5涉及硬件原型与融资、隔离部署。研发资金和投资兴趣不等于软件服务订单。 来源：Crunchbase News / 36氪 / YC Company Directory / YC Requests for Startups。 | 推断：暂不经营设备、药物管线或融资资产；若探索相关软件，先由一位实际负责人提供可验收任务与预算。 [全球分析](https://news.crunchbase.com/venture/fastest-growing-startup-sectors-funding-frontier-labs-physical-ai-robotics-semiconductors-data/)、[工业CT](https://eu.36kr.com/zh/newsflashes/4104863523554825)、[研发融资](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[硬件供给](https://www.ycombinator.com/companies/spita-labs)、[投资命题](https://www.ycombinator.com/rfs)。 |

跨源材料支持的是做法、边界或竞争判断。Flow评论与PH工作流产品不是同一批买家；密码扫描不能验证npm依赖；使用Electron的仓库不能直接认定需要内核分叉服务；融资与设备需求更不能代替软件订单。

## 6. 六项机会与100分评分

以下均为待验证假设。两个相邻主诉不自动算同一故障，拟定样本规模也不是已经完成的实验。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 零件目录的搜索回归样本与修复分流 | 18 | 18 | 9 | 14 | 7 | 5 | 71 |
| 02 已有Flow模板的库存可见性配置与交接 | 14 | 18 | 8 | 14 | 7 | 4 | 65 |
| 03 无公开价格商品的人工选配与询价交接 | 12 | 18 | 7 | 13 | 6 | 5 | 61 |
| 04 依赖变更后重新确认情报覆盖与订阅状态 | 11 | 17 | 10 | 12 | 5 | 5 | 60 |
| 05 行业报告数字的原始来源与统计口径卡片 | 10 | 16 | 9 | 13 | 5 | 4 | 57 |
| 06 Electron定制补丁的一次升级验收 | 7 | 16 | 10 | 9 | 5 | 5 | 52 |

### 01 零件目录的搜索回归样本与修复分流 — 71分

为已经收到找货投诉的零件商户，先用固定样本辨别数据、主题与搜索行为问题，交付可复核的修复或支持工单。

**买家假设：**使用者是商品运营与实施人员；拟付款人为维护大量零件号的店主或Shopify服务商。尚无买家承诺。

**窄MVP：**一家店、一个品类、20个商户提供的查询。人工标出应找到的商品和不可接受的结果，用原生预览与真实前台逐项比较；只交付字段修正建议、支持材料和复测清单。

**支持证据与反证：**P1/P2提供三名商户的相邻主诉，但没有实际查询与损失测量。 官方已有预览和搜索语法边界；G4说明检索实现供给成熟，不能据此跳到重建搜索引擎。 [商户证据](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[搜索与SKU边界](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[原生预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[技术供给](https://github.com/elastic/elasticsearch)。

**主要风险：**平台排序实验、第三方主题和不完整字段均可能造成差异；没有可重复问题就无法归因。修复可见性也不自动带来转化提升。

**评分依据：**需求18/30来自三个可定位但未核验的商户；跨源9/15主要增加边界认识；防御5/10取决于经客户确认的目录样本积累。

**两周实验与验收：**两周拟访谈3家零件类商户或服务商，在一家取得20个授权查询。第1周做基线，第2周由商户批准最小配置修改并复测；以处理工时、可复现问题数及下一次付费复测意愿验收。

**停止条件：**不能提供查询和目标商品，或原生配置一次即可解决且没有后续变更时停止；不承诺可控制平台全部排序。

**分发：**从公开Shopify零件目录与实施案例筛20家候选服务商，先询问有无在手找货工单；本期未联系。

**可积累资产：**按品类维护的完整号、部分号、别名和目标商品样本，附客户确认与版本。

**资本门槛：**低；先人工交付，未开展客户试点

### 02 已有Flow模板的库存可见性配置与交接 — 65分

帮助有具体缺货展示规则的店铺，把原生模板配置成店员能理解、能复测、能恢复的流程。

**买家假设：**使用者为店铺运营；拟付款人为已有库存展示困扰的店主或实施商。P4与P5不能视为同一问题的重复证据。

**窄MVP：**一家店、一条规则、一个销售渠道。先试原生库存模板与Sidekick，再用零库存、补货、仅一个变体缺货等授权测试样本核对结果；交付规则说明、变量来源和恢复步骤，由商户启用。

**支持证据与反证：**P4是具体操作诉求，P5是相邻配置困难，后者较旧且未说明业务流程。 官方模板和变量助手已存在；L3/L4仅支持流程交接的实现可能，并不增加商户需求样本。 [商户主诉](https://apps.shopify.com/flow/reviews?ratings%5B%5D=1&sort_by=newest)、[现成模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)、[变量与Sidekick](https://help.shopify.com/en/manual/shopify-flow/getting-started/concepts/variables)、[流程规则供给](https://www.producthunt.com/products/vevos-ai)、[运行供给](https://www.producthunt.com/products/whalesync)。

**主要风险：**免费原生工具和支持服务可能已足够；产品级与变体级规则混淆可能隐藏仍可出售商品，需先在授权测试环境确认。

**评分依据：**需求14/30受两个不同诉求与较旧评论限制；两周14/15因可基于现有功能交付；防御4/10，单次配置容易被替代。

**两周实验与验收：**两周拟找3家有明确规则的店铺，先看现成功能是否满足；在一家完成3类样本，由普通店员依交接单独立重测。争取下一条流程的付费配置，记录支持往返而非预计营收。

**停止条件：**模板或Sidekick已独立解决；没有持续变更；无法获得安全测试环境或明确启用负责人时停止。

**分发：**从公开Shopify库存实施案例筛20家服务商，优先已有运营交接任务者。

**可积累资产：**客户签认的库存边界、样本与操作手册；仅有生成Liquid能力没有壁垒。

**资本门槛：**低；先人工交付，未开展客户试点

### 03 无公开价格商品的人工选配与询价交接 — 61分

在现有询价流程内，验证人工整理的关联商品是否能帮助销售获得更完整的询价材料。

**买家假设：**使用者为工业品或定制商品销售；拟付款人为以询价成交的商户。当前只有Oceanform一条直接主诉，具体行业与预算待访谈确认。

**窄MVP：**一家店、一个产品系列、最多10组商户确认的关联关系。在现有询价页面或手工报价资料中展示关联选项，将选择交给销售；先做可点击样稿及人工跟单，不改原生推荐资格或伪造价格。

**支持证据与反证：**P3与官方推荐资格形成明确边界，尚不能证明商户需要一个新应用。 L4有工作流运行能力，G5有界面生成供给；它们不能证明零价商品能进入原生推荐，也不是询价买家证据。 [商户主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[推荐资格](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)、[工作流供给](https://www.producthunt.com/products/whalesync)、[界面供给](https://github.com/thesysdev/openui)。

**主要风险：**已有主题链接或询价应用可能足够；选配准确性依赖商户专业判断，展示更多商品也可能增加报价负担。

**评分依据：**需求12/30限于单一商户；跨源7/15因第二类来源只是相邻供给；验证13/15依赖已有询价流量，不以演示点击冒充成交。

**两周实验与验收：**两周拟访谈3家询价店铺，在一家整理10组关系并由销售确认；若有真实授权询价，记录缺信息往返是否减少，争取为下一系列付费。无真实询价则实验仍未完成。

**停止条件：**现有应用或人工链接足够、没有询价流量、无法确认搭配，或客户要求用假价格绕过平台资格时停止。

**分发：**从公开询价型Shopify商店与B2B实施案例筛20家候选，先确认现有系统。

**可积累资产：**经商户确认的选配关系、禁配条件和报价所需字段；不依赖通用推荐模型。

**资本门槛：**低；先人工交付，未开展客户试点

### 04 依赖变更后重新确认情报覆盖与订阅状态 — 60分

为同时维护多个客户仓库的小型开发服务商，区分没有匹配漏洞、尚未检查和情报状态未知。

**买家假设：**使用者为维护工程师；拟付款人为承担多个客户应用维护责任的技术负责人。PH自述和提问尚未形成已确认采购。

**窄MVP：**一个团队、最多5个获授权仓库、仅一种lockfile格式。沿用现成扫描服务，记录依赖版本、检查时间、支持格式、订阅状态和处理人；对过期或缺记录给待确认提醒，人工交付一次回执。

**支持证据与反证：**P6反映人工查找成本和对静默的担忧；作者已经提供传递依赖扫描，不能再把扫描当空白。 T4/T5帮助界定未检查与已通过的区别；Torvon不是npm扫描器，CI跳过也不等于漏洞修复验证。 [用户讨论与已有能力](https://www.producthunt.com/products/fencer-intel)、[不同检查的边界](https://github.com/TorvonHQ/torvon)、[CI运行与跳过](https://trunk.io/dynamic-ci)。

**主要风险：**原服务定时重扫即可替代；静默可能有多种原因，本期未确认订阅实际失效机制。扫描范围有限，不能出具安全保证。

**评分依据：**需求11/30因为一条成本自述加一条问题；跨源10/15是检查状态的技术支持；分发5/10，维护负责人仍待定位。

**两周实验与验收：**两周拟访谈3家维护服务商，先尝试已有通知设置。在一家记录一次依赖变更前后及一次模拟检查失败；负责人能否辨别覆盖状态、是否愿为下一周期付费是验收条件。

**停止条件：**原生定时检查与通知足够、没有多仓库维护责任、只能获得未经授权代码，或客户要求保证无漏洞时停止。

**分发：**从公开应用维护案例和安全修复案例筛20家小型开发服务商，不主动探测其系统。

**可积累资产：**仓库到检查范围、版本、责任人和处理记录的对应关系；单纯转发漏洞消息易复制。

**资本门槛：**低；先人工交付，未开展客户试点

### 05 行业报告数字的原始来源与统计口径卡片 — 57分

为定期发布行业报告的小型咨询或内容团队，验证来源卡片能否减少编辑返工与读者质疑。

**买家假设：**使用者为研究员和编辑；拟付款人为承担对外报告责任的负责人。尚未证明其愿意单独购买来源核对服务。

**窄MVP：**一份公开材料报告、最多20个关键数字。人工建立原始研究URL、发表时间、统计区间、口径和引用位置；找不到原始证据时标未知，由编辑决定删改，先用现成核查工具辅助。

**支持证据与反证：**P7提出来源追溯风险，L1已经有相关能力；这是增量人工核对假设。 M3在本轮确实出现A2与A+命名差异，说明需保留口径；它是研究者观察，不是第二位付费客户。 [用户场景与现成核查](https://www.producthunt.com/products/lenz-2)、[36氪口径](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[另一公开媒体口径](https://www.kangtan.com/company/202612/9890.html)。

**主要风险：**原始研究可能不可公开获取；多个模型一致不保证正确，现成工具可能已满足需求。不能把不同轮次名称擅自归一或把转载当独立证据。

**评分依据：**需求10/30是一名用户的流程风险描述；跨源9/15有实际口径差异但不是重复需求；防御4/10取决于长期维护领域口径。

**两周实验与验收：**两周拟找3个持续发布行业报告的团队，在一家获授权后整理20个数字；由编辑盲看原稿与来源卡片，记录更正、未决项和复核时间，争取下一期付费复核。

**停止条件：**没有持续发布、原生工具已足够、证据仅在无法获授权的付费墙内，或没有能裁定措辞的编辑时停止。

**分发：**从公开行业通讯和研究栏目筛20家持续发布团队；只研究公开联系方式，本期未外发。

**可积累资产：**经编辑确认的指标定义、原始来源与版本历史；通用事实检查壳没有壁垒。

**资本门槛：**低；先人工交付，未开展客户试点

### 06 Electron定制补丁的一次升级验收 — 52分

只为已有定制Electron补丁和构建环境的团队，核对一次上游升级后该补丁是否仍满足原来的应用需求。

**买家假设：**使用者为桌面端工程师；拟付款人为确实维护Electron分叉的产品负责人。当前只有工具作者痛点叙述，未取得独立客户证据。

**窄MVP：**一个补丁、一个操作系统、一对版本。利用客户已有CI与合法授权代码，形成补丁意图、变化点及少量关键应用行为的回归清单；只提供验收记录，不承接全平台构建托管。

**支持证据与反证：**T3作者描述分叉维护成本，官网仍候补；页面演示不构成可交付承诺。 G9源码证实Electron应用供给，未证明其持有内核分叉；官方维护建议提供更新动因，并不证明外包需求。 [作者自述](https://news.ycombinator.com/item?id=50823913)、[候补产品](https://orbital.ooo/)、[相邻应用源码](https://github.com/nightly-labs/openbot/blob/main/package.json)、[官方维护要求](https://www.electronjs.org/docs/latest/tutorial/security)、[CI供给](https://trunk.io/dynamic-ci)。

**主要风险：**自有CI或Orbital等工具可能足够；Chromium/Electron原生构建耗时和环境复杂度可能超过两周，必须先拿到可用构建。

**评分依据：**需求7/30只来自作者经验；跨源10/15支持维护场景但没有采购验证；两周9/15因构建与原生回归成本不确定。

**两周实验与验收：**两周拟访谈3个已维护定制分叉的团队。先验证其中一家能提供已有构建与补丁意图，再做单平台版本对比；以是否发现客户认可的回归、节省复核工时及一次付费验收评价。

**停止条件：**团队没有定制补丁、构建无法在约定预算内完成、现有CI已覆盖，或要求先承担全平台长期SLA时停止。

**分发：**从公开Electron分叉维护与升级案例筛20个有明确负责人团队；不把Trending仓库直接视为客户。

**可积累资产：**客户确认的补丁意图、平台行为与历次升级例外；通用构建流水线竞争充分。

**资本门槛：**有限验收可低资本；承担多平台构建集群与持续支持需额外算力和人员，不纳入本MVP。

## 7. 拒绝、拥挤与暂不推进方向

- **泛化代理平台或聊天入口。** 当前发布和Trending已展示大量协作与工作区供给；本期没有新的独立购买理由支持再做通用入口。[Switch](https://www.producthunt.com/products/switch-11)、[LangBot](https://github.com/langbot-app/LangBot)、[Openbot](https://github.com/nightly-labs/openbot)。
- **另造Flow生成器或通用漏洞订阅。** 模板、Sidekick、工作流运行与免费依赖扫描都已有供给。先验证配置交接、覆盖变化或责任人是否仍需人工服务。[变量助手](https://help.shopify.com/en/manual/shopify-flow/getting-started/concepts/variables)、[库存模板](https://help.shopify.com/en/manual/inventory-and-locations/setup/hide-out-of-stock)、[Whalesync](https://www.producthunt.com/products/whalesync)、[Fencer](https://www.producthunt.com/products/fencer-intel)。
- **靠虚构价格让询价商品进入推荐。** 平台资格是明确边界，研究应围绕已有询价流程内的展示与交接。[官方推荐要求](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)。
- **把相似词搜索直接升级为新搜索引擎。** 先拿到查询、目标商品与前台结果；没有可重复问题前，不主张更换基础设施或承诺增加销售。[原生排查](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[预览与调节](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)。
- **把模型一致、绿色CI或空扫描报告当最终正确。** 这些只是不同检查的输出。公开文档已表明覆盖和执行边界，客户验收仍需指向实际业务对象。[核查供给](https://www.producthunt.com/products/lenz-2)、[扫描边界](https://github.com/TorvonHQ/torvon)、[CI供给](https://trunk.io/dynamic-ci)。
- **自营工业CT、药物研发、硬件融资资产或多平台构建集群。** 本期资本信号不能支持小团队两周启动这些方向；机会06也只保留利用现有环境的有限验收。[工业CT](https://eu.36kr.com/zh/newsflashes/4104863523554825)、[药研融资](https://eu.36kr.com/zh/newsflashes/4104303873656581)、[硬件公司](https://www.ycombinator.com/companies/spita-labs)、[实体融资命题](https://www.ycombinator.com/rfs)、[构建供给](https://orbital.ooo/)。

## 8. 下一步实验

本期没有联系商户、发送外部消息、读取私人日志、连接客户系统或运行付费实验。以下是下一阶段建议：

1. **第1—3天筛在手任务。** 优先找已有搜索投诉或库存规则的负责人；让对方展示现成配置和具体失败样本。其他方向分别要求真实询价、维护责任、待发布报告或定制补丁。
2. **第4—7天先人工交付。** 每个试点只保留一个业务范围；搜索用商户裁定的结果集，库存用状态与恢复步骤，询价用销售确认的关联关系，其余用相应负责人认可的证据记录。
3. **第8—14天测重复需求与支付。** 记录客户确认的错误、支持往返与实际操作时间，争取下一次付费交付；没有真实任务时标未完成，不以Demo、点赞或意向替代。
4. **先比较原生替代。** 免费模板、搜索预览、变量助手、扫描服务与现有CI足够时停止开发。六项都保留各自停止条件，不要求全部继续。
5. **限制成本。** Electron方向先确认已有构建和预算；其他实验不先购硬件、持有融资资产或承诺长期SLA。两周后的需求分只随客户确认材料与真实付款更新。

## 9. 局限与待确认项

这是选择性公开快照，来源并非同时更新。GitHub是滚动榜；PH五款是当前页面所见，不能统一写成12-10首次发布；HN仅查看七日匹配中的最新100条；YC目录只检查一个分类与一家公司。Stars、票数、融资与评论都不是需求、留存或收入证明。

商城样本集中在一星筛选，有选择偏差，原日期也较今天更早；没有重现任一商户配置。搜索语义扩展、SKU字段、主题或第三方应用之间的关系仍未知。库存变量抱怨不一定与缺货规则有关，询价主诉也不能推导全部应用均不支持该模式。

PH用户与作者材料可能相关，无法核实其独立性与工作耗时。来源检查产品、只读账簿工具与密码扫描的效果均未测试。自述成本、候补页示例、厂商节省额和基准不作为本期已验证结果。

中国融资两条来自同一媒体体系；其中一条存在不同媒体轮次命名，未获得法律文件消歧。全球统计存在类别重叠，RFS复核不是新版本。IT桔子受限、YC总目录不可读等缺口均保留，没有通过补造数据填平。

## 10. 本地校验

已执行用户指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 6 opportunities, 6 themes, 32 dataset rows`。

补充检查通过：评分维度上限与加总正确、按分数降序；32个记录ID唯一并与报告标题和链接对应；五个HN帖子均在固定604800秒窗口内且晚于上一期截止；十个GitHub精选的窗口值逐项匹配本轮公开页面。

README只在报告列表顶部新增本期链接，其余内容逐字保留。文件范围检查确认仅修改`src/data/radar.json`、本报告和`README.md`；`git diff --check`通过。未提交、推送、部署或启动服务。结构与一致性校验不证明市场需求、厂商效果或融资交割。
