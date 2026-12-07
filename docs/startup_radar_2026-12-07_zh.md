# Startup Radar 创业机会日报｜2026-12-07

> UTC快照日：**2026-12-07**；证据整理截止：**2026-12-07T01:23:43Z**。GitHub三窗取样：**2026-12-07T01:20:26Z**；Show HN互动取样：**2026-12-07T01:21:40Z**；商城评级分三批采于**01:21:02Z、01:21:22Z、01:22:21Z**。
> 本期5款当前发布、5个七日内技术项目、10个Trending仓库、5条市场信号、6条主诉或功能缺口，共31条结构化记录；6个跨源主题、5个未验证机会。商城4条记录涉及5名商户，另2条PH记录是用户提问，不是7位已验证买家。

本期先验证**店铺搜索固定查询验收（66分）**，其次是**邮件改版素材交接（59分）**。前者有两名商户描述不相关结果，后者只有一名商户的草稿损失自述；都没有本期复现、付款或收入证据。[搜索评论](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[邮件评论](https://apps.shopify.com/shopify-messaging/reviews?ratings%5B%5D=1&sort_by=newest)。

原生能力明显收窄了空间：Shopify已有搜索预览、模板复制和自定义代码。候选价值只能来自客户仍然需要的验收与交接；不能因一条差评再造搜索引擎或邮件编辑器。[搜索规则](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[模板能力](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[Custom Liquid](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid)。

## 1. 方法与证据口径

研究前读取了[研究方法](startup_radar_method_zh.md)、现有[结构化数据](../src/data/radar.json)和最新的[12-06报告](startup_radar_2026-12-06_zh.md)。本期只更新指定数据、当日报告和README入口。

评分沿用100分六维：需求证据30、买家清晰度20、跨源共振15、两周可验证性15、分发路径10、防御性10。分数是研究优先级，不是成功率、TAM或投资建议。本期最高需求分18/30；所有买家画像、样本数量、前20位潜客和两周实验均为提案，尚未访谈或执行。

- **事实层次**：榜单出现、评论内容、公司目录和公开规则属于可观察记录；厂商能力、客户损失及融资完成属于各自来源的陈述，未做独立运行、账单或交割核验；商业价值和MVP属于本报告推断。
- **GitHub**：Language Any / Spoken Language Any，读取daily、weekly、monthly。三窗12/15/17条，共44条窗口记录、37个去重仓库，精选10个。窗口Stars不是总Stars，日周月不能相加；跨日窗口差值也不等于净新增。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
- **Product Hunt**：以12-07 UTC读取时的Launching Today为当前发布批次，排除Promoted。Ultramock与PandaProbe页面奖牌写2026-12-06，且均为既有产品更新；其他产品不推断首次上线日期。不保留榜单票数或排名，较早作者留言不当作今天新发布。[榜单](https://www.producthunt.com/)、[Ultramock](https://www.producthunt.com/products/ultramock)、[PandaProbe](https://www.producthunt.com/products/pandaprobe)。
- **Show HN**：固定窗口为2026-11-30T01:20:25Z至2026-12-07T01:20:25Z；公共API匹配1179条，读取按时间排序的最新100条，精选5条。它不是七日完整排名，互动值仅代表01:21:40Z快照，投稿时间也不是首版日期。[固定七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796001625%2Ccreated_at_i%3C%3D1796606425&hitsPerPage=100)。
- **市场**：Crunchbase采用12-04公开全球biotech报道，并非全行业市场总额；中国两条为12-06媒体披露，报道日期不等于交割日。YC目录是当前状态，RFS仍为Winter 2027同版复核，不能称今天的新催化剂。[全球样本](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/)、[鹿明](https://eu.36kr.com/zh/newsflashes/4100224523305984)、[蓝戒](https://eu.36kr.com/zh/newsflashes/4100224047990020)、[YC公司](https://www.ycombinator.com/companies/hue)、[RFS](https://www.ycombinator.com/rfs)。
- **需求**：商城低分筛选有选择偏差。精选评论发表于11-14至11-21，今天重新读取不代表今天新发；整体评级为应用评分，评论数来自同页各星级计数合计，未以简单加权平均重算评级。PH提问不代表真实故障或购买承诺。
- **低置信度讨论**：SixWings的Kai Milstein、Sagar Ludhiyani及Spyfolio的部分留言带平台“Likely AI”标记。标记本身不证明内容真假，但本期不把这些留言计作独立需求，也不采用其中价格、客户规模或重复实验数字。[SixWings讨论](https://www.producthunt.com/products/sixwings)、[Spyfolio讨论](https://www.producthunt.com/products/spyfolio)。
- **访问方式**：只读公开页面、公共API和公开仓库，没有登录、注册、发送邮件、运行外部项目或绕过访问控制。snapshotAt表示取样或整理截止，网页可能缓存，不能保证不同来源同步更新。

## 2. 相比12-06的实质变化

1. **当前发布五款全部换选**：本期为团队代理工作区、营销素材、规则回放、计费比较和GEO服务。上一期的安全、密码、清理和ASO产品不再列入当前精选。[今日所见批次](https://www.producthunt.com/)。
2. **技术社区五个全部换选**：本期投稿均晚于上一期证据截止，主题转为设备观测、本地文件、邮件接入、存储盘点和HTTP投递。所选互动仅1—4 points、0—1 comments，不能称为社区共识。[查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796001625%2Ccreated_at_i%3C%3D1796606425&hitsPerPage=100)。
3. **Trending十选六换**：保留omlx、Infisical、chrome-devtools-mcp、plannotator并重读窗口值；新增Strata、wacrm、autoclip、crossdesk、ffmpeg-skill和obsidian-skills。本次与上次都是44条窗口记录、37个去重仓库，但日/周/月分布由14/13/17变为12/15/17；数量相同不代表内容相同。[日](https://github.com/trending?since=daily)、[周](https://github.com/trending?since=weekly)、[月](https://github.com/trending?since=monthly)。
4. **市场四条换选、一条同版重读**：全球biotech报道替换美国大额融资周报；两条中国融资换为鹿明和蓝戒；YC公司换为Hue。RFS仍是Winter 2027，本期改看隔离环境与模型运营议题，未将同版内容包装为新发布。[全球](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/)、[鹿明](https://eu.36kr.com/zh/newsflashes/4100224523305984)、[蓝戒](https://eu.36kr.com/zh/newsflashes/4100224047990020)、[Hue](https://www.ycombinator.com/companies/hue)、[RFS](https://www.ycombinator.com/rfs)。
5. **六条痛点记录全部不同于上一期精选**：回到搜索相关性，新增询价推荐资格、连接重授权、邮件草稿、计费来源和规则审核。本轮重读11月商城评论，不宣称这些问题是历史首次发现，也没有证据表明昨天至今天发生恶化。
6. **机会重新排序**：上一期订阅交接、组合订单、开发资源、密码资产和库存配置没有本轮新增买家证据，退出本期精选，不表示问题解决。搜索方向重新入选是本次主诉、官方规则和工具供给的组合判断；仍须先复现。邮件方向因原生复制及HTML反证降为有限交接实验。

## 3. 来源覆盖与访问限制

| 来源 | 覆盖 | 观察与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 12 / weekly 15 / monthly 17 | Language Any / Spoken Language Any；44条窗口记录、37个去重仓库，精选10个，较上一期换选6个。网页工具不可读，普通匿名HTTPS三窗均200；Stars只反映各窗口关注，不能相加或视为采购。 |
| [Product Hunt](https://www.producthunt.com/) | 当前Launching Today / 精选5款 | 当前榜及5个产品页均已读，排除Promoted。五款均不同于12-06精选；Ultramock与PandaProbe页面明确标12-06站点批次，其余不推断UTC首次上线日。部分留言带Likely AI标记，未作为独立需求。 |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796001625%2Ccreated_at_i%3C%3D1796606425&hitsPerPage=100) | 1179匹配 / 最新100条 / 精选5个 | 固定七日窗口2026-11-30T01:20:25Z至12-07T01:20:25Z；只取最新100条，非完整七日热榜。精选投稿在12-06/07，互动于01:21:40Z重读；1—4 points、0—1 comments，不能称广泛采用。 |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 开发工具分类 + Hue | 总目录无可读正文；官方开发工具分类和Hue公司页可读。Hue为Fall 2026 / Active，定位是带工具、数据和状态的代理评测；公司自述不当作独立客户或营收证据。 |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027 / 同版复核 | 最新可见仍为Winter 2027。本期关注AI for the Air-Gapped Economy和Own Your Intelligence；属于投资方观点，未发现新版本，不引用政策、市场规模或性能宣传作为独立事实。 |
| [Crunchbase News](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/) | 12-04全球生物科技融资报道 | 改读全球biotech样本：截至报道时2026年融资逾450亿美元，其中AI与biotech交叉企业约150亿美元。金额集中与交易数走弱并存；不是所有行业总额，也不是12-07当日融资。 |
| [36氪 / 36氪欧洲站](https://pitchhub.36kr.com/financing-flash) | 12-06两条中国融资消息 | 鹿明机器人和蓝戒科技均为本期新选。融资列表可读，主站两条快讯及长文无实质正文，使用同一媒体欧洲站公开快讯确认日期和措辞；未验证交割、出货或客户订单。 |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 未纳入事件 | 网页工具不可读；一次普通匿名HTTPS请求返回412后停止。未登录、解挑战或改变身份，改用36氪公开消息补充中国覆盖。 |
| [Shopify App Store](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 7款正式评论页 / 精选4类主诉 | 检查Search & Discovery、Forms、Digital Downloads、Collabs、Google & YouTube、Facebook & Instagram、Messaging。精选4条记录涉及5位商户，评论日期11-14至11-21；不用AI摘要。Email旧路径404后经公开搜索找到Messaging。 |
| [一手产品讨论与官方文档](https://www.producthunt.com/products/spyfolio) | 2条PH缺口 / 4份Shopify规则 | 保留Markus Palm对计费文档覆盖的提问，以及Leo Heo对规则发布前查看的提问；都不代表采购承诺。原生搜索预览、推荐价格条件、模板复制和Custom Liquid收窄了新产品空间。 |

GitHub及商城的网页工具不可读，受限shell最初无法解析域名；经环境许可进行普通匿名HTTPS后成功。此处是工具和环境限制，不是站点封禁。GitHub三窗都明确显示两个Any。公开仓库README经GitHub工具读取；初始README路由不受工具支持，改用其支持的公开raw路径，未使用私有仓库内容。

IT桔子的一次匿名请求返回412后停止。没有处理挑战或换身份。YC总目录无可读正文，改用官方开发工具分类和Hue公司页；不声称覆盖完整YC组合。[IT桔子](https://www.itjuzi.com/)、[总目录](https://www.ycombinator.com/companies)、[分类](https://www.ycombinator.com/companies/industry/developer-tools)。

36氪主站两条快讯和对应长文没有实质正文；融资列表与36氪欧洲站快讯可读，保留同一媒体的公开口径，不把搜索到的聚合站再算独立融资证据。[鹿明主站](https://36kr.com/newsflashes/4100224523305984)、[鹿明长文](https://36kr.com/p/4097714827166729)、[蓝戒主站](https://36kr.com/newsflashes/4100224047990020)、[蓝戒长文](https://36kr.com/p/4099771664581636)、[融资列表](https://pitchhub.36kr.com/financing-flash)。

商城另查Forms、Digital Downloads、Collabs和Facebook & Instagram。前两者近期低分较旧或无具体文字，Facebook最新数条多为笼统或无文字；Collabs有具体旧主诉，但不再重复纳入。本轮按具体程度与日期筛选，不能由未纳入推断应用质量。[Forms](https://apps.shopify.com/shopify-forms/reviews?ratings%5B%5D=1&sort_by=newest)、[Digital Downloads](https://apps.shopify.com/digital-downloads/reviews?ratings%5B%5D=1&sort_by=newest)、[Collabs](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest)、[Facebook & Instagram](https://apps.shopify.com/facebook/reviews?ratings%5B%5D=1&sort_by=newest)。

原先尝试shopify-email路径返回404，公开搜索确认正式slug为shopify-messaging后读取；推荐规则也经官方重定向确认正式页面。这些路径问题不记作访问控制，未规避任何限制。[Messaging正式页](https://apps.shopify.com/shopify-messaging/reviews?ratings%5B%5D=1&sort_by=newest)、[推荐规则正式页](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)。

## 4. 来源快照

编号与JSON对应。所有外部工具功能均为作者说明，本期只读资料，没有安装、发送样本或连接生产系统。

### 4.1 当前产品发布

| 项目 | 发布口径 | 观察与边界 |
| --- | --- | --- |
| [L1 Mira](https://www.producthunt.com/products/mirasim) | 12-07 UTC所见Launching Today；不等同UTC当日首次上线 | 作者定位为多代理分流、跨会话交接与团队共享工作区。已有此类供给会挤压通用会话看板；不采用厂商折扣、节省金额和产出倍数宣传。 |
| [L2 Ultramock V3](https://www.producthunt.com/products/ultramock) | 12-07读取；页面奖牌日期2026-12-06；既有产品更新 | 作者发布新版浏览器3D样机与动效编辑，并提供MCP接入。可作为现成素材工具；没有邮件草稿恢复能力的证据，未测试导出效果。 |
| [L3 PandaProbe](https://www.producthunt.com/products/pandaprobe) | 12-07读取；页面奖牌日期2026-12-06；第二次发布 | 作者称代理提出规则修订、由回放检查决定是否采用；在回复中明确目前没有人工发布前审批。自动校验与人工批准是不同能力，不把其基准结果当生产安全保证。 |
| [L4 Spyfolio](https://www.producthunt.com/products/spyfolio) | 12-07 UTC所见Launching Today；厂商称每48小时发更新邮件 | 比较公开套餐、限额与功能；作者承认帮助文档和更新日志是否进入定期邮件尚未核实。记录功能未知，不把待测试回复改写成已经支持或确定缺失。 |
| [L5 SixWings](https://www.producthunt.com/products/sixwings) | 12-07 UTC所见Launching Today；不等同UTC当日首次上线 | 定位为代理商提供客户资料、AI回答来源和行动清单。作者将获客审计称为单次快照；本期不使用带Likely AI标记留言中的价格数字或排名经历作独立证据。 |

### 4.2 七日内Show HN项目

下表points/comments统一采于2026-12-07T01:21:40Z。项目文档读取没有刷新并混用这些数值。

| 项目与一手说明 | 投稿UTC；points / comments | 观察与边界 |
| --- | --- | --- |
| [T1 MakerMon](https://news.ycombinator.com/item?id=50789700)；[项目说明](https://github.com/xorl/makermon) | 2026-12-07T01:00:44Z；1 / 0 | README描述打印机与CNC状态、通知和历史；同时含机器控制，不能当成纯只读监控软件。作者明确主机睡眠时不运行，部分CNC完工判断为状态启发式；未连接设备验证。 |
| [T2 FileForge](https://news.ycombinator.com/item?id=50789406)；[项目说明](https://github.com/andronaft/FileForge) | 2026-12-07T00:24:20Z；4 / 0 | README定位为浏览器内图片、PDF及CSV/JSON工具，并提供图像差异比较。作者称文件不上传；本期没有网络或隐私审计，也不以工具数量证明需求。 |
| [T3 MailWebhook](https://news.ycombinator.com/item?id=50784892)；[项目说明](https://www.mailwebhook.com/email-to-webhook) | 2026-12-06T16:06:36Z；2 / 0 | 作者自述为账单及市场通知重复写解析代码；官方页已有映射、签名、投递历史和重放。现成工具是直接替代，机会只能来自客户特定数据验收；没有发送测试邮件。 |
| [T4 Varve](https://news.ycombinator.com/item?id=50784808)；[项目说明](https://github.com/varveio/varve) | 2026-12-06T15:56:19Z；1 / 1 | README说明读取对象名及元数据，支持保存清单和本地继承标签。费用是标价估算，团队权限及生命周期计划仍在路线图；不能把估算当账单或已实现节省。 |
| [T5 Stafett](https://news.ycombinator.com/item?id=50783813)；[项目说明](https://stafett.dev/) | 2026-12-06T13:53:51Z；1 / 0 | 作者标为pre-alpha；202只表示存储成功，至少一次投递需要去重。官网说明没有入队鉴权、不能保证顺序或与业务事务原子提交；仅作技术观察，未部署。 |

T3、T5的帖子都包含作者自身动机，不当作两个外部采购案例。Stafett明确是pre-alpha，且没有入队鉴权；它的公开页面还列出事务原子性与顺序限制。报告引用这些边界，不建议照抄到生产。[MailWebhook投稿](https://news.ycombinator.com/item?id=50784892)、[Stafett投稿](https://news.ycombinator.com/item?id=50783813)、[Stafett限制](https://stafett.dev/)。

### 4.3 GitHub三窗精选

均为2026-12-07T01:20:26Z的Any / Any页面记录；这里只存窗口增量，不存总Stars。

| 仓库 | 窗口及来源 | 供给定位与边界 |
| --- | --- | --- |
| [G1 Niko1221/Strata](https://github.com/Niko1221/Strata) | daily +1170 stars；[daily榜](https://github.com/trending?since=daily) | 榜单自述支持多类消费硬件的推理安装；未核验兼容性与性能，不能把关注度当企业部署。 |
| [G2 jundot/omlx](https://github.com/jundot/omlx) | daily +306 stars；[daily榜](https://github.com/trending?since=daily) | 作者定位为Apple Silicon推理与缓存服务；本期重新读取日窗，不沿用上期81的值。资源能力不是数据治理或采购证据。 |
| [G3 Infisical/infisical](https://github.com/Infisical/infisical) | daily +702 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位覆盖密钥、证书及代理访问。已有基础设施供给，不能替平台解决所有连接授权问题。 |
| [G4 ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | daily +405 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为编码代理提供浏览器调试；可作为授权页面验收工具，业务相关性仍需商户定义。 |
| [G5 ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | daily +357 stars；[daily榜](https://github.com/trending?since=daily) | 榜单描述共享收件箱、联系人和销售流程模板。属于现成竞争供给；未验证平台授权方式或生产可靠性。 |
| [G6 zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | weekly +4162 stars；[weekly榜](https://github.com/trending?since=weekly) | 作者定位为本地长视频剪辑及MCP工具；素材生成已有开源替代，不证明自动发布、传播或转化效果。 |
| [G7 kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | weekly +2822 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述跨平台远程桌面及Web访问。是远程操作供给，不证明能可靠观测工厂设备，更不能替代设备安全控制。 |
| [G8 backnotprop/plannotator](https://github.com/backnotprop/plannotator) | monthly +6904 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单包含计划、批注和团队反馈。可参考人的复核流程，但未证明可以拦截PandaProbe的自动规则发布。 |
| [G9 kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | monthly +10064 stars；[monthly榜](https://github.com/trending?since=monthly) | 作者描述通过工具契约和MCP进行本地剪辑、字幕及平台导出；不采纳功能数量或效果作为本期测试结果。 |
| [G10 obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | monthly +5952 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单定位为代理处理Obsidian及开放格式。适合参考证据记录方式，通用笔记工具本身不是计费条款监测壁垒。 |

### 4.4 市场与投资信号

| 信号 | 时间与量级 | 观察；资本门槛 |
| --- | --- | --- |
| [M1 全球生物科技融资上升但更集中](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/) | 报道2026-12-04；2026年至报道时逾450亿美元，AI交叉企业约150亿美元 | 文章称全球生物科技融资达到四年高点，同时交易笔数趋向多年低位；不能把大额融资外推为小团队预算，未读取付费底层数据库。 资本门槛：药物研发与实验平台高资本；不能由融资总量直接推出轻量软件订单。 |
| [M2 鹿明机器人：技能系统与本体量产](https://eu.36kr.com/zh/newsflashes/4100224523305984) | 报道2026-12-06；数亿元A+轮 | 公开快讯称资金用于技能生产系统、本体量产和新产品。只保留此次报道口径，不与其他历史轮次合并；未核实交割、订单或部署规模。 资本门槛：高；本体研发、量产与产业落地不属于两周软件MVP。 |
| [M3 蓝戒科技 Riingvo：智能穿戴研发与产能](https://eu.36kr.com/zh/newsflashes/4100224047990020) | 报道2026-12-06；千万级别天使轮；投资方希扬资本 | 资金用途涉及研发、产能升级、AI能力和品牌。页面未给精确币种与金额，因此保留千万级别原口径；不推断销量、健康效果或订阅收入。 资本门槛：中高；供应链、硬件交付和持续验证。 |
| [M4 Hue：带状态的代理评测环境](https://www.ycombinator.com/companies/hue) | 12-07复核；Fall 2026 / Active | 公司页定位为保留真实运行工具、数据和状态的可重复测试。是评测供给和竞争线索，没有把Active、团队履历或演示当营收证据。 资本门槛：单流程评测服务可低资本；完整多应用模拟基础设施需持续研发。 |
| [M5 YC Winter 2027：隔离环境与自有模型运营](https://www.ycombinator.com/rfs) | 12-07复核；Winter 2027，与上期同版 | AI for the Air-Gapped Economy和Own Your Intelligence强调本地部署、工作流评测与专有数据。仅为投资命题，本期未发现新增客户或新版本。 资本门槛：单流程集成可小范围验证；模型研发、硬件和大规模隔离部署为中高资本。 |

资本报道、YC投资命题和目录Active均不构成留存、收入或软件采购证据。鹿明只按本次A+报道记载，不自行调和其他历史轮次；蓝戒原文未给精确币种与金额，不补造。中国消息的网页时间保留来源日期，不擅自换算为UTC交割时间。

### 4.5 客户主诉与具体功能边界

| 主诉 / 缺口 | 评论日期与本轮评级 | 证据身份及反证 |
| --- | --- | --- |
| [P1 两位商户：搜索结果混入不相关商品](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-20/21；Search & Discovery整体2.6 / 517评 | 两位具名商户主诉；未复现。Van Der Schueren与ARTemberaubend.de分别描述不相关商品大量出现。两条同平台反馈不等于故障率；没有查询样本、主题配置或销量数据，根因未确认。 [原生预览及限制](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior) |
| [P2 Oceanform：无在线价格的询价商品不能推荐](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-18；Search & Discovery整体2.6 / 517评 | 单商户主诉 + 官方资格规则。商户称request-to-quote设置下无价格商品不能进入推荐。官方当前要求推荐商品价格高于0；这是明确的工作流适配边界，不宜直接判定为Bug或伪填价格绕过。 [推荐资格](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations) |
| [P3 Bio Moon：连接权限需要反复确认](https://apps.shopify.com/google/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-14；Google & YouTube整体4.5 / 5667评 | 单商户接入主诉；技术归因未核实。商户把重复确认归因于access token过期。没有日志支持其根因判断，可能涉及正常授权生命周期；只记录维护负担，不承诺绕过重新授权。 |
| [P4 Wear With Cashmere：邮件草稿丢失与编辑限制](https://apps.shopify.com/shopify-messaging/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-16；Messaging整体4.8 / 5001评 | 单商户损失自述 + 明确原生反证。商户自述投入4小时的邮件丢失，并抱怨布局和HTML编辑。官方已有自动保存、模板复制和Custom Liquid；不能把主诉转成全平台没有HTML能力，丢失原因与工时未独立核实。 [模板保存与复制](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[自定义代码](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid) |
| [P5 Markus Palm：计费监测是否覆盖帮助页与更新日志](https://www.producthunt.com/products/spyfolio) | 留言显示14h ago；不换算精确发布日期 | 具名提问 + 作者未验证项；无付费或损失证据。具名留言询问定期邮件能否覆盖帮助文档与更新日志；作者承认尚未验证。只记录具体工作流问题，不将留言举例的第三方调价事件写成核实事实，也不计同页Likely AI回复为新增买家。 |
| [P6 Leo Heo：希望规则发布前查看新旧内容](https://www.producthunt.com/products/pandaprobe) | 留言显示11h ago；作者回复7h ago | 用户提问 + 作者声明的缺口；未实测。用户询问能否在发布前比较规则；作者明确当前通过回放校验后自动发布，没有人工审批步骤。是具体功能边界和提问，不代表已发生生产事故或采购需求。 |

P1涉及两名商户，P2、P3、P4各一名，共五名；P5与P6只算提问者。评级时间：Search & Discovery为01:21:02Z，Google & YouTube为01:21:22Z，Messaging为01:22:21Z。整体评分未按各星级比例重算；各星级计数相加分别为517、5667、5001，皆来自对应评论页。

P4关于HTML的抱怨与当前官方能力不同；官方还说明更换活动模板会删除旧模板内容，但没有证据证明该商户做过这个操作。只列为待排查路径，不能当作已确认根因。[模板规则](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[代码编辑](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid)。

P6中“代理不能批准自己的修改”指独立回放校验，不等于已有人工审批。作者在同页进一步明确通过校验即自动发布，两句话不必视为矛盾；本期只观察到其声明，尚未产品实测。[完整讨论](https://www.producthunt.com/products/pandaprobe)。

## 5. 六个跨源主题

| 主题 | 证据组合 | 判断与边界 |
| --- | --- | --- |
| 搜索与代理改动都需要可复查的失败样本 | 商户重复主诉 + 两类评测供给；尚无同一买家交叉验证；来源：Shopify App Store / Shopify Help Center / Product Hunt / YC Company Directory / GitHub Trending | P1有两位商户描述不相关搜索结果；L3与M4提供回放评测供给，G4可辅助页面观察。评测工具面向代理，不能据此证明电商搜索客户会买新平台。 推断：先围绕一家店固定查询、预期商品与当前结果做验收。原生Search preview已存在，新价值必须来自跨版本记录和业务负责人裁决。 [主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[现成预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[回放供给](https://www.producthunt.com/products/pandaprobe)、[模拟环境](https://www.ycombinator.com/companies/hue)、[浏览器工具](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| 通知接入需要分清授权、接收和业务完成 | 接入主诉 + 作者自用经历 + 队列供给；问题层次不同；来源：Shopify App Store / Show HN / MailWebhook官方页面 / Stafett官方页面 | P3报告反复确认连接权限；T3作者自述重复解析账单与市场通知，T5明确202仅代表入队且至少一次投递。它们不是同一故障的三份验证。 推断：有限接入验收应分别记录凭据状态、解析结果、HTTP接收和下游业务记录。先在已有连接器旁核对，不绕过重新授权，也不把2xx当业务已完成。 [连接主诉](https://apps.shopify.com/google/reviews?ratings%5B%5D=1&sort_by=newest)、[作者经历](https://news.ycombinator.com/item?id=50784892)、[现有接入](https://www.mailwebhook.com/email-to-webhook)、[投递边界](https://stafett.dev/) |
| 价格与AI引用都需要原始出处和时间 | 具名提问 + 当前监测供给；购买意愿未知；来源：Product Hunt原始讨论 / Spyfolio发布 / SixWings发布 / GitHub Trending | P5询问帮助页及更新日志覆盖，Spyfolio作者称自动邮件尚未核实这些来源；L5则把AI回答和引用来源作为交付依据。两类报告的共同点是证据溯源，并非已验证的统一市场。 推断：先替已有定价复盘的团队核对少数官方页面，明确套餐、动作单位及生效时间。SixWings相关Likely AI留言不计独立需求，不能由单次回答推导稳定排名或市场价格。 [计费覆盖边界](https://www.producthunt.com/products/spyfolio)、[引用供给](https://www.producthunt.com/products/sixwings)、[开放格式资料工具](https://github.com/obsidianmd/obsidian-skills) |
| 营销素材生成之后还有版本交接工作 | 单商户损失自述 + 原生反证 + 素材工具供给；来源：Shopify App Store / Shopify Help Center / Product Hunt / Show HN / GitHub Trending | P4称邮件草稿丢失；官方已有自动保存、模板复制和代码编辑，不能写成全平台无这些能力。L2、T2和G6/G9增加素材制作供给，但视频工具不是邮件恢复方案。 推断：只验证一家服务商能否用已有模板副本、素材文件和预览记录缩短改版交接；若原生复制足够，停止做独立软件。 [草稿主诉](https://apps.shopify.com/shopify-messaging/reviews?ratings%5B%5D=1&sort_by=newest)、[原生模板](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[HTML能力](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid)、[素材制作](https://www.producthunt.com/products/ultramock)、[本地文件工具](https://github.com/andronaft/FileForge) |
| 本地运行供给增多，企业采购仍未被证明 | 开源工具 + Trending + 同版投资观点；无采购证据；来源：Show HN / 项目README / GitHub Trending / YC Requests for Startups | T2处理浏览器内文件，T4只读盘点存储，G1/G2定位本地推理；M5关注隔离环境和自有模型。它们处理不同资源，不能合并成一个已验证的企业平台需求。 推断：从一个获授权文件流程核对可见数据和边界即可。Varve标价估算不等于账单节省，本地运行也不自动构成安全认证。 [文件工具](https://github.com/andronaft/FileForge)、[只读盘点](https://github.com/varveio/varve)、[本地推理](https://github.com/Niko1221/Strata)、[投资观点](https://www.ycombinator.com/rfs) |
| 硬件资本与设备观测工具之间仍缺客户证据 | 中国融资 + 全球资本集中 + 早期技术项目；来源：36氪 / Crunchbase News / Show HN / MakerMon README | M2/M3资金用途涉及机器人或穿戴研发与产能；M1显示生物科技资本集中；T1是新发布的打印/CNC监控工具，不是上述被投企业的供应商或订单证据。 推断：小团队最多先验证一个设备数据交付需求；本期没有合格买家，暂不立项。机器人量产、消费硬件及药物研发均标为高资本或中高资本方向。 [鹿明](https://eu.36kr.com/zh/newsflashes/4100224523305984)、[蓝戒](https://eu.36kr.com/zh/newsflashes/4100224047990020)、[全球biotech](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/)、[设备工具](https://github.com/xorl/makermon) |

## 6. 五项机会与评分

全部为**未验证假设**。以下预算、时间和交付设计仅描述可验证范围，不证明完整业务已成立。需求分没有因Stars、融资或重复厂商页面加分。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Shopify店铺搜索的固定查询验收 | 18 | 18 | 8 | 12 | 6 | 4 | 66 |
| 02 营销邮件改版前的素材与模板交接 | 13 | 18 | 7 | 13 | 5 | 3 | 59 |
| 03 AI SaaS计费条款的来源核对与变更提醒 | 11 | 17 | 9 | 12 | 5 | 4 | 58 |
| 04 账单邮件到业务记录的接入验收 | 8 | 16 | 10 | 12 | 5 | 4 | 55 |
| 05 代理规则发布前的人工复核清单 | 5 | 16 | 12 | 11 | 5 | 4 | 53 |

### 01 Shopify店铺搜索的固定查询验收 — 66分

为维护多家店铺的实施服务商，把商户认为不相关的搜索结果变成能重复检查、提交给原厂支持的具体案例。

**买家假设：** 使用者为商品运营与店铺实施人员；拟付款人为已有搜索排障工单的Shopify服务商负责人。评论者是否愿意购买未知。

**窄MVP：** 一家授权店、一个语言和市场、20个由商户选定的查询。记录预期商品、原生Search preview与实际页面结果、主题及应用配置；输出经运营裁决的差异和复测记录，不建立新搜索引擎。

**证据与反证：** P1有两名商户分别在11-20/21描述不相关结果，但没有原始查询或损失日志。两人来自同一商城，不构成跨平台需求验证。 官方已有预览和排障方法，也明确匹配宽度没有开关；G4提供页面观察工具，L3/M4提供回放思路。相邻供给只支持可实现性，不能证明买单。 [商户主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[官方行为与预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-behavior)、[浏览器观察](https://github.com/ChromeDevTools/chrome-devtools-mcp)、[回放供给](https://www.producthunt.com/products/pandaprobe)、[模拟评测竞争](https://www.ycombinator.com/companies/hue)。

**评分理由：** 需求18/30来自两条近期明确主诉，但缺复现和损失量化；跨源8/15因为评测供给不是第二类买家证据。防御性依赖积累经商户裁决的案例。

**主要风险：** 原生预览及一次配置调整可能已足够；不同会话或搜索类型会产生差异，误把预期行为当回归会增加工单。

**两周实验与验收：** 两周拟访谈3家有既有搜索工单的服务商，取得一家店20个授权查询，先跑官方预览，再用人工表格记录。让业务负责人验收异常、比较排障工时，并争取一次付费复测。

**停止条件：** 拿不到真实查询与配置、原生预览已经满足交付、只有排名喜好而没有可裁决预期，或无法区分第三方搜索和原生搜索时停止。

**分发路径：** 从公开Shopify实施案例筛前20家服务商；优先已有商品发现或搜索排障服务的团队。本期未联系。

**可积累资产：** 客户确认的相关性样本、配置变化和复测历史；截图或通用浏览器脚本本身易复制。

**资本门槛：** 低；以人工验收开始。完整搜索替换与实时索引不在MVP。

### 02 营销邮件改版前的素材与模板交接 — 59分

先帮助小型店铺服务商留存一次活动的模板副本、素材来源和已批准预览，验证是否能减少改版后的重做。

**买家假设：** 使用者为邮件营销运营与设计人员；拟付款人为代运营服务商或有固定活动节奏的小品牌负责人，尚无采购证据。

**窄MVP：** 一家店、一次活动。先使用原生模板复制，保留客户自有文案、图片、链接清单和桌面/移动预览；由商户在测试收件箱确认版本。没有已验证导出接口就手工交接，不承诺找回已丢失草稿。

**证据与反证：** P4是一个商户关于草稿丢失的具体自述，4小时仅为其报告值，不能估算全市场损失。 官方已支持自动保存、复制和Custom Liquid；L2/T2及G9是素材制作供给。它们构成现成替代和辅助工具，不是额外邮件丢稿客户。 [主诉](https://apps.shopify.com/shopify-messaging/reviews?ratings%5B%5D=1&sort_by=newest)、[原生模板能力](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[HTML与Liquid](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid)、[素材供给](https://www.producthunt.com/products/ultramock)、[本地处理](https://github.com/andronaft/FileForge)。

**评分理由：** 需求13/30受单样本和原生反证限制；两周13/15是人工交付可行性的判断，不是效果验证。只做素材归档防御性很弱。

**主要风险：** 原生复制已解决问题，客户不愿增加归档动作；平台内部草稿状态无法可靠读取，截图不能完整重建动态邮件。

**两周实验与验收：** 两周拟找3家邮件代运营团队，先展示原生模板复制。仅在一家仍有跨人交接成本时整理一次活动，对比复制模板与完整交接的重建时间和漏项，由负责人决定是否付一次服务费。

**停止条件：** 原生复制已足够、没有反复改版、拿不到自有素材，或客户要求保证恢复历史丢失内容时停止。

**分发路径：** 从公开邮件营销与Shopify代运营案例筛前20家；先确认其确实使用Messaging。

**可积累资产：** 经客户确认的素材、动态字段与活动版本对应关系；单一模板备份缺少壁垒。

**资本门槛：** 低；一次交接服务。新邮件发送平台与代管生产发送不在范围。

### 03 AI SaaS计费条款的来源核对与变更提醒 — 58分

给已有定价复盘任务的小型SaaS团队，核对价格页之外的官方计费说明，交付能指回原文的变化清单。

**买家假设：** 使用者为产品运营或竞品研究人员；拟付款人为按月复核竞争套餐的产品负责人。P5只是具名提问，预算与频率仍未知。

**窄MVP：** 三个由客户指定的竞争产品，每个最多价格页、计费帮助页、更新日志三类公开且允许访问的来源。记录套餐、计费动作单位、公开限额、发布日期与核对时间；由人复核改变，无法确认时写未知。

**证据与反证：** P5明确追问帮助页和更新日志；作者回复尚未验证其定期邮件覆盖，支持一个待验证的来源核对缺口。 L4已有免费竞品比较，L5已有带来源的客户报告，G10可承载开放格式记录。不能把这些供给计作多个采购方，也不采用同页Likely AI留言的价格例子。 [提问与作者边界](https://www.producthunt.com/products/spyfolio)、[相邻证据报告](https://www.producthunt.com/products/sixwings)、[资料记录工具](https://github.com/obsidianmd/obsidian-skills)。

**评分理由：** 需求11/30仅来自具体提问，无账单或决策损失；跨源9/15主要是证据交付供给。没有实际变更时，不能用伪造调价证明产品价值。

**主要风险：** 现成工具很快补齐，客户手动查看文档已经足够；文案变化不等于实际涨价，地区、账户与合同差异容易导致误报。

**两周实验与验收：** 两周拟找3家已经做竞品定价复盘的SaaS团队，人工核对三个产品并隔周复查。客户需确认至少一处遗漏来源或误解得到纠正，并愿意为下一轮核对付费；如两周无实际变更，结论保持未验证。

**停止条件：** 只有泛泛兴趣、来源需要绕过登录或robots限制、无法区分公开标准套餐和客户合同，或现有Spyfolio已经覆盖全部需求时停止。

**分发路径：** 从公开SaaS定价复盘文章和产品运营社群筛前20位有持续任务的负责人；不自动群发。

**可积累资产：** 经人确认的计费动作词典、来源对应和历史版本；网页文本差异本身不构成壁垒。

**资本门槛：** 低；有限公开页面人工核对。大规模抓取与付费数据库不在MVP。

### 04 账单邮件到业务记录的接入验收 — 55分

为正在连接现有业务邮箱的小型集成服务商，核对邮件字段如何进入目标系统，并把重试、重复和未完成状态分开。

**买家假设：** 使用者为集成开发者与收件业务人员；拟付款人为已有客户邮箱接入项目的服务商。当前只有T3作者自用经历，没有独立客户订单。

**窄MVP：** 一个授权邮箱导出、一个发件方、最多30封脱敏样本。先离线定义字段映射，再在客户批准的测试接收端检查邮件标识、解析值、投递回执与目标记录；不做付款、自动入账或生产邮件发送。

**证据与反证：** T3作者描述重复为账单及市场通知写解析代码，官方产品已经提供映射、重放和去重所需标识，是明显现成替代。 T5明确入队、投递和事务边界；P3另显示授权维护主诉，但不是邮件丢失证据。小MVP只验证具体映射与业务验收，不建设新队列。 [作者经历](https://news.ycombinator.com/item?id=50784892)、[现有邮件能力](https://www.mailwebhook.com/email-to-webhook)、[队列边界](https://stafett.dev/)、[相邻授权主诉](https://apps.shopify.com/google/reviews?ratings%5B%5D=1&sort_by=newest)。

**评分理由：** 需求8/30因为只见作者自身触发；两类社区工具提升工程可行性而非客户数量。所有精确样本规模都是实验建议。

**主要风险：** MailWebhook等现有工具已足够；没有稳定的业务记录标识就无法判断完成，重复提交可能造成副作用；早期队列的鉴权与事务边界不适合直接搬到生产。

**两周实验与验收：** 两周拟访谈3家有在手集成项目的服务商；一家提供脱敏邮件后人工标注期望字段。由业务负责人核对30封以内结果，记录映射维护和排查时间，测试环境模拟重复与失败并争取一次验收费。

**停止条件：** 没有授权样本、无法定义目标记录、业务方认为现成工具界面已够用，或必须在生产系统重放真实事件才能证明价值时停止。

**分发路径：** 从公开邮箱、ERP和订单集成服务案例筛前20家，优先已有明确项目的实施负责人。

**可积累资产：** 客户确认的发件格式、映射版本、重复识别和业务验收样本；通用解析器或重试队列很难形成壁垒。

**资本门槛：** 低；有限离线样本与测试接收端。托管邮箱基础设施与财务自动化平台另行评估。

### 05 代理规则发布前的人工复核清单 — 53分

为已有规则审批要求的小型软件团队，将一次代理规则提案、受影响案例和批准结果放到同一份可审阅记录中。

**买家假设：** 使用者为维护业务代理的工程师；拟付款人为已经承担规则发布责任的技术负责人。P6是功能提问，尚无已确认买家或事故。

**窄MVP：** 一个测试工作流、一条规则修订、最多十个由客户定义的案例。离线比较旧规则、新规则及结果，列明未覆盖行为，再由负责人批准其自己控制的发布流程；不假定能拦截PandaProbe现有自动发布。

**证据与反证：** P6询问发布前能否看新旧规则，作者明确目前通过回放校验后自动发布，没有人工审批。缺口来自作者回复，未做产品实测。 L3已有自动校验，M4已有状态回放，G8已有计划与评审供给；M5也谈工作流评测。供给充足，新增价值只可能在客户具体的批准记录与发布交接。 [提问与作者回复](https://www.producthunt.com/products/pandaprobe)、[评测环境](https://www.ycombinator.com/companies/hue)、[已有评审工具](https://github.com/backnotprop/plannotator)、[投资观点](https://www.ycombinator.com/rfs)。

**评分理由：** 需求仅5/30：具体提问不等于重复损失。跨源12/15反映发布、目录和开源工具共振，不能升级为付费证据。

**主要风险：** 供应商补一个审批功能即可替代；不完整案例可能漏掉行为变化，回放成功不能保证无提示注入或生产失误。客户现有PR审批也可能已满足。

**两周实验与验收：** 两周拟访谈3个已上线业务代理且已有变更审批流程的团队。用一家自愿提供的离线提案完成一次审阅，比较现有PR流程的审阅时间和遗漏；只有负责人愿为持续整理付费且流程可明确停在批准前才继续。

**停止条件：** 拿不到实际规则提案、现有PR模板已经足够、产品无法通过受支持方式停在发布前，或客户要求保证自动改进绝不出错时停止。

**分发路径：** 从公开代理工程实施案例筛前20个有明确维护责任的团队；不以Stars或作者互动当潜在预算。

**可积累资产：** 经客户裁决的规则变更、案例覆盖和审批记录；通用审批按钮几乎没有防御性。

**资本门槛：** 低；离线复核服务。完整代理平台或多应用模拟基础设施不在MVP。

## 7. 拒绝、拥挤与暂不推进方向

- **通用多代理工作区或新的评测平台。** Mira、PandaProbe、Hue与plannotator已有相邻供给。本期只保留一次规则复核的窄实验；没有独立买家证明需要重建整套平台。[Mira](https://www.producthunt.com/products/mirasim)、[PandaProbe](https://www.producthunt.com/products/pandaprobe)、[Hue](https://www.ycombinator.com/companies/hue)、[plannotator](https://github.com/backnotprop/plannotator)。
- **只会对比价格页的监控器。** Spyfolio已有比较和邮件更新。只有客户确实需要覆盖更多官方来源与动作计费语义时才测试机会03，不能把厂商尚未测试的功能写成永久空白。[作者回复](https://www.producthunt.com/products/spyfolio)。
- **保证AI提及、排名或价格答案正确的GEO工具。** SixWings已有来源与改进报告；相关留言的低置信度标记又限制需求判断。单次回答只能保存为快照，不能证明排名或干预效果。[发布与讨论](https://www.producthunt.com/products/sixwings)。
- **新的通用邮件编辑器或自动草稿恢复器。** 原生模板、自动保存和Custom Liquid已存在；P4没有足够数据证明底层保存缺陷。机会02只验证仍然存在的交接成本。[模板](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/templates)、[代码能力](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/create-email/custom-liquid)。
- **绕过询价商品资格或连接授权。** P2由推荐价格条件直接解释，P3的重授权可能是正常机制。没有证据支持伪造价格、延长无效token或绕过平台规则，暂不立项。[推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)、[连接主诉](https://apps.shopify.com/google/reviews?ratings%5B%5D=1&sort_by=newest)。
- **再造邮件解析器与重试队列。** MailWebhook和Stafett已有供给；Stafett的早期鉴权、原子性和顺序边界尤其限制直接应用。机会04只做一条业务接入验收，不能把入队或HTTP成功当业务完成。[邮件能力](https://www.mailwebhook.com/email-to-webhook)、[队列限制](https://stafett.dev/)。
- **把本地运行等同企业隔离部署认证。** FileForge、Varve和本地推理项目没有本期独立测试；Varve的账单估算与路线图不能写成实际节省和已上线团队权限。[FileForge](https://github.com/andronaft/FileForge)、[Varve](https://github.com/varveio/varve)、[Strata](https://github.com/Niko1221/Strata)。
- **自研机器人、穿戴硬件、药物研发平台或大型推理基础设施。** 本期资本和技术供给不提供小团队订单证据；相关方向明确为中高或高资本，不能当两周可完成的完整创业项目。[鹿明](https://eu.36kr.com/zh/newsflashes/4100224523305984)、[蓝戒](https://eu.36kr.com/zh/newsflashes/4100224047990020)、[全球biotech](https://news.crunchbase.com/health-wellness-biotech/startup-funding-2026-ai-isomorphic-data/)、[YC投资命题](https://www.ycombinator.com/rfs)。

## 8. 下一步实验

1. **第1—3天确认真实触发。** 优先搜索实施和邮件代运营团队，要求现有工单、查询或活动素材；先展示官方预览、模板复制及代码能力。没有重复工作就不开发。
2. **第4—7天做有限人工交付。** 搜索只做一个语言/市场的固定查询；邮件只整理一次活动；计费只核对客户指定的公开来源。邮件接入使用脱敏导出，规则审核使用离线提案。
3. **第8—14天由买家验收。** 客户裁决每条差异，记录工时、漏项和剩余手工步骤，再争取一次真实付费。没有实际变化的监测实验继续标为未知，不合成“调价”或“故障”作为成果。
4. **达到停止条件就停止。** 原生功能足够、拿不到授权样本、不能明确批准边界或只有作者自用故事时，不扩大投入。不得以榜单热度、融资或泛泛好评代替客户证据。
5. **复评而非续写故事。** 两周后按复现、交付、客户确认和付款重新评分。上述步骤均未实施；本轮没有联系评论者、发招募消息、安装外部项目或改动生产系统。

## 9. 局限与待确认项

本轮是选择性扫描：HN只读七日查询中的最新100条；GitHub是滚动榜单；PH的“今天”按站点批次而非UTC日界；YC只检查一个分类及一家公司。因此本报告不声称覆盖所有发布、公司或融资。

商城的五名商户都来自低分筛选，评论在11月而非今日。P1没有实际查询，P2没有店铺配置，P3没有授权日志，P4没有草稿历史；不计算故障率或经济损失。当前评分与评论内容也不能用于推断应用总体需求。

P5是计费来源提问，第三方调价例子未独立核验；P6是审核功能提问，没有事故证据。PH标注Likely AI的留言只作为降权背景，不作独立需求。厂商有关性能、成本节省、客户规模与自动修复保证没有被采用。

技术资料全部未运行。MakerMon不只是只读监控，设备状态推断也不是安全判断；Stafett投递不是业务事务；Varve标价估算不是实际账单。这些限制决定只保留窄实验。[MakerMon](https://github.com/xorl/makermon)、[Stafett](https://stafett.dev/)、[Varve](https://github.com/varveio/varve)。

IT桔子未能访问，36氪部分主站正文不可读，融资只有公开媒体口径。Crunchbase数据截至12-04，未读取付费数据库；RFS同版复核不能证明新变化。五个机会全部等待客户验证。

## 10. 本地验证

已执行指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 5 opportunities, 6 themes, 31 dataset rows`。

补充一致性检查通过：31个唯一记录编号与报告对应；五项六维分数均在权重上限内、加总正确并按降序排列；UTC日期与时间戳、固定七日HN窗口、GitHub三窗覆盖和48个去重HTTP(S)来源地址格式正确。链接格式检查不等于所有页面持续可访问，实际读取限制见第3节。

`git diff --check`通过。README只新增一条置顶报告链接，全部历史保留；工作区变更仅为`src/data/radar.json`、本报告和`README.md`。未提交、推送、部署或启动服务。结构与一致性校验不能证明客户需求、工具效果或融资交割。
