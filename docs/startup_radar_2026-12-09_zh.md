# Startup Radar 创业机会日报｜2026-12-09

> UTC快照日：**2026-12-09**；证据整理截止：**2026-12-09T01:24:16Z**。GitHub三窗采于**01:20:12Z**，HN互动采于**01:20:11Z**，Shopify评级采于**01:20:45Z**。其他网页使用整理截止时间；它不代表内容发布日期，页面可能缓存。
> 本期5款当前发布、5个七日内技术项目、10个Trending仓库、5条市场信号、6条需求记录，共31条结构化记录；6个跨源主题、6个未验证机会。4条商城记录涉及5名商户，另2条记录来自PH讨论。

本期优先验证**Walmart单品类字段映射核对（71分）**和**组合商品组件核对（65分）**。两者有可定位的商户主诉，但没有拿到账户日志、失败样本、付费订单或客户验收。首先使用平台现成功能确认问题是否仍存在。[Marketplace Connect评论](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[Bundles评论](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest)、[原生字段映射](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)。

今天最有用的反证是：**平台已能做很多被评论者认为难做的操作**。例如字段映射、商家后台修改订阅产品和订单日期都已存在；机会应是一次有边界的核对或交接，而非重造平台。[字段类型与映射](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[订阅合同管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。

## 1. 方法与证据口径

研究前已读取[研究方法](startup_radar_method_zh.md)、现有[结构化数据](../src/data/radar.json)与最近的[12-08报告](startup_radar_2026-12-08_zh.md)。沿用以下100分口径，分数仅安排研究顺序；买家、MVP和实验规模是研究提案。

| 维度 | 上限 | 本期判断方式 |
| --- | --- | --- |
| 需求证据 | 30 | 具体、重复且能量化的工作损失；只有提问、厂商自述时低分 |
| 买家清晰度 | 20 | 明确使用者、责任人与拟付款人，但不冒充已确认买家 |
| 跨源共振 | 15 | 区分需求、技术供给、投资观点；同一厂商多份材料不算独立客户 |
| 两周可验证性 | 15 | 可先人工完成一个范围明确的交付 |
| 分发路径 | 10 | 能定位前20位潜客的渠道；本期未外发招募 |
| 防御性 | 10 | 经客户裁决的记录、映射和流程位置，而非模型调用 |

- **观察与推断分开。** 页面文字、榜单出现与评论是观察；产品能力、损失和融资是来源陈述，未被本期实测。所有机会仍是未验证假设，Stars、互动和融资不等于需求、留存或收入。
- **GitHub三窗均为Any / Any。** 无编程语言路径及口语筛选，页面标签也分别确认；21/15/17条窗口记录、48个去重仓库。窗口Stars不是总Stars，不能将日周月相加，也不把相邻两天窗口差值当净新增。[daily](https://github.com/trending?since=daily)、[weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。
- **PH站点批次与UTC分开。** 12-09 UTC读取的首页明确标Tuesday, December 8，包含Standard Capital Day专题；五款均在当前Launching Today中，排除Promoted。它们并非全部首次上线，同投资方专题也使供给样本相关。本期不保存PH票数或排名。[当前首页](https://www.producthunt.com/)。
- **HN窗口固定七日。** 2026-12-02T01:20:10Z至2026-12-09T01:20:10Z，API匹配1209条，本轮读取最新100条并精选5条。不是完整七日排名；投稿日不等于产品首次发布日，互动只代表采样瞬间。[固定七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796174410%2Ccreated_at_i%3C%3D1796779210&hitsPerPage=100)。
- **融资日期与金额不混用。** 三条融资报道均标12-08，但报道日不等于交割日；昂心生物是成立以来累计融资，不能写成单轮。YC目录为当前公司状态，RFS仍为Winter 2027同版。[全球](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/)、[中国累计融资](https://eu.36kr.com/zh/newsflashes/4103168819807750)、[中国Pre-A](https://eu.36kr.com/zh/newsflashes/4102915804710661)、[YC目录](https://www.ycombinator.com/companies/routerplus)、[RFS](https://www.ycombinator.com/rfs)。
- **评级与评论日期分开。** 商城评级是今天重读的整体值，原评论日期为10-16至12-03；较旧主诉不代表今天新增或恶化。低分筛选、具名讨论和作者回复都有选择偏差，未独立核验评论者身份或经济损失。
- **采用原生能力作为反证。** 官方文档和同一产品作者回复并非第二组需求证据。标有Likely AI的留言、宣传性节省金额、未经证实的指控、无具体问题的差评均未纳入。
- **研究为公开只读。** 没有安装或执行所列项目、使用私人日志、登录客户系统或开展付费实验。未处理验证码、签名、登录墙、站点挑战或访问限制。

## 2. 相比12-08的实质变化

比较基线为[12-08报告](startup_radar_2026-12-08_zh.md)。以下只描述两期精选，不宣称是项目首次出现。

1. **发布五款全部换选。** 从客服整合、设计文件、本地访问控制等转向评测、运行回放、血缘、回调及财务流程；今天的PH批次明确是12-08站点日期。[当前榜](https://www.producthunt.com/)。
2. **技术五个全部换选。** 本期五条投稿时间为12-08T15:40:29Z至22:30:38Z，均晚于上一期证据截止。重点转向模型更换、成本口径、迁移锁和动作结果，而不是把低互动称为广泛采用。[七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796174410%2Ccreated_at_i%3C%3D1796779210&hitsPerPage=100)。
3. **Trending十选七换。** 保留并重新采样chrome-devtools-mcp、magnitude、plannotator；新选Helm、Flux、Elasticsearch、Prometheus、oMLX、CrossDesk及ffmpeg-skill。三窗从上一期48条/41个去重仓库变为53条/48个，属于榜单组成变化。逐项链接与窗口值见4.3节。
4. **市场四条换选、一条同版复核。** 全球月报换成ContextPath融资；中国机器人样本换成昂心生物和博辉合生；YC公司换成RouterPlus；RFS同版改看垂直模型和自主掌握模型。[ContextPath](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/)、[昂心生物](https://eu.36kr.com/zh/newsflashes/4103168819807750)、[博辉合生](https://eu.36kr.com/zh/newsflashes/4102915804710661)、[RouterPlus](https://www.ycombinator.com/companies/routerplus)、[RFS](https://www.ycombinator.com/rfs)。
5. **需求六条全部换选。** 从Klaviyo、Inbox和Featurebase转向商品属性、套装规则、订阅变更、数据表选择和评测分歧。P1合并两个商户相邻主诉，避免把同一问题拆条凑数；P4保留10-16原日期。
6. **六个机会重新评分。** 上期账户退出、Canny迁移、邮件品牌、会议准备和数据室权限未获本轮新增买家证据，退出今日优先队列，不表示问题已经解决。新机会需求分最高18/30，模型更换只有4/30，保留供给热度与需求之间的距离。

## 3. 来源覆盖与访问限制

| 来源 | 覆盖 | 观察与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 21 / weekly 15 / monthly 17 | 已确认三窗Language Any / Spoken Language Any；53条窗口记录、48个去重仓库，精选10个。较上一期精选换选7个。普通匿名HTTPS可读；窗口Stars不可相加或当作采购。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。 |
| [Product Hunt](https://www.producthunt.com/) | 当前批次5款 + 2条需求记录 | 首页明确为Tuesday, December 8 / Standard Capital Day；12-09 UTC读到的当前批次不是12-09首次上线证明。五款均较上一期换选，已读产品页；投资方专题带来供给相关性，排除Promoted和标Likely AI的留言。 [Agnost](https://www.producthunt.com/products/agnost-ai)、[Trigger.dev](https://www.producthunt.com/products/trigger-dev)、[Artie](https://www.producthunt.com/products/artie)、[Callhome](https://www.producthunt.com/products/callhome-by-casco)、[Concourse](https://www.producthunt.com/products/concourse-2)。 |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796174410%2Ccreated_at_i%3C%3D1796779210&hitsPerPage=100) | 1209匹配 / 最新100条 / 精选5个 | 固定七日窗口2026-12-02T01:20:10Z至12-09T01:20:10Z；精选均为12-08投稿，互动1—4 points、0 comments。只读取最新100条，不是完整七日热榜；一手项目说明均已核查，未执行。 |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 开发工具分类 + RouterPlus | 总目录无可读正文，改读官方分类和公司页；RouterPlus为Fall 2026 / Active。公司定位与客户规模声明不等于今日融资或独立采购验证。 [总目录](https://www.ycombinator.com/companies)、[公司页](https://www.ycombinator.com/companies/routerplus)。 |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027 / 同版复核 | 最新可见版本未变，本期聚焦Vertical Foundation Models与Own Your Intelligence。没有把版本复核写成新发布，也未采用其中政策、性能或市场规模数字。 |
| [Crunchbase News](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/) | 12-08 ContextPath融资报道 | 公开独家报道首笔外部融资650万美元；本期替换上一期月度集中度样本。采用媒体报道口径，不采用创始人营收数字，不访问付费数据库。 |
| [36氪 / 36氪欧洲站](https://pitchhub.36kr.com/financing-flash) | 12-08两条中国融资 | 昂心生物为累计数千万美元，博辉合生为数千万元Pre-A轮。主站快讯出现安全检测后停止，改用同媒体公开欧洲站正文；同一媒体分站不是独立交叉证实。 [昂心生物](https://eu.36kr.com/zh/newsflashes/4103168819807750)、[博辉合生](https://eu.36kr.com/zh/newsflashes/4102915804710661)。 |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 不纳入事件 | 网页工具不可读；普通匿名HTTPS一次返回412后停止。没有登录、处理挑战或更换身份；以36氪公开报道补充中国覆盖。 |
| [Shopify App Store](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest) | 4页检查 / 4条精选 / 5名商户 | 读取Bundles、Marketplace Connect、Subscriptions、Forms。精选原评论日期10-16至12-03；P1合并两名Walmart商户，评级来自本轮页面。Forms具体评论较旧，未纳入。低分筛选不能估算故障率。 [Bundles](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest)、[Subscriptions](https://apps.shopify.com/shopify-subscriptions/reviews?ratings%5B%5D=1&sort_by=newest)、[Forms（未入选）](https://apps.shopify.com/shopify-forms/reviews?ratings%5B%5D=1&sort_by=newest)。 |
| [Shopify官方帮助文档](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize) | 映射、套装和订阅边界复核 | 字段映射已存在但限制类型；组合商品按组件配送；商家后台能修改订阅产品和订单日期。没有将商户不便概括为完全缺少能力，未访问管理员页面。 [上架要求](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/requirements)、[套装说明](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)、[兼容性](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)、[客户自助](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/customer-experience)、[合同管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。 |

网页工具无法读取GitHub Trending和所试Shopify评论页；受限shell最初也无法解析域名。经环境许可后，普通匿名HTTPS读取成功，属于工具/网络环境问题。三窗的两个语言标签均直接确认为Any，没有更换身份或使用登录内容。

IT桔子的一次匿名HTTPS返回412后停止。36氪主站的两条快讯及储能文章出现安全检测页后停止该路径，使用欧洲站现成公开正文确认两条精选；未尝试解挑战。主站阻断记录：[昂心生物](https://36kr.com/newsflashes/4103168819807750)、[博辉合生](https://36kr.com/newsflashes/4102915804710661)、[储能文章（未入选）](https://36kr.com/p/4101948142093318)。欧洲站与主站是同一媒体，不能当成两个独立来源。

YC总目录无可读正文，改读开发工具分类及RouterPlus，不声称遍历目录。GitHub项目README通过连接器的公开文件路径读取，未使用私有仓库内容。Protocolis网页工具不可读，但普通匿名HTTPS成功；仅阅读说明，没有运行浏览器代理。

商城读取四个一星且按最新排序的页面。Forms近期评论较含混，具体长评较旧，未选用；商城自动生成的商户摘要不作为需求证据。保留评论日期与商户名便于定位，不声称动态评论列表是固定归档。[Forms未入选页](https://apps.shopify.com/shopify-forms/reviews?ratings%5B%5D=1&sort_by=newest)。

## 4. 来源快照

编号与JSON一致。以下为来源描述，不是本期安装、使用或复现结果。

### 4.1 当前产品发布

| 记录 | 时间口径 | 观察及边界 |
| --- | --- | --- |
| [L1 Evals by Agnost AI](https://www.producthunt.com/products/agnost-ai) | 12-09 UTC读取当前发布；站点批次12-08；产品页奖牌同日 | 作者描述从生产对话生成测试、由人校准判分并模拟工具状态。已有反馈闭环；不是已验证的自动纠错效果，也不能把示例退款当真实客户损失。 |
| [L2 Trigger.dev: Agent observability](https://www.producthunt.com/products/trigger-dev) | 12-09 UTC所见Launching Today；首页标Tuesday, December 8 | 发布说明将模型调用、工具、重试、人工批准和成本置于同一轨迹，并支持修复后回放。观察能力已有供给；回放是否安全仍取决于业务副作用和环境。 |
| [L3 Artie Catalog](https://www.producthunt.com/products/artie) | 12-09 UTC所见当前发布；首页12-08批次 | 作者称读取源端元数据与查询历史，提供血缘、结构变化及认证/弃用标记，并称不SELECT业务表。自动发现表不等于表的业务口径或数据时效已获确认。 |
| [L4 Callhome by Casco](https://www.producthunt.com/products/callhome-by-casco) | 12-09 UTC所见当前发布；首页12-08批次 | 发布提供HTTP/HTTPS/DNS回调捕获、等待和模拟响应，支持自托管。作者要求公共实例只用合成数据；捕获内容仍是不可信输入，收到回调不代表下游业务已成功。 |
| [L5 Concourse](https://www.producthunt.com/products/concourse-2) | 12-09 UTC所见当前发布；首页12-08批次 | 作者称计算由代码完成，判断由模型辅助，写回受团队规则与批准控制，数字可追溯到来源。未采纳节省金额、客户规模或审计保证；确定性计算仍依赖正确输入。 |

L4公共回调实例只适合作者要求的合成数据；回调内容可能包含不可信文本。L2“回放”和L5“写回”是不同能力，均不能推导重复执行无副作用。这里只把它们作为已有技术供给。[Callhome作者边界](https://www.producthunt.com/products/callhome-by-casco)、[Trigger.dev发布](https://www.producthunt.com/products/trigger-dev)、[Concourse发布](https://www.producthunt.com/products/concourse-2)。

### 4.2 七日内Show HN项目

所有points/comments均为**2026-12-09T01:20:11Z**的公共搜索API快照，未换算成用户数。五条均在固定七日窗口内。

| 项目与一手说明 | 投稿UTC；points / comments | 观察及边界 |
| --- | --- | --- |
| [T1 EvalShift](https://news.ycombinator.com/item?id=50809764)；[项目说明](https://github.com/evalshift/evalshift-cli)、[互动API](https://hn.algolia.com/api/v1/items/50809764) | 2026-12-08T15:40:29Z；4 / 0 | README描述生产轨迹捕获、双模型比较和工具调用规则。默认按记录回合比较，多轮采用记录结果回放；不是自由运行代理的完整行为证明。未运行，未采用作者生产稳定性或覆盖率声明作验证。 |
| [T2 taskreceipt](https://news.ycombinator.com/item?id=50813902)；[项目说明](https://github.com/AstrowareAI/taskreceipt)、[互动API](https://hn.algolia.com/api/v1/items/50813902) | 2026-12-08T20:15:14Z；1 / 0 | 作者工具从本地日志计算API标价等值；Codex默认仅计tokens。该等值不是订阅实际账单；每任务硬停止仍列为下一步，不能写成现有功能。 |
| [T3 QueryGate PostgreSQL PR Guard](https://news.ycombinator.com/item?id=50815602)；[项目说明](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)、[互动API](https://hn.algolia.com/api/v1/items/50815602) | 2026-12-08T22:30:38Z；1 / 0 | 作者说明在临时PostgreSQL中检查锁、表重写和EXPLAIN差异；合成统计不代表生产负载。外部分支缺密钥时可SKIPPED且退出0，绿色检查不自动等于完成验证。 |
| [T4 Protocolis](https://news.ycombinator.com/item?id=50815264)；[项目说明](https://protocolis.co/)、[互动API](https://hn.algolia.com/api/v1/items/50815264) | 2026-12-08T22:00:31Z；1 / 0 | 官网声明操作后重读页面，报告实际变化或未生效原因。页面状态不证明ERP、结算等后台终态；本期未调用服务，不采用厂商基准和成本对比作为实测结果。 |
| [T5 Dooly](https://news.ycombinator.com/item?id=50813185)；[项目说明](https://github.com/dooly-project/dooly)、[互动API](https://hn.algolia.com/api/v1/items/50813185) | 2026-12-08T19:24:17Z；1 / 0 | README描述复用GPU操作测量，并用CPU运行调度器预测延迟与吞吐。模拟结果不是实际服务SLA或账单；采集画像仍有硬件和运行环境要求。 |

T2作者给出的个人API标价等值不能当作其实际付款；按任务硬停止尚属路线图。T3的SKIPPED/退出0边界和T1的记录回合回放范围均来自项目文档，提醒“成功状态”需要具体解释。T4/T5的基准、吞吐与成本宣传没有独立复现。[taskreceipt](https://github.com/AstrowareAI/taskreceipt)、[QueryGate](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)、[EvalShift](https://github.com/evalshift/evalshift-cli)、[Protocolis](https://protocolis.co/)、[Dooly](https://github.com/dooly-project/dooly)。

### 4.3 GitHub日、周、月窗口

均为**2026-12-09T01:20:12Z**窗口Stars。跨窗同仓库只占一条结构化记录；它们可以是成熟基础设施，而非最近创建的项目。

| 仓库 | 窗口与直接来源 | 供给定位与限制 |
| --- | --- | --- |
| [G1 ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | daily +398 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为编码代理接入Chrome调试；提供观察手段，不能替代业务验收。 |
| [G2 helm/helm](https://github.com/helm/helm) | daily +23 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为Kubernetes包管理器；是成熟基础设施的当期关注信号，不是新创业公司发布。 |
| [G3 fluxcd/flux2](https://github.com/fluxcd/flux2) | daily +13 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为Kubernetes持续交付与GitOps；配置同步不能单独证明客户工作流正确。 |
| [G4 elastic/elasticsearch](https://github.com/elastic/elasticsearch) | daily +18 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为分布式搜索引擎；检索供给已成熟，不据此推荐通用搜索壳。 |
| [G5 prometheus/prometheus](https://github.com/prometheus/prometheus) | daily +43 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为监控和时间序列数据库；基础观测不自动解释一次业务操作是否完成。 |
| [G6 magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | daily +1409 stars；weekly +3172 stars；[daily榜](https://github.com/trending?since=daily)、[weekly榜](https://github.com/trending?since=weekly) | 榜单描述跨GPU、内存与SSD加载模型；日周双窗出现，硬件兼容与性能未经本期验证。 |
| [G7 jundot/omlx](https://github.com/jundot/omlx) | weekly +1007 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述Apple Silicon上的连续批处理和SSD缓存；关注度不证明运行成本低于云服务。 |
| [G8 kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | weekly +2514 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述跨平台远程桌面及Web客户端；不能由接入能力推断已具备企业审计或隔离。 |
| [G9 kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | monthly +10400 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述本地FFmpeg工具及MCP接口；只记录供给，不把技能数量或宣传效果当客户采用。 |
| [G10 backnotprop/plannotator](https://github.com/backnotprop/plannotator) | monthly +7132 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单列计划、批注、代码审阅及团队反馈；人工审阅工具是现成替代，责任与验收口径仍需团队定义。 |

### 4.4 市场与投资

| 信号 | 时间与量级 | 观察与资本门槛 |
| --- | --- | --- |
| [M1 ContextPath：工作变化与AI上下文](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/) | 报道2026-12-08；首笔外部融资650万美元，DIG Ventures领投 | 报道援引公司披露，定位为识别可自动化流程并根据人工修改更新工作上下文。未核验资金交割，不采用创始人营收声明证明需求。 **资本门槛：**软件切口可低资本；跨企业接入与持续交付成本未验证。 |
| [M2 昂心生物：AI药研累计融资](https://eu.36kr.com/zh/newsflashes/4103168819807750) | 报道2026-12-08；成立以来累计数千万美元 | 资金用途据报道为研发平台、自研管线和团队扩充。累计金额不是本日单轮融资；无交割、临床或客户订单独立核验。 **资本门槛：**高；药物管线与实验研发超出小团队两周软件MVP。 |
| [M3 博辉合生：生物制造与AI配色](https://eu.36kr.com/zh/newsflashes/4102915804710661) | 报道2026-12-08；数千万元Pre-A轮，兴湘资本领投 | 报道资金用途含菌株、发酵工艺、AI配色模型和产能扩张。扩产是拟定用途，不是已建成产能，也不证明向小型软件公司采购。 **资本门槛：**高；发酵工艺、生产线与规模化交付。 |
| [M4 RouterPlus：按实际负载选择推理供给](https://www.ycombinator.com/companies/routerplus) | 12-09复核；Fall 2026 / Active | 公司页称用客户流量评测模型、匹配推理供应商，并检查峰值容量及备用供应商。客户规模和节省数字未独立验证；这是现有竞争供给，不是当日融资。 **资本门槛：**有限评测可低资本；承诺容量、垫付算力和运营供给市场需要额外资金。 |
| [M5 YC Winter 2027：垂直模型与自主掌握模型](https://www.ycombinator.com/rfs) | 12-09复核；最新可见仍为Winter 2027，同版新选主题 | 本期关注Vertical Foundation Models与Own Your Intelligence：投资方强调领域数据、可验证评价和企业工作流。观点不等于客户预算，也未验证文中模型性能判断。 **资本门槛：**训练基础模型与专用硬件属高资本；两周只适合验证数据和评价条件。 |

本期全球覆盖是一条公开融资报道，并非全球融资总量。中国金额保留原文区间，未补造估值或交割时间。M5只表示投资方的偏好；未将政策、专业资格、模型性能或市场规模表述当作本期核实结果。

### 4.5 客户主诉与功能诉求

| 记录 | 评论及评级口径 | 证据身份、观察与反证 |
| --- | --- | --- |
| [P1 两名Walmart商户：必填属性无法完成映射](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-07及11-04；Marketplace Connect整体4.2 / 2179评 | **同平台两名商户主诉 + 官方能力边界；未取得报错样本。**shopnathans.com称表单缺少必填资料；Layerform Collective称所需字段和metafield尝试未能同步。官方支持部分类型映射、排除JSON类型，但不能据此认定两人的根因相同或当前仍未解决。 [原生字段映射](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[上架要求](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/requirements)。 |
| [P2 Vinoscout：组合商品订单缺少税行](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-23；Marketplace Connect整体4.2 / 2179评 | **单商户具体主诉；根因和处理结果未知。**商户称组合商品支持有问题、订单未设置tax lines，支持未给修复时间。未取得原始订单及渠道配置；不能推断全部商户受影响或给出税务正确性结论。 [原生组合商品说明](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)、[兼容性边界](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)。 |
| [P3 アニーズパントリー：订阅客户不能自行换品或改配送日](https://apps.shopify.com/shopify-subscriptions/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-12-03；Subscriptions整体3.8 / 938评 | **近期单商户功能诉求 + 原生功能反证。**日文评论明确抱怨客户侧操作不便。官方已提供部分客户自助功能，商家后台可编辑产品、频率和订单计划；缺口可能只是客户到运营的交接，而非缺少修改引擎。 [客户自助范围](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/customer-experience)、[后台合同与日期管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。 |
| [P4 STORE STARTRC：套装件数与免邮口径不一致](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-10-16；Bundles整体2.9 / 560评 | **较旧单商户主诉；官方仅确认部分边界。**商户称两件套装在按件数免邮时仅计一项，并提到不能设套装独立配送规则。官方确认无独立shipping profile、按组件规则计运费；免邮件数问题未复现，较旧主诉只作验收线索。 [配送及兼容限制](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)、[折扣与组件规则](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)。 |
| [P5 JC与Zain Huda：代理选错数据表或猜测结构](https://www.producthunt.com/products/artie) | JC显示3h ago；Zain显示6h ago；保留相对时间 | **具名用户自述 + 厂商已有能力；不是购买证明。**JC称代理不止一次查询过期副本；Zain称猜结构浪费时间。作者回复已有自动发现、认证/弃用标记和使用量信息。未独立核验身份或损失，不能把现有目录能力再称空白。 |
| [P6 Abdul Rehman：人工与自动评测持续分歧时如何修正](https://www.producthunt.com/products/agnost-ai) | 提问及作者回复显示17h ago；不换算绝对发表日 | **用户提问 + 作者回复；需求强度弱。**用户询问团队反复不同意自动判分时由谁修正。作者称已有按客户学习并随新轨迹衰减的记忆。属于功能边界提问，没有证明实际故障、重复损失或付费意愿。 |

Marketplace Connect **4.2 / 2179评**、Subscriptions **3.8 / 938评**、Bundles **2.9 / 560评**均采于01:20:45Z，为应用整体值，不是单条评价星级。P1两名、P2—P4各一名，共五名商户；没有用总评论数推算投诉率。[Marketplace Connect](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[Subscriptions](https://apps.shopify.com/shopify-subscriptions/reviews?ratings%5B%5D=1&sort_by=newest)、[Bundles](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest)。

两点会直接改变验证设计：第一，Shopify不支持JSON类型metafield映射，不能推出它“不支持任何JSON格式的渠道数据”，也不能据此认定P1根因；第二，订阅后台能修改产品和计划，但配送期望、订单日与到货日需要分别确认。[类型边界](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[订阅合同管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。

## 5. 六个跨源主题

| 主题 | 证据与来源 | 推断 |
| --- | --- | --- |
| 商品字段与数据表都需要明确的业务映射 | 商户重复主诉 + 开发者自述 + 现成供给；不同场景；来源：Shopify App Store / Shopify Help Center / Product Hunt / Show HN。P1两名商户遇到上架属性问题，P5用户描述选错表；L3已有目录，T3可检查迁移结构。它们支持先澄清数据来源，但并非同一买家需求。 | 推断：先用原生能力建立少量字段或表的人工确认记录；语法、类型和目录发现不能替代业务含义与数据时效判断。 [商品主诉](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[原生映射](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[数据表讨论](https://www.producthunt.com/products/artie)、[迁移检查](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)。 |
| 套装在促销、订单和配送中有不同计算单位 | 两个应用中的商户主诉 + 官方规则 + 相邻工具供给；来源：Shopify App Store / Shopify Help Center / Product Hunt / Show HN。P2涉及订单税行，P4涉及件数与免邮；官方区分父商品与组件。L5强调来源记录，T4描述操作后检查，均不能证明套装规则已正确实现。 | 推断：围绕一个受支持组合核对来源、组件及结果。先确认渠道兼容；缺税行与税额错误不同，不能用浏览器成功提示代替订单证据。 [订单主诉](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[件数主诉](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest)、[组件规则](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)、[来源记录供给](https://www.producthunt.com/products/concourse-2)、[页面结果检查](https://protocolis.co/)。 |
| 订阅变更请求与实际生效需要分别验收 | 近期单商户诉求 + 原生后台能力 + 回调与运行工具；来源：Shopify App Store / Shopify Help Center / Product Hunt。P3要求客户自行换品或改配送日；官方后台已能编辑合同和日期。L4捕获回调、L2展示运行过程，只是相邻实现手段，未证明订阅商户需要代理平台。 | 推断：用现有客服入口和后台先交付变更回执，分别标记请求、商家确认、合同更新和预定订单日期；不承诺到货时间。 [客户诉求](https://apps.shopify.com/shopify-subscriptions/reviews?ratings%5B%5D=1&sort_by=newest)、[客户自助](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/customer-experience)、[合同与日期](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)、[回调供给](https://www.producthunt.com/products/callhome-by-casco)、[运行轨迹](https://www.producthunt.com/products/trigger-dev)。 |
| 自动评测也需要可追溯的人工裁决 | 用户边界提问 + 两类评测供给 + 新融资；需求仍弱；来源：Product Hunt / Show HN / Crunchbase News。P6询问自动判分与人工分歧；L1已有学习闭环，T1已有回归比较，M1关注随工作变化更新上下文。融资不能证明校准服务的购买意愿。 | 推断：验证一条业务规则的判分变更记录是否节省复核成本；已有工具足够时不另造评测平台。 [提问与已有反馈](https://www.producthunt.com/products/agnost-ai)、[回归工具](https://github.com/evalshift/evalshift-cli)、[上下文融资](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/)。 |
| 模型成本需同时看质量、计价口径与峰值负载 | 技术自述 + YC竞争供给 + Trending；缺独立买家；来源：Show HN / YC Company Directory / GitHub Trending / Product Hunt。T2给API标价等值，T5预测服务性能；M4已提供模型和容量选择，G6/G7是本地推理供给。以上均未证明真实账单减少。 | 推断：小团队可以先卖一次有预算上限的迁移比较；须分开实际账单、标价估算和性能模拟，不经营GPU资产或承诺容量。 [成本口径](https://github.com/AstrowareAI/taskreceipt)、[性能模拟](https://github.com/dooly-project/dooly)、[竞争供给](https://www.ycombinator.com/companies/routerplus)、[本地推理](https://github.com/magnitudedev/magnitude)、[现成成本观察](https://www.producthunt.com/products/trigger-dev)。 |
| 垂直AI资本关注落地条件，但小团队订单仍待验证 | 中国融资 + YC投资观点；没有需求层证据；来源：36氪 / YC Requests for Startups。M2/M3面向药研、发酵与生产，M5关注垂直模型与企业掌握模型。两条中国报道是资金与拟定用途，未给小型软件外包采购证据。 | 推断：只跟踪领域数据、评价和集成需求，不将自研药物、发酵产线或基础模型训练包装成两周MVP。 [AI药研](https://eu.36kr.com/zh/newsflashes/4103168819807750)、[生物制造](https://eu.36kr.com/zh/newsflashes/4102915804710661)、[投资观点](https://www.ycombinator.com/rfs)。 |

跨源只表示材料有连接点。一个产品的发布、评论与作者回复并不构成三组独立需求；代码与融资只能提供可行性或竞争信息。P6仅是提问，机会06甚至没有独立客户投诉，不能用多来源数量弥补这一缺口。

## 6. 六项机会与100分评分

以下分数为研究判断，实验数字为拟定规模；没有已完成实验、客户承诺或预计收入。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Walmart单品类必填字段的映射核对 | 18 | 19 | 8 | 14 | 7 | 5 | 71 |
| 02 组合商品从促销到订单的组件核对 | 15 | 18 | 8 | 13 | 6 | 5 | 65 |
| 03 订阅换品和改期请求的人工交接回执 | 13 | 18 | 7 | 14 | 6 | 3 | 61 |
| 04 给固定业务问题建立经确认的数据表清单 | 11 | 17 | 10 | 12 | 5 | 4 | 59 |
| 05 自动评测标准变更的人工复核记录 | 8 | 16 | 10 | 12 | 5 | 4 | 55 |
| 06 一次模型替换的质量与实际成本核对 | 4 | 16 | 11 | 10 | 4 | 5 | 50 |

### 01 Walmart单品类必填字段的映射核对 — 71分

为已有上架失败工单的商户，交付能指到字段来源、映射配置和失败回执的检查单。

**买家假设：**使用者为商品运营或Shopify实施人员；拟付款人为已维护Walmart渠道的商户负责人或实施服务商。当前没有已确认付费买家。

**窄MVP：**一个商户、一个品类、最多20个SKU。以授权导出、原始错误和原生Mapping设置为输入，分清源数据缺失、类型不支持、映射遗漏与渠道拒绝；输出最小复现和可交给平台支持的材料，不臆造商品属性或自动上架。

**证据与反证：**P1合并两名不同商户的具体失败描述，是本期最接近重复工作损失的证据；未取得报错、耗时或订单金额。 官方已有metafield映射且列出不支持类型；L3与T3只是数据结构和来源核对的相邻供给，不是新增电商买家。 [两名商户主诉](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[原生映射与类型](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[上架要求](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/requirements)、[元数据供给](https://www.producthunt.com/products/artie)、[结构检查供给](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)。

**评分理由：**需求18/30：两名商户但同一平台，损失未量化；跨源8/15因独立技术材料只支持做法；防御5/10依赖品类映射与真实拒绝案例积累。

**主要风险：**原生映射或支持工单可能已解决；平台尚未支持的属性不能靠通用校验器补齐，错误猜值会使商品资料失真。

**两周实验与验收：**两周拟访谈3家已有失败工单的商户或服务商，取得一家授权样本。先用原生映射处理，再记录仍失败的字段、往返和操作时间；由客户按合法流程提交一次修正并提供结果，争取一次验收费。

**停止条件：**没有在手错误、原生配置即可一次解决且无重复工作，或只能通过虚构资料、绕过准入上架时停止。

**分发：**从公开Shopify/Walmart实施案例整理前20家服务商名单；本期未联系任何人。

**可积累资产：**客户确认的品类字段、支持范围、错误代码及修复回执；通用CSV读取本身没有壁垒。

**资本门槛：**低；人工服务先行，本期未开展客户实验。

### 02 组合商品从促销到订单的组件核对 — 65分

在上线一次套装活动前，核对父商品、组件数量、配送规则和导入订单字段的对应关系。

**买家假设：**使用者为电商运营和实施人员；拟付款人为承担活动上线责任的商户或服务商。P2与P4是不同问题，不代表同一故障复现。

**窄MVP：**一个套装、三种购物车场景、一个目标渠道。先确认渠道及组合受官方支持；用获授权的测试环境和脱敏历史订单，核对件数、运费规则、折扣分配和税行是否保留。税务负责人判断税务口径，工具只比较记录。

**证据与反证：**P2报告组合订单缺tax lines；P4报告套装件数与免邮不一致，两条分别来自Marketplace Connect和Bundles。 官方明确组件配送及折扣规则；L5和T4支持来源与结果核对的实现思路，未独立验证这些商户配置。 [订单主诉](https://apps.shopify.com/marketplace-connect/reviews?ratings%5B%5D=1&sort_by=newest)、[促销主诉](https://apps.shopify.com/shopify-bundles/reviews?ratings%5B%5D=1&sort_by=newest)、[组件与折扣](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)、[兼容和配送](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)、[页面结果检查](https://protocolis.co/)。

**评分理由：**需求15/30：两名商户的相邻主诉，其中一条较旧；两周13/15受测试环境和渠道兼容约束；不按争议税额评分。

**主要风险：**问题可能是平台兼容限制，无法由外部工具修复。缺少税行不等于税额必然错；样本通过也不涵盖所有渠道和税制。

**两周实验与验收：**两周拟找3家计划发布套装的实施团队，先复核原生限制，在一家完成三场景人工比对。运营负责人签认哪些字段必须保留，再验证下一次活动是否愿付验收费。

**停止条件：**目标渠道不受支持、原生规则说明已解决问题、没有授权订单样本，或客户要求保证所有税务结果正确时停止。

**分发：**从公开套装活动和多渠道实施案例筛前20家服务商；本期未招募。

**可积累资产：**按渠道和套装版本确认的验收样例与异常记录；不把平台规则据为自有能力。

**资本门槛：**低；人工服务先行，本期未开展客户实验。

### 03 订阅换品和改期请求的人工交接回执 — 61分

把客户提出的变更与商家后台实际生效记录连起来，减少客服反复确认。

**买家假设：**使用者为订阅店铺客服；拟付款人为已有换品或改期工单的店主。仅一条近期商户诉求，频率与预算尚不清楚。

**窄MVP：**一家店、最多10个真实授权请求，沿用现有客服入口。生成产品、数量、目标日期和单次/长期变更清单，由店员在原生后台处理，再提供前后状态回执；区分账单日、订单计划与到货日，不新建订阅引擎。

**证据与反证：**P3直接提出客户侧换品和改配送日不便。 官方客户自助与商家后台能力不同，后台已有改产品和订单计划；L4/L2是过程观察供给，并非第二组订阅客户证据。 [商户诉求](https://apps.shopify.com/shopify-subscriptions/reviews?ratings%5B%5D=1&sort_by=newest)、[客户自助](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/customer-experience)、[后台合同管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)、[回调验收供给](https://www.producthunt.com/products/callhome-by-casco)。

**评分理由：**需求13/30受单样本限制；两周14/15因可人工交付；防御3/10，简单表单与模板容易被原生功能替代。

**主要风险：**现有客服模板和后台可能足够；改频率会影响计费频率，改计划也可能影响已有日期安排，不能把用户期望日期直接当实际到货承诺。

**两周实验与验收：**两周拟访谈3家有持续订阅的店铺，先展示原生能力。若仍有交接成本，在一家跟踪最多10次请求，比较客服往返和状态确认时间，争取下一批付费处理。

**停止条件：**客户自助已经覆盖、请求偶发、无后台责任人，或实验必须代扣款、伪装客户登录时停止。

**分发：**从公开订阅商品店铺与实施服务商筛前20家，优先有固定客服负责人者；本期未联系。

**可积累资产：**经店主确认的变更类型、限制及处理记录；仅当流程重复发生才有持续价值。

**资本门槛：**低；人工服务先行，本期未开展客户实验。

### 04 给固定业务问题建立经确认的数据表清单 — 59分

在代理执行固定分析任务前，由数据负责人确认每个业务问题应使用哪张表及何时需要重审。

**买家假设：**使用者为分析师与数据工程师；拟付款人为已允许代理查库的小型B2B团队技术负责人。尚无采购承诺。

**窄MVP：**一个业务域、五个常用问题、最多20张候选表。利用现有目录、授权元数据和已有数据质量记录，人工确认业务口径、所有者、弃用状态及最近核验时间，输出问题到表的清单和不能确定的项；不搭新目录或扫描敏感行。

**证据与反证：**P5包含选到过期副本的自述及猜结构的时间损失，但没有原始查询与损失测量。 L3已提供自动发现和认证/弃用标记，T3检查结构变化；M1也在做上下文更新。机会只在这些工具之后仍缺业务负责人裁决时成立。 [原始讨论与现成功能](https://www.producthunt.com/products/artie)、[结构检查](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)、[上下文竞争](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/)。

**评分理由：**需求11/30：两条讨论未独立核验且来自同一发布页；跨源10/15有技术与资本供给，但不表示采购共识；分发5/10因责任人尚待寻找。

**主要风险：**原生目录认证就能解决；查询量高不等于业务正确，结构最新也不等于数据新鲜。缺数据质量记录时必须保留未知。

**两周实验与验收：**两周拟找3名有代理查库实践的数据负责人，先尝试其原生目录。在一家由负责人签认五个问题的表选择，用已有历史问题比较错误选择与复核工时，确认是否愿为下一业务域付费。

**停止条件：**现有认证标记已足够、没有重复业务问题、没有能签认口径的人，或无法获得授权元数据时停止。

**分发：**从公开分析工程和数据集成案例筛前20个技术负责人；不根据融资推定预算。

**可积累资产：**经业务负责人裁决的问题、表、版本与例外关系；目录生成本身竞争充分。

**资本门槛：**低；人工服务先行，本期未开展客户实验。

### 05 自动评测标准变更的人工复核记录 — 55分

让一次判分修正能够追到业务规则、人工裁决和回归结果，先测试它是否减少团队争论。

**买家假设：**使用者为AI应用工程师与业务质检负责人；拟付款人为已部署特定客服流程的负责人。P6是提问，不能当成交需求。

**窄MVP：**一条已确认业务规则、最多20个授权脱敏案例、两个评测版本。人工标注分歧原因与裁决人，用已有工具重跑固定样本，保留修改前后的得分和未决项，不让模型自行改业务规则。

**证据与反证：**P6询问人工与自动判分分歧；作者已声明存在反馈学习，因此不能声称平台没有反馈功能。 T1提供双模型回归，M1关注工作变化；这些提示规则会变化，但不证明客户愿再购买校准软件。 [用户提问与已有学习闭环](https://www.producthunt.com/products/agnost-ai)、[现成回归工具](https://github.com/evalshift/evalshift-cli)、[上下文更新供给](https://news.crunchbase.com/ai/contextpath-enterprise-ai-sabir-alizada-majdi-haouech-meta/)。

**评分理由：**需求8/30因为只有边界提问；跨源10/15是供给一致性；验证12/15需先取得真实且可由负责人裁决的分歧样本。

**主要风险：**平台已有的人审流程足够；小样本和有偏人工标签可能把错误规则固化，自动适应可能掩盖标准变动。

**两周实验与验收：**两周拟访谈3个已有评测争议的团队，取得一家固定规则和样本，由业务负责人盲看两个版本的判分与来源，比较裁决时间；以第二次付费复核作为后续门槛。

**停止条件：**没有真实分歧、业务规则本身未确定、现成人审已足够，或客户只要通用评测平台时停止。

**分发：**从公开AI质检、评测实践和客服系统实施案例筛前20个团队；未发外部消息。

**可积累资产：**有版本和裁决责任人的业务案例及例外记录；自动写judge提示词不构成壁垒。

**资本门槛：**低；人工服务先行，本期未开展客户实验。

### 06 一次模型替换的质量与实际成本核对 — 50分

在切换模型前给出范围有限的比较结果，明确区分标价、模拟与客户实际支出。

**买家假设：**使用者为AI应用工程师；拟付款人为已有模型更换计划且能提供计费记录的技术负责人。本期没有独立客户投诉支持该服务。

**窄MVP：**一个工作流、两个候选配置、最多20个授权案例和事先约定的预算上限。沿用现成评测工具比较输出与工具行为，将可取得的调用用量与账单口径核对；没有实际计费凭证时只报估算，不自动切生产。

**证据与反证：**T2明确输出API标价等值，T1提供迁移比较，T5提供性能模拟；三者均不是实际节省的客户证明。 M4已提供模型评测与容量选择，L2已有成本观察，G6/G7提供本地推理；竞争直接，需求分维持低位。 [标价口径](https://github.com/AstrowareAI/taskreceipt)、[回归比较](https://github.com/evalshift/evalshift-cli)、[性能模拟](https://github.com/dooly-project/dooly)、[直接竞争](https://www.ycombinator.com/companies/routerplus)、[已有成本观察](https://www.producthunt.com/products/trigger-dev)。

**评分理由：**需求4/30：仅供给和作者自测；跨源11/15不补足需求缺口。两周10/15受真实账单、样本与调用预算限制，不承诺降本比例。

**主要风险：**客户已有平台可免费完成；离线回放不能覆盖新动作分支，价格表、缓存和账单折扣也可能使推算失真。

**两周实验与验收：**两周拟找3家已有换模计划的团队，先确认其平台现有报告。仅在一家有授权案例和固定预算时做一次人工比较；由负责人判断能否据此做决定，并验证是否愿付一次验收费。

**停止条件：**没有近期换模计划、无法取得账单口径、现成工具已足够，或要求先购买GPU/承诺生产容量时停止。

**分发：**从公开模型迁移技术案例筛前20家小型AI产品团队；当前买家和渠道均待验证。

**可积累资产：**客户认可的工作流、质量门槛、计价口径和历次迁移记录；通用token统计易复制。

**资本门槛：**有限比较为低资本；运营GPU集群、垫付算力或承诺容量属高资本，不纳入本MVP。

## 7. 拒绝、拥挤与暂不推进方向

- **通用评测、追踪或数据目录平台。** L1/L2/L3已经覆盖大量能力；只验证一条规则或一个业务域中仍需人工裁决的部分。[Agnost](https://www.producthunt.com/products/agnost-ai)、[Trigger.dev](https://www.producthunt.com/products/trigger-dev)、[Artie](https://www.producthunt.com/products/artie)。
- **重做Walmart连接器、组合商品引擎或订阅平台。** 官方已有字段映射、组件规则和合同管理。平台不支持的场景应明确拒绝，不能通过伪造属性或绕过渠道限制交付。[映射](https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/customize)、[组合商品](https://help.shopify.com/en/manual/products/bundles/shopify-bundles)、[兼容性](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)、[订阅管理](https://help.shopify.com/en/manual/products/purchase-options/subscriptions/shopify-subscriptions/manage-subscriptions/manage-contracts)。
- **把回调、页面变化或绿色CI当作完整业务成功。** Callhome只捕获回调，Protocolis检查页面，QueryGate存在跳过边界；下游终态仍需客户系统的证据。[Callhome](https://www.producthunt.com/products/callhome-by-casco)、[Protocolis](https://protocolis.co/)、[QueryGate](https://github.com/marketplace/actions/querygate-postgresql-pr-guard)。
- **只凭标价报表售卖“已降本”。** taskreceipt明确是API标价等值，Dooly为模拟，RouterPlus已有直接竞争。未对齐实际账单、质量和峰值时，不承诺节省比例。[成本口径](https://github.com/AstrowareAI/taskreceipt)、[模拟](https://github.com/dooly-project/dooly)、[竞争](https://www.ycombinator.com/companies/routerplus)。
- **生物管线、发酵产线、基础模型训练或GPU容量经营。** 这些方向需要资金、数据及专业交付，融资与RFS都不是小团队订单。有限软件核对可以先验证，重资产创业不列入两周实验。[昂心生物](https://eu.36kr.com/zh/newsflashes/4103168819807750)、[博辉合生](https://eu.36kr.com/zh/newsflashes/4102915804710661)、[RFS](https://www.ycombinator.com/rfs)。
- **泛化的“另一个AI助手”。** 本期没有足以支持这一方向的独立买家证据。已有产品覆盖多种工作流，机会只保留有责任人、触发点和可验收输出的窄范围。

## 8. 下一步实验

这些是待执行的研究计划，本期没有联系商户、读取私人日志、调用付费模型、连接客户系统或开展试点。

1. **第1—3天确认在手工作。** 优先寻找已有Walmart失败工单、套装上线计划或订阅变更积压的负责人。先展示原生能力，再问仍需多少人工往返；只接受有授权的材料。
2. **第4—7天人工完成最小交付。** 字段清单对原始错误，套装核对对组件和订单，订阅回执对后台状态。数据表和评测方向必须由业务负责人裁决，缺记录的结果写未知。
3. **第8—14天验证复用与付款。** 记录客户确认的缺项、处理工时和第二次使用意愿，争取一次付费服务。没有新任务或真实生效记录时保留待验证，不用模拟成功充当交付。
4. **对机会06设额外门槛。** 先取得明确换模计划、计费口径和预算上限，再决定是否比较；不先采购硬件或承诺生产切换。
5. **按停止条件退出。** 原生功能足够、无重复责任、拿不到合法样本或只获得泛泛兴趣时不开发。两周后只凭客户确认与付款更新需求分。

## 9. 局限与待确认项

这是选择性公开快照：GitHub为滚动榜，PH为站点12-08当前批次，HN只读取七日匹配的最新100条，YC只检查一个分类与一家公司。不同来源并非同时更新；本期只与12-08精选比较，未排查这些项目在更早报告中的出现情况。

商城主诉未经复现；P1原始必填字段未知，P2渠道与订单配置未知，P4原评论较旧。P3反映的是客户侧不便，不能否定商家后台已有能力。P5/P6来自同一批发布讨论而非独立采购访谈；作者回复表示能力存在，也不证明用户问题已经解决。

API标价、模拟吞吐、页面状态、CI退出码和真实业务结果有不同含义。所有工具文档和厂商基准均未执行验证，本期没有账单、订单、客户验收或收入证明。融资只保留公开报道口径，昂心生物累计金额不能重新计为今日单轮。

IT桔子受412限制，36氪主站部分内容为安全检测；这些缺口已保留。中国报道的欧洲站不是第二独立媒体，全球单笔融资不代表全市场。全部六项仍为未验证假设，资本较重的方向已明确排除在小团队MVP之外。

## 10. 本地校验

已执行用户指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 6 opportunities, 6 themes, 31 dataset rows`。

补充检查通过：六项评分均在维度上限内、加总正确且降序排列；31个记录ID唯一并与报告对应；UTC日期与文件名一致；五个HN投稿落在固定604800秒窗口；GitHub三窗指标与本轮采样一致。

README仅置顶新增本期链接，逐字核对保留原有历史。文件范围检查确认只修改`src/data/radar.json`、本报告与`README.md`；`git diff --check`通过。未提交、推送、部署或启动服务。结构与一致性校验不证明客户需求、厂商效果或融资完成。
