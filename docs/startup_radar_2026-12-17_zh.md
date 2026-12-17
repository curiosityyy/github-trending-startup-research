# Startup Radar 创业机会日报｜2026-12-17

> UTC快照日：**2026-12-17**；公开证据整理截止：**2026-12-17T01:20:04Z**。
> HN互动采于01:17:19Z；GitHub三窗采于01:17:20Z，筛选条件于01:18:37Z另行确认；Shopify原评采于01:17:49—01:18:36Z，Facebook与Klaviyo整体评级于01:19:36Z复核。未单列网页使用整理截止作为snapshotAt，可能包含缓存，不代表内容发布时间。
> 本期5款当前发布、5个七日内技术项目、10个Trending仓库、4条市场信号、5条主诉或产品缺口，共29条结构化记录；6个跨源主题、5个未验证机会。

优先研究**促销数据与素材的对照验收（64分）**，其次是**账户失联时的账单与支持证据包（63分）**。近期商户评论提供问题线索，但本轮没有核对订单、收费记录、配置或真实损失，也没有访谈和付费承诺。[促销主诉](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[账户主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[已有官方支持](https://help.klaviyo.com/hc/en-us/articles/115001002272)。

## 1. 方法、时间口径与评分

研究前已阅读[研究方法](startup_radar_method_zh.md)、现有JSON及[12-16报告](startup_radar_2026-12-16_zh.md)。本期继续使用100分框架：

| 维度 | 上限 | 本期评分边界 |
| --- | --- | --- |
| 需求证据 | 30 | 近期原评优于旧评论；单样本、未知根因及只有供给的方向降分 |
| 买家清晰度 | 20 | 分开使用者、验收人和拟付款人；岗位明确不等于有预算 |
| 跨源共振 | 15 | 主诉、官方机制与工具供给分别计；同一产品页不重复计算客户 |
| 两周可验证性 | 15 | 一名客户、一条工作流、有限样本；不依赖完整平台建设 |
| 分发路径 | 10 | 提出前20位候选的筛选渠道，本轮不外联 |
| 防御性 | 10 | 看客户认可的映射、规则和历史；通用界面与模型调用不单独计分 |

“观察”指页面可见内容；产品效果、用户经历与融资金额是来源陈述；机会、评分、买家、MVP和实验数量均是研究假设。Stars、票数、融资和评论不是需求、收入或留存证明。

- **GitHub：**三窗均确认Language Any、Spoken Language Any。采集47条窗口记录、44个去重仓库，精选10个；窗口Stars不相加，不从两期榜单之差推导日增长。[daily](https://github.com/trending?since=daily)、[weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly)。
- **Product Hunt：**五项均为当前首页可见发布，站内归档为12-16。只称当前发布或更新批次，不称12-17 UTC首次上线；排除广告位且不保留票数。[首页](https://www.producthunt.com/)、[12-16归档](https://www.producthunt.com/leaderboard/daily/2026/12/16)。
- **Show HN：**固定窗口为2026-12-10T01:17:19Z至2026-12-17T01:17:19Z，共604800秒。API返回1230个匹配，本轮仅浏览最新100条，再选五条；不是全部七日项目的排名。投稿和项目发布日期分开，互动只保留采样时点。[固定七日公开查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796865439%2Ccreated_at_i%3C%3D1797470239&hitsPerPage=100)。
- **评论：**Facebook两条为12-16，Klaviyo为12-11，Inbox为10-29旧评论；G-MOS提问只保留15h ago相对标记。评级是整个应用的当次值，不是低分样本均值或故障率。[Facebook](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[Klaviyo](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[Inbox](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1)、[G-MOS](https://www.producthunt.com/products/g-mos)。
- **反证优先：**官方已有账号访问及通知机制；Gleap、Tonen页面中的示例是产品演示，不计真实投诉；同源报道或厂商回复也不算独立客户验证。[账户访问入口](https://help.klaviyo.com/hc/en-us/account-access-request)、[通知机制](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/)、[Gleap演示](https://www.gleap.ai/)、[Tonen演示](https://tonen.app/)。
- **执行范围：**仅公开授权页面和公共API。未安装或运行候选产品、接入客户账户、提交表单、发送外联或开展客户实验。

## 2. 相比12-16的实质变化

1. **五款发布全部换选。** 转向商品Feed、云工作区、客服修复、融资材料和实拍素材制作，依据新的12-16归档，而非沿用上期12-15批次。[当期归档](https://www.producthunt.com/leaderboard/daily/2026/12/16)。
2. **五个社区项目全部换选。** 四条投稿为12-16，Extruct为12-17；全部晚于上期整理截止。Extruct官网文章标作12-16，不能将HN投稿时间当文章发布时间。[投稿窗口](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796865439%2Ccreated_at_i%3C%3D1797470239&hitsPerPage=100)、[Extruct原文](https://expand.ai/blog/fast-accurate-structured-data-from-documents)。
3. **GitHub十选7换。** 保留并重采hyperframes、context-mode和ffmpeg-skill，新增七项；三窗由上期44条/39个去重仓库变为47条/44个。这个差异只描述榜单组成。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
4. **市场表重新取证。** 以12-16发表的Crunchbase月度统计和玮航融资报道替换上期全球与中国条目；目录换选Xulux；RFS同版改看离线部署与自有模型，不冒称新一轮投资命题。[Crunchbase](https://news.crunchbase.com/startups/new-unicorns-crunchbase-board-valuation-anthropic-ai-deeptech/)、[玮航](https://m.pedaily.cn/news/573275)、[Xulux](https://www.ycombinator.com/companies/xulux)、[RFS](https://www.ycombinator.com/rfs)。
5. **需求五项全部换选。** 四条商城主诉加一条厂商确认的接入缺口；新增了近期问题，但Inbox仍是旧样本。未把空白一星评价或官网演示凑成需求。[近期商户原评](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[集成缺口讨论](https://www.producthunt.com/products/g-mos)。
6. **五项机会重写并重新排序。** 上期搜索、恢复、语音和稿件查证未取得本轮新增证据，退出优先表；不表示问题已解决。账户相关方向由后端权益回归改为商户访问与账单材料交接，没有假定新旧主诉根因相同。最高分从68变为64只是本期研究排序变化。

## 3. 来源覆盖与访问限制

| 来源 | 本期覆盖 | 结果与边界 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 12 / weekly 18 / monthly 17 | 三窗Language Any / Spoken Language Any；47条窗口记录、44个去重仓库，精选10个。窗口Stars不相加；筛选条件于01:18:37Z另行确认。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly) |
| [Product Hunt](https://www.producthunt.com/) | 5款当前发布 / 12-16站内归档 | 五款均在12-17 UTC读取的当前首页、产品页与12-16归档出现，与上期五选无重合。排除Promoted，不采票数；归档日不是UTC首次上线日。 [当期归档](https://www.producthunt.com/leaderboard/daily/2026/12/16)、[G-MOS](https://www.producthunt.com/products/g-mos)、[Paradev Cloud](https://www.producthunt.com/products/superset-5)、[Gleap 2](https://www.producthunt.com/products/gleap)、[Cap Table by Lovie](https://www.producthunt.com/products/captable-by-lovie)、[Solid Labs](https://www.producthunt.com/products/solid-labs) |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796865439%2Ccreated_at_i%3C%3D1797470239&hitsPerPage=100) | 1230匹配 / 最新100条 / 精选5条 | 固定七日12-10T01:17:19Z至12-17T01:17:19Z；只检查最新100条，不是七日热榜。五条投稿均晚于上期截止，投稿日期不等于项目诞生日期。  |
| [YC Company Directory](https://www.ycombinator.com/companies) | 开发工具分类 / 2家公司页 | 总目录无可读行；开发工具分类、Xulux与Vorflux公司页可读。市场表精选Xulux，Vorflux用于核对已有竞争供给；未遍历全目录。 [开发工具分类](https://www.ycombinator.com/companies/industry/developer-tools)、[Xulux](https://www.ycombinator.com/companies/xulux)、[Vorflux](https://www.ycombinator.com/companies/vorflux) |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027同版复核 | 最新可见版本未变；本期换看AI for the Air-Gapped Economy与Own Your Intelligence，属于投资观点，不是本日融资或客户订单。  |
| [Crunchbase News](https://news.crunchbase.com/startups/new-unicorns-crunchbase-board-valuation-anthropic-ai-deeptech/) | 12-16发布 / 11月统计 | 公开报道统计11月新增23家独角兽、其中13家为深科技。记录统计期间与发布日期，不把新发表的月报当作当日融资总量。  |
| [36氪 + 投资界](https://pitchhub.36kr.com/financing-flash) | 2篇正文受限 / 1条中国融资核对 | 36氪列表可读；玮航科技及DELTIC AI正文显示安全检测后停止。玮航融资改由投资界正文核对；DELTIC未纳入市场表，其备选转载页证书主机名不匹配，未跳过TLS校验。 [玮航受限正文](https://36kr.com/p/4114385090119173)、[DELTIC受限正文](https://36kr.com/p/4114498885375622)、[投资界正文](https://m.pedaily.cn/news/573275) |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 无事件纳入 | 网页工具无法读取；普通匿名HTTPS返回412后停止，未登录、处理挑战或更换身份。  |
| [Shopify App Store](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1) | 4个可读评论页 / 4条商户主诉 | 读取Google & YouTube、Facebook & Instagram、Klaviyo和Inbox，精选四条有具体内容的商户主诉。评论日期12-16、12-11及10-29；空白评价不计需求。shopify-email路径404，无数据纳入。 [Klaviyo](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[Inbox](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1)、[Google & YouTube](https://apps.shopify.com/google/reviews?sort_by=newest&ratings%5B%5D=1) |
| [厂商与平台官方说明](https://help.klaviyo.com/hc/en-us/articles/115001002272) | 现有解法、边界与反证 | 核对账号访问支持、取消与关户区别、Inbox通知权限、PDF网络说明及CI工具适用范围。Gleap网页中的演示工单不计真实客户投诉；G-MOS厂商确认的集成缺口单列。 [取消和关闭账户](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[Shopify嵌入关系](https://help.klaviyo.com/hc/en-us/articles/56142616176667)、[Inbox通知](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/)、[PDF验证说明](https://keptpdf.com/verify)、[Stepci范围](https://github.com/vmskonakanchi/stepci/blob/main/README.md)、[G-MOS原始讨论](https://www.producthunt.com/products/g-mos) |
| [WordPress.org 官方插件市场](https://wordpress.org/support/plugin/woocommerce/reviews/?filter=1) | 1个列表 / 未纳入需求表 | 浏览WooCommerce一星列表，列表所见最新讨论仍为数月前，未将其重新包装为近期事故；本期需求主要使用Shopify及PH原始讨论。  |

GitHub Trending与Shopify在网页工具中出现内部读取错误，普通匿名HTTPS则返回可读正文；这属于工具读取差异。首次沙箱请求无法解析域名，随后使用获准网络执行读取公开页面，没有使用站点凭据。

IT桔子返回412后停止。36氪两篇正文显示安全检测，未处理挑战；投资界正文可读，故中国市场采用该报道。DELTIC备选转载页出现证书主机名不匹配，没有禁用TLS验证，也未把转载摘要扩写成已核实正文。shopify-email路径404，无条目纳入。[IT桔子](https://www.itjuzi.com/)、[36氪玮航正文](https://36kr.com/p/4114385090119173)、[36氪DELTIC正文](https://36kr.com/p/4114498885375622)、[投资界替代正文](https://m.pedaily.cn/news/573275)、[证书错误的候选转载页](https://api.aitntnews.com/newDetail.html?newId=32255)。

GitHub连接器仅用于公开README读取。市场和技术条目没有从私有数据库、登录后台或受限接口补全。商城整体评级单独直读头部，没有由四舍五入的星级柱状图推算总评数。

## 4. 来源快照

记录编号与JSON一致；下列功能均为来源描述，未安装或运行。

### 4.1 当前发布

| 记录与直接来源 | 日期口径 | 观察与边界 |
| --- | --- | --- |
| [L1 G-MOS](https://www.producthunt.com/products/g-mos) | 12-17 UTC读取；PH站内[12-16批次](https://www.producthunt.com/leaderboard/daily/2026/12/16) | 按商品数据更新素材；电商直连仍列为后续计划。属于厂商说明，未检验收益。 [产品官网](https://g-mos.com/product-feed-image-editor) |
| [L2 Paradev Cloud](https://www.producthunt.com/products/superset-5) | 12-17 UTC读取；PH站内[12-16批次](https://www.producthunt.com/leaderboard/daily/2026/12/16) | 为代码工作区提供独立云机器；新版本供给，隔离与成本未实测。  |
| [L3 Gleap 2](https://www.producthunt.com/products/gleap) | 12-17 UTC读取；PH站内[12-16批次](https://www.producthunt.com/leaderboard/daily/2026/12/16) | 将工单上下文用于调查和生成待审PR；演示中的合并与上线是分开的状态。 [官网流程演示](https://www.gleap.ai/) |
| [L4 Cap Table by Lovie](https://www.producthunt.com/products/captable-by-lovie) | 12-17 UTC读取；PH站内[12-16批次](https://www.producthunt.com/leaderboard/daily/2026/12/16) | 导入后人工确认，并分开承诺、签署和到账。不是本轮已验证的账务结果。 [官网与导入边界](https://www.lovie.co/captable/) |
| [L5 Solid Labs](https://www.producthunt.com/products/solid-labs) | 12-17 UTC读取；PH站内[12-16批次](https://www.producthunt.com/leaderboard/daily/2026/12/16) | 从实拍素材制作广告并允许人工编辑；没有验证交付质量与投放表现。  |

### 4.2 七日内技术社区

以下互动均采于**2026-12-17T01:17:19Z**，五项互动低，仅用于发现新供给。

| 记录与投稿链接 | 投稿时间；互动快照 | 原始项目说明与边界 |
| --- | --- | --- |
| [T1 Extruct](https://news.ycombinator.com/item?id=50928977) | 2026-12-17T01:10:51Z；2 points / 0 comments | 纯文本字段抽取；作者披露训练/开发集边界问题，性能未独立复现。 [项目原始说明](https://expand.ai/blog/fast-accurate-structured-data-from-documents) |
| [T2 Stepci](https://news.ycombinator.com/item?id=50923297) | 2026-12-16T18:02:05Z；3 points / 0 comments | Docker逐步快照；部分Actions语法尚未覆盖，不能撤销外部副作用。 [项目原始说明](https://github.com/vmskonakanchi/stepci/blob/main/README.md) |
| [T3 Testpilot](https://news.ycombinator.com/item?id=50921964) | 2026-12-16T16:34:59Z；2 points / 0 comments | 自有设备用于CI；没有按分钟租金不代表零总成本。 [项目原始说明](https://github.com/testpilot-ci/testpilot/blob/main/README.md) |
| [T4 Tonen](https://news.ycombinator.com/item?id=50921385) | 2026-12-16T15:51:27Z；2 points / 0 comments | 页面元素评论与线程定位；示例反馈不算客户证据。 [项目原始说明](https://tonen.app/) |
| [T5 KeptPDF](https://news.ycombinator.com/item?id=50921834) | 2026-12-16T16:24:40Z；1 points / 0 comments | 浏览器内脱敏的厂商声明；官方披露仍有计数和分析请求，未实测。 [项目原始说明](https://keptpdf.com/)、[网络与验证说明](https://keptpdf.com/verify) |

### 4.3 GitHub Trending三窗

均为**2026-12-17T01:17:20Z**的榜单窗口展示值，非仓库总Stars；不把周、月窗口相加。

| 记录与仓库 | 窗口展示值 | 研究定位及榜单依据 |
| --- | --- | --- |
| [G1 heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | daily +2118 stars | 视频素材工作流；仅供给与关注信号。[daily榜](https://github.com/trending?since=daily) |
| [G2 Zaneris/passenger](https://github.com/Zaneris/passenger) | daily +523 stars | C#与.NET开发环境；仅供给与关注信号。[daily榜](https://github.com/trending?since=daily) |
| [G3 aquasecurity/trivy](https://github.com/aquasecurity/trivy) | daily +48 stars | 软件依赖与配置检查；仅供给与关注信号。[daily榜](https://github.com/trending?since=daily) |
| [G4 vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | daily +6 stars | 特定硬件推理适配；仅供给与关注信号。[daily榜](https://github.com/trending?since=daily) |
| [G5 mksglu/context-mode](https://github.com/mksglu/context-mode) | weekly +6499 stars | 本地上下文管理；仅供给与关注信号。[weekly榜](https://github.com/trending?since=weekly) |
| [G6 stablyai/orca](https://github.com/stablyai/orca) | weekly +19863 stars；monthly +62548 stars | 多代理任务管理；仅供给与关注信号。[weekly榜](https://github.com/trending?since=weekly)、[monthly榜](https://github.com/trending?since=monthly) |
| [G7 ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | weekly +906 stars | 多渠道客服模板；仅供给与关注信号。[weekly榜](https://github.com/trending?since=weekly) |
| [G8 Tencent/LoopForge](https://github.com/Tencent/LoopForge) | monthly +5349 stars | 可重复的软件交付；仅供给与关注信号。[monthly榜](https://github.com/trending?since=monthly)、[工作流与审批说明](https://github.com/Tencent/LoopForge/blob/main/README.md) |
| [G9 cursor/plugins](https://github.com/cursor/plugins) | monthly +9125 stars | 开发工具插件规范；仅供给与关注信号。[monthly榜](https://github.com/trending?since=monthly) |
| [G10 kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | monthly +11066 stars | 本地视频工具；仅供给与关注信号。[monthly榜](https://github.com/trending?since=monthly) |

入选只表示本轮出现在榜上，不代表项目今天创建。README与榜单定位也不能替代兼容性测试。wacrm的连接方式和授权未核验，本期不以它承诺跨平台客服集成。[仓库原页](https://github.com/ArnasDon/wacrm)。

### 4.4 投资与市场

| 记录与直接来源 | 原日期与口径 | 观察、推断边界与资本门槛 |
| --- | --- | --- |
| [M1 Crunchbase：11月新增独角兽放缓、深科技占多数](https://news.crunchbase.com/startups/new-unicorns-crunchbase-board-valuation-anthropic-ai-deeptech/) | 报道2026-12-16；统计2026年11月：新增23家，其中13家深科技 | 数据方称11月新增数量为年内最低；这是其独角兽榜口径的月度回顾。不能推断种子融资、客户需求或整个创业市场同步变弱。 **资本门槛：**部分深科技方向高；分类统计不代表所有软件创业都需大额资本。 |
| [M2 玮航科技：超亿元B轮，面向消防装备交付](https://m.pedaily.cn/news/573275) | 报道2026-12-16；B轮超人民币1亿元，精确金额未披露 | 投资界称盛世投资领投，资金面向产品研发、产能与服务体系；并描述仍处首台套交付和密集验证阶段。融资、订单、交付和收入必须分开，未独立核验交割与性能。 **资本门槛：**高；飞行平台、消防车辆、测试验证与售后，不按两周软件MVP推荐。[36氪公开列表](https://pitchhub.36kr.com/financing-flash) |
| [M3 Xulux：开发工具的代理使用评测](https://www.ycombinator.com/companies/xulux) | 12-17复核；Winter 2027 / Active | YC公司页称通过跨模型与运行框架的评测查找工具被代理弃用的原因。公司定位与批次可见，转化改善、客户付费和自动修复成效未核验。 **资本门槛：**低至中；先做有限任务评测，模型调用与维护成本需控制。[目录入口](https://www.ycombinator.com/companies)、[开发工具分类](https://www.ycombinator.com/companies/industry/developer-tools) |
| [M4 YC Winter 2027：离线部署与企业自有模型](https://www.ycombinator.com/rfs) | 12-17复核；最新可见仍为Winter 2027 | 本期关注AI for the Air-Gapped Economy与Own Your Intelligence：强调本地部署、业务评测和企业控制。属于投资偏好，不是本日新增订单、行业效果证明或采购预算。 **资本门槛：**任务评测可低成本验证；隔离基础设施、硬件和专门模型训练可能需要较高资本。 |

M1是数据方的回顾统计，M2是融资报道，M3是企业定位，M4是投资观点；四者都不是今日客户采购验证。Vorflux官方公司页也显示云代理交付供给，作为竞争反证读取；页面中的“近日融资”缺乏本次可确认的绝对公告日期，未另计为当日融资。[Vorflux官方公司页](https://www.ycombinator.com/companies/vorflux)。

### 4.5 客户主诉与已确认缺口

| 记录与原始来源 | 原日期及整体评级 | 事实身份与关键边界 |
| --- | --- | --- |
| [P1 The Weaving Circle：出现商户未设置的折扣](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1) | 评论2026-12-16；Facebook & Instagram整体3.9 / 6240评 | **近期具体主诉；根因与损失未核验。**商户询问为何出现未自行设置的折扣并要求补偿。仅为单方主诉；没有订单、促销配置与结算材料，无法判断折扣来源、谁承担成本或是否存在平台错误。 [销售渠道官方说明](https://help.shopify.com/en/manual/online-sales-channels/social-commerce/facebook-instagram-by-meta/index) |
| [P2 Italian Corner：Facebook渠道无法连接账户](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1) | 评论2026-12-16；Facebook & Instagram整体3.9 / 6240评 | **近期单用户主诉；未复现。**商户报告应用无法连接账户；没有错误码、角色或权限记录。与P1是同一应用的不同主诉，不能合并成同一故障或用两条评论推算发生率。  |
| [P3 LEMMO：无法访问账户且有未知收费](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1) | 评论及回复2026-12-11；Klaviyo整体4.7 / 3523评 | **近期主诉 + 厂商回应 + 已有官方路径。**商户自述无法访问或恢复账户、出现不知情收费；厂商回复称已通过邮件协助。官方已有账号访问和账单专用入口，不能写成无客服，也未验证收费不当或问题已解决。 [官方支持及访问入口](https://help.klaviyo.com/hc/en-us/articles/115001002272)、[取消与关闭区别](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[Shopify嵌入账户关系](https://help.klaviyo.com/hc/en-us/articles/56142616176667) |
| [P4 Swing Design：通知邮箱与CRM工单转交需求](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1) | 原评论2026-10-29；Shopify Inbox整体4.6 / 5843评 | **较旧但具体的集成主诉；今日复核，非新事故。**商户希望修改收通知邮箱，并将消息转入现有CRM，因为Shopify只是其渠道之一。官方说明通知发给有权限的用户且只能管理自身设置；不能由这条旧评论断言平台没有人工接管或所有导出能力。 [通知权限与设置](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/) |
| [P5 G-MOS：电商平台直连尚在计划](https://www.producthunt.com/products/g-mos) | 12-17读取；提问与回复显示15h ago，未确认绝对时间 | **用户提问 + 厂商确认；与L1同页，不算独立需求样本。**Rafał Groń询问缺少Merchant Feed的小型WooCommerce店如何接入；厂商确认现有CSV/XML、表格及Merchant Center接口可用，Shopify/WooCommerce直连待加入。是已确认的产品边界，不是故障或采购承诺。 [官网已有Feed工具](https://g-mos.com/product-feed-image-editor) |

P1与P2来自同一个应用列表，不是两类独立市场；P3的厂商回复不能证明已解决，也不能忽略；P4距离本期已数周，需重新访谈确认；P5与L1同页，是接入边界而非第二份客户损失证据。Facebook与Klaviyo评级采于01:19:36Z，Inbox采于01:18:36Z；评分和评论总数均不能用于估算事故概率。

## 5. 六个跨源主题

| 主题 | 证据标签与来源 | 推断与可追溯依据 |
| --- | --- | --- |
| 商品数据自动更新后，促销结果仍需验收 | **近期商户主诉 + 发布供给；非重复需求验证。**P1提出非预期折扣，P5暴露Feed接入边界；L1可自动更新素材，L5与G1/G10增加创作供给。P5与L1同页，不重复计算客户样本。 来源：Shopify App Store / Product Hunt / GitHub Trending。 | 推断：先做一家店一个市场的源数据、素材与落地页对照；只有确认实际错配后才考虑自动化。 [折扣主诉](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[Feed供给与边界](https://www.producthunt.com/products/g-mos)、[素材生成供给](https://www.producthunt.com/products/solid-labs)、[视频工具](https://github.com/kajisho5/ffmpeg-skill) |
| 登录、应用连接与订阅收费是不同状态 | **近期主诉 + 官方机制 + 相邻产品设计。**P2仅报告连接失败，P3涉及账户与收费；Klaviyo官方把账户访问、取消计划和关闭账户分开处理。L4展示分阶段状态设计，只是相邻参考。 来源：Shopify App Store / Klaviyo Help Center / Product Hunt。 | 推断：为负责多个商户软件的运营人员整理时间线、账号归属、发票与工单状态，先用官方支持路径验证服务价值。 [连接主诉](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[收费与访问主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[已有支持入口](https://help.klaviyo.com/hc/en-us/articles/115001002272)、[取消与关闭](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[分阶段状态示例](https://www.lovie.co/captable/) |
| 客服交接需要保留消息位置与责任人 | **较旧商户集成主诉 + 官方设置 + 新供给。**P4要求将Inbox消息交给已有CRM；通知权限已有文档。L3与T4分别提供工单上下文和页面反馈定位，二者不是另两名同类买家。 来源：Shopify App Store / Shopify Help Center / Product Hunt / Show HN。 | 推断：验收一个现有客服工作流的通知、认领、回查和回复闭环，先确认授权数据通路；不承诺不存在的Inbox接口。 [原始集成主诉](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1)、[通知机制](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/)、[工单供给](https://www.producthunt.com/products/gleap)、[网页反馈定位](https://tonen.app/) |
| 云端代理工作区增加CI兼容性验证任务 | **发布、开源与目录供给；缺独立买家损失。**L2提供云机器；T2只覆盖部分Actions语法，T3提供自有机器运行；G8已有审批流程，M3提供跨模型工具评测。没有本期客户日志证明迁移失败率。 来源：Product Hunt / Show HN / GitHub Trending / YC Company Directory。 | 推断：限定一个无外部写入的构建任务，对照本地调试、目标运行器和现有托管CI，记录不支持项而非宣称完全兼容。 [工作区供给](https://www.producthunt.com/products/superset-5)、[Stepci限制](https://github.com/vmskonakanchi/stepci/blob/main/README.md)、[Testpilot](https://github.com/testpilot-ci/testpilot/blob/main/README.md)、[现成编排](https://github.com/Tencent/LoopForge/blob/main/README.md)、[工具评测供给](https://www.ycombinator.com/companies/xulux) |
| 文档抽取、脱敏与状态确认要分别验收 | **厂商、社区与投资观点；尚无客户验证。**T1公开抽取方法及评测局限，T5披露本地文件处理与网络调用边界，L4要求导入逐行确认；M4支持企业控制，但不证明目标买家愿意付款。 来源：Show HN / Expand官方博客 / KeptPDF官方说明 / Product Hunt / YC Requests for Startups。 | 推断：以授权样本核对残留文本和必要业务字段，保留人工签认与未知项；哈希证书不证明敏感内容全部清除，抽取JSON也不证明事实正确。 [抽取说明及局限](https://expand.ai/blog/fast-accurate-structured-data-from-documents)、[网络边界](https://keptpdf.com/verify)、[导入复核](https://www.lovie.co/captable/)、[投资命题](https://www.ycombinator.com/rfs) |
| 资本向深科技集中，不等于轻量软件需求已证实 | **全球统计 + 中国融资 + YC投资命题。**M1是11月统计，M2是12-16披露的设备融资；M4关注受限环境部署。统计、融资与投资偏好分属不同证据，不能推算小团队获客或行业回暖。 来源：Crunchbase News / 36氪 / 投资界 / YC Requests for Startups。 | 推断：将硬件制造、现场安全验证和离线基础设施单列高资本路径；小团队只先验证明确交付岗位的有限服务。 [全球统计](https://news.crunchbase.com/startups/new-unicorns-crunchbase-board-valuation-anthropic-ai-deeptech/)、[中国消防融资](https://m.pedaily.cn/news/573275)、[YC方向](https://www.ycombinator.com/rfs) |

## 6. 五项机会与评分

全部为**未验证假设**。评分只安排下一轮研究，不代表成功率、投资回报或市场规模。下列客户数量、测试规模和时间安排是提案，尚未实施。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 一场促销的Feed、素材与落地页对照验收 | 12 | 18 | 9 | 14 | 7 | 4 | 64 |
| 02 账户失联时的账单与支持证据包 | 13 | 18 | 8 | 13 | 7 | 4 | 63 |
| 03 一个销售渠道到现有工单系统的交接验收 | 10 | 17 | 10 | 12 | 7 | 4 | 60 |
| 04 单个CI构建任务的隔离复现与迁移核对 | 6 | 18 | 11 | 12 | 6 | 4 | 57 |
| 05 对外共享账单PDF的脱敏与字段保留验收 | 5 | 17 | 10 | 12 | 6 | 4 | 54 |

### 01 一场促销的Feed、素材与落地页对照验收 — 64分

为已有商品投放的商户，在活动开始和结束时找出可确认的价格、币种、SKU及期限错配。

**买家：**使用者为商品运营；拟付款人为负责多个Shopify店铺的广告或电商服务商负责人。当前只有公开主诉和接入提问，没有访谈或预算承诺。

**窄MVP：**一家店、一个市场、20个SKU、一场活动；由运营确认预期价格和生效时区，用授权导出与预览截图逐项比较Feed、素材和落地页。交付错配、来源与复验清单，先人工执行。

**支持证据与反证：**P1是近期非预期折扣主诉，但无法据此认定Feed错误或商户实际承担费用。它只提供应核对促销状态的线索。 L1提供自动更新素材，P5确认直连接入仍有边界；L5/G10也已有创作工具。机会是一次实际活动的验收，不能把生成素材或CSV转换本身当独有价值。 [近期折扣主诉](https://apps.shopify.com/facebook/reviews?sort_by=newest&ratings%5B%5D=1)、[Feed产品与原始讨论](https://www.producthunt.com/products/g-mos)、[已有素材工具](https://g-mos.com/product-feed-image-editor)、[销售渠道能力](https://help.shopify.com/en/manual/online-sales-channels/social-commerce/facebook-instagram-by-meta/index)。

**主要风险：**折扣可能来自正确的配置或另一渠道机制，验收未必解决原主诉；现有Feed工具与代理商检查表也可能已经足够。

**评分依据：**需求12/30：近期单方主诉，无损失与配置核验；买家18/20：活动交付责任明确；跨源9/15：主诉与供给互补但无重复客户验证；两周14/15：人工样本可交付；分发7/10：服务商集中；防御4/10：易被现有工具覆盖。

**两周实验：**两周提案：访谈3家有下一场促销的服务商，获一家授权后完成20个SKU在活动前后两次对照；让运营签认真实错配，记录排查时间，并争取下一场活动的付费复验。

**停止条件：**拿不到预期价格或授权样本、无可确认错配，或原生预览与现有检查表已覆盖全部需求时停止。

**分发与可积累资产：**从公开Shopify投放与Feed管理案例筛20家服务商，优先近期有促销排期者；本期未外联。 客户认可的活动规则、SKU映射和历次错配记录；单次CSV映射与通用生成界面没有壁垒。

**资本门槛：**低；用现有导出、预览和人工核验，不建设广告投放网络。

### 02 账户失联时的账单与支持证据包 — 63分

为代管商户营销软件的服务商，把账户归属、访问故障、收费记录和支持处理状态整理成可交接材料。

**买家：**使用者为商户运营和客户经理；拟付款人为承担软件维护的电商代理商负责人。没有证据证明商户会单独购买账号恢复服务。

**窄MVP：**一个已授权商户、一个软件账户；整理管理员角色、故障时间、脱敏发票、错误截图和官方支持记录，列出已确认与未知状态，由账户所有者经官方入口提交。恢复访问和账单处理分别验收。

**支持证据与反证：**P3自述账户不可访问且有未知收费；厂商已回复协助。P2只提供相邻的渠道连接问题，不证明两者根因一致。 官方已有账户访问入口，取消计划、关闭账户与卸载Shopify应用也有明确区别。先核对现有路径，不能把仍有费用直接判为不当扣款；L4的分阶段状态只是设计参考。 [账户与收费主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[账号访问官方入口](https://help.klaviyo.com/hc/en-us/account-access-request)、[官方支持范围](https://help.klaviyo.com/hc/en-us/articles/115001002272)、[取消与关闭区别](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[卸载与账号关系](https://help.klaviyo.com/hc/en-us/articles/56142616176667)、[相邻状态设计](https://www.lovie.co/captable/)。

**主要风险：**真正问题可能仅需一次官方支持，附加服务价值很小；身份核验和退款决定掌握在平台，材料齐全也不能保证恢复或退费。

**评分依据：**需求13/30：近期具体主诉，收费事实未核实；买家18/20：维护职责清楚；跨源8/15：官方机制和相邻供给，不当作多个同类客户；两周13/15：能交付证据包但不控制平台解决时间；分发7/10；防御4/10。

**两周实验：**两周提案：访谈3家代管营销账号的服务商，获一家授权后整理一次在手案例，比较补充材料次数与人工耗时；只有愿为下一次账户交接付费才继续产品化。

**停止条件：**官方支持已一次解决、材料不能证明账户授权、需要接收密码或验证码，或客户要求保证退款时停止。

**分发与可积累资产：**从公开营销自动化维护套餐筛20家服务商；先确认是否承担账户交接与续费管理，未发送消息。 客户批准的角色清单、事件时间线及平台处理记录；公开帮助文档本身不构成壁垒。

**资本门槛：**低；人工整理与文档交付，不持有资金、不代理绕过身份核验。

### 03 一个销售渠道到现有工单系统的交接验收 — 60分

为多渠道商户确认新消息能到达责任人、可在原会话定位并形成可确认的回复闭环。

**买家：**使用者为客服主管；拟付款人为维护现有CRM与店铺集成的服务商负责人。直接需求来自一条10月旧评论，近期重复性未验证。

**窄MVP：**一个渠道、一个既有工单系统、10条获授权的合成测试会话。先核对通知与角色设置；仅用已存在的官方集成或人工脱敏交接，记录认领、会话链接和回复状态，不先建设通用收件箱。

**支持证据与反证：**P4明确要求CRM转交与通知地址控制；Shopify已有按用户权限工作的通知设置，不能声称其完全缺少通知或人工接管。 L3已提供带上下文的客服到工程流程，T4保留页面位置和反馈线程。它们说明成熟替代正在增加；未证明可以自动导出Inbox或直接连接商户现有CRM。 [原始集成主诉](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1)、[现有通知设置](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/)、[现有工单供给](https://www.producthunt.com/products/gleap)、[反馈定位供给](https://tonen.app/)。

**主要风险：**原生配置或现有客服软件已足够，且目标渠道可能没有可授权的接口；人工转交量少时难以形成持续付费。

**评分依据：**需求10/30：旧单样本；买家17/20：角色明确但额外预算未知；跨源10/15：原评、官方机制与两种供给；两周12/15：受授权数据通路限制；分发7/10；防御4/10：平台替代强。

**两周实验：**两周提案：先访谈3家多渠道商户，确认目前仍有交接遗漏；一家授权后跑10条测试会话，记录无法定位、无人认领和重复回复，再让客服主管判断是否值得付费维护。

**停止条件：**只需调整已有通知设置、无法取得合法的数据交接方式，或必须使用未公开接口与抓取登录后台时停止。

**分发与可积累资产：**从公开Shopify与CRM集成服务案例筛20家实施商；本期未进入客户后台或发送测试消息。 客户签认的交接责任表、渠道与工单映射以及验收历史；聊天界面本身易复制。

**资本门槛：**低；已有工具与有限服务，不开发全渠道客服平台。

### 04 单个CI构建任务的隔离复现与迁移核对 — 57分

为准备更换运行器的小型开发团队，说明一个构建任务为什么在本地、云工作区与目标CI中表现不同。

**买家：**使用者为构建维护工程师；拟付款人为小型SaaS技术负责人。本期只有工具供给和厂商问题陈述，尚无独立买家损失证据。

**窄MVP：**一个仓库的一条无生产写入构建任务；先列语法、镜像和环境依赖，在受支持步骤上复现失败并导出最小差异，再与现有托管CI结果对照。不承诺覆盖整个Actions语义。

**支持证据与反证：**T2提供逐步快照但明确缺少部分Actions语法，T3提供自有设备运行；两者并非相互等价或已经验证的完整替代。 L2增加云工作区供给，G8已有可重复流程与审批；M3提供工具使用评测，另有Vorflux云代理产品。通用编排已拥挤，切口应是一条客户任务的兼容性证据。 [Stepci范围](https://github.com/vmskonakanchi/stepci/blob/main/README.md)、[Testpilot](https://github.com/testpilot-ci/testpilot/blob/main/README.md)、[云工作区](https://www.producthunt.com/products/superset-5)、[现有交付编排](https://github.com/Tencent/LoopForge/blob/main/README.md)、[工具评测供给](https://www.ycombinator.com/companies/xulux)、[云代理竞争供给](https://www.ycombinator.com/companies/vorflux)。

**主要风险：**本地容器与真实CI、外部服务存在差异；排查成本可能高于迁移收益，客户也可能已用现成调试器解决。

**评分依据：**需求6/30：没有目标客户主诉；买家18/20：技术责任明确；跨源11/15：发布、开源与目录互证供给；两周12/15：须收窄语法和副作用；分发6/10；防御4/10：现成工具可替代。

**两周实验：**两周提案：访谈3家有运行器迁移任务的团队，获一家授权后对同一提交、固定依赖与环境做有限重复运行；交付失败复现、最小修复及未支持项，记录人工调试耗时。

**停止条件：**没有在手迁移任务、必须依赖未支持语法才能复现、需要生产凭据或外部写入，或现有CI调试已经足够时停止。

**分发与可积累资产：**从公开自托管CI与开发环境迁移案例筛20家小型服务商；不将仓库Star用户直接当作潜在付费客户。 获授权的任务依赖清单、环境差异和复现案例；不依赖模型或通用运行界面。

**资本门槛：**低至中；受控临时运行资源，不采购机器集群或运营公共CI云。

### 05 对外共享账单PDF的脱敏与字段保留验收 — 54分

为小型记账服务商，在把客户材料交给外包录入人员前核对敏感内容是否清除、必要金额和日期是否保留。

**买家：**使用者为资料整理人员；拟付款人为对文档交付负责的记账服务商负责人。当前没有原始客户投诉、访谈或支付承诺。

**窄MVP：**一家服务商、一种文档、10份授权样本；由负责人定义必须删除与保留的字段，使用现有本地工具处理，再人工检查可复制文本、元数据及关键数字。只交付残留、遗漏与未知清单，不出具会计或合规认证。

**支持证据与反证：**T5已提供本地脱敏与证书，官方验证页仍披露分析和使用计数；哈希只能标识文件，不能证明所有敏感内容已清除。 T1支持字段抽取但披露训练与开发集边界问题；L4已有人工导入确认，M4提出企业控制。它们都是供给或投资信号，不能替代本流程的付费验证。 [本地PDF工具](https://keptpdf.com/)、[网络与验证边界](https://keptpdf.com/verify)、[抽取方法与评测局限](https://expand.ai/blog/fast-accurate-structured-data-from-documents)、[既有导入复核](https://www.lovie.co/captable/)、[企业控制命题](https://www.ycombinator.com/rfs)。

**主要风险：**现有PDF工具可能已经足够；扫描图像、隐藏内容或抽取误差可能遗漏信息，增加复核成本。把材料发给模型也会改变隐私边界。

**评分依据：**需求5/30：仅供给，无买家证据；买家17/20：交付责任可定位；跨源10/15：不同验证层互补；两周12/15：依赖授权样本与人工标准；分发6/10；防御4/10：既有工具替代强。

**两周实验：**两周提案：访谈3家记账服务商，取得一家对10份样本的字段规则后盲检处理结果；记录漏删、误删、关键字段错漏与耗时，询问下一批是否愿意付费复核。

**停止条件：**无授权样本、不能确定可共享范围、处理必须上传到未经允许的服务，或原有PDF工具与流程已足够时停止。

**分发与可积累资产：**从公开账单整理和外包录入服务案例筛20家小型机构；本期没有收集真实账单。 客户认可的字段标准、文档类型与失败样本；提示词和通用脱敏规则没有单独壁垒。

**资本门槛：**低；现有工具和人工复核起步，专用训练与隔离硬件属于后续高资本扩展。

## 7. 拒绝、拥挤与暂不推进方向

- **通用客服机器人、云代理IDE和流程编排。** 本轮已有Gleap、Paradev、Vorflux及LoopForge；没有证据支持再造相同入口。优先验证一家客户的一条交付任务。[Gleap](https://www.producthunt.com/products/gleap)、[Paradev](https://www.producthunt.com/products/superset-5)、[Vorflux](https://www.ycombinator.com/companies/vorflux)、[LoopForge](https://github.com/Tencent/LoopForge/blob/main/README.md)。
- **再做广告生成器或通用Feed导入器。** G-MOS和Solid已有供给，G-MOS也计划补齐电商直连。短期缺口容易被厂商覆盖，不能单靠这一点立项。[G-MOS](https://www.producthunt.com/products/g-mos)、[Solid Labs](https://www.producthunt.com/products/solid-labs)。
- **承诺恢复账户、追回费用或认定平台错误。** 本期没有账单、配置和身份核验材料；官方访问支持路径已经存在。仅研究材料准备与交接，不把一条主诉当裁定。[原评](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[官方访问入口](https://help.klaviyo.com/hc/en-us/account-access-request)、[官方取消规则](https://help.klaviyo.com/hc/en-us/articles/1260805595309)。
- **因旧评论断言Inbox无法人工接管或另造全渠道平台。** 本期选入的是通知地址和CRM转交需求；原生通知按用户权限工作，需求需先排除配置问题。[原始评论](https://apps.shopify.com/inbox/reviews?sort_by=newest&ratings%5B%5D=1)、[通知设置](https://help.shopify.com/en/manual/inbox/configure-inbox/inbox-notifications/)。
- **把容器回滚、PDF哈希或结构化JSON当完整正确性证明。** 分别需要外部状态、残留内容及字段事实的独立核对。现有工具说明已公开适用边界，不能省掉客户验收。[Stepci](https://github.com/vmskonakanchi/stepci/blob/main/README.md)、[KeptPDF说明](https://keptpdf.com/verify)、[Extruct方法](https://expand.ai/blog/fast-accurate-structured-data-from-documents)。
- **直接复制消防飞行器、隔离硬件或专用模型训练。** 这类方向有资本与工程门槛，不纳入本期两周软件交付评分；融资与RFS只支持观察。[玮航融资](https://m.pedaily.cn/news/573275)、[YC投资命题](https://www.ycombinator.com/rfs)。
- **依赖绕过访问限制的采集。** 不基于IT桔子受限内容或36氪挑战页编造事件，也不将其作为商业交付的数据依赖。

## 8. 下一步实验

本节是建议，不是已开展的客户工作。

1. **第1—3天先找在手任务。** 优先一家有近期促销排期的服务商，或一家正处理账户访问与账单问题的商户维护商。确认责任人、授权样本和目前人工流程；没有实际任务就不开发。
2. **第4—7天交付一次有限结果。** 促销按20个SKU做对照；账户问题先整理单个账号材料并核对官方入口。分别记录客户认可的问题、误报、未确认项和实际耗时。
3. **第8—14天检查重复与付款。** 争取下一场活动、下一次账户交接或下一批资料的付费复验；把口头兴趣、明确报价、订单和实际付款分别记录。
4. **其余方向先过前提。** 客服交接须有现成合法通路；CI须有一条无生产副作用的迁移任务；PDF须有客户确认的删留规则。前提不成立便停止，不用新平台补齐所有缺口。
5. **用验收标准决定是否继续。** 只有客户确认结果有用、重复发生且愿付费，才将人工步骤做成工具。时间节省、修复完成和获得收入是不同结果。

## 9. 局限

这是选择性公开快照。PH采用站内12-16批次，HN只查看固定七日匹配中的最新100条；YC总目录无可读行，使用开发工具分类及个别公司页补足。GitHub数字和商店评级会继续变化，不能按跨报告差值推断增长。

需求质量仍有限：四条商城主诉分属三个应用，其中Inbox发表于10-29；P5只有相对时间，且是提问及产品边界。原评身份、配置、损失与最终处理结果未经独立核验，低分筛选也有选择偏差。机会04和05没有直接买家证据，因此需求分分别仅6/30与5/30。

官方文档、产品演示和README说明已有能力与限制，不等于本轮实测；KeptPDF的隐私承诺、Testpilot的隔离描述、Extruct的性能评测均未复现。Extruct披露的训练/开发集边界也要求后续另建客户样本集，而非沿用宣传成绩。[KeptPDF验证说明](https://keptpdf.com/verify)、[Testpilot README](https://github.com/testpilot-ci/testpilot/blob/main/README.md)、[Extruct原文](https://expand.ai/blog/fast-accurate-structured-data-from-documents)。

融资报道没有交割文件验证，目录身份不等于收入证明，RFS是同版观点。没有以厂商演示中的金额、工单或客户角色充当真实市场数据。未使用客户文档、生产凭据、真实支付或电话；所有MVP及实验仍待验证。

## 10. 本地校验

指定命令：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

指定校验已通过，实际输出：`Radar validation passed: 5 opportunities, 6 themes, 29 dataset rows`。

补充核对通过：29个记录ID唯一；六项评分维度均在上限内、加总正确且按总分降序；HN投稿时间和互动逐项匹配本轮API采样，均在固定七日窗口内且晚于上期截止；GitHub窗口Stars逐项匹配三窗采样。整体评级、来源URL格式、报告中的记录名称与主链接均已核对，未保留带凭据参数的链接。

README只在报告列表顶部新增12-17链接，历史内容保留。文件范围检查确认仅修改`src/data/radar.json`、本日报告与`README.md`，`git diff --check`通过。未提交、推送、部署或启动服务。结构与一致性校验不证明市场需求、产品效果或客户付费。
