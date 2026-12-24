# Startup Radar 创业机会日报｜2026-12-24

> UTC快照日：**2026-12-24**；公开资料整理截止：**2026-12-24T01:20:40Z**。
> GitHub三窗读取于01:17:36—01:17:37Z，HN互动于01:17:35Z；入选商城原评于01:18:56—01:18:58Z，整体评级读取时刻逐条列明。其他网页以整理截止归档，可能包含缓存，不表示同秒抓取。
> 本期：**5款当前发布、5个技术社区项目、10个Trending仓库、4条市场信号、5条具体主诉，共29条记录；7个跨源主题、6个未验证机会。**

优先研究**Klaviyo降档生效与账单交接核验（64分）**、**评论迁移前的资产与展示差异验收（62分）**和**Canvas切换前的应用组件兼容性检查（61分）**。这些是小范围服务假设，没有真实账户复现、客户采访或付款承诺。原始线索见[Klaviyo原评](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[Judge.me原评](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)。

改变本期排序的是原生能力与边界：降档有生效账期；评论导入后仍可另行添加视频；Canvas对应用组件有明确限制。先验证一次交接是否有价值，再考虑开发。[计费机制](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[导入说明](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[Canvas限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements)。

## 1. 方法与时间口径

研究前读取了[研究方法](startup_radar_method_zh.md)、原JSON和最近的[12-22报告](startup_radar_2026-12-22_zh.md)。评分按下表相加，满分100，仅用于安排研究顺序，不代表成功率、市场规模或投资建议。

| 维度 | 上限 | 评分依据 |
| --- | ---: | --- |
| 需求证据 | 30 | 优先近期具体损失与支出；缺账单、日志、重复频次和付费证据则降分 |
| 买家清晰度 | 20 | 分开使用者、批准者与拟付款人 |
| 跨源共振 | 15 | 区分商户主诉、原生机制、技术供给和投资观点，不按链接数打分 |
| 两周可验证性 | 15 | 一个客户、一条流程、有限授权样本，有明确验收项 |
| 分发路径 | 10 | 前20家潜在客户的可操作筛选方法，非已取得线索数 |
| 防御性 | 10 | 已签认规则、例外和失败样本；通用界面或模型调用不构成壁垒 |

**观察与推断分开。** 产品功能和客户合同属于厂商自述，融资属于公告或数据方统计，评论是单方主诉；主题、评分、MVP和实验是本报告推断。Stars、票数、评级、评论和融资都不证明需求或收入。本轮只读公开资料，没有安装候选项目、运行其代码、访问私人账户或发送外联。

- **GitHub：**三窗均为Language Any / Spoken Language Any；窗口Stars分开保存，不相加、不当总Stars。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
- **Product Hunt：**12-24 UTC读取时首页批次对应站内12-23。Lelu有Featured归档；其余四项由当前首页和产品页“Launching today”确认，未取得独立历史发布日期。批次日期不等于首次上线日，不采集Promoted或易变票数。[当前首页](https://www.producthunt.com/)、[12-23归档](https://www.producthunt.com/leaderboard/daily/2026/12/23)。
- **Show HN：**固定七日为**2026-12-17T01:00:00Z至2026-12-24T01:00:00Z**，跨度604800秒。API返回1284个匹配，本轮查看最新100条，精选五项均为12-23投稿。截止时刻之后的投稿不在本次样本，亦非七日全量热度排名。[固定查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1797469200%2Ccreated_at_i%3C%3D1798074000&hitsPerPage=100)。
- **Marketplace：**定向读1星评论，不能估计总体故障率。7个应用评论页可读，选5条覆盖3个应用；原评年龄依次为3、3、15、13、33天。整体评级与原评星级分列；精确评数取页面总数或星级计数加总，不从“51K”等缩写推算。
- **独立性：**HN作者与其README是同一供给方；官方帮助页与同平台商户评论也不是两个独立需求样本。关联店重复同一计费事件仅保留一组。
- **访问：**只用公开匿名网页和API；遇412或安全检测停止，不处理挑战、不更换身份、不绕过登录或限流。

## 2. 相比12-22的实质变化

| 项目 | 本期变化 | 判断影响 |
| --- | --- | --- |
| 发布 | 五项全部替换为L1—L5，聚焦调用审批、观测、故障材料与邮件基础设施 | 新发布主要是供给；没有因功能丰富而提高需求分 |
| 技术社区 | 上期六项退出本期精选，新选五项12-23投稿T1—T5 | 从账单转换、迁移与落盘恢复转向检查门禁、修订冲突和任务资源 |
| Trending | 23/14/18条，合计55条、52个去重仓库；上期15/13/18、46条、41个 | 十个精选中六个新入选；3FS、anarlog、context-mode、cursor/plugins四个重新采样。组成变化不代表市场增长率 |
| 市场 | M1换为12-23融资分布，M2换为荷声投资方公告，M3换为Plover Labs | RFS仍同版，只改变选读重点；不伪装成新增融资 |
| 需求 | P1—P5均不在12-22需求表；两条Judge.me和两条Klaviyo症状分开，同时说明同平台集中 | P5较早，仅作观察背景；没有把所有问题写成今天发生 |
| 机会 | 六个假设重新评分，前三项围绕实际商户变更 | 上期商品接入、订阅改期、订单字段等移出本期优先表，不表示已经解决；后三项仍是供给驱动的低证据提案 |

当期出处见[PH首页](https://www.producthunt.com/)、[HN查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1797469200%2Ccreated_at_i%3C%3D1798074000&hitsPerPage=100)、[GitHub日榜](https://github.com/trending?since=daily)、[全球统计](https://news.crunchbase.com/ai/venture-funding-startups-2026-charts-data/)、[中国投资公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)、[YC公司页](https://www.ycombinator.com/companies/plover-labs)；上期基线来自[12-22报告](startup_radar_2026-12-22_zh.md)。

## 3. 来源覆盖与访问限制

| 来源 | 覆盖 | 观察与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 23 / weekly 14 / monthly 18 | 三窗均确认Language Any / Spoken Language Any；55条窗口记录、52个去重仓库，精选10个。窗口Stars不相加，不当作采用量。 [weekly](https://github.com/trending?since=weekly)、[monthly](https://github.com/trending?since=monthly) |
| [Product Hunt](https://www.producthunt.com/) | 5款当前发布 / 首页站内12-23批次 | 读取首页、五个产品页及12-23 Featured/All归档。Lelu在Featured中；其他四项由当前首页及产品页确认。排除Promoted，不保留票数，不称首次上线。 [Featured归档](https://www.producthunt.com/leaderboard/daily/2026/12/23)、[All归档](https://www.producthunt.com/leaderboard/daily/2026/12/23/all) |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1797469200%2Ccreated_at_i%3C%3D1798074000&hitsPerPage=100) | 1284匹配 / 查看最新100条 / 精选5条 | 固定七日为12-17T01:00:00Z至12-24T01:00:00Z；只查看第一页100条，五项均为12-23投稿。互动绑定01:17:35Z，不声称七日全量排行。 |
| [YC Company Directory](https://www.ycombinator.com/companies) | 开发工具分类 + Plover Labs公司页 | 总目录没有可读正文，分类和公司页可读。记录Fall 2026 / Active及当前定位；公司自述的客户合同未独立验证。 [可读分类](https://www.ycombinator.com/companies/industry/developer-tools)、[公司页](https://www.ycombinator.com/companies/plover-labs) |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027同版复核 | 仍为Winter 2027；本期选读隔离环境部署与AI辅助专业服务，不标作今日新发布，也不当作采购需求。 |
| [Crunchbase News](https://news.crunchbase.com/ai/venture-funding-startups-2026-charts-data/) | 12-23全球AI融资分布统计 | 使用数据方公开文章，金额口径截止2026年前11个月；没有进入付费数据库，也不将部分年度统计写成全年终值。 |
| [36氪 + 启明创投](https://pitchhub.36kr.com/financing-flash) | 公开融资列表 + 荷声投资方公告 | 列表可读；荷声、哈泰两条详情显示安全检测后停止。荷声改用12-23启明公告；金额按一手公告写亿元级，不拆分单轮。 [投资方公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)、[受限荷声详情](https://36kr.com/newsflashes/4124172258021376)、[受限哈泰详情](https://36kr.com/newsflashes/4124544254169353) |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 无事件纳入 | 网页工具不可读，普通匿名请求返回412后停止；未登录、处理挑战或更换身份。中国融资采用可读公开列表及投资方公告。 |
| [Shopify App Store](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1) | 7个应用评论页可读 / 精选5条、3个应用 | 定向读取最新1星评论；原评年龄3、3、15、13、33天。关联店评论去重；空白原评和过旧样本不填充需求，shopify-flow地址404。 [Judge.me](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[Search & Discovery](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1) |
| [官方文档与项目边界](https://help.klaviyo.com/hc/en-us/articles/115000976672) | 计费、导入、Canvas、Word与执行范围 | 核对原生降档、导入后补视频、Canvas组件限制及Word合并。Klaviyo两篇文档对自动降档可搭配选项表述不同，保留为待核实项。 [计费偏好](https://help.klaviyo.com/hc/en-us/articles/4405883690651)、[评论导入](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[Canvas限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements)、[Word原生合并](https://support.microsoft.com/en-us/word/combine-document-revisions)、[Lelu执行范围](https://github.com/Lelu-ai/lelu/blob/main/README.md) |

GitHub Trending及商城评论在网页工具中出现内部错误，普通匿名HTTPS可读；沙箱DNS失败后使用获准的只读网络请求。这与来源自身的访问拒绝分开记录。[IT桔子](https://www.itjuzi.com/)返回HTTP 412后停止；[荷声详情](https://36kr.com/newsflashes/4124172258021376)、[哈泰详情](https://36kr.com/newsflashes/4124544254169353)显示安全检测，未继续处理挑战。荷声改用[启明创投公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)；哈泰只作为列表覆盖，不加入市场事件表。

YC总目录无可读正文，改读公开分类与公司页。[shopify-flow评论地址](https://apps.shopify.com/shopify-flow/reviews?sort_by=newest&ratings%5B%5D=1)返回404，没有拿其他应用评论顶替。没有使用Dealroom、Crunchbase付费资料或任何私人文档。

## 4. 来源快照

编号与JSON一致；功能说明均未经本轮运行验证。网页会继续变化，以下时间与统计口径仅固定本轮观察。

### 4.1 当前产品发布

| 产品与直接来源 | 日期口径 | 观察与边界 |
| --- | --- | --- |
| [L1 Lelu](https://www.producthunt.com/products/lelu-ai) | 12-24 UTC读取；当前首页发布批次对应站内12-23 | 此次更新提供本地MCP服务及代理模式，审批绑定所见参数；作者明确仅添加可选工具不构成强制执行。 [本期Featured归档](https://www.producthunt.com/leaderboard/daily/2026/12/23)、[作者边界](https://github.com/Lelu-ai/lelu/blob/main/README.md) |
| [L2 Axiom MCP](https://www.producthunt.com/products/axiomhq) | 12-24 UTC读取；当前首页发布批次对应站内12-23 | 此次更新把工程师使用的机器数据查询接入代理，强调宽表与输出预算；没有复测诊断准确率。 [当前发布首页](https://www.producthunt.com/) |
| [L3 TraceX](https://www.producthunt.com/products/tracex) | 12-24 UTC读取；当前首页发布批次对应站内12-23 | 此次更新以录屏和讲解生成带时间点的复现材料，再只读调查并提出修复PR；仍标私人测试版。 [当前发布首页](https://www.producthunt.com/) |
| [L4 Browser use Permission Layer for agents](https://www.producthunt.com/products/browser-use-permission-layer-for-agents) | 12-24 UTC读取；当前首页发布批次对应站内12-23 | 产品页将浏览与付款、发送、删除等动作分流；规则和模型判断的覆盖率未在本轮验证。 [当前发布首页](https://www.producthunt.com/) |
| [L5 GentleMail](https://www.producthunt.com/products/gentlemail) | 12-24 UTC读取；当前首页发布批次对应站内12-23 | 产品页提供自有Cloudflare账户中的邮件、API和MCP，营销发送使用自有SES；没有验证送达率或总运维成本。 [当前发布首页](https://www.producthunt.com/) |

L1—L3为产品页所示的后续发布或更新，不能按公司首次上线计数。L2—L5的当期证据来自首页及产品页，归档可读部分没有独立确认其历史发布日期。

### 4.2 最近七日技术社区

互动快照统一为**2026-12-24T01:17:35Z**；这些精选仅有1—2 points、0 comments，不能称获得社区需求验证。投稿新不代表仓库新。RigLock的README网页工具标缓存3天，内容与读取时刻的差异保留。

| 项目与原帖 | 投稿及互动快照 | 一手说明与边界 |
| --- | --- | --- |
| [T1 Hookclamp](https://news.ycombinator.com/item?id=51029505) | 投稿2026-12-23T21:59:38Z；2 points / 0 comments（2026-12-24T01:17:35Z快照） | README描述本地钩子、受保护文件规则及精简测试输出；未实测运行时覆盖与误拦截。 [项目一手说明](https://github.com/minh27ten/hookclamp/blob/main/README.md) |
| [T2 RigLock](https://news.ycombinator.com/item?id=51025884) | 投稿2026-12-23T17:13:39Z；2 points / 0 comments（2026-12-24T01:17:35Z快照） | README描述将编写与复核分离，并提供无需模型调用的静态检查；独立调度不保证检查充分。 [项目一手说明](https://github.com/Wilson1030/RigLock/blob/main/README.md) |
| [T3 Mergeclause](https://news.ycombinator.com/item?id=51029358) | 投稿2026-12-23T21:49:21Z；2 points / 0 comments（2026-12-24T01:17:35Z快照） | README描述三方合并为Word修订，重叠编辑保留为冲突；原生Word已有合并功能，增量价值待测。 [项目一手说明](https://github.com/AnmolSahai/mergeclause/blob/main/README.md)、[Word原生合并](https://support.microsoft.com/en-us/word/combine-document-revisions) |
| [T4 Tillpad](https://news.ycombinator.com/item?id=51027239) | 投稿2026-12-23T18:53:34Z；1 points / 0 comments（2026-12-24T01:17:35Z快照） | 官网宣称每项任务有独立工作区、费用上限和删除回执；回执不是本轮独立核验的数据清除证明。 [项目一手说明](https://tillpad.dev/) |
| [T5 InfiniteGPU](https://news.ycombinator.com/item?id=51029558) | 投稿2026-12-23T22:03:31Z；2 points / 0 comments（2026-12-24T01:17:35Z快照） | README区分自有PC与付费网络，并提示网络延迟和参与节点可见数据；未测速度、成本或隔离效果。 [项目一手说明](https://github.com/Scalerize/InfiniteGpu/blob/main/README.md) |

### 4.3 GitHub Trending三个窗口

55条窗口记录、52个去重仓库中精选10个；同一仓库跨窗只占一行。下列数值是榜单展示的窗口增量，不是总Stars，也不能跨窗口累加。

| 仓库与直接来源 | 窗口展示值 / UTC读取 | 观察与边界 |
| --- | --- | --- |
| [G1 NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | daily +2957 stars；daily 2026-12-24T01:17:37Z | 榜单描述桌面、浏览器和终端操作代理；本轮没有运行或审计其隔离。 [daily榜](https://github.com/trending?since=daily) |
| [G2 alibaba/open-code-review](https://github.com/alibaba/open-code-review) | daily +414 stars；daily 2026-12-24T01:17:37Z | 榜单描述确定性流水线结合模型审阅；实际缺陷覆盖率和误报率未知。 [daily榜](https://github.com/trending?since=daily) |
| [G3 mlflow/mlflow](https://github.com/mlflow/mlflow) | daily +14 stars；daily 2026-12-24T01:17:37Z | 榜单定位为调试、评估和监控平台；已有成熟工具是新建通用评测台的竞争反证。 [daily榜](https://github.com/trending?since=daily) |
| [G4 pydantic/pydantic](https://github.com/pydantic/pydantic) | daily +34 stars；daily 2026-12-24T01:17:37Z | 榜单描述Python类型驱动校验；格式有效不能证明业务事实正确。 [daily榜](https://github.com/trending?since=daily) |
| [G5 vllm-project/vllm](https://github.com/vllm-project/vllm) | daily +55 stars；daily 2026-12-24T01:17:37Z | 榜单定位为模型推理与服务引擎；不将项目宣传视为本轮成本测试。 [daily榜](https://github.com/trending?since=daily) |
| [G6 deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | weekly +1847 stars；weekly 2026-12-24T01:17:36Z | 榜单面向训练与推理存储；生产集成和设备成本需单独验证。 [weekly榜](https://github.com/trending?since=weekly) |
| [G7 fastrepl/anarlog](https://github.com/fastrepl/anarlog) | weekly +3416 stars；weekly 2026-12-24T01:17:36Z | 榜单描述本地SQLite、无会议机器人及自带模型凭据；本地保存不等于所有模型调用离线。 [weekly榜](https://github.com/trending?since=weekly) |
| [G8 google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | weekly +2498 stars；monthly +3336 stars；weekly 2026-12-24T01:17:36Z；monthly 2026-12-24T01:17:37Z | 周榜和月榜均出现；官方技能供给不能证明企业采购。 [weekly榜](https://github.com/trending?since=weekly)、[monthly榜](https://github.com/trending?since=monthly) |
| [G9 mksglu/context-mode](https://github.com/mksglu/context-mode) | monthly +9936 stars；monthly 2026-12-24T01:17:37Z | 榜单描述本地沙箱和检索控制上下文；没有复测压缩率及任务质量。 [monthly榜](https://github.com/trending?since=monthly) |
| [G10 cursor/plugins](https://github.com/cursor/plugins) | monthly +8802 stars；monthly 2026-12-24T01:17:37Z | 榜单为插件规范及官方插件；通用插件入口已有平台供给。 [monthly榜](https://github.com/trending?since=monthly) |

### 4.4 当前投资与市场信号

| 信号与直接来源 | 发布或观察口径 | 事实边界与资本强度 |
| --- | --- | --- |
| [M1 AI融资金额集中，不能外推到普通创业团队](https://news.crunchbase.com/ai/venture-funding-startups-2026-charts-data/) | 12-23发布；2026年前11个月AI每月占全球风投金额56%—92% | 数据方统计显示各月金额向AI集中；统计截止为前11个月，不是全年终值，也不是融资笔数占比。 数据方公开统计；金额口径；资本强度：基础模型等方向资本较重；本条不是投入建议。 |
| [M2 荷声科技：A1、A2轮支持芯片级超声平台](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮) | 12-23投资方公告；两轮累计亿元级，精确金额未披露 | 启明确认领投A1，资金用于平台迭代和模组交付等；36氪列表写数亿元，采用一手公告的较粗口径，不推算单轮金额。 投资方公告；未核验交割、收入或临床效果；资本强度：高；芯片研发、制造与专业应用验证，非两周完整产品。[36氪公开列表](https://pitchhub.36kr.com/financing-flash) |
| [M3 Plover Labs：以确定性门禁承接代理代码](https://www.ycombinator.com/companies/plover-labs) | 12-24读取；目录标Fall 2026 / Active | 公司页描述把代码库既有错误转成合并检查，并自述已有企业合同；未向客户核实，不能作为独立采购证据。 官方目录中的公司自述；不是本日新融资；资本强度：有限检查交付低至中；企业集成和长期维护另计。[开发工具分类](https://www.ycombinator.com/companies/industry/developer-tools) |
| [M4 YC Winter 2027：本地部署与AI辅助专业服务](https://www.ycombinator.com/rfs) | 12-24复核仍为Winter 2027；没有发现新版 | 本期选读AI for the Air-Gapped Economy和The $15-an-Hour Expert；这是投资人愿望，不能充当客户预算、监管结论或真实工资。 同版投资观点重新选读；非今日发布；资本强度：专业流程验证可轻量；完整隔离部署、硬件与认证资本较重。 |

M1采用全球风投金额口径，不把AI占比外推为获投企业比例。M2公告与媒体可能同源，精确金额保持未知；未引用企业收入、临床计划或技术性能作为已验证结果。M3的客户合同说法仅是公司自述。M4与上期同版，本次没有发现新一季RFS。

### 4.5 具体客户主诉与评级

| 原评与直接来源 | 日期、评级及定位 | 主诉与反证 |
| --- | --- | --- |
| [P1 femdisc：联系人减少后，降档入口和账单未如预期变化](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1) | 原评2026-12-21；应用整体4.7 / 3541评；3天前；原评ID 2468819，1星；原评读取2026-12-24T01:18:56Z；评级读取2026-12-24T01:18:25Z | 12-21原评称清理联系人后仍被按旧档计费；关联店femdisc.fr重复同一案例，合并为一组。未取得账单；不判定超收。 [计费机制](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[偏好设置](https://help.klaviyo.com/hc/en-us/articles/4405883690651) |
| [P2 Firma Etérea：Canvas中不能启用评论组件](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1) | 原评2026-12-21；应用整体5.0 / 51873评；3天前；原评ID 2469274，1星；原评读取2026-12-24T01:18:57Z；评级读取2026-12-24T01:18:26Z | 12-21原评称新Canvas模式无法启用widget。Shopify文档列有app block/embed编辑限制；尚未验证该店具体主题。 [Canvas限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements) |
| [P3 immunizeLABS：旧评论验证标记和视频迁移不符预期](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1) | 原评2026-12-09；应用整体5.0 / 51873评；15天前；原评ID 2456923，1星；原评读取2026-12-24T01:18:57Z；评级读取2026-12-24T01:18:26Z | 12-09原评担心旧评论和UGC迁移。官方普通导入不带验证标记、不直接导视频，但允许后续编辑添加视频；未验证不等于虚假。 [导入限制与后续编辑](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[来源和验证规则](https://judge.me/terms) |
| [P4 LEMMO：账号无法恢复时仍出现收费](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1) | 原评2026-12-11；应用整体4.7 / 3541评；13天前；原评ID 2458448，1星；原评读取2026-12-24T01:18:56Z；评级读取2026-12-24T01:18:25Z | 12-11原评称无法访问、恢复账号并遭遇未知收费；厂商同日回复称已通过邮件联系。恢复结果、费用原因与责任均未知。  |
| [P5 Van Der Schueren：搜索返回大量不相关商品](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1) | 原评2026-11-21；应用整体2.7 / 515评；33天前；原评ID 2437076，1星；原评读取2026-12-24T01:18:58Z；评级读取2026-12-24T01:18:58Z | 11-21原评描述搜索结果相关性退化，11-20另一商户有相近主诉。距快照33天，缺查询样本及当前配置，不作为本日新事故。  |

**去重与剔除。** femdisc.fr与femdisc描述同一联系人清理事件，只保留P1；“tatazy”空白评论不形成需求事实。Stock Sync的12-11原评为空，12-15厂商回复虽解释供应商超时并称恢复，不能改写为商户已证实的持续故障。PageFly、Order Printer Pro与Shopify Bundles可读的低分样本较旧，未填入本期需求表。[Klaviyo原页](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[Judge.me原页](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[Stock Sync](https://apps.shopify.com/stock-sync/reviews?sort_by=newest&ratings%5B%5D=1)、[PageFly](https://apps.shopify.com/pagefly/reviews?sort_by=newest&ratings%5B%5D=1)、[Order Printer Pro](https://apps.shopify.com/order-printer-pro/reviews?sort_by=newest&ratings%5B%5D=1)、[Shopify Bundles](https://apps.shopify.com/shopify-bundles/reviews?sort_by=newest&ratings%5B%5D=1)。

**三项不能省略的反证：**

1. Klaviyo计费总览将自动降档与flexible sending关联，偏好设置页还列出None；两者表述并不完全一致。本期不据此硬编码可选项，以账户实际界面、合同类型和支持确认作为下一步证据。[总览](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[偏好细则](https://help.klaviyo.com/hc/en-us/articles/4405883690651)。
2. Judge.me普通导入说明与条款对验证条件的表述范围不同；有订单材料也不代表工具可以自行授予徽章。以目标平台确认为准，不把未验证标记等同虚假评价，不把视频批量导入限制写成完全无法添加视频。[导入说明](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[验证规则](https://judge.me/terms)。
3. Canvas限制适用于组件配置路径，不能由一条评论推断所有主题都无法显示Judge.me。未取得P2的具体主题和设置，检查方案应保留“待复现”。[官方限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements)。

## 5. 跨源主题

以下“跨源”包含相邻工程参考和竞争供给，不等同独立客户验证。

### 5.1 联系人、权限和套餐状态要分别核对

**证据标签：近期主诉 + 官方机制 + 相邻供给；尚无独立账单。** 来源：Shopify App Store、Klaviyo Help Center、Show HN、Product Hunt。

观察：P1/P4涉及套餐变更及账户访问；T4提供费用上限，L5提供自有账户部署。后三者不是同类计费事件。

推断：先做单账户变更前后和生效日的交接表；支出下降须等真实后续账单，不能由删除联系人或部署成功推算。

直接来源：[主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[计费机制](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[费用上限供给](https://tillpad.dev/)、[邮件部署供给](https://www.producthunt.com/products/gentlemail)。

### 5.2 迁移要保留内容、归属和展示状态

**证据标签：评论迁移主诉 + 官方导入机制 + 相邻文件工具。** 来源：Shopify App Store、Judge.me Help Center、Show HN、Microsoft Support。

观察：P3关注历史评论和媒体；T3保留作者修订及冲突。评论真实性与合同修订不是同一个需求样本。

推断：先交付迁移差异清单和需人工处理项；普通导入不附验证标记，不应把它改成虚假评论或承诺恢复认证。

直接来源：[迁移原评](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[导入边界](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[修订工具](https://github.com/AnmolSahai/mergeclause/blob/main/README.md)、[原生合并](https://support.microsoft.com/en-us/word/combine-document-revisions)。

### 5.3 页面可生成，既有组件和结果仍需验收

**证据标签：新旧商户主诉 + 平台限制 + 故障交接产品。** 来源：Shopify App Store、Shopify Help Center、Product Hunt。

观察：P2是近期Canvas主诉，P5是33天前搜索相关性主诉；L3提供录屏到诊断的交接。时间和问题类型分开记录。

推断：主题切换先核对关键组件，搜索另留查询样本；录屏能提供线索，但不能单独证明根因或回归已修复。

直接来源：[组件原评](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[搜索原评](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[Canvas边界](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements)、[诊断供给](https://www.producthunt.com/products/tracex)。

### 5.4 工具审批必须连接实际执行路径

**证据标签：多项发布 + 社区钩子 + Trending；仅供给共振。** 来源：Product Hunt、Show HN、GitHub Trending、Lelu README。

观察：L1/L4处理执行前审批，T1提供钩子；G1提供电脑操作代理。作者说明与榜单都未证明目标买家损失。

推断：先验证一个既有流程的审批、拒绝与人工接管；不能把可选审批工具当成所有动作都受控。

直接来源：[调用审批](https://www.producthunt.com/products/lelu-ai)、[浏览器审批](https://www.producthunt.com/products/browser-use-permission-layer-for-agents)、[钩子](https://github.com/minh27ten/hookclamp/blob/main/README.md)、[执行边界](https://github.com/Lelu-ai/lelu/blob/main/README.md)、[电脑代理](https://github.com/NVIDIA/NOCA)。

### 5.5 把已知错误转成可重复检查，而非增加一轮模型意见

**证据标签：YC公司自述 + 社区工具 + 开源供给；需求偏弱。** 来源：YC Company Directory、Show HN、GitHub Trending。

观察：M3、T1/T2与G2/G3分别提供合并门禁、独立复核及评估工具；没有本轮独立客户验收记录。

推断：小团队先收集一类真实返工，比较原有CI与新增检查的漏检、误报和维护成本；通用审阅台竞争充分。

直接来源：[公司供给](https://www.ycombinator.com/companies/plover-labs)、[检查工具](https://github.com/minh27ten/hookclamp/blob/main/README.md)、[独立复核](https://github.com/Wilson1030/RigLock/blob/main/README.md)、[代码审阅](https://github.com/alibaba/open-code-review)、[评估平台](https://github.com/mlflow/mlflow)。

### 5.6 自有账户、本地存储和完全隔离是不同交付承诺

**证据标签：产品发布 + 项目边界 + YC观点 + Trending。** 来源：Product Hunt、Show HN、YC Requests for Startups、GitHub Trending。

观察：L5是自有云账户，G7强调本地记录，T5涉及跨PC数据，M4希望服务隔离环境；不能把这些定位统一标为离线。

推断：先列清数据保存、计算位置与外部依赖，再限定可交付场景；尚无足够买家证据把通用本地AI部署排为高分机会。

直接来源：[自有账户](https://www.producthunt.com/products/gentlemail)、[跨PC边界](https://github.com/Scalerize/InfiniteGpu/blob/main/README.md)、[本地记录](https://github.com/fastrepl/anarlog)、[投资观点](https://www.ycombinator.com/rfs)。

### 5.7 资本集中支持供给扩张，不决定小团队选题

**证据标签：全球统计 + 中国投资方公告 + YC观点。** 来源：Crunchbase News、启明创投、36氪、YC Requests for Startups。

观察：M1记录AI融资金额集中，M2涉及芯片与超声模组；M4包含部署及专业服务。金额、技术落地和采购意愿是不同证据。

推断：小团队优先测试一个验收或交接环节；芯片制造、硬件平台和完整隔离部署应单列资本较重方向。

直接来源：[全球统计](https://news.crunchbase.com/ai/venture-funding-startups-2026-charts-data/)、[中国投资公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)、[公开融资列表](https://pitchhub.36kr.com/financing-flash)、[YC观点](https://www.ycombinator.com/rfs)。

## 6. 机会排序与详细分析

所有机会均为**未验证假设**。01—03有具体商户线索，仍缺原始业务材料；04—06主要由供给与官方功能启发，需求分仅5—6/30。人数、样本数和两周安排是实验提案，不是已执行结果。

| 排序 / 假设 | 需求 /30 | 买家 /20 | 跨源 /15 | 验证 /15 | 分发 /10 | 防御 /10 | 总分 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 01 Klaviyo降档生效与账单交接核验 | 14 | 18 | 7 | 14 | 7 | 4 | 64 |
| 02 评论迁移前的资产与展示差异验收 | 12 | 18 | 8 | 13 | 7 | 4 | 62 |
| 03 Canvas切换前的应用组件兼容性检查 | 12 | 18 | 8 | 13 | 6 | 4 | 61 |
| 04 代理合并门禁的历史事故回放 | 6 | 17 | 10 | 12 | 6 | 5 | 56 |
| 05 单一浏览器工作流的审批覆盖验收 | 5 | 17 | 10 | 12 | 6 | 4 | 54 |
| 06 Word合同双人修订的冲突交接 | 5 | 16 | 7 | 12 | 5 | 4 | 49 |

### 01. Klaviyo降档生效与账单交接核验｜64分

**假设：**为负责多店营销账户的服务商核对清理、选档、权限和生效日，交付可追溯的待处理清单。

**买家：**使用者是营销运营；拟付款人是管理客户Klaviyo账户的服务商或店主。尚无额外付费承诺。

**窄MVP：**一家店、一个Profiles & Email账户、一个账期。只读整理活跃联系人计数、当前套餐、变更历史、生效日期和账单，区分待刷新、待选档、待生效与需平台支持，不代删联系人。

**支持证据：**

- P1是近期具体变更主诉；关联店的相同事件只算一组。
- 官方已有降档路径；两篇文档对自动降档可搭配选项表述不同，须以该账户可见设置和平台确认复核。

直接来源：[原评与厂商回复](https://apps.shopify.com/klaviyo-email-marketing/reviews?sort_by=newest&ratings%5B%5D=1)、[计费总览](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[设置细则](https://help.klaviyo.com/hc/en-us/articles/4405883690651)。

**主要风险：**可能只是原生设置或账期解释；没有账单和变更记录不能判定多收费。平台端问题无法由外部工具修复，节省及退款均不能承诺。

**两周实验：**访谈3家有在手降档任务的营销服务商，选1个授权账户回放一次变更，记录尚未解释的计费项和支持往返次数。向下一账期复核报价；若账期晚于两周，保持节省未知。

**停止条件：**原生界面一次解释全部差异、没有重复任务或拿不到账单时停止；不得以失联为由尝试绕过账号恢复流程。

**分发：**从公开展示Klaviyo代运营案例的服务商中筛前20家，优先有近期套餐调整者；本轮未外联。

**防御性：**客户确认的套餐、账期与变更历史映射；一般提醒功能容易被原厂覆盖。

**资本强度：**低；单账户只读分析和人工交接。

**评分依据：**需求14：近期具体但单方且关联店重复；买家18：账户责任清晰；跨源7：同生态主诉与机制；验证14：只读单账期；分发7：营销服务商；防御4：规则公开。

### 02. 评论迁移前的资产与展示差异验收｜62分

**假设：**让商户在更换评论工具前知道哪些内容能导入、哪些需要补充，以及哪些展示身份不会自动保留。

**买家：**使用者是迁移实施人员；拟付款人为有存量评论和媒体的品牌店主或电商服务商。

**窄MVP：**先限一个来源平台、一个目标Judge.me店铺和20条商户有权迁移的样本。核对正文、商品映射、图片、视频、原验证来源与目标展示，交付预检表和人工处理步骤；徽章由平台规则决定。

**支持证据：**

- P3提供具体迁移顾虑；普通导入和后续视频编辑需分别核验。
- T3的修订归属是相邻工程思路；不增加评论商户的需求样本，也不替代目标平台验证。

直接来源：[迁移原评](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[导入机制](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[验证来源规则](https://judge.me/terms)、[归属保留参考](https://github.com/AnmolSahai/mergeclause/blob/main/README.md)。

**主要风险：**原生导入器可能足够；某些状态本就不应跨平台继承。视频许可、旧媒体链接和商品映射缺失会限制交付，不应承诺全量无损。

**两周实验：**访谈3家近期更换评论工具的服务商，获得一份授权导出后先做离线预检；由客户在测试店完成样本导入，比较缺失项和返工时间，再询问下一批固定报价。

**停止条件：**客户只要求把未验证评论强行标成已验证、缺少媒体使用权，或原生导入日志已完全满足验收时停止。

**分发：**从公开评论工具迁移案例中筛20家实施商，优先拥有旧平台导出与目标测试店者。

**防御性：**客户签认的字段映射、媒体例外与展示差异记录；不以通用CSV转换作为壁垒。

**资本强度：**低；离线预检和小样本验收。

**评分依据：**需求12：15天前具体主诉，无实际资产样本；买家18：迁移预算归属明确；跨源8：官方机制与相邻工具；验证13：小样本可交付；分发7；防御4。

### 03. Canvas切换前的应用组件兼容性检查｜61分

**假设：**在主题迁移前确认依赖组件的展示和配置状态，减少上线后才发现评论等功能缺失的返工。

**买家：**使用者是店铺设计与QA人员；拟付款人为承担Shopify主题交付的服务商。

**窄MVP：**一家店、一个候选主题副本、三个关键页面。记录必需app blocks/embeds、可见状态、原配置和恢复路径；先在既有主题编辑流程中准备副本，由店主决定是否采用Canvas。

**支持证据：**

- P2是近期组件主诉；Canvas官方边界足以改变迁移方案。
- L3展示录屏交接供给，可作为留证参考，但本轮未验证其诊断能力。

直接来源：[组件原评](https://apps.shopify.com/judgeme/reviews?sort_by=newest&ratings%5B%5D=1)、[Canvas要求与限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements)、[录屏交接供给](https://www.producthunt.com/products/tracex)。

**主要风险：**平台可能很快补齐功能，现有实施清单也可能已覆盖；检查不能解除平台限制。副本与原主题不自动同步，需确认客户接受该交付方式。

**两周实验：**访谈3家有当前改版项目的服务商，为1个授权主题副本完成组件清单和页面对照；记录原清单漏项、检查耗时与返工，向下一次主题交付报价。

**停止条件：**没有在手迁移任务、所需组件无法按官方流程保留，或原有QA清单已经覆盖时停止；不以修改隐藏接口解决兼容性。

**分发：**从公开Shopify主题改版案例筛20家服务商，先确认是否真的计划切换Canvas。

**防御性：**特定主题、组件版本和页面的验收样本；平台变化会持续消耗维护成本。

**资本强度：**低；测试副本与人工验收。

**评分依据：**需求12：3天前单条功能主诉；买家18：交付责任明确；跨源8：平台机制与相邻发布；验证13：副本小范围检查；分发6；防御4。

### 04. 代理合并门禁的历史事故回放｜56分

**假设：**将客户反复出现的一类返工变成可复现的检查，并证明它比现有CI多拦下什么。

**买家：**使用者是技术负责人和QA；拟付款人为已有代理编码流程、需要对客户交付负责的小型开发公司。

**窄MVP：**一个非生产仓库、一个失败类型、五个脱敏历史样本。沿用现有CI补充一项确定性检查，回放通过与失败样本，交付误报、漏检和维护说明。

**支持证据：**

- M3是厂商对合并门禁的商业定位自述，未获得独立客户证词。
- T1/T2及G2/G3已经提供检查和评估工具；优先集成现成能力，再证明剩余缺口。

直接来源：[YC公司页](https://www.ycombinator.com/companies/plover-labs)、[Hookclamp](https://github.com/minh27ten/hookclamp/blob/main/README.md)、[RigLock](https://github.com/Wilson1030/RigLock/blob/main/README.md)、[既有审阅工具](https://github.com/alibaba/open-code-review)、[既有评估平台](https://github.com/mlflow/mlflow)。

**主要风险：**没有重复事故时会退化成一次配置服务；机械检查也会漏掉业务错误，工具升级可能让维护成本超过价值。

**两周实验：**先找3家已使用编码代理的开发服务商；仅在拿到可重现的返工样本后实施，比较原CI与新增检查，由技术负责人签认结果并决定是否购买后续维护。

**停止条件：**没有真实失败样本、原CI已能拦截，或新增检查误报造成的人工成本更高时停止。

**分发：**从公开代理编码交付案例筛20家开发服务商；优先有近期返工或交付复盘者。

**防御性：**客户的已确认失败样本、业务约束和检查演进记录。

**资本强度：**低至中；单仓库检查。完整企业平台另计。

**评分依据：**需求6：主要是作者及公司声明；买家17：代码交付责任明确、预算未知；跨源10：YC、HN和榜单供给；验证12：历史样本；分发6；防御5：可积累验收集。

### 05. 单一浏览器工作流的审批覆盖验收｜54分

**假设：**让采用电脑操作代理的小团队明确哪些动作需要人确认，并核对这些规则是否落实到执行。

**买家：**使用者是自动化实施人员；拟付款人为替客户维护浏览器工作流的服务商。

**窄MVP：**一个测试站点、一个工作流和20个由客户定义的模拟动作。列出动作、参数、批准者和预期状态，验证允许、拒绝、取消与人工接管；不连接真实付款或消息发送。

**支持证据：**

- L1/L4提供相邻审批产品，表明通用工具已有竞争。
- Lelu作者说明可选工具与强制执行路径不同；T1钩子和G1电脑代理提供集成背景，仍无独立买家损失记录。

直接来源：[调用审批](https://www.producthunt.com/products/lelu-ai)、[执行范围](https://github.com/Lelu-ai/lelu/blob/main/README.md)、[浏览器审批](https://www.producthunt.com/products/browser-use-permission-layer-for-agents)、[本地钩子](https://github.com/minh27ten/hookclamp/blob/main/README.md)、[电脑代理](https://github.com/NVIDIA/NOCA)。

**主要风险：**审批疲劳、运行时未接入或规则不完整都可能让交付无效；本项只能确认约定样本，不能承诺所有动作安全。

**两周实验：**访谈3家已维护浏览器自动化的服务商，先用现成工具为1条测试流程验收；记录不必要审批与遗漏动作，只有客户愿为下一次流程变更复验付费才产品化。

**停止条件：**客户没有真实工作流、原有权限和审批已充分覆盖，或无法在测试环境隔离真实副作用时停止。

**分发：**从公开浏览器自动化实施案例中筛20家服务商，优先已有人工批准节点者。

**防御性：**客户认可的动作清单、审批责任和版本化验收记录；通用审批弹窗本身没有壁垒。

**资本强度：**低至中；一条测试流程，不建设通用控制平台。

**评分依据：**需求5：只有供给及作者边界；买家17：实施责任可定位；跨源10：PH、HN、榜单；验证12：测试流程；分发6；防御4。

### 06. Word合同双人修订的冲突交接｜49分

**假设：**为仍通过多个Word副本协作的团队整理修订归属与未解决冲突，供负责人继续审阅。

**买家：**使用者是合同运营人员；拟付款人为处理多方文档往返的小型服务公司。尚无实际买家采访或付款证据。

**窄MVP：**一份脱敏基础文档和两份修订副本；先用Word原生合并作基线，再比较T3输出的作者归属、重叠编辑和未解决项。只做版本整理，内容取舍交给授权审阅者。

**支持证据：**

- T3提供保留修订和冲突的工具供给，没有证明客户付费。
- Microsoft已经提供原生合并及共同编辑；这是必须先比较的替代方案。YC专业服务命题只作背景。

直接来源：[社区工具](https://github.com/AnmolSahai/mergeclause/blob/main/README.md)、[Word原生合并](https://support.microsoft.com/en-us/word/combine-document-revisions)、[投资观点背景](https://www.ycombinator.com/rfs)。

**主要风险：**Word和共同编辑可能已经足够；复杂格式、表格或文本提取错误会增加复核负担。不能把技术合并解释为条款正确或已获批准。

**两周实验：**访谈3家确实往返Word副本的团队，获得1份脱敏样本；由负责人核对每处未解决修改，比较原生流程的耗时。只有重复任务且愿为下一批付费才继续。

**停止条件：**共同编辑或原生合并已解决、拿不到合法样本，或格式丢失无法可靠发现时停止。

**分发：**从公开合同运营或文档流程实施案例筛20家服务团队，先确认目前是否仍交换多个副本。

**防御性：**客户认可的文档结构、修订例外与验收样本；通用比较功能易替代。

**资本强度：**低；离线文档整理和人工复核。

**评分依据：**需求5：没有独立目标买家主诉；买家16：文档运营角色可定位；跨源7：HN工具与原生替代，YC仅背景；验证12；分发5；防御4。

## 7. 拥挤或暂不优先的方向

| 方向 | 判断与直接来源 |
| --- | --- |
| 再造通用审批弹窗或代理控制台 | Lelu与Browser use Permission Layer已有相邻供给；先证明特定流程存在未覆盖的交接，不以工具数量证明市场。[Lelu](https://www.producthunt.com/products/lelu-ai)、[浏览器审批](https://www.producthunt.com/products/browser-use-permission-layer-for-agents) |
| 通用代码审阅或评测平台 | Plover、Hookclamp、MLflow和Alibaba工具已覆盖相邻能力；先回放真实失败样本，再判断差异。[公司页](https://www.ycombinator.com/companies/plover-labs)、[检查工具](https://github.com/minh27ten/hookclamp/blob/main/README.md)、[MLflow](https://github.com/mlflow/mlflow)、[审阅工具](https://github.com/alibaba/open-code-review) |
| 自动清理联系人并保证省钱、退费 | 生效时间、权限和合同类型都会影响判断；没有下一账单不能确认节省。[计费规则](https://help.klaviyo.com/hc/en-us/articles/115000976672) |
| 迁移工具自动恢复验证徽章 | 标记属于平台验证机制；应该交付来源与差异清单。[导入机制](https://judge.me/help/en/articles/8223181-importing-reviews-from-your-own-spreadsheet-with-the-import-wizard)、[验证规则](https://judge.me/terms) |
| 全自动修复搜索或一次性断言Canvas兼容 | P5是较早主诉，P2也缺店铺复现；先取得查询、主题与配置证据。[搜索原评](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)、[Canvas限制](https://help.shopify.com/en/manual/online-store/themes/canvas/requirements) |
| 新的全功能邮件平台或“自托管必然便宜” | GentleMail已提供供给；邮件送达、备份和运维没有本轮数据。[产品页](https://www.producthunt.com/products/gentlemail) |
| 芯片级超声、自建训练存储或完整隔离部署 | **资本较重。** 融资和投资观点不能替代设备、集成和交付预算；小团队先做一个有限验收环节。[荷声公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)、[3FS](https://github.com/deepseek-ai/3FS)、[YC RFS](https://www.ycombinator.com/rfs) |
| 自动决定合同条款或替代Word全部协作 | T3只是版本处理供给，Word已有合并；先评估增量价值，不把合并成功视为内容获批。[Mergeclause](https://github.com/AnmolSahai/mergeclause/blob/main/README.md)、[原生Word](https://support.microsoft.com/en-us/word/combine-document-revisions) |

## 8. 下一轮实验与验收

下表仅为提案。本轮未联系商户、索取账户、报价、收款或做真实配置变更。

| 时间 | 动作 | 验收证据 |
| --- | --- | --- |
| 第1—3天 | 优先访谈01—03的当前任务买家，每方向先3家；确认谁负责、原生流程、重复频次 | 客户认可的问题描述、当前材料与预算责任人；没有真实任务即停 |
| 第4—7天 | 只选一个方向、一家客户；单账期、20条迁移样本或三个页面 | 原始状态、变更记录、未解释项、人工签认；记录原生工具已解决的部分 |
| 第8—14天 | 对比耗时、返工、误报和支持往返；提出下一批固定范围报价 | 分开记录愿意试用、接受报价与实际付款；账期未到时不宣称节省 |
| 04—06的前置门槛 | 先取得历史失败、真实自动化流程或多副本文档，再做隔离样本试验 | 没有目标买家材料时，不用Demo替代需求证明；保留停止原因 |

下一期除刷新来源外，应优先追问是否取得上述材料。连续使用、续费及规模化获客均待后续观察；本报告没有证据可以给出这些结果。

## 9. 限制与待核实项

- **抽样与时间。** HN只看100/1284条；PH按当前首页批次；Trending只是页面展示；商城是1星定向样本。P5已33天，当前是否持续未知。[HN查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1797469200%2Ccreated_at_i%3C%3D1798074000&hitsPerPage=100)、[PH首页](https://www.producthunt.com/)、[搜索原评](https://apps.shopify.com/search-and-discovery/reviews?sort_by=newest&ratings%5B%5D=1)。
- **缓存差异。** 非互动网页以整理截止归档，RigLock README及部分帮助文档有缓存标记；快照时刻不能当作发布日期或事实首次发生日。[RigLock](https://github.com/Wilson1030/RigLock/blob/main/README.md)、[Klaviyo细则](https://help.klaviyo.com/hc/en-us/articles/4405883690651)。
- **来源集中。** 五条主诉来自三个应用，P1关联店已去重；同平台帮助文档不增加独立需求样本。没有真实账单、主题副本、导出文件或客户日志。
- **能力边界。** 未测试候选项目、重现商户故障或验证厂商客户合同；费用上限、删除回执、模型速度和审批覆盖等仍是作者声明。[Tillpad](https://tillpad.dev/)、[InfiniteGPU](https://github.com/Scalerize/InfiniteGpu/blob/main/README.md)、[Lelu边界](https://github.com/Lelu-ai/lelu/blob/main/README.md)、[Plover](https://www.ycombinator.com/companies/plover-labs)。
- **金额与阶段。** 融资公告未核验交割；年度部分统计不当全年终值；中国融资精确金额未知；RFS未发现新版。[Crunchbase](https://news.crunchbase.com/ai/venture-funding-startups-2026-charts-data/)、[启明公告](https://www.qimingvc.com/cn/news/启明星-荷声科技连续完成a1、a2两轮融资，启明创投领投a1轮)、[RFS](https://www.ycombinator.com/rfs)。
- **访问缺口。** IT桔子412、36氪详情安全检测、YC总目录空白及一个商城404均保留，替代来源已注明。没有通过技术手段绕过来源限制。

## 10. 本地交付检查

按要求执行以下命令，退出码为0：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

输出：`Radar validation passed: 6 opportunities, 7 themes, 29 dataset rows`。

另已核对评分加总和六维上限、HN固定七日范围、GitHub三窗覆盖、评论年龄、各段实质更新、报告与JSON编号及分数一致、README历史链接完整保留。修改范围检查仅出现三个获准路径；`git diff --check`通过。

仅更新`src/data/radar.json`、本日报及README入口。未修改应用代码、依赖、脚本、部署文件、历史报告或Git配置，未提交、推送、部署或启动服务。本地校验不证明客户验证或网站已经发布。
