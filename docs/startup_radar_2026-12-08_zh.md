# Startup Radar 创业机会日报｜2026-12-08

> UTC快照日：**2026-12-08**；证据整理截止：**2026-12-08T01:20:40Z**。GitHub三窗取样于**01:20:04Z**，Show HN互动于**01:19:26Z**，Klaviyo评级于**01:18:24Z**、Inbox评级于**01:18:50Z**。未单独记录采集秒数的网页使用整理截止时间；这些时间不代表来源内容更新时间。
> 本期5款当前发布、5个七日内技术项目、10个Trending仓库、5条市场信号、6条主诉或功能诉求，共31条结构化记录；6个跨源主题、5个未验证机会。4条商城记录涉及4名商户，另2条来自Product Hunt用户讨论或评论。

本期优先测试**Klaviyo账户交接（65分）**和**Canny到Featurebase的客户关系对账（64分）**。前者有用量与退出通知主诉；后者有明确迁移疑问及官方CSV导入边界。都没有本期客户访谈、复现、订单或收入证明。[商户主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest)、[迁移提问](https://www.producthunt.com/products/featurebase)、[CSV边界](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)。

最值得核实的是**不同迁移路径的范围**：Featurebase发布作者称可完整搬迁Canny记录，官方CSV说明则要求单独规划评论和投票者关系。两者可能分别指代人工迁移服务与自助导入，不能直接写成产品矛盾或数据丢失。[发布讨论](https://www.producthunt.com/products/featurebase)、[迁移文档](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)。

## 1. 方法与证据口径

研究前读取了[研究方法](startup_radar_method_zh.md)、当前[结构化数据](../src/data/radar.json)和最近的[12-07报告](startup_radar_2026-12-07_zh.md)。沿用六维100分：需求30、买家20、跨源15、两周验证15、分发10、防御10。分数表示研究顺序，不代表成功概率或市场规模。本期需求分最高15/30；所有买家、实验数量和付费目标均为提案。

- **观察与推断分开。** 榜单出现、评论文字和文档能力是可读记录；用户损失、厂商效果及融资完成均为来源陈述。商业价值、买家和MVP是研究假设，没有将热度或资本当作需求证明。
- **GitHub采用Any / Any。** 三个滚动窗口分别16/14/18条，共48条、41个去重仓库；精选10个。窗口Stars不是总Stars，也不能将日周月相加或把跨日差值当净新增。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
- **发布批次与UTC日期分开。** Product Hunt采用读取时的Launching Today并排除推广位。Featurebase奖牌标12-07，其他精选只记录当前批次，不猜首次发布日或精确站点日界；不保留PH票数和排名。[当前榜](https://www.producthunt.com/)、[Featurebase](https://www.producthunt.com/products/featurebase)。
- **HN固定七日窗口。** 2026-12-01T01:18:07Z至2026-12-08T01:18:07Z；公共API匹配1194条，本轮读取最新100条，精选5条，逐项重读互动。不是完整七日热榜，投稿时间也不代表首版上线时间。[固定查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796087887%2Ccreated_at_i%3C%3D1796692687&hitsPerPage=100)。
- **市场时间分层。** 全球月报发表于12-03，数据截至12-02，覆盖11月；两条中国融资报道发表于12-07，报道日不等于交割日。YC目录是当前状态，RFS仍为Winter 2027同版。[全球月报](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[九天创智](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[零差云控](https://eu.36kr.com/zh/newsflashes/4101506437055746)、[Xulux](https://www.ycombinator.com/companies/xulux)、[RFS](https://www.ycombinator.com/rfs)。
- **低分评论有选择偏差。** 商城精选评论发表于10-29至11-19，今天重读不代表新增或仍未解决。应用整体评级与评论总数是本轮页面快照，不能估算故障率。PH的15h ago、4d ago保留相对时间，身份和购买行为未独立核验。
- **不采用低置信度讨论及宣传数字。** HelpRange和Postproxy部分留言带Likely AI标记，未纳入独立需求；作者回复可用于记录其声明，但不是实测。FormProof的报告样例明确是虚构商家，未当作真实交付。[HelpRange讨论](https://www.producthunt.com/products/helprange)、[Postproxy讨论](https://www.producthunt.com/products/postproxy)、[FormProof样例](https://getformproof.com/)。
- **仅公开只读研究。** 没有登录、注册、执行外部项目、连接客户系统或绕过访问控制；未采集私有账号内容。网页可能缓存，跨源采集不是同一瞬间的市场全景。

## 2. 相比12-07的实质变化

比较基线为[12-07报告](startup_radar_2026-12-07_zh.md)，只比较两期精选，不把换选解释为项目首次出现。

1. **发布五款全部换选。** Mira等上一期精选退出当前列表，本期转向客服整合、开放设计文件、广告API、本地访问控制与数据室AI接入。[当前PH批次](https://www.producthunt.com/)。
2. **Show HN五个全部换选。** 新选投稿均在12-07 15:19—23:52 UTC，晚于上一期01:23:43Z截止。主题从设备与邮件接入转向CRM验收、SQL语义、知识时效、受限诊断和广告变更；互动仅1—4 points，尚不能叫广泛采用。[七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796087887%2Ccreated_at_i%3C%3D1796692687&hitsPerPage=100)。
3. **Trending十选六换。** 保留并重新取样Infisical、chrome-devtools-mcp、plannotator、obsidian-skills；新增icm-architect、openui、magnitude、cursor/plugins、stitch-skills、formal-math。三窗记录由44增至48，去重由37变41；这是榜单组成比较，不能推断市场需求增长。详见第4.3节的仓库及窗口来源。
4. **市场四条换选、一条同版复核。** 全球biotech样本换为全球11月月报；中国融资换为九天创智、零差云控；YC公司换为Xulux。RFS改看机器人供应链和实体融资，未发现新版本。[月报](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[九天创智](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[零差云控](https://eu.36kr.com/zh/newsflashes/4101506437055746)、[Xulux](https://www.ycombinator.com/companies/xulux)、[RFS](https://www.ycombinator.com/rfs)。
5. **六条需求记录全部换选。** 从搜索相关性、草稿丢失等转向用量状态、退出通知、邮件品牌、多渠道客服、迁移关系和客户会议准备。4条商城记录中最旧为10-29，未宣称问题在今天恶化。
6. **机会重新评分。** 上期搜索固定查询、竞品计费来源监测、账单邮件接入和规则发布复核缺少本轮新增买家证据，退出本期优先队列；不表示问题已解决。邮件方向从草稿交接缩窄到发送前品牌验收，平台和主诉均已更新。

## 3. 来源覆盖与访问限制

| 来源 | 本轮覆盖 | 观察与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 16 / weekly 14 / monthly 18 | Language Any / Spoken Language Any；48条窗口记录、41个去重仓库，精选10个，较12-07换选6个。网页工具不可读，普通匿名HTTPS读取成功；窗口Stars不相加，不代表采购。 |
| [Product Hunt](https://www.producthunt.com/) | 当前Launching Today / 精选5款 | 五款均不同于上一期精选，已读产品页及作者讨论；Featurebase奖牌为12-07站点批次。12-08 UTC读到的当前发布不等于UTC当天首次上线；排除Promoted，不采用厂商效果数字或Likely AI留言作为需求。 |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1796087887%2Ccreated_at_i%3C%3D1796692687&hitsPerPage=100) | 1194匹配 / 最新100条 / 精选5个 | 固定七日窗口12-01T01:18:07Z至12-08T01:18:07Z；只读最新100条，非完整七日排名。五个精选均为12-07投稿，互动1—4 points、0—2 comments；已读对应一手文档，未运行。 |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 开发工具分类 + Xulux | 总目录无可读正文；分类与Xulux公司页可读。Xulux标为Winter 2027 / Active，提供面向代理的开发工具评测。目录当前状态不等于本日融资或客户转化验证。 |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | Winter 2027 / 同版复核 | 最新可见仍为Winter 2027，本期关注机器人供应链和实体AI融资；未发现新版本，不采用文中的政策、市场规模及收益数字作为已核实事实。 |
| [Crunchbase News](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/) | 12-03报道 / 11月全球融资 | 公开月报统计截至12-02：11月全球融资500亿美元，11家AI相关企业获得超过一半。属于已报道融资统计，种子阶段存在滞后；不是12-08当日资金流或小企业软件预算。 |
| [36氪 / 36氪欧洲站](https://pitchhub.36kr.com/financing-flash) | 12-07两条中国融资消息 | 本期新选九天创智近亿元A轮、零差云控数亿元C++++轮。主站快讯无实质正文，使用同媒体欧洲站公开正文确认日期和轮次；没有公司交割或客户订单核验。 |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 未纳入事件 | 网页工具不可读；一次普通匿名HTTPS返回412后停止。没有登录、解挑战或更换身份，改用36氪公开消息补充中国覆盖。 |
| [Shopify App Store](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest) | 7个评论页 / 精选4条商户主诉 | 检查Translate & Adapt、Klaviyo、AfterShip、PageFly、Inbox、Printful、DSers；Flow所试路径404。精选来自Klaviyo和Inbox，评论日期10-29至11-19，均标原日期；评级为今日取样。排除含混评论及投诉对象与所在应用不符的记录。 |
| [产品讨论与官方帮助文档](https://www.producthunt.com/products/featurebase) | 2条PH需求记录 + 原生能力核对 | Featurebase的迁移提问与按客户查看会后进展的评论分别保留。官方文档已提供CSV迁移、请求状态更新、MCP、Klaviyo用量及邮件预览能力；不将现成功能写成市场空白。 |

GitHub与Shopify评论页的网页工具不可读，受限shell最初也无法解析域名；经环境许可进行普通匿名HTTPS后读取成功。这是工具和网络环境限制，不是绕过站点访问控制。GitHub日榜另在01:20:25Z确认两个语言标签均为Any；三窗使用无语言路径和无口语筛选的公开URL。项目README使用GitHub连接器读取公开仓库，未使用私有仓库信息。

IT桔子一次匿名请求返回412后停止，没有处理挑战或更换身份。YC总目录无正文，改读官方开发工具分类和Xulux，不声称遍历全部公司。36氪两条主站快讯无实质正文，欧洲站为同一媒体的公开正文，不能算第二个独立消息源。[IT桔子](https://www.itjuzi.com/)、[YC目录](https://www.ycombinator.com/companies)、[分类](https://www.ycombinator.com/companies/industry/developer-tools)、[九天创智](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[零差云控](https://eu.36kr.com/zh/newsflashes/4101506437055746)。

商城共读7个有效评论页；Flow所试路径返回404后未纳入。Translate & Adapt近期低分较笼统，AfterShip和PageFly最前具体低分较旧，Printful最近评论未给可复现问题。DSers有一条12月长评实际投诉CJ供应商，未归因给DSers，也未把其金额纳入机会评分。其余12月评论较含混，不为凑新鲜度使用。

[Translate & Adapt](https://apps.shopify.com/translate-and-adapt/reviews?ratings%5B%5D=1&sort_by=newest)、[AfterShip](https://apps.shopify.com/aftership/reviews?ratings%5B%5D=1&sort_by=newest)、[PageFly](https://apps.shopify.com/pagefly/reviews?ratings%5B%5D=1&sort_by=newest)、[Printful](https://apps.shopify.com/printful/reviews?ratings%5B%5D=1&sort_by=newest)、[DSers](https://apps.shopify.com/dsers/reviews?ratings%5B%5D=1&sort_by=newest)、[Flow所试路径](https://apps.shopify.com/shopify-flow/reviews?ratings%5B%5D=1&sort_by=newest)。上述未纳入不代表应用质量结论。

## 4. 来源快照

编号与JSON一致。除互动和榜单采样外，所有能力均为厂商或项目作者描述，未安装或测试。

### 4.1 当前产品发布

| 产品 | 发布口径 | 观察及边界 |
| --- | --- | --- |
| [L1 Featurebase](https://www.producthunt.com/products/featurebase) | 12-08读取Launching Today；奖牌日期2026-12-07；第5次发布 | 作者将客服、文档、反馈和触达整合到共享客户数据中，并声称支持历史导入。官方CSV迁移有具体对象边界；不能将营销表述理解为所有路径均无损。 |
| [L2 OpenPencil](https://www.producthunt.com/products/openpencil-2) | 12-08 UTC所见当前发布；不是首次上线日证明 | 作者描述.fig读写、CLI/SDK及代码导出；同时把完整格式兼容列为持续目标。适合作为文件可迁移性的技术供给，未验证复杂设计往返结果。 |
| [L3 Postproxy Ads](https://www.producthunt.com/products/postproxy) | 12-08 UTC当前更新；作者明确提供合成指标沙箱 | 作者说明广告创建、状态Webhook和沙箱；旧评论的沙箱诉求不能继续当缺口。作者回复称X认证在平台审核阶段处理，不预先核验；不能保证广告获批或投放收益。 |
| [L4 Alesia](https://www.producthunt.com/products/alesia) | 12-08 UTC当前发布；macOS Public Beta | 作者称以本地规则保护文件及敏感数据，并回答换用子进程读取仍受内核约束；这些是实现声明，本期没有绕过测试或安全认证。Linux与Windows在作者路线图中。 |
| [L5 HelpRange Guest AI assistants](https://www.producthunt.com/products/helprange) | 12-08 UTC所见当前更新；既有数据室产品 | 作者说明买家AI按该买家权限读取文档文本，AI访问单独记录并可断开；受IP、国家或应用限制的数据室拒绝AI连接。不能由功能说明推断已消除外泄风险。 |

Postproxy六个月前的一条评论要求沙箱；当前作者已经说明沙箱返回合成指标且不花预算，因此该旧诉求不作为未满足需求。OpenPencil作者同时表示完整.fig兼容仍是目标，不能将“能打开”写成无损往返。[Postproxy新旧讨论](https://www.producthunt.com/products/postproxy)、[OpenPencil作者说明](https://www.producthunt.com/products/openpencil-2)。

### 4.2 七日内技术社区项目

points/comments均为2026-12-08T01:19:26Z公共API快照；投稿日为UTC。本文没有把互动数换算成活跃用户。

| 项目与一手说明 | 投稿UTC；points / comments | 观察及边界 |
| --- | --- | --- |
| [T1 FormProof](https://news.ycombinator.com/item?id=50799910)；[项目说明](https://getformproof.com/)；[互动API](https://hn.algolia.com/api/v1/items/50799910) | 2026-12-07T20:08:20Z；2 / 0 | 官方页说明先检查渲染和填入，再经HubSpot提交服务投递测试，核对CRM并清理测试联系人；明确不点击网页Submit、不检查通知及工作流。样例为虚构商家，不能当真实客户成功案例。 |
| [T2 pgtk](https://news.ycombinator.com/item?id=50802369)；[项目说明](https://github.com/freshtonic/pgtk)；[互动API](https://hn.algolia.com/api/v1/items/50802369) | 2026-12-07T23:52:00Z；1 / 0 | README描述Rust解析器、目录模型和类型分析；项目尚未到1.0，兼容性数字是作者回归集结果。语法与类型检查不证明数据迁移、执行性能或业务关系正确。 |
| [T3 agent-librarian](https://news.ycombinator.com/item?id=50800707)；[项目说明](https://github.com/gesposito/agent-librarian)；[互动API](https://hn.algolia.com/api/v1/items/50800707) | 2026-12-07T21:08:45Z；1 / 0 | 项目分开自动标记与人工判断，记录来源、疑似矛盾及过期线索；文档称修改需显式命令且可恢复。不能把提示过期当内容必然错误，未安装或读取私人记忆。 |
| [T4 Redis Audit](https://news.ycombinator.com/item?id=50797250)；[项目说明](https://github.com/dragonflydb/redis-audit-skill)；[互动API](https://hn.algolia.com/api/v1/items/50797250) | 2026-12-07T16:38:35Z；4 / 2 | README先审代码，再获批准读取实例，描述命令白名单与脱敏；标为预发布且仅测试过Claude Code代理。由Dragonfly团队开发，建议迁移存在供应商视角；性能案例未独立复现。 |
| [T5 Adfile](https://news.ycombinator.com/item?id=50796260)；[项目说明](https://github.com/adfile-dev/adfile)；[互动API](https://hn.algolia.com/api/v1/items/50796260) | 2026-12-07T15:19:43Z；3 / 0 | README将YAML计划、差异查看和执行分开，MCP apply需授权并绑定已展示计划；部分覆盖尚未接触真实账户，删除有不可逆语义。未连接广告账号或花费预算。 |

FormProof的检查路线没有点击网页Submit，故不能覆盖所有网页提交脚本；通知及工作流也明确不在范围。Adfile区分计划与apply，并注明尚未实测的覆盖需要看其待办。Redis Audit是供应商开发的预发布工具；其文档中的测试、脱敏和成本声明都未在本轮复现。[FormProof](https://getformproof.com/)、[Adfile](https://github.com/adfile-dev/adfile)、[Redis Audit](https://github.com/dragonflydb/redis-audit-skill)。

### 4.3 GitHub三窗口

以下均为2026-12-08T01:20:04Z的窗口Stars；同一仓库跨窗只占一条数据记录。未采用总Stars。

| 仓库 | 窗口及来源 | 供给定位与边界 |
| --- | --- | --- |
| [G1 RinDig/icm-architect](https://github.com/RinDig/icm-architect) | daily +1293 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为将流程或现有文件夹组织成代理工作区；目录结构不是可验证业务结果，也不证明企业采购。 |
| [G2 thesysdev/openui](https://github.com/thesysdev/openui) | daily +1306 stars；weekly +4419 stars；[daily榜](https://github.com/trending?since=daily)、[weekly榜](https://github.com/trending?since=weekly) | 榜单定位为生成式UI开放标准；本期日周双窗出现，只表明开发者关注，未验证生产可用性。 |
| [G3 Infisical/infisical](https://github.com/Infisical/infisical) | daily +582 stars；[daily榜](https://github.com/trending?since=daily) | 榜单自述覆盖密钥、证书、访问及代理；已有控制面供给，不能把关注度当企业已完成权限治理。 |
| [G4 magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | daily +1026 stars；[daily榜](https://github.com/trending?since=daily) | 作者定位为跨GPU、内存与SSD加载模型；未运行硬件兼容或性能测试，不引用性能宣传作为效果证据。 |
| [G5 ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | daily +432 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位为编码代理提供浏览器调试；可辅助授权页面观察，无法替客户决定品牌或业务结果是否正确。 |
| [G6 cursor/plugins](https://github.com/cursor/plugins) | weekly +1750 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单标为插件规范及官方插件；属于既有集成供给，不等于所有第三方工具都能无损连接。 |
| [G7 google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | weekly +2534 stars；monthly +8521 stars；[weekly榜](https://github.com/trending?since=weekly)、[monthly榜](https://github.com/trending?since=monthly) | 榜单定位为Stitch MCP配套技能；周月双窗出现，说明接入工具供给，不证明设计资产迁移无损。 |
| [G8 anthropics/formal-math](https://github.com/anthropics/formal-math) | weekly +1039 stars；[weekly榜](https://github.com/trending?since=weekly)、[README](https://github.com/anthropics/formal-math/blob/main/README.md) | README提供Lean形式化项目及各自固定工具链；本期只记录工程供给，没有执行构建或独立验证其中数学命题。 |
| [G9 backnotprop/plannotator](https://github.com/backnotprop/plannotator) | monthly +7015 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单列计划、批注、代码评审及团队反馈；为人工确认提供现成供给，不证明具体代理操作已经受控。 |
| [G10 obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | monthly +6218 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述Markdown等开放格式接入；可辅助保留出处和版本，通用笔记格式本身不构成客户进展服务壁垒。 |

### 4.4 市场与投资

| 信号 | 时间与量级 | 观察；资本门槛 |
| --- | --- | --- |
| [M1 11月全球融资集中于少数大额交易](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/) | 报道2026-12-03；统计截至12-02；全球500亿美元、11家AI相关企业获逾半 | 公开月报覆盖11月全球已报道融资；早期交易存在报告滞后。大额集中不能推导小团队客户预算，未读取付费底层数据库。 **资本门槛：**大额AI融资多为高资本方向；不据此推荐重资产创业。 |
| [M2 九天创智：室外机器人与供应链投入](https://eu.36kr.com/zh/newsflashes/4101975346398465) | 报道2026-12-07；近亿元A轮 | 报道列资金用途为模型及机器人平台、场景迭代、市场与供应链建设。保留近亿元原口径，不采用部署规模宣传，也未验证交割。 **资本门槛：**高；机器人本体、供应链和规模制造超出两周软件MVP。 |
| [M3 零差云控：机器人关节产能与自动化](https://eu.36kr.com/zh/newsflashes/4101506437055746) | 报道2026-12-07；数亿元C++++轮（原文轮次） | 公开快讯称资金用于技术研发、扩产与自动化、海外渠道。未独立核验融资到账、营收或客户数，保留原文轮次而不自行改写。 **资本门槛：**高；精密部件研发与产能扩建。 |
| [M4 Xulux：让开发工具适配代理的评测供给](https://www.ycombinator.com/companies/xulux) | 12-08复核；Winter 2027 / Active | 公司页定位为跨模型与代理框架评测，寻找代理放弃工具的原因。是当前竞争供给，所述转化效果没有独立客户证据；不将批次理解为融资公告日。 **资本门槛：**单工具人工评测可低资本；持续多模型评测需要计算预算。 |
| [M5 YC Winter 2027：机器人供应链与实体AI融资](https://www.ycombinator.com/rfs) | 12-08复核；与上一期同版 | 本期查看Robots Made in America与Wall Street for the Physical Buildout；属于投资命题，未采用其中政策、收益与市场数量作为独立事实。 **资本门槛：**制造、融资与资产持有高资本；需另行专业验证。 |

Crunchbase以已报道交易统计，早期融资存在补录滞后；不将月度总额视为今日完成融资。中国两条只保留原文金额和轮次，不补造精确金额、交割日期或营收。RFS是投资方意见，不是政策核查，本期没有采用其政策数字。[统计方法](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[九天创智](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[零差云控](https://eu.36kr.com/zh/newsflashes/4101506437055746)、[RFS](https://www.ycombinator.com/rfs)。

### 4.5 客户主诉与具体诉求

| 记录 | 评论与评级时间口径 | 证据身份、观察与反证 |
| --- | --- | --- |
| [P1 NZ Diver：尚未使用就遇到用量超限提示](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-19；Klaviyo整体4.7 / 3505评 | **单商户主诉 + 官方计量规则；根因未知。**商户称安装后未使用即收到超限提示，并称试用访问受阻。官方按可收邮件的active profiles等计量，免费账户超限不自动升级；没有该账户日志，不能据此认定误扣费或欺诈。 [计费规则](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[查看用量](https://help.klaviyo.com/hc/en-us/articles/17543571835675)。 |
| [P2 toycargeek：卸载后仍收到升级警告](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-01；Klaviyo整体4.7 / 3505评 | **单商户退出主诉 + 厂商回复；结果未知。**商户称取消并卸载后继续收到超限升级邮件；厂商同日回复表示会停止后续通知。未见结果确认或扣款证据；通知、取消生效和数据删除应分别核对。 [取消与关闭说明](https://help.klaviyo.com/hc/en-us/articles/1260805595309)。 |
| [P3 chelsy's：邮件Logo与店铺品牌不一致](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-19；Klaviyo整体4.7 / 3505评 | **具体单商户主诉；原生预览构成替代。**商户用荷兰语反映邮件Logo不符合其网站品牌，厂商11-20回复已联系。没有原始邮件或配置；官方已有预览、测试邮件及共享审核链接，不能当作缺少编辑能力。 [预览与测试](https://help.klaviyo.com/hc/en-us/articles/115005081907)。 |
| [P4 Swing Design：客服消息需汇入多渠道CRM](https://apps.shopify.com/inbox/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-10-29；Inbox整体4.6 / 5829评 | **较旧商户功能诉求；今日重读不等于今日新增。**商户称无法修改接收通知的邮箱，并希望将消息转到其CRM工单系统，因为Shopify只是一个销售渠道。较旧单样本，未确认当前接口能力；不能承诺未经支持的转发或导出。 |
| [P5 Agshin Rajabov：切换客服工具时担心历史关系丢失](https://www.producthunt.com/products/featurebase) | 留言显示15h ago；不换算精确发表日 | **用户迁移疑问 + 不同一手说明待澄清；无损失或付款证明。**提问者关心旧文章、会话及谁请求了功能。作者声称可迁移Intercom/Canny；官方CSV文档却限定字段映射并说明票数不能重建投票者。可能是不同迁移路径，不能直接断言产品缺陷。 [CSV迁移文档](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)。 |
| [P6 Karl-Kristjan Saar：希望按客户看上次会议以来的变化](https://www.producthunt.com/products/featurebase) | 评论显示4d ago；不换算精确发表日 | **具名用户改进建议；频率、预算与身份未独立核验。**评论者希望集中查看已交付、未关闭和待其输入事项，并称表格仍需会前追更新。官方已有状态通知与MCP读请求能力；缺口是否仍存在需要产品实测。 [现有状态更新](https://help.featurebase.app/en/help/articles/1155632-requests-faqs)、[现有MCP](https://help.featurebase.app/articles/6144007-featurebase-mcp-server)。 |

Klaviyo整体4.7 / 3505评采于01:18:24Z，Inbox整体4.6 / 5829评采于01:18:50Z，总数直接来自评论页标题。整体评级不能当作投诉严重度或故障率。P1—P3是三位不同商户，P4是一位商户；P5是提问，P6是改进建议，均不等于已验证买家。

官方说明Klaviyo按active profiles和发送量等计量，免费账户超限并不自动升级；取消某个套餐与关闭账号不同。P1/P2因此只支持“状态核对值得问”，不支持“误扣费已成立”。P3也有强替代：原生预览、测试与共享审核均已存在。[计费规则](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[取消与关闭](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[邮件预览](https://help.klaviyo.com/hc/en-us/articles/115005081907)。

## 5. 六个跨源主题

| 主题 | 证据级别与来源 | 判断 |
| --- | --- | --- |
| 流程动作之后，需要核对真实业务状态 | 商户主诉 + 官方规则 + 两类工具供给；不是同一故障的重复验证；来源：Shopify App Store / Klaviyo Help Center / Show HN / 项目官方文档 | P1/P2区分用量警告、取消与通知；T1把提交和CRM联系人分开，T5区分计划和广告执行。它们共同提示状态边界，但没有统一买家证据。 推断：围绕一个客户的账户或交付记录做状态核对。FormProof不点击网页Submit且不检查后续工作流，不能称完整端到端验收。 [用量主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest)、[官方规则](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[表单边界](https://getformproof.com/)、[广告计划](https://github.com/adfile-dev/adfile)。 |
| 工具合并带来客户关系的迁移验收问题 | 较旧多渠道主诉 + 当前迁移提问 + 官方导入边界；来源：Shopify App Store / Product Hunt / Featurebase官方文档 / Show HN | P4希望客服进入CRM，P5关心历史文章、会话和请求者。L1作者的完整迁移表述与CSV文档的票数/投票者边界可能对应不同服务，不能直接认定矛盾。 推断：先核对导入路径及客户关系，再决定能否切换。T2的类型检查只能辅助字段层，无法证明客户身份、权限和投票关系保留。 [多渠道主诉](https://apps.shopify.com/inbox/reviews?ratings%5B%5D=1&sort_by=newest)、[迁移提问](https://www.producthunt.com/products/featurebase)、[CSV范围](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)、[技术供给](https://github.com/freshtonic/pgtk)。 |
| 客户进展和代理记忆都依赖出处与时效 | 用户改进建议 + 知识工具供给；需求场景不同；来源：Product Hunt / Featurebase官方文档 / Show HN / GitHub Trending | P6想看上次客户会议后的变化，T3标记过期与矛盾，G10处理开放格式记录。代理记忆工具不是客户成功需求验证，也不自动识别已交付。 推断：客户会议摘要先限定到少数已确认请求和原始状态记录；缺来源或未复核时保持未知。现有Featurebase通知和MCP是直接替代。 [用户建议](https://www.producthunt.com/products/featurebase)、[现成功能](https://help.featurebase.app/en/help/articles/1155632-requests-faqs)、[来源检查](https://github.com/gesposito/agent-librarian)、[开放格式](https://github.com/obsidianmd/obsidian-skills)。 |
| 素材能生成，品牌和交付仍需客户验收 | 单商户Logo主诉 + 原生预览 + 设计与验证工具供给；来源：Shopify App Store / Klaviyo Help Center / Product Hunt / Show HN / GitHub Trending | P3报告邮件Logo不合品牌；L2与G7是设计接入供给，T1强调检查交付结果。它们不证明同一客户需要新平台，也不证明Logo问题来自导入。 推断：先用原生预览和测试邮件核对一次活动的批准素材、链接及版本。若现有预览足够，就不做独立软件。 [Logo主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest)、[原生预览](https://help.klaviyo.com/hc/en-us/articles/115005081907)、[设计供给](https://www.producthunt.com/products/openpencil-2)、[验证边界](https://getformproof.com/)。 |
| 代理权限的价值在于可验证的范围 | 发布声明 + 开源控制设计 + YC竞争供给；没有独立采购证据；来源：Product Hunt / Show HN / GitHub Trending / YC Company Directory | L4描述子进程约束，L5按买家权限开放文档；T4使用只读白名单，G3/G9提供访问管理和审阅，M4提供代理评测。都未在本期运行。 推断：只做一个数据室的合成文件权限验收，明确允许、拒绝和撤销结果。工具声明不等于隔离证明，平台自带测试可能已足够。 [本地控制声明](https://www.producthunt.com/products/alesia)、[数据室](https://www.producthunt.com/products/helprange)、[白名单设计](https://github.com/dragonflydb/redis-audit-skill)、[评测竞争](https://www.ycombinator.com/companies/xulux)。 |
| 机器人资本扩张不等于小团队软件订单 | 中国融资 + 全球集中度 + 同版投资命题；缺需求层；来源：36氪 / Crunchbase News / YC Requests for Startups | M2/M3资金用于机器人平台、部件与产能，M1显示全球大额集中，M5关注实体AI融资。来源并未证明这些企业向小型软件供应商开放预算。 推断：本期仅跟踪资本与竞争，不推荐自研机器人、资产租赁或供应链重投入；没有明确买家和授权样本前不立软件项目。 [九天创智](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[零差云控](https://eu.36kr.com/zh/newsflashes/4101506437055746)、[全球月报](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[RFS](https://www.ycombinator.com/rfs)。 |

跨源共振不等于多组客户验证。相同公司的发布、文档和回复只构成同一供应方的不同材料；开源实现只增加可行性信息。本期没有任何机会达到已验证需求状态。

## 6. 五项机会与100分评分

各维度严格按研究方法上限评分。表内分数为研究判断；实验规模、前20位潜客和验收目标均为拟定条件，尚未执行。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Klaviyo用量与退出状态的交接单 | 15 | 18 | 8 | 14 | 6 | 4 | 65 |
| 02 Canny到Featurebase的请求与客户关系对账 | 12 | 18 | 9 | 14 | 6 | 5 | 64 |
| 03 营销邮件发送前的品牌与链接核对 | 13 | 18 | 7 | 14 | 6 | 3 | 61 |
| 04 按客户整理上次会议以来的请求变化 | 10 | 17 | 9 | 13 | 5 | 4 | 58 |
| 05 小型数据室开放AI前的权限核对 | 5 | 16 | 12 | 10 | 4 | 5 | 52 |

### 01 Klaviyo用量与退出状态的交接单 — 65分

为维护客户营销账户的服务商，交付一份能区分用量、套餐状态、取消生效与通知处理的核对记录。

**买家假设：**使用者为邮件代运营人员；拟付款人为承担账户交接责任的Shopify服务商负责人。两名评论者的付费意愿未知。

**窄MVP：**一家客户、一个Klaviyo账户、一次交接。由客户在原生Billing页面提供脱敏截图与生效日期，核对active profiles、发送量、保留套餐、取消状态和通知工单；未知项留待复核，不代删联系人或代取消服务。

**证据与反证：**P1是11-19试用超限主诉，P2是11-01卸载后通知主诉；两者没有已确认误扣费或重复损失金额。 官方用量和取消文档已说明计量与状态区别；T1/T5仅支持逐步验收的技术思路，不能作为第二组计费买家。 [试用与退出主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest)、[计费规则](https://help.klaviyo.com/hc/en-us/articles/115000976672)、[账户用量](https://help.klaviyo.com/hc/en-us/articles/17543571835675)、[取消与关闭](https://help.klaviyo.com/hc/en-us/articles/1260805595309)、[业务状态验收供给](https://getformproof.com/)。

**评分理由：**需求15/30：两条具体但不同的单账户主诉，缺账单与日志；跨源8/15主要是规则和技术边界，不是多个平台买家验证。

**主要风险：**原生Billing与一次支持工单可能已经足够；通知持续不等于订阅仍收费，取消生效也不等于所有数据已删除。

**两周实验与验收：**两周拟访谈3家代运营服务商。取得一家授权账户的一次交接资料，先用官方流程完成核对，记录少了多少往返、哪些状态无法确认，再争取一次付费交接。若取消生效日晚于实验期，验收保持待完成。

**停止条件：**原生页面已满足交接、没有反复往返、无法取得授权材料，或客户要求保证退款、自动抑制联系人时停止。

**分发与可积累资产：**从公开Shopify邮件代运营案例筛前20家有账户接手或退出服务的团队；本期未联系。 经客户确认的状态、规则版本及交接凭证；单张清单可复制，长期价值须来自重复流程。

**资本门槛：**低；人工服务先行，尚未发生客户验证。

### 02 Canny到Featurebase的请求与客户关系对账 — 64分

先验证一次迁移是否保留客户需要的关系，再把它沉淀成迁移交付工具。

**买家假设：**使用者为产品运营和实施人员；拟付款人为已有迁移计划的SaaS产品负责人或实施服务商。当前只有迁移疑问，没有已确认数据损失。

**窄MVP：**一个Canny导出、一个Featurebase测试空间、最多30条经客户选定的请求。核对正文、状态、作者、评论、投票总数、可识别投票者及可见性；先向厂商确认CSV与代迁移的不同范围，只报告证据和未迁对象。

**证据与反证：**P5提问者担心历史关系；发布作者声称可完整迁移，但官方CSV文档明确总票数不还原投票者，评论等需另行规划。 P4显示多渠道客服衔接诉求，是相邻场景；T2只提供字段和类型检查思路，不能证明业务关系迁移正确。 [迁移提问与作者回复](https://www.producthunt.com/products/featurebase)、[官方CSV边界](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)、[相邻CRM诉求](https://apps.shopify.com/inbox/reviews?ratings%5B%5D=1&sort_by=newest)、[字段检查供给](https://github.com/freshtonic/pgtk)。

**评分理由：**需求12/30受提问性质限制；买家18/20因迁移项目负责人明确；两周14/15是有限样本人工对账可行性判断，不能视为已交付。

**主要风险：**厂商代迁移可能已经完整处理；客户原始导出本身可能缺少关系或授权。把匿名票数变成客户身份会制造假数据。

**两周实验与验收：**两周拟找3家已经决定迁移的团队；选一家先确认使用哪条官方路径，用原始导出和测试结果逐项对账。由负责人裁决缺项是否阻止切换，比较其已有检查成本并争取一次验收费。

**停止条件：**没有在手迁移项目、厂商已提供同等对象对账、源端没有合法可用关系数据，或必须读取未授权客户记录时停止。

**分发与可积累资产：**从公开Canny替换和客服工具实施案例筛前20个负责人；优先一次实际迁移，未进行招募。 不同导出格式的对象映射、未覆盖项与客户确认记录；不能靠通用CSV读取建立壁垒。

**资本门槛：**低；人工服务先行，尚未发生客户验证。

### 03 营销邮件发送前的品牌与链接核对 — 61分

围绕一封真实活动邮件，帮助代运营团队拿到品牌负责人可复查的批准记录。

**买家假设：**使用者为邮件运营和设计师；拟付款人为替多个品牌交付活动的服务商。P3未证明其愿意购买新软件。

**窄MVP：**一个品牌、一封邮件、一套客户批准的Logo和目标链接。先用Klaviyo原生预览及测试收件箱核对素材、跳转和桌面/移动显示；记录批准版本及未测试行为，不建设邮件编辑器。

**证据与反证：**P3是11-19的Logo不一致主诉，没有原始邮件、配置或损失证明。 官方已提供预览、测试邮件及共享审核；L2/G7提供设计工具，T1说明验证应明确覆盖边界。这些是供给与反证，不是额外商户需求。 [Logo主诉](https://apps.shopify.com/klaviyo-email-marketing/reviews?ratings%5B%5D=1&sort_by=newest)、[原生预览与限制](https://help.klaviyo.com/hc/en-us/articles/115005081907)、[设计供给](https://www.producthunt.com/products/openpencil-2)、[验证边界](https://getformproof.com/)。

**评分理由：**需求13/30来自一个具体商户，跨源7/15因主要是相邻工具；防御性3/10，只有客户版本资产和固定交付流程可能增加价值。

**主要风险：**原生预览已经足够；共享预览不等于特定收件箱渲染或真实退订行为，不能将未测试项标成通过。

**两周实验与验收：**两周拟访谈3家代运营团队，先展示原生审核功能。仅在仍有跨人漏项时，用一封客户授权邮件交付人工核对单，记录发现项和返工时间，由负责人决定是否为下一次交付付费。

**停止条件：**原生预览已解决、没有品牌批准素材、客户只要通用模板，或必须发送真实客户名单才能验收时停止。

**分发与可积累资产：**从公开Klaviyo实施和邮件设计案例筛前20家团队；本期没有发送邮件或联系客户。 客户批准的品牌素材、活动版本与例外记录；通用截图比较易复制。

**资本门槛：**低；人工服务先行，尚未发生客户验证。

### 04 按客户整理上次会议以来的请求变化 — 58分

将一个客户已确认的请求、状态变化和待确认事项整理成会前材料，每项都能回到原记录。

**买家假设：**使用者为客户成功经理或项目负责人；拟付款人为已有周期客户会议的小型B2B SaaS负责人。当前只见一条具体改进建议。

**窄MVP：**一个客户、两次会议、最多10条已有请求。读取获授权的导出或受支持的只读接口，以会议日期作边界，列出变化、来源、负责人和待输入项；不自动向客户发送，不把代码合并当客户已可用。

**证据与反证：**P6要求按客户查看会后进展，并将表格追更新作为现状；频率与支出未核验。 官方状态更新和MCP已能提供许多输入；T3/G10支持出处与时效记录。没有证据表明需要独立AI助手。 [用户建议](https://www.producthunt.com/products/featurebase)、[已有状态沟通](https://help.featurebase.app/en/help/articles/1155632-requests-faqs)、[现有MCP](https://help.featurebase.app/articles/6144007-featurebase-mcp-server)、[来源与时效工具](https://github.com/gesposito/agent-librarian)、[开放格式](https://github.com/obsidianmd/obsidian-skills)。

**评分理由：**需求10/30：单条用户建议，尚无重复客户；分发5/10和防御性4/10体现平台内置能力的挤压。跨源9/15属于实现思路而非采购共识。

**主要风险：**原生通知或现成MCP提示词就能替代；错误客户映射会泄露别的客户信息，状态变化也可能没有真实交付。

**两周实验与验收：**两周拟找3位已有固定客户会议的负责人，在一家完成两次人工摘要；由客户经理逐项核对身份、状态与来源，比较准备工时，再决定是否为第三次付费。

**停止条件：**原生筛选或MCP已足够、没有重复会议、请求无法可靠归属客户，或只要通用摘要时停止。

**分发与可积累资产：**从公开B2B客户成功与实施案例筛前20位有周期汇报责任的人；本期未发送招募。 经客户经理确认的客户—请求—交付关系和状态口径；通用总结本身没有壁垒。

**资本门槛：**低；人工服务先行，尚未发生客户验证。

### 05 小型数据室开放AI前的权限核对 — 52分

在一个合成资料室中验证买家、文件和代理之间的允许、拒绝与撤销行为，交付范围明确的证据。

**买家假设：**使用者为数据室运营和技术人员；拟付款人为准备开放代理访问的小型交易顾问或B2B供应商。尚无已确认采购方。

**窄MVP：**一个受支持测试数据室、两个测试买家、六份合成文件；事先约定权限表，验证可读、不可读、断开后的结果与日志对应。仅使用平台支持的连接方式，无法验证的边界标未知，不处理真实交易资料。

**证据与反证：**L5声明按买家权限开放文本并区分AI日志；L4的用户询问子进程边界，作者声明内核约束。二者都未做本期独立验证。 T4提供只读白名单设计，G3/G9已有权限与审阅供给；M4已有代理评测竞争。多源共振是供给层，需求仍弱。 [数据室能力](https://www.producthunt.com/products/helprange)、[本地控制与提问](https://www.producthunt.com/products/alesia)、[受限诊断设计](https://github.com/dragonflydb/redis-audit-skill)、[访问管理](https://github.com/Infisical/infisical)、[评测竞争](https://www.ycombinator.com/companies/xulux)。

**评分理由：**需求仅5/30：厂商声明和功能边界提问没有重复损失；跨源12/15只表示多种供给出现。两周10/15受测试环境和明确权限边界约束。

**主要风险：**平台自带测试已足够，或权限组合覆盖不全产生虚假安全感；测试通过不能证明不会复制、截图或向其他系统泄露。

**两周实验与验收：**两周拟访谈3家正在考虑开放AI读取的资料室运营方；若一家已有具体计划，先用合成文件和原生功能跑权限表，要求管理员复核每项结果，并验证是否愿意购买一次范围明确的验收。

**停止条件：**没有具体开放计划、无法建立受支持测试环境、平台已提供同等报告，或客户要求安全认证及保证不泄露时停止。

**分发与可积累资产：**从公开数据室实施及小型交易服务案例筛前20家有技术负责人的团队；不凭融资新闻推断预算。 经过管理员裁决的权限组合、版本和回归记录；完整安全认证不在范围。

**资本门槛：**低至中；有限验收可人工做，跨平台安全产品和认证不属于两周MVP。

## 7. 拒绝、拥挤与暂不推进方向

- **再造通用客服整合平台。** Featurebase已有整合产品、迁移和请求更新能力；本期只测试未被满足的对象对账或会前准备，不能将整个客服市场当空白。[发布](https://www.producthunt.com/products/featurebase)、[迁移范围](https://help.featurebase.app/en/help/articles/7999032-migrating-from-canny)、[状态沟通](https://help.featurebase.app/en/help/articles/1155632-requests-faqs)。
- **把沙箱或审批按钮当广告产品壁垒。** Postproxy当前已有沙箱，Adfile已有计划与授权执行；没有独立广告客户主诉。X认证审核边界不能用技术绕过。[Postproxy](https://www.producthunt.com/products/postproxy)、[Adfile](https://github.com/adfile-dev/adfile)。
- **又一个邮件编辑器或通用截图测试器。** Klaviyo原生预览已覆盖大量工作；品牌核对仅在客户仍有跨人批准成本时成立。[预览及限制](https://help.klaviyo.com/hc/en-us/articles/115005081907)。
- **宣称完整的网页表单端到端监测。** FormProof没有点击真实Submit，也不检查后续通知或工作流；新的建议必须明确补哪一段，本期没有合格独立买家，不立单独机会。[官方检查范围](https://getformproof.com/)。
- **保证设计文件无损迁移、代理绝不越权或本地运行即安全。** OpenPencil完整兼容仍是目标；Alesia/HelpRange的隔离能力是厂商声明；开源工具未实测。只做有边界的样本验收，不给全局保证。[OpenPencil](https://www.producthunt.com/products/openpencil-2)、[Alesia](https://www.producthunt.com/products/alesia)、[HelpRange](https://www.producthunt.com/products/helprange)、[Redis Audit](https://github.com/dragonflydb/redis-audit-skill)。
- **泛化的客户或代理知识助手。** Featurebase MCP、agent-librarian及开放格式技能已有供给。机会04只看一个客户、两次会议、可溯源状态；普通摘要很容易被原生功能替代。[MCP](https://help.featurebase.app/articles/6144007-featurebase-mcp-server)、[记忆整理](https://github.com/gesposito/agent-librarian)、[开放格式](https://github.com/obsidianmd/obsidian-skills)。
- **自研机器人、部件工厂、GPU资产融资或基础模型。** 本期资本信号缺少小团队采购证据，均属高资本或需要另行专业验证的方向，不能包装成两周可交付的创业MVP。[中国机器人](https://eu.36kr.com/zh/newsflashes/4101975346398465)、[关节部件](https://eu.36kr.com/zh/newsflashes/4101506437055746)、[全球资本](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[实体融资命题](https://www.ycombinator.com/rfs)。

## 8. 下一步实验

1. **第1—3天筛真实工作。** 优先找已有营销账户交接、Canny迁移或周期客户会议的负责人，要求具体项目和授权样本。先展示现成平台能力，避免把不了解功能当需求。
2. **第4—7天人工交付。** 账户核对用原生页面凭证；迁移用原始导出与测试结果；邮件用批准素材和测试收件箱；会议材料逐项指回记录。权限验证只用合成数据与受支持测试环境。
3. **第8—14天由买家裁决。** 记录准备工时、往返和发现的缺项，争取一次付费服务。取消尚未生效、没有第二次会议或没有真实变更时，保持待验证，不用模拟成功代替客户结果。
4. **达到停止条件即停止。** 原生功能足够、拿不到材料、无持续责任人或只能提供泛泛兴趣时不开发。当前没有招募、外发消息、执行这些实验或安装所列工具。
5. **两周后重新评分。** 只用客户确认、交付和付款更新需求分。榜单、融资和厂商声称的节省不进入实际收入记录。

## 9. 局限与待确认项

本轮是选择性公开扫描。GitHub是滚动榜，PH是站点当前批次，HN只读七日匹配中的最新100条，YC只检查一个分类与一家公司；不声称穷尽所有发布或融资。新选择可能在更早历史报告中出现，本期只与12-07比较。

商城主诉存在单样本与低分筛选偏差，且原评论日期早于快照日。没有Klaviyo用量日志、取消生效证明、原始邮件或Inbox连接配置，因此不能判断故障根因、处理完成或经济损失。作者承诺联系或停止通知也不等于商户已确认解决。

Featurebase完整迁移表述与CSV说明需要向供应商确认服务范围；票数不等于身份。P6可能已被现有筛选、通知或MCP满足。两个PH需求记录均缺少独立付款与使用频率证据；标注Likely AI的留言未计入需求。

工具文档、兼容性、控制策略及基准未运行验证。形式化数学仓库中的命题没有本期数学审查；FormProof的示例不是实单，Redis Audit由供应商制作，Adfile有尚未触达真实账户的部分。不得把资料可读等同产品可用或安全。

IT桔子受412限制，36氪主站部分正文不可读；中国融资只保留同媒体公开口径。全球月报存在统计滞后，RFS同版不是新增催化。所有五个机会仍是未验证假设，尚无收入或客户验收。

## 10. 本地验证

已执行指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 5 opportunities, 6 themes, 31 dataset rows`。

补充一致性检查通过：31个唯一记录编号与报告对应；五项六维分数未超过权重上限、加总正确且降序排列；UTC日期、固定七日HN窗口、GitHub三窗覆盖与56个去重HTTP(S)来源地址格式正确。链接格式校验不代表所有网页持续可访问，实际限制见第3节。

`git diff --check`通过。README仅置顶新增本期链接，历史完整保留；工作区变更仅为`src/data/radar.json`、本报告和`README.md`。未提交、推送、部署或启动服务。结构校验不能证明客户需求、工具效果或融资完成。
