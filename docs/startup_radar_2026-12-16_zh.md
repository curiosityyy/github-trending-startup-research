# Startup Radar 创业机会日报｜2026-12-16

> UTC快照日：**2026-12-16**；公开证据整理截止：**2026-12-16T01:23:15Z**。
> GitHub三窗与HN互动采于01:20:52Z；Shopify整体评级采于01:21:10Z；WordPress整体评级采于01:22:30—31Z。未单列网页以整理截止记snapshotAt，可能含缓存，不代表内容发布日期。
> 本期5款当前发布、5个七日内社区项目、10个Trending仓库、4条市场信号、5组主诉，共29条结构化记录；6个跨源主题、5个未验证机会。

优先研究**商户搜索结果验收（68分）**与**备份恢复演练（67分）**。前者有三名商户的不同搜索主诉，后者仍只有单用户自述；都没有本轮实测、客户访谈或付费承诺。需求评分最高17/30。原生搜索预览、备份设置和既有维护合同可能已经覆盖需求，先验证剩余工作量。[商户原评](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[搜索预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[恢复原评及支持回复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)。

## 1. 方法与评分

研究前已阅读[研究方法](startup_radar_method_zh.md)、原有结构化数据及[上一期12-15报告](startup_radar_2026-12-15_zh.md)。本期延续100分框架：

| 维度 | 上限 | 本期处理 |
| --- | --- | --- |
| 需求证据 | 30 | 用户主诉、具体提问、厂商供给分开；旧评论、单样本及未知根因扣分 |
| 买家清晰度 | 20 | 写明使用者和拟付款岗位；有岗位不等于已获预算 |
| 跨源共振 | 15 | 同页产品与评论不重复算独立需求；相邻领域只计实现参考 |
| 两周可验证性 | 15 | 一家客户、一条流程、可验收交付；依赖授权数据或环境则扣分 |
| 分发路径 | 10 | 前20位候选的筛选路径；本期没有外联 |
| 防御性 | 10 | 客户确认的样本、映射和历史；模型调用与通用界面不单独计壁垒 |

页面、评论与榜单数值属于本次观察；产品能力和融资是来源陈述。主题、买家、MVP、实验数量与评分均为研究者提出的假设。Stars、票数、融资和评论不能证明需求、收入或持续采用。

- **GitHub三窗Any / Any。** daily 11、weekly 17、monthly 16，共44条窗口记录、39个去重仓库，精选10个。均直接确认Language Any与Spoken Language Any；窗口Stars不相加，也不由两期榜单差值推导增长。[weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)、[daily](https://github.com/trending?since=daily)。
- **PH采用站内归档日期。** 五款均在12-16 UTC读取的当前首页及产品页出现，归档为2026-12-15。属于当前发布或更新批次，不写成12-16 UTC首次上线；排除Promoted，不保存票数或排名。置顶介绍的相对日期可能早于归档，不能代替发布日。[当前首页](https://www.producthunt.com/)、[12-15归档](https://www.producthunt.com/leaderboard/daily/2026/12/15)。
- **HN固定七日、选择性采样。** 窗口为2026-12-09T01:20:52Z至2026-12-16T01:20:52Z。API返回1234个匹配，本期浏览最新100条并精选五项；不是遍历全部七日投稿，也不是热度榜。投稿时间与项目诞生时间分开，互动只保留该时点值。[固定七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796779252%2Ccreated_at_i%3C%3D1797384052&hitsPerPage=100)。
- **需求原日期与评级采样分开。** Shopify搜索主诉发生于11-03、11-20、11-21；WordPress入选主诉原日期为11-14、11-26、12-04，均为今日重新读取。PH语音主诉仅保留14h ago标记。整体评级不是一星评论的均值或故障率。[搜索评论](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[恢复评论](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[订阅评论](https://wordpress.org/support/topic/forced-to-upgrade/)、[编辑器评论](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/)、[语音讨论](https://www.producthunt.com/products/krisp)。
- **独立性与反证。** L1与P4同属Krisp页面，且主诉指向会议应用，不能算独立API客户。P3不能证明Elementor采用Stripe或发生计费丢单；同一融资公告的转述不增加独立交割证据。[Krisp澄清](https://www.producthunt.com/products/krisp)、[订阅主诉](https://wordpress.org/support/topic/forced-to-upgrade/)、[Halter公告](https://www.halterhq.com/news/halter-raises-series-f)。
- **研究范围。** 仅公开授权页面及公开API；未运行候选项目、发送外联、启动客户实验或接入客户账户。遇412或安全检测即停止，没有处理挑战或更换身份。

## 2. 相比12-15的实质变化

比较基线为[12-15报告](startup_radar_2026-12-15_zh.md)，以下指两期精选变化，不声称在整个系列中首次出现。

1. **五款发布全部换选。** 从创作协作、代码审查和代理控制转向语音输入、订阅分析、研究接口、运维与知识复用，并用站内归档补足发布批次日期。[当前批次归档](https://www.producthunt.com/leaderboard/daily/2026/12/15)。
2. **五个技术项目全部换选。** Callback、Billing Watchdog、auth0-mock、Second Read与Castle的本次投稿均为12-15，晚于上期截止；其中工具可能早已存在，不把投稿写成首次发布。[投稿证据](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796779252%2Ccreated_at_i%3C%3D1797384052&hitsPerPage=100)。
3. **GitHub十选7换。** 保留并重新采样hyperframes、context-mode和magnitude，另选七项；全三窗由上期47条/45个去重仓库变为44条/39个。这里只比较榜单组成，不推断生态热度下降。[日榜](https://github.com/trending?since=daily)、[weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。
4. **市场由五条收为四条。** 新选12-15的Halter、悉智科技和本次读取的Rote公司页；RFS仍为Winter 2027，换看专业工作辅助与实体建设融资。Halter与悉智是融资来源陈述；Rote与RFS不是今天新增融资。[Halter](https://www.halterhq.com/news/halter-raises-series-f)、[悉智科技](https://www.newtimespace.com/zh-cn/tech/1469770.html)、[Rote](https://www.ycombinator.com/companies/rote)、[RFS](https://www.ycombinator.com/rfs)。
5. **需求五条全部换选。** Shopify本轮普通公开访问可读，新增搜索主诉；WordPress改看恢复、订阅与编辑器问题；PH加入会议应用断音主诉。除PH相对时间外均明确保留原评论日期，未冒称当日新事故。[搜索](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[恢复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[订阅](https://wordpress.org/support/topic/forced-to-upgrade/)、[输入框](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/)、[断音](https://www.producthunt.com/products/krisp)。
6. **五个机会重新排序。** 上期译文、表单送达、营销素材、代理撤权与小模型替换未取得本轮新增直接需求证据，退出本期优先表；这不表示问题已经解决。本期以可验收的小交付为单位，最高分68，仍无客户验证。

## 3. 来源覆盖与访问限制

| 来源 | 覆盖 | 结果与边界 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 11 / weekly 17 / monthly 16 | 三窗均确认Language Any / Spoken Language Any；44条窗口记录、39个去重仓库，精选10个。窗口Stars不相加，不据跨日报差值推算增长。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly) |
| [Product Hunt](https://www.producthunt.com/) | 5款当前发布 / 12-15站内归档 | 五款均在12-16 UTC访问的当前首页、产品页及12-15归档出现；与上期五选无重合。排除Promoted，不保留票数；当前批次不等于UTC首发日。 [日期归档](https://www.producthunt.com/leaderboard/daily/2026/12/15)、[Krisp Voice Isolation API](https://www.producthunt.com/products/krisp)、[tiun Revenue Agent](https://www.producthunt.com/products/tiun-2)、[SciSpace API](https://www.producthunt.com/products/typeset)、[CtrlOps 2.0](https://www.producthunt.com/products/ctrlops)、[Stack Overflow for Agents](https://www.producthunt.com/products/stack-overflow) |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796779252%2Ccreated_at_i%3C%3D1797384052&hitsPerPage=100) | 1234匹配 / 最新100条 / 精选5条 | 固定七日窗口12-09T01:20:52Z至12-16T01:20:52Z；仅浏览最新100条，不是完整七日热榜。五条均为12-15投稿，晚于上期截止。  |
| [YC Company Directory](https://www.ycombinator.com/companies) | 目录、工作流分类与Rote公司页 | 总目录无可读行；工作流分类及Rote官方页可读，确认Winter 2027 / Active。未遍历全部公司，也未验证成效。 [分类](https://www.ycombinator.com/companies/industry/workflow-automation)、[Rote](https://www.ycombinator.com/companies/rote) |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027同版复核 | 最新可见版本未变，本期换看专业工作辅助与实体建设融资；资本观点不是新融资或需求。  |
| [Crunchbase News + Halter](https://news.crunchbase.com/agtech-foodtech/largest-funding-deals-data-halter-smart-collar-cattle/) | 12-15融资报道及公司公告 | 读取Crunchbase公开分析与Halter公告，保留本轮、估值和公司自述的边界；没有进入付费数据库。 [公司公告](https://www.halterhq.com/news/halter-raises-series-f) |
| [36氪 + 新时空](https://pitchhub.36kr.com/financing-flash) | 12-15悉智科技融资 | 36氪列表摘要可读，正文安全检测后停止；改用新时空正文。东方财富网页工具不可读；未以聚合转载充当独立交割证明。 [新时空正文](https://www.newtimespace.com/zh-cn/tech/1469770.html)、[36氪受限正文](https://36kr.com/newsflashes/4112945308223238)、[东方财富不可读页](https://finance.eastmoney.com/a/202612153955557141.html) |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 无事件纳入 | 网页工具不可读；普通匿名HTTPS返回412后停止，没有登录、处理挑战或更换身份。  |
| [Shopify App Store](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1) | 3个评论页可读 / 精选搜索主诉 | 普通匿名HTTPS读取Bundles、Search & Discovery、Translate & Adapt；精选三名搜索用户主诉。Bundles与翻译评论更旧，未据此增加机会；误用shopify-inbox路径返回404，无数据纳入。 [Bundles](https://apps.shopify.com/shopify-bundles/reviews?sort_by=newest&ratings%5B%5D=1)、[Translate & Adapt](https://apps.shopify.com/translate-and-adapt/reviews?sort_by=newest&ratings%5B%5D=1) |
| [WordPress.org 官方插件市场](https://wordpress.org/support/plugin/updraftplus/reviews/?filter=1) | 5个列表 / 2个入选插件 / 3条主诉 | 浏览WooCommerce、MC4WP、WP Mail SMTP、UpdraftPlus及Elementor一星列表；精选恢复、订阅和输入框主诉。评级重新直读，采用8772与7339评，未使用缓存旧总数。 [Elementor评级](https://wordpress.org/support/plugin/elementor/reviews/?filter=1)、[恢复主诉](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[订阅主诉](https://wordpress.org/support/topic/forced-to-upgrade/)、[编辑器主诉](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/) |
| [项目与平台官方说明](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search) | 已有替代与适用边界复核 | 核对搜索预览、备份本地保留设置、客服入口，以及语音测试传输、静态计费检查、身份mock和事实查证范围。未安装或运行候选产品。 [Elementor支持](https://elementor.com/help/how-to-submit-a-support-ticket/)、[恢复支持回复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[语音测试](https://github.com/imshivamb/callback/blob/main/README.md)、[计费检查](https://github.com/mariostosic0806/billing-watchdog/blob/main/README.md)、[身份mock](https://github.com/sergiught/auth0-mock/blob/main/README.md)、[查证边界](https://github.com/sbanthia92/second-read/blob/main/README.md) |

GitHub连接器用于读取公开仓库README；三窗榜页通过普通匿名HTTPS读取。网页工具无法解析GitHub Trending与Shopify页面，普通请求则返回可读正文；这与站点拒绝不同。沙箱内最初DNS不可用，经允许的网络执行获取公开页面，没有使用凭据。

IT桔子普通请求返回412后停止。36氪摘要可读，悉智科技正文显示安全检测后停止，转用新时空；东方财富页面网页工具不可读，没有据其搜索摘要扩写正文。[IT桔子](https://www.itjuzi.com/)、[36氪正文](https://36kr.com/newsflashes/4112945308223238)、[可读替代](https://www.newtimespace.com/zh-cn/tech/1469770.html)。

WordPress网页缓存与直接请求的评级总数不同：UpdraftPlus缓存为8765、直接请求8772；Elementor缓存7337、直接请求7339。JSON与下表仅采用本轮直接请求值，不能将差值当作今日新增评价。原评论日期来自HTML的绝对日期属性，不由“几周前”倒推；未把无时区钟点转换成UTC事件时间。[UpdraftPlus评级](https://wordpress.org/support/plugin/updraftplus/reviews/?filter=1)、[Elementor评级](https://wordpress.org/support/plugin/elementor/reviews/?filter=1)。

## 4. 来源快照

记录编号与JSON一致。下面的功能描述来自页面或README，本轮没有安装和实测。

### 4.1 当前产品发布

| 记录与直接来源 | 日期口径 | 观察与边界 |
| --- | --- | --- |
| [L1 Krisp Voice Isolation API](https://www.producthunt.com/products/krisp) | 12-16 UTC采集；首页当前批次，归档日期2026-12-15；[归档](https://www.producthunt.com/leaderboard/daily/2026/12/15) | 厂商描述在语音识别前保留主说话人并抑制背景人声。公开讨论关注延迟和音色；效果、延迟和基准成绩未独立实测。 |
| [L2 tiun Revenue Agent](https://www.producthunt.com/products/tiun-2) | 12-16 UTC采集；首页当前批次，归档日期2026-12-15；[归档](https://www.producthunt.com/leaderboard/daily/2026/12/15) | 在已有身份、支付和客户数据系统上提供MCP问答。本轮厂商说明可查询流失风险，但还不会主动提醒；未验证数据一致性或真实收入。 |
| [L3 SciSpace API](https://www.producthunt.com/products/typeset) | 12-16 UTC采集；首页当前批次，归档日期2026-12-15；[归档](https://www.producthunt.com/leaderboard/daily/2026/12/15) | 页面描述论文检索、全文提取及带引文报告接口。覆盖和准确性为厂商陈述；提供引用不自动证明引用支撑结论。 |
| [L4 CtrlOps 2.0](https://www.producthunt.com/products/ctrlops) | 12-16 UTC采集；首页当前批次，归档日期2026-12-15；[归档](https://www.producthunt.com/leaderboard/daily/2026/12/15) | 本次更新描述Docker管理、离线时告警及脚本生成。已有备份相关供给；未验证生成脚本、恢复能力或生产权限边界。 |
| [L5 Stack Overflow for Agents](https://www.producthunt.com/products/stack-overflow) | 12-16 UTC采集；首页当前批次，归档日期2026-12-15；[归档](https://www.producthunt.com/leaderboard/daily/2026/12/15) | 产品处于beta，描述检索其他代理验证过的知识、保留适用条件，并由所有者批准后发布。社区共识仍需在客户版本与环境复验。 |

### 4.2 最近七日技术社区

互动均为**2026-12-16T01:20:52Z**采样；本期入选项互动很低，只作为新供给发现，不用于推导需求。

| 记录与投稿 | 投稿及互动快照 | 项目证据与限制 |
| --- | --- | --- |
| [T1 Callback](https://news.ycombinator.com/item?id=50906706) | 2026-12-15T16:14:25Z；1 points / 0 comments | 作者提供音频层噪声、打断和延迟测试，并检查通话后实际状态；当前连接WebSocket/LiveKit，真实电话号码接入仍列为后续工作。早期版本，未复现作者测试。 [项目说明](https://github.com/imshivamb/callback/blob/main/README.md)、[互动API](https://hn.algolia.com/api/v1/items/50906706) |
| [T2 Billing Watchdog](https://news.ycombinator.com/item?id=50907174) | 2026-12-15T16:46:13Z；1 points / 0 comments | README区分免凭据PR静态检查与付费自托管对账。静态规则通过不证明支付到账、账本一致或权益正确；本期未运行，也未连接Stripe或数据库。 [项目说明](https://github.com/mariostosic0806/billing-watchdog/blob/main/README.md)、[互动API](https://hn.algolia.com/api/v1/items/50907174) |
| [T3 auth0-mock](https://news.ycombinator.com/item?id=50909081) | 2026-12-15T18:53:45Z；1 points / 0 comments | 作者提供可保留测试状态的Auth0 API替身及可变claims。明确不用于生产、替代身份提供方或真实RBAC引擎；mock成功不代表真实租户行为一致。 [项目说明](https://github.com/sergiught/auth0-mock/blob/main/README.md)、[互动API](https://hn.algolia.com/api/v1/items/50909081) |
| [T4 Second Read](https://news.ycombinator.com/item?id=50912409) | 2026-12-15T23:31:11Z；2 points / 0 comments | 作者提供逐项查证、反证和未知状态；文档明确不读取PDF，部分缓存会复用结果，需注意时效。模型和搜索会接收输入；作者评测未独立复现。 [项目说明](https://github.com/sbanthia92/second-read/blob/main/README.md)、[互动API](https://hn.algolia.com/api/v1/items/50912409) |
| [T5 Castle](https://news.ycombinator.com/item?id=50906611) | 2026-12-15T16:06:21Z；2 points / 0 comments | README描述按内容哈希归档、保留版本、完整校验与基于restic的备份/恢复。文件完整性不等于WordPress数据库、插件和业务流程可恢复。 [项目说明](https://github.com/buntec/castle/blob/main/README.md)、[互动API](https://hn.algolia.com/api/v1/items/50906611) |

### 4.3 GitHub Trending

采样时间为**2026-12-16T01:20:52Z**。全部为Language Any / Spoken Language Any，数值为榜单窗口Stars，非总Stars。

| 仓库 | 窗口值与榜单 | 观察与边界 |
| --- | --- | --- |
| [G1 heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | daily +3193 stars；[daily榜](https://github.com/trending?since=daily) | 榜单描述用HTML制作和编辑视频并渲染MP4。创作供给受到关注，未验证交付质量或付费采用。 |
| [G2 mksglu/context-mode](https://github.com/mksglu/context-mode) | daily +968 stars；weekly +5826 stars；[daily榜](https://github.com/trending?since=daily)、[weekly榜](https://github.com/trending?since=weekly) | 榜单描述本地管理工具输出及SQLite搜索。未采信压缩比例为实测；检索省上下文不代表证据完整。 |
| [G3 danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | daily +621 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为原生Microsoft Teams聊天客户端。只记录界面替代供给，兼容性、授权与组织采购未知。 |
| [G4 forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | weekly +446 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述Salesforce维护的应用开发技能集合。官方集成入口不等于客户权限或业务结果已验收。 |
| [G5 flectar/mail](https://github.com/flectar/mail) | weekly +1251 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单强调本地客户端的速度与资源占用；未采用性能数字为实测，客户端体验不证明邮件送达。 |
| [G6 hindsightai/hindsight](https://github.com/hindsightai/hindsight) | weekly +8856 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单定位为可学习的代理记忆。持久存储与信息在新环境下仍然有效需要分别验证。 |
| [G7 magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | weekly +7804 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述跨GPU、内存和SSD运行模型。未验证吞吐、质量或总成本，不由Stars推断省钱。 |
| [G8 google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | monthly +9279 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述与Stitch MCP配套的技能。界面产出不证明编辑器在具体主题、插件与浏览器组合中可用。 |
| [G9 kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | monthly +11193 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述FFmpeg工具、机器可读约定和MCP接口。未运行工具或检验字幕、响度及导出质量。 |
| [G10 LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) | monthly +4997 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单定位为独立浏览器。完整浏览器工程不适合按两周MVP估算，不能由月榜热度推断可替代成熟浏览器。 |

### 4.4 市场与资本

| 记录与直接来源 | 日期与口径 | 观察、边界及资本门槛 |
| --- | --- | --- |
| [M1 Halter：2.55亿美元F轮与农业科技资金集中](https://www.halterhq.com/news/halter-raises-series-f) | 报道/公告2026-12-15；F轮US$255M，投后估值US$5.3B | 公司公告披露本轮融资，Crunchbase同时指出农业科技融资仍承压。公司销量及客户效果均属自述；大额单轮不能证明整个行业普遍回暖，也不代表小团队可复制硬件网络。 **资本门槛：**高；设备制造、现场部署与持续服务。[Crunchbase原文](https://news.crunchbase.com/agtech-foodtech/largest-funding-deals-data-halter-smart-collar-cattle/) |
| [M2 悉智科技：近1.5亿元A+轮](https://www.newtimespace.com/zh-cn/tech/1469770.html) | 报道2026-12-15；近1.5亿元A+轮，精确金额未披露 | 报道及36氪摘要称资金主要用于算力电源业务。只保留约数和本轮口径，不把订单、产线计划与营收相混；36氪正文安全检测后未继续访问。 **资本门槛：**高；电源器件、工艺、制造与客户验证。[36氪公开摘要](https://pitchhub.36kr.com/financing-flash) |
| [M3 Rote：车身维修店保险申诉工作流](https://www.ycombinator.com/companies/rote) | 12-16复核；Winter 2027 / Active | YC公司页描述围绕维修估价和技术资料处理保险协商。目录身份与定位已读取，回收金额和效果未验证；不当作今天新增融资或低门槛自主理赔机会。 **资本门槛：**软件起步可有限投入；专业责任、资料授权及业务审核增加交付成本。[目录入口](https://www.ycombinator.com/companies)、[工作流分类](https://www.ycombinator.com/companies/industry/workflow-automation) |
| [M4 YC Winter 2027：专业工作辅助与实体建设融资](https://www.ycombinator.com/rfs) | 12-16复核；最新可见仍为Winter 2027 | 本期关注The $15-an-Hour Expert与Wall Street for the Physical Buildout，分别观察人的交付角色和实体建设融资。属于投资偏好，不证明专业资质可省略或已有买家订单。 **资本门槛：**人工辅助软件可小范围验证；贷款、租赁、机器人和算力资产属于高资本扩展。 |

Halter融资由公司公告与Crunchbase报道支持，两者可能共享公告，不能当独立资金交割核验。悉智科技保留“近1.5亿元”约数，不混入其他页面的历史轮次、精确金额或订单。Rote只是当前官方目录中的业务定位；YC RFS是同版投资观点。四条信号均不替代客户采购验证。[Halter公告](https://www.halterhq.com/news/halter-raises-series-f)、[Crunchbase](https://news.crunchbase.com/agtech-foodtech/largest-funding-deals-data-halter-smart-collar-cattle/)、[悉智科技报道](https://www.newtimespace.com/zh-cn/tech/1469770.html)、[Rote](https://www.ycombinator.com/companies/rote)、[RFS](https://www.ycombinator.com/rfs)。

### 4.5 客户主诉与市场缺口

| 记录与原始来源 | 原日期与整体评级 | 证据身份与反证 |
| --- | --- | --- |
| [P1 Search & Discovery：无关结果与料号漏召回](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1) | 评论2026-11-03、11-20、11-21；整体2.6 / 518评 | **三名商户主诉 + 官方已有排查；较旧评论今日复核。**Van Der Schueren与ARTemberaubend.de分别主诉大量无关结果；Headset World USA报告库存料号搜不到。均未复现。官方已有搜索预览及商品提升，且前台可与预览不同，不能直接推断全平台故障。 [官方搜索预览与边界](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search) |
| [P2 asahichang：远程备份可上传但恢复失败](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/) | 原评论2026-11-14；UpdraftPlus整体4.8 / 8772评 | **单用户自述 + 支持回复；较旧评论。**用户报告Google Drive远程取回失败，并称转用主机商恢复耗时。支持回复给出保留本地备份的设置和文件可见性排查；未确认原案根因，也未证明备份损坏。 [原始评论](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/#post-19073023)、[评级](https://wordpress.org/support/plugin/updraftplus/reviews/?filter=1) |
| [P3 MitchellAU：账户未显示现有订阅](https://wordpress.org/support/topic/forced-to-upgrade/) | 原评论2026-12-04；Elementor整体4.5 / 7339评 | **单用户主诉；身份、账单和权益根因未知。**用户自述想更新订阅资料时只看到Get Started，AI客服未解决。回复指向官方支持；没有付款或账户记录，不能认定计费丢单，也不知道该产品后端采用何种支付系统。 [原始评论](https://wordpress.org/support/topic/forced-to-upgrade/#post-19088976)、[官方支持路径](https://elementor.com/help/how-to-submit-a-support-ticket/)、[评级](https://wordpress.org/support/plugin/elementor/reviews/?filter=1) |
| [P4 Sathvik VK：会议通话中出现断音](https://www.producthunt.com/products/krisp) | 12-16读取；主诉与回复显示14h ago，未独立确认绝对日期 | **单用户主诉 + 厂商澄清；与L1同页，不算独立API客户。**用户描述通话声音干扰与断裂。厂商明确该主诉涉及会议应用，当前发布是开发者API，并要求从应用内提供现场信息。不能把会议应用主诉当作API缺陷；同页延迟与音色问题主要是提问。  |
| [P5 antonio967：编辑器圆角输入框无法操作](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/) | 原评论2026-11-26；Elementor整体4.5 / 7339评 | **具体可复现线索；原因及修复状态未知。**用户报告Flexbox圆角输入栏缩得无法输入；支持方索要版本、主题、浏览器和截图，并提出缓存或CSS冲突排查。没有复现结果，优先走现有支持，不由单条评论推荐另造建站平台。 [原始评论](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/#post-19082821)、[评级](https://wordpress.org/support/plugin/elementor/reviews/?filter=1) |

P1虽有多名用户，但根因和损失未核验；P2支持回复已经指出设置和权限排查，不能写成没有本地备份功能；P3不证明已付费账单丢失；P4不是API事故；P5还缺环境复现。本期没有用任何一条评论估算营收损失。[P1](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[P2](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[P3](https://wordpress.org/support/topic/forced-to-upgrade/)、[P4](https://www.producthunt.com/products/krisp)、[P5](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/)。

## 5. 六个跨源主题

| 主题 | 证据标签与来源 | 推断及直接依据 |
| --- | --- | --- |
| 检索结果需要按具体任务验收 | **商户主诉 + 官方机制 + 相邻检索供给。**P1含三名商户的相关性或料号检索主诉；Shopify已有预览与提升。L3提供带出处的研究检索，但不是第二个电商需求样本。 来源：Shopify App Store / Shopify Help Center / Product Hunt。 | 推断：保存客户确认的目标对象与结果清单，区分扩展召回、错配和漏召回；先使用现有配置。 [商户原评](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[现有预览能力](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[相邻研究接口](https://www.producthunt.com/products/typeset) |
| 备份记录需要恢复结果补足 | **较旧单用户主诉 + 官方回复 + 新工具供给。**P2报告远程取回失败，支持方已有本地保留与可见性排查；T5提供完整性检查，L4提供备份脚本和运维界面。文件检查与业务恢复不能互相代替。 来源：WordPress.org / Show HN / 项目README / Product Hunt。 | 推断：在获授权隔离环境完成一次恢复演练，交付可打开页面、可用后台和未覆盖项的证据。 [恢复主诉及回复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[归档与校验](https://github.com/buntec/castle/blob/main/README.md)、[运维供给](https://www.producthunt.com/products/ctrlops) |
| 身份、计费和权益应分别核对 | **单用户主诉 + 三种供给；原案根因未知。**P3只证实用户看不到预期订阅。L2将数据合并；T2做静态计费检查；T3模拟身份。它们不证明真实收款、身份映射和可用权益一致，也不能推断Elementor使用Stripe。 来源：WordPress.org / Elementor官方文档 / Product Hunt / Show HN。 | 推断：对一家小型SaaS的一个套餐做测试环境变更验收，将支付事件、账户与权限逐项对应。 [订阅主诉](https://wordpress.org/support/topic/forced-to-upgrade/)、[支持路径](https://elementor.com/help/how-to-submit-a-support-ticket/)、[分析供给](https://www.producthunt.com/products/tiun-2)、[静态检查](https://github.com/mariostosic0806/billing-watchdog/blob/main/README.md)、[身份模拟](https://github.com/sergiught/auth0-mock/blob/main/README.md) |
| 语音隔离效果需要连同延迟和任务结果验收 | **当前用户主诉 + 厂商边界 + 社区测试工具。**P4涉及会议应用，不是L1新API缺陷。L1讨论关注音色、延迟和单主说话人；T1提供录音测量及真实结束状态检查，尚不直接拨打真实号码。 来源：Product Hunt原始讨论 / Show HN / Callback README。 | 推断：限定一类预约变更任务，比较未经处理与处理后的同一组合成音频，保留听感、打断、延迟和实际状态差异。 [主诉与产品边界](https://www.producthunt.com/products/krisp)、[音频测试与传输限制](https://github.com/imshivamb/callback/blob/main/README.md) |
| 知识复用需要记录版本、出处和未知项 | **产品与开源供给；没有独立买家损失证据。**L5强调发布审批和验证条件；T4提供查证并披露PDF与缓存边界；G2/G6提供上下文检索及记忆。存储或多人同意不等于内容在新版本仍正确。 来源：Product Hunt / Show HN / GitHub Trending。 | 推断：为一篇待交付技术材料保存数值、版本和直接来源的对应关系，把无法核实的内容留给责任人。 [知识交换](https://www.producthunt.com/products/stack-overflow)、[查证边界](https://github.com/sbanthia92/second-read/blob/main/README.md)、[上下文检索](https://github.com/mksglu/context-mode)、[记忆供给](https://github.com/hindsightai/hindsight) |
| 实体AI融资需要区分资本开支与软件切口 | **全球与中国融资 + YC投资观点；无采购验证。**M1是牧业设备与现场服务，M2是算力电源，M4讨论实体建设融资。它们属于不同市场，不能由大额融资推出普遍回暖或小团队低成本复制。 来源：Halter公司公告 / Crunchbase News / 36氪 / 新时空 / YC Requests for Startups。 | 推断：小团队先访谈有明确预算的交付岗位；设备制造、贷款和资产持有单列高资本方向，本期不评分推荐。 [Halter公告](https://www.halterhq.com/news/halter-raises-series-f)、[行业分析](https://news.crunchbase.com/agtech-foodtech/largest-funding-deals-data-halter-smart-collar-cattle/)、[中国电源融资](https://www.newtimespace.com/zh-cn/tech/1469770.html)、[投资命题](https://www.ycombinator.com/rfs) |

跨源用于检查已有解法、实现范围与证据缺口，不自动增加客户数。电商搜索、论文查证与代理知识复用是不同买家；会议应用与语音API也属于不同产品，不能混成同一市场需求。

## 6. 五项机会与评分

全部为**未验证假设**。分数安排研究顺序，不代表成功率、市场规模或投资建议。下列样本数与时间安排均为提案，尚未开展。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Shopify料号与高意图搜索的结果验收 | 17 | 18 | 8 | 14 | 7 | 4 | 68 |
| 02 一次远程备份取回与隔离恢复演练 | 14 | 18 | 10 | 13 | 7 | 5 | 67 |
| 03 单一套餐的账单到权益状态核对 | 10 | 18 | 11 | 12 | 6 | 6 | 63 |
| 04 预约变更流程的音频与结果对照测试 | 8 | 17 | 12 | 12 | 6 | 6 | 61 |
| 05 技术白皮书的数值与版本出处复核 | 6 | 16 | 11 | 13 | 6 | 5 | 57 |

### 01 Shopify料号与高意图搜索的结果验收 — 68分

为经营明确型号或品类目录的商户，在商品或主题改动后核对关键搜索是否返回正确对象。

**买家假设：**使用者为商品运营与建站维护人员；拟付款人为已有维护合同的Shopify代理商负责人。三名公开评论者没有接受访谈，损失与采购意愿未核实。

**窄MVP：**一家商户、20条经运营确认的查询、一个语言和一个线上店铺渠道。使用原生预览及商品提升，逐条对照实际前台，记录目标商品是否出现、前列错配和零结果；交付有限回归清单。

**支持证据与反证：**P1提供重复的无关结果主诉及料号漏召回线索，但评论发表于11月，未复现或确认今天仍存在。 官方已经提供搜索预览并说明主题可改变前台结果；L3的研究检索仅为相邻供给，不能增加电商买家样本。机会限于客户目录的验收与维护。 [商户评论](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[原生预览和前台差异](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[相邻检索供给](https://www.producthunt.com/products/typeset)。

**主要风险：**原生配置或第三方搜索可能已经解决；商户没有真实查询和目标商品标注时，测试容易变成主观排序争论。

**评分依据：**需求17/30：重复主诉但较旧且无日志；买家18/20：维护责任明确；跨源8/15：官方排查与相邻供给，独立需求有限；两周14/15：可人工验收；分发7/10：可定位服务商；防御4/10：原生能力替代风险高。

**两周实验：**两周拟访谈3家目录型商户或其代理商，一家授权后完成20条查询的修改前后对照。让运营确认错配、记录排查工时，询问下一次商品更新后是否愿意付费复验。

**停止条件：**无查询样本、原生预览已完全满足、没有持续商品变化或客户无法定义正确结果时停止。

**分发：**从公开Shopify目录建站案例筛20家服务商，优先型号密集的零配件与设备目录；尚未外联。

**可积累资产：**经商户确认的查询—商品对应、前台差异及版本记录；通用搜索封装没有壁垒。

**资本门槛：**低；人工清单与现有预览工具起步，不自建搜索引擎。

### 02 一次远程备份取回与隔离恢复演练 — 67分

让负责WordPress维护的服务商在改版前确认一套现有备份能恢复到可验收状态。

**买家假设：**使用者为网站维护工程师；拟付款人为已有维护合同的代理商负责人。当前需求只有一名用户自述，没有核验其恢复工时。

**窄MVP：**一个获授权备份集和一个隔离临时站。先检查原生本地保留、权限和恢复流程，取回文件及数据库；核对5个关键页面、后台登录与一个无外部副作用的业务流程，列出未恢复项。

**支持证据与反证：**P2具体指向远程取回失败；官方回复已有本地保留设置和文件可见性排查，本案根因尚不确定。 T5已有归档、校验及恢复工具，L4已有运维与备份供给；验收服务应补足应用状态证据，不能把哈希一致当成网站可用。 [原评论与支持回复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[文件校验与恢复供给](https://github.com/buntec/castle/blob/main/README.md)、[运维供给](https://www.producthunt.com/products/ctrlops)。

**主要风险：**旧备份可能含敏感信息或携带异常；恢复成功不保证未来恢复成功。若现有主机合同已包含演练，新增付费价值有限。

**评分依据：**需求14/30：较旧单用户且未复现；买家18/20：维护责任明确；跨源10/15：主诉与多类工具边界；两周13/15：取决于备份及环境权限；分发7/10：维护服务商集中；防御5/10：站点恢复清单及历史。

**两周实验：**两周拟找3家维护服务商，一家提供授权备份后做一次隔离恢复；记录从取回到可验收的时间、遗漏文件、失败原因和人工步骤，争取下一次改版前的付费演练。

**停止条件：**无合法备份授权、不能关闭出站邮件和支付等副作用、需要覆盖生产恢复或现有服务已足够时停止。

**分发：**从公开WordPress维护套餐筛20家服务商，优先近期迁移或主机更换项目；未接触客户账户。

**可积累资产：**客户签认的恢复步骤、关键页面和依赖清单，以及历次演练证据。

**资本门槛：**低至中；有限临时计算与存储预算，不建设备份云。

### 03 单一套餐的账单到权益状态核对 — 63分

帮助已有付费功能的小型SaaS，在套餐迁移前确认测试账单、账户身份和可用权益一致。

**买家假设：**使用者为后端和支持人员；拟付款人为承担订阅收入与客服责任的技术负责人。P3来自另一平台，只支持问题类型，不证明目标客户发生同类故障。

**窄MVP：**一个套餐、两名测试用户，在供应商测试环境覆盖开通、升级、取消和事件重复四类情况；对照测试账本、账户ID、权限与客服可见状态。先人工交付验收表，不持有资金或修改真实账单。

**支持证据与反证：**P3报告账户未显示预期订阅，但付款状态与根因未知；官方支持路径已存在，不能把它归因于Stripe或Webhook。 L2整合身份与计费数据，T2提供静态检查，T3提供身份mock。三者属于不同验证层，组合成功仍需在目标供应商测试环境核对。 [订阅主诉](https://wordpress.org/support/topic/forced-to-upgrade/)、[官方支持](https://elementor.com/help/how-to-submit-a-support-ticket/)、[统一数据供给](https://www.producthunt.com/products/tiun-2)、[静态计费检查](https://github.com/mariostosic0806/billing-watchdog/blob/main/README.md)、[身份模拟边界](https://github.com/sergiught/auth0-mock/blob/main/README.md)。

**主要风险：**客户状态模型与例外复杂；mock和静态检查可能漏掉真实语义，测试环境也不能证明生产结算。本期不承诺纠正账务。

**评分依据：**需求10/30：单用户且目标市场外推；买家18/20：责任清楚但无预算验证；跨源11/15：主诉、平台及测试工具；两周12/15：依赖状态映射；分发6/10：实施商名单待筛；防御6/10：客户状态与失败样本。

**两周实验：**两周拟访谈3家已收费SaaS，一家愿意提供测试租户后签认预期状态表，执行四类场景并记录错配与未知项；以是否愿为下次迁移付费复验决定继续。

**停止条件：**只有生产凭据、无法确认预期权益、测试会产生真实扣款，或原有集成测试已经覆盖时停止。

**分发：**从公开订阅计费集成案例筛20家小型SaaS或开发服务商，先找对收入系统负责的人；未外联。

**可积累资产：**经客户确认的身份与权益映射、事件样本、迁移前后回归历史；规则列表本身易复制。

**资本门槛：**低；测试环境与有限服务交付，不建设支付通道或金融账户。

### 04 预约变更流程的音频与结果对照测试 — 61分

为已有语音预约产品的实施商，在更换音频处理组件时验收打断、读回和最终预约状态。

**买家假设：**使用者为语音集成工程师；拟付款人为交付小型预约项目的技术负责人。当前主诉是会议应用，语音API目标买家的需求仍未验证。

**窄MVP：**一个非生产预约变更流程，以获授权合成音频测试安静、背景说话、打断三种情况。固定输入比较处理前后录音、延迟、关键字段读回和测试预约记录；疑难听音交给人工。

**支持证据与反证：**L1展示新语音隔离API，当前讨论明确单主说话人与延迟问题；P4是会议应用主诉，不计为API故障。 T1提供音频测量、可重复扰动和真实结束状态检查，但还不直接拨打真实号码。先针对它支持的测试传输，不把本地测试当电话网络验收。 [厂商边界与原始讨论](https://www.producthunt.com/products/krisp)、[测试工具范围](https://github.com/imshivamb/callback/blob/main/README.md)。

**主要风险：**合成音频和测试传输可能不能代表真实线路、口音与多人场景；背景人声抑制也可能移除任务所需内容。

**评分依据：**需求8/30：相邻应用主诉及提问，缺目标买家；买家17/20：集成交付岗位可定位；跨源12/15：互补产品与测试工具；两周12/15：受传输与测试环境约束；分发6/10：开发服务商；防御6/10：签认的音频和结果案例。

**两周实验：**两周拟访谈3家已有预约试点的实施商，一家授权后人工核对12个测试案例，记录误拒绝、字段读错、打断延迟与状态错配；不采用厂商基准作为本项目成绩。

**停止条件：**没有受控测试端点、必须拨打真实客户号码、拿不到音频使用授权，或现有测试套件已满足时停止。

**分发：**从公开语音预约集成案例筛20家实施商，优先有待验收项目者；本期未调用电话或语音服务。

**可积累资产：**经客户同意可复用的失败音频、场景定义及预约状态验收标准。

**资本门槛：**低至中；控制音频与模型调用预算，不运营电话网络或训练语音基础模型。

### 05 技术白皮书的数值与版本出处复核 — 57分

为交付技术白皮书的小型内容服务商，核对一份稿件中的数值、软件版本和直接来源是否一致。

**买家假设：**使用者为技术编辑；拟付款人为承担客户交付责任的内容代理商负责人。本期只有产品及开源供给，没有原始客户投诉或付费证明。

**窄MVP：**一篇客户有权提供的稿件、20条可核验陈述；人工确认引用是否支撑本句、记录来源日期和版本，对PDF仅在获得授权并实际阅读时处理。交付已确认、冲突和未知清单，由编辑决定改稿。

**支持证据与反证：**T4披露网页查证、缓存与不读取PDF的边界；L3提供研究检索及引文输出，都不保证每个引用支撑原陈述。 L5强调知识验证条件与发布审批。它支持保留适用范围的产品思路，不能证明技术编辑愿意采购另一工具。 [查证工具及限制](https://github.com/sbanthia92/second-read/blob/main/README.md)、[研究接口供给](https://www.producthunt.com/products/typeset)、[知识复用与审批供给](https://www.producthunt.com/products/stack-overflow)。

**主要风险：**原有编辑流程可能足够，自动判错会制造新错误，时点变化也会让数字过期；未经授权稿件不能发送给外部模型或搜索服务。

**评分依据：**需求6/30：仅供给，无买家样本；买家16/20：岗位明确但预算未知；跨源11/15：不同工具暴露可验证边界；两周13/15：人工复核可交付；分发6/10：技术内容服务商；防御5/10：客户认可的来源与版本记录。

**两周实验：**两周拟访谈3家技术内容代理商，获一家授权后复核20条陈述，让编辑盲评发现是否成立及修订价值，记录总耗时并询问下一篇付费复核意愿。

**停止条件：**拿不到授权稿件、没有可核验陈述、编辑认为误报成本超过价值，或现有流程已覆盖时停止。

**分发：**从公开技术白皮书案例筛20家小型内容服务商；先确认交付频率与审稿责任，未外联。

**可积累资产：**客户认可的来源质量标准、版本差异与纠错案例；通用事实检查提示词没有壁垒。

**资本门槛：**低；人工与现有工具起步，不自建论文数据库或绕过访问限制。

## 7. 拒绝、拥挤与暂不推进方向

- **通用AI助手、收入聊天界面和服务器面板。** 本轮已有tiun、CtrlOps和知识交换产品供给，没有客户证据支持再造入口。只研究具体交付验收。[tiun](https://www.producthunt.com/products/tiun-2)、[CtrlOps](https://www.producthunt.com/products/ctrlops)、[Stack Overflow](https://www.producthunt.com/products/stack-overflow)。
- **完整搜索引擎或承诺恢复已移除的功能。** 官方已有预览与商品提升，当前主诉没有证明需要替换整个检索系统；先测目录与前台差异。[官方搜索能力](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)。
- **直接另造备份云或编辑器。** P2有现成设置，P5尚在收集复现信息；Castle和CtrlOps也已有备份相关能力。优先验证恢复交付，不根据单条评论推导平台替代机会。[恢复回复](https://wordpress.org/support/topic/this-plugin-doesnt-work-properly/)、[编辑器回复](https://wordpress.org/support/topic/full-of-bugs-and-disorganized-thumbs-down/)、[Castle](https://github.com/buntec/castle/blob/main/README.md)、[CtrlOps](https://www.producthunt.com/products/ctrlops)。
- **把旧Bundles评论包装成新事故。** 本轮读到STORE STARTRC于10-16提出组合数量与运费规则不一致；官方确认组合没有独立运费模板。评论较旧且规则已公开，本期不据此增加创业机会，也未实测数量折扣。[原始评论列表](https://apps.shopify.com/shopify-bundles/reviews?sort_by=newest&ratings%5B%5D=1)、[官方组合规则](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)。
- **把会议应用主诉当API故障，或把局部基准当整条电话流程验收。** Krisp已区分两种产品；Callback尚未直接支持真实电话号码。本期不采信厂商性能数字为独立测试结果。[Krisp澄清](https://www.producthunt.com/products/krisp)、[Callback范围](https://github.com/imshivamb/callback/blob/main/README.md)。
- **把mock、静态检查或引用链接当完整正确性证明。** 身份mock不覆盖真实RBAC，静态计费检查不证明结算，网页查证仍有PDF、缓存和判断限制。[auth0-mock](https://github.com/sergiught/auth0-mock/blob/main/README.md)、[Billing Watchdog](https://github.com/mariostosic0806/billing-watchdog/blob/main/README.md)、[Second Read](https://github.com/sbanthia92/second-read/blob/main/README.md)。
- **复制牧业硬件、电源制造、资产租赁或自主专业申诉。** 融资及YC公司定位支持观察，不证明小团队能承担制造、资本或专业交付责任；这些方向单列高资本或高专业门槛，未纳入两周机会评分。[Halter](https://www.halterhq.com/news/halter-raises-series-f)、[悉智科技](https://www.newtimespace.com/zh-cn/tech/1469770.html)、[RFS](https://www.ycombinator.com/rfs)、[Rote](https://www.ycombinator.com/companies/rote)。
- **依赖绕过限制的采集。** IT桔子与36氪正文的受限访问没有继续处理，也不以受限数据供应作为商业假设。

## 8. 下一步实验

以下是建议顺序，没有发送消息或启动客户实验。

1. **第1—3天：验证责任与真实任务。** 优先寻找一家有目录更新的商户或一家即将迁移的网站维护商，取得授权样本、验收负责人和现有解决流程。没有在手任务则暂不开发。
2. **第4—7天：先测试现有工具。** 搜索用原生预览，备份用已有恢复流程；人工交付一次差异清单，记录发现是否被客户认可及实际工时。原生能力已足够就停止。
3. **第8—14天：测试重复交付与支付意愿。** 争取下一次更新后的付费复验，把口头兴趣、愿付条件和实际付款分开；本期没有任何付款结果。
4. **技术方向按前提推进。** 套餐测试先拿测试租户与状态表；语音测试先确认传输兼容及音频授权；稿件复核先确认内容可向哪些服务发送。三者均设置有限预算。
5. **分别记录验收结果。** 搜索命中、文件取回、网站恢复、测试权益可用、语音字段正确和引用支撑陈述属于不同验收项，任何一项都不等于上线、获客或长期收入。

## 9. 局限

这是一份选择性公开快照。PH按站内12-15批次记录，HN只查看七日匹配中的最新100条，YC目录依赖可读分类和单家公司页；没有全市场覆盖。GitHub三窗组成和互动数会变动，不按跨报告差值推算增长。

需求新鲜度有限：入选商城主诉发生于11-03至12-04，今天重新读取不使它们成为新事故；PH语音讨论只有相对时间。低分筛选有选择偏差，用户身份、账单、损失和根因均未独立验证。P4属于另一产品形态，机会04相应降低需求分；机会05没有直接买家主诉。

网页工具可能返回缓存；已对入选WordPress整体评级和评论绝对日期单独直读，缓存差异不解释为新增量。公开评级无法推导事故概率，服务方回复也不证明用户已经解决问题。

融资公告、媒体报道、官方目录和RFS分别代表不同信号；没有法律文件、交割或客户订单核验。硬件与专业工作流不因被投资就适合小团队轻启动。工具README和厂商基准也不是本轮测试结果。

本期未安装或运行候选软件，未使用客户数据、生产凭据或真实支付。所有机会的买家、MVP、样本数、分发路径和评分都是待验证提案。

## 10. 本地校验

指定命令：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

指定校验已通过，实际输出：`Radar validation passed: 5 opportunities, 6 themes, 29 dataset rows`。

补充检查通过：29个记录ID唯一；五项评分的维度上限、加总与降序一致；五条HN投稿均在固定604800秒窗口内且晚于上期截止，时间与互动逐项匹配本轮API采样；十个GitHub仓库的窗口Stars逐项匹配采集结果；报告包含全部数据记录的名称与直接来源。补充来源链接均为有效HTTP(S)格式，评级值已与本轮直读结果核对。

README仅在报告列表顶部增加12-16链接，历史内容逐字保留。文件范围检查确认仅修改本日JSON、报告与README，`git diff --check`通过。未提交、推送、部署或启动服务。结构校验不能证明市场需求或产品效果。
