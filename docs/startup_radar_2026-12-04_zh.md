# Startup Radar 创业机会日报｜2026-12-04

> UTC快照日：**2026-12-04**；公开证据整理截止：**2026-12-04T01:21:04Z**。GitHub三窗取样：**2026-12-04T01:19:09Z**；Show HN互动取样：**2026-12-04T01:20:17Z**；精选商城评级取样：**2026-12-04T01:19:39Z**。
> 本期5款当前发布、5个七日内社区项目、10个Trending仓库、5条市场信号、7条主诉或个人工作负担，共32条结构化记录；6个跨源主题、6个未验证机会。记录数不等于独立客户数。

本期优先验证**商品搜索相关性回归验收（68分）**与**创作者申请资料核对（67分）**。前者有两位近期商户的相似反馈，后者有明确的人工筛查负担；两者均缺现场复现、可量化损失和付款证据。[搜索原始评论](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[Collabs原始评论](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest)。

平台已具备搜索预览、风险标记和争议处理，当前发布也已覆盖代理验收及演示数据编辑。建议先检查客户现成工具之外是否仍有重复劳动，再决定是否开发；没有把功能数量、热度或融资当作需求。[搜索原生能力](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[风险分析](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/community-guidelines)、[Rook](https://www.producthunt.com/products/lambdatest)、[ArcDemo](https://www.producthunt.com/products/arcdemo)。

## 1. 方法与时间口径

研究前读取了[研究方法](startup_radar_method_zh.md)、现有[结构化数据](../src/data/radar.json)及[上一期12-03报告](startup_radar_2026-12-03_zh.md)。本期重新读取各来源，保留观察、厂商声明、媒体统计、个人主诉和研究推断之间的区别。

评分沿用六维100分：需求证据30、买家清晰度20、跨源共振15、两周可验证性15、分发路径10、防御性10。分数只安排研究顺序，不表示成功概率、TAM或收入预测。所有买家画像、潜客数量、实验规模和收费方式均为拟议设计；本期未联系客户、执行产品实验或取得付款。

- **GitHub**：Language Any / Spoken Language Any，daily、weekly、monthly三窗；保存精选仓库的窗口Stars增量，不是总Stars，重叠窗口不可相加。刷新前后的滚动增量也不能解释为净新增或流失。[日榜](https://github.com/trending?since=daily)、[周榜](https://github.com/trending?since=weekly)、[月榜](https://github.com/trending?since=monthly)。
- **Product Hunt**：采用12-04 UTC读取时的Launching Today批次，排除Promoted，含已有产品更新。站点日界与UTC不同；CreateOS明确标为12-03站点发布批次，hiCreator作者也预告12-03发布。作者留言可更早，不能把五款写成12-04首次上线。本期不保存投票或排名。[当前列表](https://www.producthunt.com/)、[CreateOS产品页](https://www.producthunt.com/products/createos)、[hiCreator产品页](https://www.producthunt.com/products/hicreator)。
- **Show HN**：固定七日为2026-11-27T01:19:09Z至2026-12-04T01:19:09Z，查询返回1158项，取最新100条并精选5个。互动在01:20:17Z读取，仅为快照，不是全周热度榜；所选均在12-03或12-04投稿。[固定七日查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795742349%2Ccreated_at_i%3C%3D1796347149&hitsPerPage=100)。
- **市场**：Crunchbase及中科天塔正文日期为12-03；致远钠科保留列表“14小时前”，不倒推出精确交割时间。YC公司状态为本轮复核；RFS仍为Winter 2027，不是今日新版本。[全球统计](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[中科天塔](https://www.nbd.com.cn/articles/2026-12-03/4666799.html)、[36氪列表](https://pitchhub.36kr.com/financing-flash)、[RFS](https://www.ycombinator.com/rfs)。
- **需求**：所选商城主诉日期为11-10至11-23；12-04重新读取不代表当天新投诉。整体评级与单条星级分开；低分筛选有选择偏差。PH保留留言相对时间；T1和P7属于同一作者，不重复计独立需求。
- **验证边界**：Call4Agents是11-30测量、12-01公布、12-04投稿的合成实验，使用模拟模型和假银行，未由本期复跑。文档检查、接口检查、行动状态检查各有不同覆盖范围。[实验原文](https://salahmakboul.github.io/call4agents/leaderboard/)、[SkillUnit边界](https://github.com/Elecash/skillunit)、[MCP测试工具](https://github.com/simplymanas/mcp-master-tester)。

只使用公开授权页面和公共API，没有登录、处理验证码、绕过签名、风控或访问限制。snapshotAt表示取样或整理截止，不能保证所有网页同时更新或没有缓存。

## 2. 相比12-03的实质变化

1. **五款发布全部换选**：从权限、工作流、HR、密钥和浏览器任务测试，转为创作者合作、代理行动验收、沙箱开源、网站实验和交互演示。[当前PH批次](https://www.producthunt.com/)。
2. **五个Show HN项目全部换选**，投稿均晚于上一期截止；本期关注技能说明、CSV、崩溃重放、远程构建和MCP接口。所选快照仅1—3 points、0—1 comments，不称社区共识。[固定查询](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795742349%2Ccreated_at_i%3C%3D1796347149&hitsPerPage=100)。
3. **Trending换入9个、保留anthropics/skills 1个**，全部重读窗口。三窗从上期50条、44个去重仓库变为本期52条、46个；这是页面覆盖变化，不是市场规模增长。[日](https://github.com/trending?since=daily)、[周](https://github.com/trending?since=weekly)、[月](https://github.com/trending?since=monthly)。
4. **市场新增4条样本、RFS同版复核1条**：11月全球资金集中度、中科天塔、致远钠科和Agency Tool Company，替换上一期具体市场样本。中国两个方向均需高资本，未将其硬件研发放入六个小团队MVP。[全球](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[中国](https://pitchhub.36kr.com/financing-flash)、[YC公司](https://www.ycombinator.com/companies/agency-tool-company)。
5. **七条主诉或工作负担全部换选**：五条商城记录涉及六位商户，另有一位演示制作者和一位工具作者。P2佣金归因与P1申请筛查不能合并根因；P4询价商品的限制有官方条件支持，列为反证。[Collabs](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest)、[搜索](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[Shop](https://apps.shopify.com/shop/reviews?ratings%5B%5D=1&sort_by=newest)、[演示讨论](https://www.producthunt.com/products/arcdemo)、[作者经历](https://news.ycombinator.com/item?id=50746821)。
6. **六个机会重新收窄与评分**：店铺验收从聊天叠层转向搜索相关性；代理方向从日志/权限转向说明迁移及中断恢复。上期Walmart映射、商品回答和HR交接没有新增客户证据，退出本期精选，不代表已解决。

## 3. 来源覆盖与访问记录

| 来源 | 本期覆盖 | 口径与限制 |
| --- | --- | --- |
| [GitHub Trending](https://github.com/trending?since=daily) | daily 16 / weekly 16 / monthly 20 | Language Any / Spoken Language Any；三窗52条、去重46仓库，精选10个。网页工具不可读，普通匿名HTTPS均200。保留窗口增量，不能相加或视为付费采用。 |
| [Product Hunt](https://www.producthunt.com/) | Launching Today批次 / 精选5款 | 重读当前列表与5个产品页；与12-03报告精选完全不同，排除Promoted。站点日界非UTC日界；CreateOS页面明确为12-03站点批次，含更新发布；不保留票数。 |
| [Show HN / Algolia](https://hn.algolia.com/api/v1/search_by_date?tags=show_hn&numericFilters=created_at_i%3E%3D1795742349%2Ccreated_at_i%3C%3D1796347149&hitsPerPage=100) | 1158匹配 / 最新100条 / 精选5个 | 固定七日2026-11-27T01:19:09Z至12-04T01:19:09Z；取回最新100条，精选12-03至12-04投稿，非全周排名。points/comments按01:20:17Z取样；项目能力及测试结果属作者自述。 |
| [YC Company Directory](https://www.ycombinator.com/companies/industry/developer-tools) | 开发工具分类 + Agency Tool Company | 总目录无可读正文，官方分类与公司页可读；Summer 2026 / Active为当前页面状态。机器人软件部署和实机CI是企业定位，未采用性能倍数和客户数量作独立验证。 |
| [YC Requests for Startups](https://www.ycombinator.com/rfs) | 最新可见Winter 2027 / 同版复核 | 与上期同版本，本期关注将业务流程转为评测及自有模型维护；硬件、数据中心与本地部署为资本边界。投资偏好不等于客户预算，本期不采纳其中政策或宏观预测数字。 |
| [Crunchbase News](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/) | 12-03发布的11月全球融资分析 | 公开新闻正文可读，使用其11月500亿美元、11家公司获逾半资金的统计口径；未查询付费数据库或核验交割。新增报道替换上期生物技术分析。 |
| [36氪 / 每日经济新闻](https://pitchhub.36kr.com/financing-flash) | 2条中国融资信号 | 中科天塔由每经12-03正文补证；致远钠科仅有36氪列表金额及轮次，保留14小时前。3个初查36氪详情及后续钠电详情都仅5行无正文；格式塔微信原文不可读，未纳入该事件。 |
| [IT桔子](https://www.itjuzi.com/) | HTTP 412 / 未纳入事件 | 网页工具不可读；普通匿名HTTPS返回412后停止，没有处理挑战、登录或换身份。中国市场信号采用36氪公开列表与每经正文。 |
| [Shopify App Store](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest) | 7款应用评论页 / 精选5条商城记录 | 查Forms、Bundles、Subscriptions日期页及Collabs、Search & Discovery、Translate & Adapt、Shop一星日期页。精选5条记录涉及6位商户；筛选有负面偏差，评价不是已证实事故。 |
| [官方文档 / PH及HN原始讨论](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search) | 5份平台规则 + 2条个人工作负担 | 复核Collabs风险与争议处理、搜索预览、推荐价格条件及Shop状态原因。ArcDemo留言和SkillUnit作者经历分别纳入，不能与对应发布重复计为独立需求；没有联系评论者。 |

GitHub网页工具不可读，本机受限环境不能解析外网域名；获环境许可后普通匿名HTTPS成功读取三窗，页面均显示两项Any筛选。Show HN使用公共Algolia API；两个HN条目网页工具不可读时，以API原文和项目页补充。没有把工具渲染失败称为站点封禁。

IT桔子普通请求返回HTTP 412后停止。36氪的格式塔、万象智维、中科天塔及致远钠科详情均只返回5行、无可读正文；格式塔微信原文也不可读。本期只纳入有每经正文的中科天塔，以及明确标低证据强度的致远钠科列表记录，没有补造原文。[格式塔详情](https://36kr.com/newsflashes/4097214666376457)、[万象智维详情](https://36kr.com/p/4096039563466370)、[中科天塔详情](https://36kr.com/newsflashes/4096028270952969)、[致远钠科详情](https://36kr.com/p/4096372258488838)、[微信原文（不可读）](https://mp.weixin.qq.com/s/-ljWsWWqD7kLwvb938PHmw)、[替代正文](https://www.nbd.com.cn/articles/2026-12-03/4666799.html)。

YC总目录没有可读正文，改用官方开发工具分类及公司页。商城页面通过普通HTTPS可读；Forms和Subscriptions最新页多为空文字或笼统评价，Bundles页面最新可见具体评价较早，Translate最新低分不够具体，未以它们凑新增主诉。未采用商城AI摘要、厂商演示或营销数字作为独立客户证据。

## 4. 来源快照

编号与JSON一一对应。产品能力保持作者或厂商自述身份；本次未安装、运行或安全审计这些项目。

### 4.1 当前产品发布

| 项目 | 日期 / 证据身份 | 观察与边界 |
| --- | --- | --- |
| [L1 hiCreator](https://www.producthunt.com/products/hicreator) | 12-04 UTC所见Launching Today；作者预告12-03发布；当前发布批次；厂商功能说明 | 厂商定位覆盖筛选、洽谈、合同与付款，并保留关键决定的人工批准。产品一体化不证明申请者身份真实或佣金归因准确；规模与成效宣传未计入需求。 [当前列表](https://www.producthunt.com/) |
| [L2 Rook for Agent Assurance / TestMu AI](https://www.producthunt.com/products/lambdatest) | 12-04 UTC所见Launching Today；既有平台更新；当前更新发布；作者说明及限制 | 作者称根据代码或规范生成场景并检查实际状态，无法观察的动作标Unable to Verify。明确区别于网站测试；只有旧规范时仍受旧预期约束。未测试覆盖率。 [当前列表](https://www.producthunt.com/) |
| [L3 CreateOS Sandbox OSS](https://www.producthunt.com/products/createos) | 12-04 UTC所见Launching Today；页面标12-03发布批次；既有产品开源发布；厂商架构声明 | 作者说明以Firecracker微虚拟机运行，支持暂停和私网；出口在未设规则时开放，可创建时配置允许列表。开源和隔离均不证明已通过安全验证，自托管仍需KVM等环境。 [当前列表](https://www.producthunt.com/)、[公开仓库](https://github.com/NodeOps-app/createos-sandbox) |
| [L4 pagent](https://www.producthunt.com/products/pagent) | 12-04 UTC所见Launching Today；当前发布；作者功能与使用条件 | 厂商提供变体构建及实验工作流；作者答复已有组件变化识别及错误阈值暂停。低流量不能靠自动化消除统计限制；不采用厂商测试数量或流量门槛作效果证明。 [当前列表](https://www.producthunt.com/) |
| [L5 ArcDemo](https://www.producthunt.com/products/arcdemo) | 12-04 UTC所见Launching Today；当前发布；作者说明 + 一位用户手工负担 | 支持HTML捕获及图像/录像生成演示，编辑跨步骤内容并经MCP操作。作者已回应叙事数据填充诉求；不能把已有功能当新空白市场，也未验证其数据一致性。 [当前列表](https://www.producthunt.com/) |

### 4.2 最近七日Show HN项目

points/comments统一采于2026-12-04T01:20:17Z；投稿日与项目诞生、测试或版本日期分别处理。

| 项目 / 一手说明 | 投稿UTC；points / comments | 观察与边界 |
| --- | --- | --- |
| [T1 SkillUnit](https://news.ycombinator.com/item?id=50746821)；[项目](https://github.com/Elecash/skillunit) | 2026-12-03T15:05:35Z；3 / 1 | 从测试生成技能文档，并区分代码事实与描述清晰度；作者明确不检查代理是否遵守技能。新投稿不等于首次版本发布，也不证明外部团队会采购。 |
| [T2 ShopTools.one](https://news.ycombinator.com/item?id=50746512)；[项目](https://www.shoptools.one) | 2026-12-03T14:47:26Z；2 / 0 | 官网说明在浏览器检查CSV结构、SKU和图片等。是格式处理供给，未验证规则与最新Shopify全部字段一致；不能据CSV通过判断搜索相关性或Shop审核通过。 |
| [T3 Call4Agents崩溃重放测试](https://news.ycombinator.com/item?id=50754521)；[项目](https://salahmakboul.github.io/call4agents/leaderboard/) | 2026-12-04T00:19:45Z；1 / 0 | 12-04投稿，页面是12-01公布、11-30测得的合成测试：模拟模型、文件充当银行及进程终止。作者报告默认恢复可重复动作；不是实际扣款事故，未复跑，不能外推到所有版本或配置。 |
| [T4 Offrig](https://news.ycombinator.com/item?id=50747955)；[项目](https://github.com/spiritledsoftware/offrig) | 2026-12-03T16:10:16Z；1 / 0 | README定位将本地命令卸载到远端容器或虚拟机，保持本地worktree为来源，标为早期开发。没有本期计费、速度或构建一致性实测。 |
| [T5 MCP Master Tester](https://news.ycombinator.com/item?id=50747337)；[项目](https://github.com/simplymanas/mcp-master-tester) | 2026-12-03T15:36:14Z；1 / 0 | README提供工具结构检查、冒烟测试和破坏性变更diff；默认跳过可能写入的工具。协议与结构测试不能保证客户业务动作正确，未执行项目。 |

### 4.3 GitHub三窗精选

窗口增量统一采于2026-12-04T01:19:09Z。精选十个仓库均来自本次Any / Any页面；G4跨三窗只算一个仓库。

| 仓库 | 窗口Stars增量及原榜 | 供给定位与边界 |
| --- | --- | --- |
| [G1 nginx/nginx](https://github.com/nginx/nginx) | daily +119 stars；[daily榜](https://github.com/trending?since=daily) | 榜单列出官方开源NGINX仓库；作为成熟基础设施供给观察，不把每日Stars解释为新需求。 |
| [G2 openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | daily +126 stars；[daily榜](https://github.com/trending?since=daily) | 榜单定位AI推理优化和部署工具；与YC机器人实机CI形成相邻供给信号，本期未测模型或硬件性能。 |
| [G3 zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | daily +694 stars；[daily榜](https://github.com/trending?since=daily) | 项目自述本地视频切片及MCP接入；只是内容生产供给，不证明创作者有真实受众或营销回报。 |
| [G4 google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | daily +490 stars；weekly +2852 stars；monthly +7398 stars；[daily榜](https://github.com/trending?since=daily)、[weekly榜](https://github.com/trending?since=weekly)、[monthly榜](https://github.com/trending?since=monthly) | 三窗均出现；榜单说明为Stitch MCP的技能库。窗口重叠不能相加，技能存在不等于版本变化后仍可执行。 |
| [G5 ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | weekly +933 stars；[weekly榜](https://github.com/trending?since=weekly) | 面向编码代理的Chrome DevTools工具进入周榜；可作为授权页面复测候选，不能替代商品相关性的人工判断。 |
| [G6 dream-num/univer](https://github.com/dream-num/univer) | weekly +675 stars；[weekly榜](https://github.com/trending?since=weekly) | 榜单描述编辑、计算、协作及文件处理SDK。可供构造演示数据，未确认特定产品的导入接口或商业许可适用范围。 |
| [G7 anthropics/skills](https://github.com/anthropics/skills) | monthly +17590 stars；[monthly榜](https://github.com/trending?since=monthly) | 本期唯一保留的上期精选仓库，重读月窗值；公共技能供给增强，对应的API事实及使用结果仍需独立验证。 |
| [G8 thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | monthly +10766 stars；[monthly榜](https://github.com/trending?since=monthly) | 项目自述采集、压缩及注入会话上下文；记住旧记录不能证明业务状态仍正确，未核验兼容范围和隐私保证。 |
| [G9 heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | monthly +17495 stars；[monthly榜](https://github.com/trending?since=monthly) | 榜单描述通过HTML生成或编辑视频；内容制作工具已有供给，不构成新视频代理平台的需求证明。 |
| [G10 Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | monthly +6997 stars；[monthly榜](https://github.com/trending?since=monthly) | 项目定位Instagram内容与文案技能；厂商的增长词汇不采信为结果，不能用于证明合作申请者资质。 |

### 4.4 市场与投资信号

| 信号 | 日期 / 证据身份 | 观察与资本边界 |
| --- | --- | --- |
| [M1 11月全球融资继续集中于少数大额轮次](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/) | 报道2026-12-03；11月总额500亿美元，11家公司获得逾半；当期媒体数据分析；非交易交割或客户需求 | Crunchbase按其数据库统计11月全球融资，显示大额轮次集中。金额是媒体统计口径，未独立核验交易；不能据此推算小团队可获得的预算或收入。 资本门槛：大额轮次并非小团队进入门槛的证明；不推荐据此自建基础模型。  |
| [M2 中科天塔：星载激光通信与软件研发](https://www.nbd.com.cn/articles/2026-12-03/4666799.html) | 报道2026-12-03；A++轮3亿元人民币；近期媒体融资报道；未独立核验交割 | 每经正文将资金用途指向通信终端产线与模型升级；采用正文轮次，不将标题中的A轮系列另算一轮。没有交割材料或采购订单。 资本门槛：高；产线、硬件、验证与交付周期，不适合两周自建平台。 [36氪列表](https://pitchhub.36kr.com/financing-flash)、[36氪详情（无正文）](https://36kr.com/newsflashes/4096028270952969) |
| [M3 致远钠科：无负极钠电池产业化](https://pitchhub.36kr.com/financing-flash) | 12-04读取列表14小时前；6000万元PreA轮；近期列表报道；缺可读完整正文 | 列表标题及摘要给出该轮融资，并提到无负极钠电池产业化；文章正文不可读，不补造投资人、交割日期、性能或产能。仅保留列表可见事实。 资本门槛：高；电化学研发及产业化，非小团队软件MVP。 [对应文章（无可读正文）](https://36kr.com/p/4096372258488838) |
| [M4 Agency Tool Company：机器人部署与实机CI](https://www.ycombinator.com/companies/agency-tool-company) | 12-04复核；Summer 2026 / Active；当前官方目录状态 + 企业自述 | 公司页描述增量部署、断网恢复以及目标硬件上的CI。属于现有竞争供给，未采用公司自述的性能和客户数字作验证，也不称为今日融资。 资本门槛：中；实机供应与运维有成本；建通用机器人或硬件云为高资本。 [开发工具分类](https://www.ycombinator.com/companies/industry/developer-tools) |
| [M5 YC Winter 2027：将企业工作流变成可维护的评测](https://www.ycombinator.com/rfs) | 12-04复核；最新可见Winter 2027，同版；投资观点；非新版本或采购事件 | Own Your Intelligence条目关注工作流评测、专家数据及生产失败反馈；本期仅取投资方向。并无本期客户预算，基础模型和封闭环境部署仍有不同资本门槛。 资本门槛：有限评测服务可低资本；自研模型、硬件或数据中心为高资本。  |

### 4.5 原始主诉与工作负担

整体评级均来自本次读取的商城筛选页，不等于单条评价星级，也不用于计算投诉发生率。P1/P2是不同商户的不同问题，P3合并两位相似反馈，P4/P5为各一位商户；P6是个人使用经历，P7是项目作者自己的维护经历。

| 主诉 / 原文 | 日期与评级口径 | 观察、反证及边界 |
| --- | --- | --- |
| [P1 True Colour Beauty：重复申请占用筛查时间](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-18；Collabs整体4.2 / 458评；近期具名商户主诉；未复现或量化 | 商户称收到无内容资料和疑似用不同邮箱重复申请，耗时人工筛选。只是商户怀疑，未证实账号关联或欺诈；官方已有连接风险标记，申请阶段是否仍有缺口待查。 [已有风险分析](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/community-guidelines) |
| [P2 IKON SWEDEN：质疑一笔佣金的归因](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-10；Collabs整体4.2 / 458评；近期单个商户陈述；根因和金额未知 | 商户认为销售并非来自合作却仍需支付佣金；缺订单、归因链及支付状态，不能认定欺诈或实际损失金额。官方已有待付佣金的争议处理流程，不能描述为完全无申诉渠道。 [原生争议流程](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/payments) |
| [P3 两位商户：搜索出现大量不相关商品](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-21 / 11-20；Search & Discovery整体2.6 / 518评；两位近期具名商户主诉；缺查询样本和损失量化 | Van Der Schueren - Bouwen & Wonen与ARTemberaubend.de分别报告大量不相关结果。两位相似主诉不证明同一根因；官方已有搜索预览及boost，主题与第三方搜索可能改变前台结果。 [官方预览与调整](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search) |
| [P4 Oceanform：询价商品无法进入推荐](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-18；Search & Discovery整体2.6 / 518评；近期具名主诉 + 当前官方产品条件 | 商户称没有在线价格的询价商品不能成为推荐；官方要求被推荐商品价格大于零，与其体验方向一致。没有证据证明是新缺陷；不应填假价格规避条件。 [推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations) |
| [P5 Hound Gawd! Records：音乐目录被判不适合Shop销售](https://apps.shopify.com/shop/reviews?ratings%5B%5D=1&sort_by=newest) | 评论2026-11-23；Shop整体4.9 / 10849评；近期商户主诉；审核因果未验证 | 商户将商品拒绝归因于描述中的词语；这是其判断，未取得平台原因码或完整商品资料。官方可逐商品查看状态与不合格原因；关键词替换不等于解决资格问题。 [原生状态与原因](https://help.shopify.com/en/manual/online-sales-channels/shop/manage-shop-store/products-and-collections) |
| [P6 演示制作者：逐屏填充叙事数据耗时](https://www.producthunt.com/products/arcdemo) | 留言10h ago；保留页面相对时间；个人具体工作负担 + 厂商现成替代 | Heather J McCloskey称在另一款未具名工具手工改演示数据花了数小时，并希望尝试ArcDemo。不是ArcDemo现有故障；作者已提供HTML及MCP填充方案，剩余付费缺口未证实。  |
| [P7 SkillUnit作者：技能说明落后于代码](https://news.ycombinator.com/item?id=50746821) | 投稿2026-12-03T15:05:35Z；与T1同一主体；作者个人维护负担；非独立客户验证 | 作者表示其维护库时遇到说明过时或模糊，进而构建SkillUnit。没有提供外部买家或工时；T1与P7不能叠加成两份需求，文档检查也不保证代理照做。 [项目边界](https://github.com/Elecash/skillunit) |

## 5. 原生能力对机会的约束

- **搜索已有预览与调整。** 官方预览可比较配置前后结果，前台主题或第三方搜索却可能与预览不同。机会01只检查客户真实目录与页面的剩余问题，不把预览本身包装成新功能。[官方说明](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)。
- **Collabs已有风险分析及争议处理。** 近期主诉值得访谈，但不能写成平台没有保护。申请者重复候选、平台高风险标记和某笔佣金归因是三个不同判断；机会02仅处理第一类的资料核对。[风险](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/community-guidelines)、[佣金争议](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/payments)。
- **询价推荐与审核原因不能靠格式工具解决。** 推荐价格条件解释了P4的一部分边界；P5尚无平台回执。保留真实商品信息，先分辨字段问题与资格限制。[推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)、[Shop状态](https://help.shopify.com/en/manual/online-sales-channels/shop/manage-shop-store/products-and-collections)、[CSV工具](https://www.shoptools.one/)。
- **演示数据填充已有人做。** ArcDemo对P6的回应直接提供现成路径；机会03只能在客户试用后，验证行业内容及一致性核对是否仍有工时，不能再以MCP编辑为核心卖点。[原始讨论](https://www.producthunt.com/products/arcdemo)。
- **说明检查与行动检查已有工具。** SkillUnit检查说明，MCP Master Tester检查接口，Rook检查动作证据；新服务需要客户实际版本、业务预期或恢复场景。[SkillUnit](https://github.com/Elecash/skillunit)、[MCP Master Tester](https://github.com/simplymanas/mcp-master-tester)、[Rook](https://www.producthunt.com/products/lambdatest)。
- **恢复测试中的未知不能自动当成功。** Call4Agents实验的保护方式包含停止恢复并交给人判断，不等于自动完成支付；本期不将其宣传外推为所有业务的完整保证。[实验及限制](https://salahmakboul.github.io/call4agents/leaderboard/)。

## 6. 跨源主题

| 主题 | 证据身份 / 来源 | 观察与推断 |
| --- | --- | --- |
| 商品搜索需要业务真值与前后台对照 | 两位近期商户主诉 + 官方替代 + 技术供给；未复现；Shopify App Store、Shopify Help Center、Show HN、GitHub Trending | P3是独立商户的相似反馈；官方已提供预览及boost。T2只能检查目录格式，G5提供浏览器调试，均不能判断商品应否命中。 推断：先做客户确认的查询与商品回归集，逐项比较预览和前台；先排查主题、配置及源数据，避免直接重建搜索引擎。 [两位主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[原生预览](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[目录工具](https://www.shoptools.one/)、[浏览器调试](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| 创作者合作自动化之前仍需人工核对申请证据 | 具体筛查主诉 + 另一归因争议 + 当前发布；根因未验证；Shopify App Store、Shopify Help Center、Product Hunt、GitHub Trending | P1反映重复申请筛查，P2是另一个不同阶段的佣金争议；L1及G10证明合作与内容工具已有供给，官方已有风险分析。 推断：窄切口是授权申请资料的去重候选和人工核对清单；零粉丝不是欺诈证据，申请去重也不能验证佣金归因。 [商户陈述](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest)、[原生风险标记](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/community-guidelines)、[合作供给](https://www.producthunt.com/products/hicreator)、[内容供给](https://github.com/Jakeschincariol/instagram-agent-skill) |
| 产品演示的叙事数据准备仍需验证剩余工时 | 一位使用者经历 + 同页厂商解决方案 + 相邻工具供给；弱共振；Product Hunt原始讨论、ArcDemo发布、GitHub Trending | P6是手工改数据的个人经历，L5已经提供MCP填充；G6是可编程表格组件，并不是第二位演示客户。 推断：先用现成工具交付一个行业故事及一致性核对；只有客户仍有可量化剩余工时才做服务，不另造通用演示录制器。 [经历与已有回应](https://www.producthunt.com/products/arcdemo)、[相邻表格组件](https://github.com/dream-num/univer) |
| 技能文档正确与代理执行正确必须分开验收 | 作者自身维护困难 + 开源供给 + YC投资观点；Show HN、项目README、GitHub Trending、Product Hunt、YC RFS | T1/P7是同一作者，G4/G7反映技能生态；SkillUnit明确只检查说明，L2则检查行动证据。M5仍是投资观点而非采购。 推断：可从一个SDK版本变化开始维护可执行示例和说明来源，再单独采样代理任务结果；不能用描述测试通过代替执行成功。 [个人经历](https://news.ycombinator.com/item?id=50746821)、[检查范围](https://github.com/Elecash/skillunit)、[技能仓库](https://github.com/anthropics/skills)、[行动验收](https://www.producthunt.com/products/lambdatest)、[投资命题](https://www.ycombinator.com/rfs) |
| 代理中断恢复要检查真实副作用是否重复 | 作者合成实验 + 当前验收工具发布；没有生产事故证据；Show HN、Call4Agents项目页、Product Hunt、GitHub Trending | T3使用假银行、模拟模型与指定版本，不能推广为真实付款事故；L2已有状态验收，T5已有接口diff。恢复上下文的G8也不证明外部动作幂等。 推断：在客户自有测试环境核对一次写入、重试及未知状态的处理，交付窄场景证据；通用验收平台已有竞争，先找实际维护者。 [实验及边界](https://salahmakboul.github.io/call4agents/leaderboard/)、[现有验收](https://www.producthunt.com/products/lambdatest)、[接口检查](https://github.com/simplymanas/mcp-master-tester)、[上下文工具](https://github.com/thedotmack/claude-mem) |
| 目录格式、推荐资格与渠道审核属于不同层 | 两类商户主诉 + 官方产品条件 + CSV工具供给；Shopify App Store、Shopify Help Center、Show HN | P4询价商品受推荐价格条件约束；P5仅推测审核由关键词引发；T2的格式检查并不解决二者。官方可查看逐商品状态。 推断：只对真实原因码与源资料做可追溯核对，区分可修字段、明确不合格及未知；不得承诺CSV通过就能上架，也不建议伪造价格或替换词语绕过审核。 [询价主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[官方推荐条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)、[渠道主诉](https://apps.shopify.com/shop/reviews?ratings%5B%5D=1&sort_by=newest)、[状态与原因](https://help.shopify.com/en/manual/online-sales-channels/shop/manage-shop-store/products-and-collections)、[格式工具](https://www.shoptools.one/) |

跨源可以证明供给可用或竞争已存在，并不必然增强需求。来自同一作者、同一公司或同一评论的多个页面都不增加独立买家数量；演示主题的第二类来源只是相邻技术供给，已标为弱共振。

## 7. 六项机会与评分

全部为**未验证假设**。最高需求分为18/30；没有访谈、付款、上线或营收验证。低资本只描述建议的窄实验，不表示完整业务没有成本。

| 机会 | 需求/30 | 买家/20 | 跨源/15 | 两周/15 | 分发/10 | 防御/10 | 总分 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Shopify商品搜索的相关性回归验收 | 18 | 18 | 10 | 12 | 6 | 4 | 68 |
| 02 创作者申请资料的去重与人工核对台账 | 16 | 18 | 11 | 12 | 6 | 4 | 67 |
| 03 单一行业产品演示的叙事数据核对包 | 13 | 17 | 8 | 13 | 5 | 3 | 59 |
| 04 SDK升级时的技能说明与示例迁移验收 | 9 | 16 | 11 | 11 | 5 | 4 | 56 |
| 05 代理写入动作在中断后的重放验收 | 6 | 17 | 12 | 10 | 4 | 5 | 54 |
| 06 音乐商品进入Shop前的拒绝原因核对包 | 12 | 16 | 7 | 10 | 4 | 3 | 52 |

### 01 Shopify商品搜索的相关性回归验收 — 68分

为更换主题、调整搜索配置或批量更新商品的店铺，建立可重复检查的查询与商品样本，定位相关性变化来自哪一层。

**买家假设：** 使用者为商品运营和主题实施工程师；拟付款人为维护多家Shopify店铺的服务商负责人。尚未确认真实买家。

**窄MVP：** 一家授权店、一个商品类别、20条客户真实查询；运营标注应命中及不应命中的商品，比较原生预览与前台结果，记录配置和目录版本。先用现成预览，再交付差异表、复现步骤及修正复测。

**证据与反证：** P3有11-20/21两位商户的相似具体反馈，但没有查询原文、版本或订单损失。 官方已有搜索预览与boost，且解释了主题或第三方工具导致差异的可能；T2/G5仅提供格式检查和浏览器操作能力。 [近期商户主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[原生预览及边界](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-modify-search)、[已有CSV工具](https://www.shoptools.one/)、[浏览器调试供给](https://github.com/ChromeDevTools/chrome-devtools-mcp)。

**评分理由：** 两位近期主诉使需求为18/30；没有复现及付费，不能给高需求分。原生工具明确压低防御性。

**主要风险：** 原生预览或调整商品字段可能已足够；人工相关性判断有分歧，发现错项不证明转化提升，客户可能只愿购买一次排查。

**两周实验与验收：** 两周拟访谈3家已有改版排期的服务商；只为一家获授权店构建20条查询基线。由运营裁决差异，记录原生功能之外新增定位的错项与复测工时；一次付费交付后再决定持续服务。

**停止条件：** 原生预览已解决全部问题；客户无法提供业务真值或重复改版；要求保证销量增长时停止。

**分发路径：** 从公开Shopify实施案例筛前20家有维护业务的服务商，优先有近期主题或目录变更者；尚未联系。

**可积累资产：** 客户确认的查询标签、目录版本和前台差异历史；单纯自动搜索或截图没有壁垒。

**资本门槛：** 低；有限目录与回归服务，不建设新搜索基础设施。

### 02 创作者申请资料的去重与人工核对台账 — 67分

在品牌批准新合作之前，把申请材料中的重复候选和缺失依据整理成运营可复核的队列，减少反复翻找。

**买家假设：** 使用者为创作者合作运营；拟付款人为已有持续招募活动的小型消费品牌或代理商负责人。付费意愿未知。

**窄MVP：** 一个品牌、一个招募批次、最多50份获授权申请；只按商户已有资料和申请者提交的账号链接列出去重候选、资料缺项与待确认项。先检查Collabs原生风险功能，再由运营逐项确认，不自动拒绝、联系申请者或调整佣金。

**证据与反证：** P1直接描述重复申请筛查负担，但同一人多邮箱只是怀疑，零粉丝不等于欺诈。 P2是另一位商户的佣金归因争议，与申请去重不是同一问题；L1已有完整合作工作流，官方已有风险分析和争议处理。 [两类商户陈述](https://apps.shopify.com/collabs/reviews?ratings%5B%5D=1&sort_by=newest)、[原生风险能力](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/community-guidelines)、[原生佣金争议](https://help.shopify.com/en/manual/promoting-marketing/collabs/merchants/payments)、[合作运营竞争](https://www.producthunt.com/products/hicreator)。

**评分理由：** 有明确耗时主诉却未量化，需求16/30；流程买家清晰，原生反证与误判风险限制总分。

**主要风险：** 平台功能或招聘规则即可解决；误合并会伤害正常创作者，申请资料可能不足。初筛服务不能认定欺诈或保证营销效果。

**两周实验与验收：** 两周拟访谈3家正在招募的品牌；取得一家脱敏样本，与运营原有筛查并行比较时间、误合并及新增缺项。只有原生能力之外仍有重复劳动且愿付一次整理费才继续。

**停止条件：** 缺少有权处理的资料、需要跨站秘密追踪、无法人工裁决候选，或平台过滤已经足够时停止。

**分发路径：** 从品牌公开合作招募页和创作者营销服务案例筛前20家，优先有明确运营岗位者；不联系评论者。

**可积累资产：** 品牌批准的材料标准、重复候选裁决及批次历史；通用抓取名单不构成资产。

**资本门槛：** 低；授权资料整理服务，不建创作者支付或身份认证平台。

### 03 单一行业产品演示的叙事数据核对包 — 59分

为有明确演示排期的B2B团队，先交付一个业务故事所需的合成数据和跨步骤一致性核对。

**买家假设：** 使用者为售前工程师和产品营销；拟付款人为需要重复制作行业演示的小型B2B SaaS销售负责人。

**窄MVP：** 一个客户画像、一个获批业务故事、五个演示步骤；先用ArcDemo现有编辑或MCP能力填入虚构名称、金额和状态，再由业务方校验跨屏引用与状态转换，保留来源表。仅处理演示副本。

**证据与反证：** P6是一位使用者在另一未具名工具手工改数据花数小时的陈述，没有采购承诺。 L5作者已明确提供MCP填充，G6只是相邻的表格组件供给，不能构成第二位需求样本。 [具体经历与厂商回应](https://www.producthunt.com/products/arcdemo)、[相邻数据组件](https://github.com/dream-num/univer)。

**评分理由：** 明确工作负担但单样本且已有直接替代；需求13/30，跨源仅8/15、防御性3/10。

**主要风险：** 现成ArcDemo已经解决大部分工作；剩余工作可能只是一次内容制作，合成数据也可能误述产品真实能力。

**两周实验与验收：** 两周拟找3家有下一场演示排期的团队，先让一家用现成工具；只有仍需跨步骤核对时交付五步样本。以业务负责人验收、净节省编辑工时和一次付款为继续条件。

**停止条件：** 原工具已完成全部任务、没有重复演示需求、客户要求复用未授权真实客户资料或夸大产品能力时停止。

**分发路径：** 从B2B SaaS公开演示页与实施案例筛前20家有行业售前资料的团队。

**可积累资产：** 客户认可的行业情境、字段关系和叙事验收规则；录屏或生成假名字易复制。

**资本门槛：** 低；演示内容与验收服务，不开发新的录制平台。

### 04 SDK升级时的技能说明与示例迁移验收 — 56分

把一次SDK版本变化对应的技能说明、可执行示例与结果边界整理成维护者能签收的迁移包。

**买家假设：** 使用者为SDK维护者和开发者关系工程师；拟付款人为已有公开技能包、准备发布新SDK的小型开发工具公司技术负责人。

**窄MVP：** 一个SDK、两个确定版本、十条高频用法；优先用SkillUnit等现成测试生成能力，标注默认值、参数、错误返回及过期描述的证据。另列小样本代理使用结果，不把文档测试当作行为保证。

**证据与反证：** T1/P7来自同一作者维护困难，README明确区分说明检查与代理是否遵守，没有外部买家验证。 G4/G7是技能生态供给，L2已有行为验收，M5是将工作流转为评测的投资观点；供给共振不增加客户数量。 [作者经历](https://news.ycombinator.com/item?id=50746821)、[现成工具及限制](https://github.com/Elecash/skillunit)、[技能生态](https://github.com/anthropics/skills)、[行为验收竞争](https://www.producthunt.com/products/lambdatest)、[YC投资方向](https://www.ycombinator.com/rfs)。

**评分理由：** 仅作者个人问题，需求9/30；有清晰升级触发和现成工具，适合先做小额迁移服务而非新框架。

**主要风险：** 库维护者可自行用开源工具完成；模型判断清晰度会波动，测试选择可能漏掉实际用法，服务难以持续收费。

**两周实验与验收：** 两周拟访谈3家已发布技能的SDK团队；一家提供确定的升级diff与十条客户用法，维护者确认修正和未覆盖项后争取一次付费。无需搭建全新测试平台。

**停止条件：** 没有真实升级或错误样例、维护者用现成工具可独立完成、或要求保证所有代理都遵循说明时停止。

**分发路径：** 从公开SDK版本日志及技能仓库筛前20个有商业产品的维护团队；开源Stars不作为预算筛选条件。

**可积累资产：** 经维护者确认的API行为与说明映射及迁移回归集；生成Markdown本身没有壁垒。

**资本门槛：** 低；单次迁移服务，客户另行批准任何模型测试预算。

### 05 代理写入动作在中断后的重放验收 — 54分

在一个业务动作交付前，验证中断和重试是否导致重复写入，并把无法确定的状态交回负责人处理。

**买家假设：** 使用者为维护代理集成的平台工程师；拟付款人为已有退款、建单或CRM写入自动化的小型SaaS技术负责人。尚未取得生产需求。

**窄MVP：** 客户自有隔离环境、一类虚构业务动作；覆盖正常完成、动作前中断、动作后未记账时中断及响应丢失，检查目标状态和关联标识。先尝试已有Rook及项目方案，输出成功、失败、未知；不连接真实支付或代客户重试。

**证据与反证：** T3是作者在指定版本及默认恢复方式下的合成实验，测量日期11-30；不证明这些框架在所有环境都会重复真实付款。 L2已有实际状态检查，T5有接口测试；这些工具证明供给成熟，没有证明客户需要另买平台。 [合成实验原文](https://salahmakboul.github.io/call4agents/leaderboard/)、[实现与恢复边界](https://github.com/salahmakboul/call4agents)、[现成行动验收](https://www.producthunt.com/products/lambdatest)、[接口测试工具](https://github.com/simplymanas/mcp-master-tester)。

**评分理由：** 没有商户事故或买家样本，需求仅6/30；技术跨源12/15用于判断可验证性，不提升市场确信度。

**主要风险：** 问题可能由现有幂等键或平台机制解决；测试中能观察不代表所有外部状态可观察，模拟环境与真实服务语义可能不同。

**两周实验与验收：** 两周先找3家已有写入集成的团队；一家批准预期状态和虚构测试数据后才执行有限场景。只有发现现有测试漏项、负责人接受未知状态处理且愿付一次验收费才继续。

**停止条件：** 拿不到隔离环境或预期状态、现有测试已完整覆盖、客户要求测试直接使用真钱或盲目重试未知结果时停止。

**分发路径：** 从公开代理集成案例筛前20家有明确发布验收岗位的SaaS团队；不把基准作者视为已确认买家。

**可积累资产：** 客户认可的状态机、恢复决策及反例记录；通用日志面板没有壁垒。

**资本门槛：** 低至中；有限测试服务；生产支付、托管资金与通用安全平台不在MVP。

### 06 音乐商品进入Shop前的拒绝原因核对包 — 52分

为收到具体Shop商品拒绝的音乐商户，把平台原因与真实商品资料逐项对应，帮助运营决定修正资料还是请求官方复核。

**买家假设：** 使用者为目录运营；拟付款人为持续向Shop上新音乐商品的小型唱片商或其电商服务商。目标画像为推断。

**窄MVP：** 一家店、十个被拒商品；客户提供后台原因、原始描述、图片和类别，整理可修字段、明确资格限制与未知项。保留真实标题和商品性质，只准备证据包，由商户按其官方通知或支持流程处理。

**证据与反证：** P5只有一位11-23商户的关键词因果判断，未提供平台回执或完整资料，不能认定误判。 官方已可逐商品查看状态；T2格式校验不能判定资格。应先测资料整理是否确有剩余工时，不能许诺自动上架。 [原始主诉](https://apps.shopify.com/shop/reviews?ratings%5B%5D=1&sort_by=newest)、[官方状态与原因](https://help.shopify.com/en/manual/online-sales-channels/shop/manage-shop-store/products-and-collections)、[格式工具的能力边界](https://www.shoptools.one/)。

**评分理由：** 近期具体主诉但单样本、根因未知；需求12/30、跨源7/15；仅列为低成本访谈候补。

**主要风险：** 原生后台或官方支持已足够；商品可能确实不符合规则，等待审核不受服务商控制，复核结果不可保证。

**两周实验与验收：** 两周拟访谈3家有真实拒绝回执的目录团队；一家提供十个获授权样本后整理证据。验收是原因可追溯、运营减少整理时间和一次付费；审核通过率不作为承诺。

**停止条件：** 没有回执、问题可直接按现成帮助解决、商品明确不符合政策，或客户要求改词隐藏商品性质时停止。

**分发路径：** 从公开唱片商店及垂直电商服务案例筛前20家，先确认其实际使用Shop渠道。

**可积累资产：** 客户确认的商品类型、平台回执与处理历史；简单关键词表没有壁垒。

**资本门槛：** 低；资料整理服务，不替代平台审核或提供法律结论。

## 8. 拒绝、拥挤与高资本方向

- **通用创作者运营代理、CSV修复器、演示录制器。** 本期已有直接供给。除非拿到客户现成工具之外的剩余问题，不再推荐另造一个通用助手。[hiCreator](https://www.producthunt.com/products/hicreator)、[ShopTools](https://www.shoptools.one/)、[ArcDemo](https://www.producthunt.com/products/arcdemo)。
- **通用代理验收平台或MCP检查面板。** 当前发布和开源项目已覆盖大量基础能力；机会04/05先做有限交付，不以功能列表推导需求。[Rook](https://www.producthunt.com/products/lambdatest)、[MCP Master Tester](https://github.com/simplymanas/mcp-master-tester)、[SkillUnit](https://github.com/Elecash/skillunit)。
- **因询价商品未被推荐就创建新推荐引擎。** 官方有明确价格条件；先确认商户真正需要的报价工作流与主题能力。本期没有相应购买证据，P4不单列机会。[主诉](https://apps.shopify.com/search-and-discovery/reviews?ratings%5B%5D=1&sort_by=newest)、[官方条件](https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations)。
- **用关键词改写保证Shop审核通过。** P5的因果未经验证，原生状态信息应先读；服务只整理真实资料，不伪造价格、类别或隐藏商品性质。[主诉](https://apps.shopify.com/shop/reviews?ratings%5B%5D=1&sort_by=newest)、[状态规则](https://help.shopify.com/en/manual/online-sales-channels/shop/manage-shop-store/products-and-collections)。
- **低流量网站的快速显著增长承诺。** pagent已经提供自动化实验及暂停机制；自动生成变体不能凭空增加统计信息，本期不采纳厂商留言中的阈值建议为通用统计标准。[作者讨论](https://www.producthunt.com/products/pagent)。
- **新建沙箱云、本地视频代理或通用机器人交付平台。** CreateOS、G3/G9及Agency Tool Company体现现有供给，本期缺独立客户迁移或预算证据。[沙箱](https://www.producthunt.com/products/createos)、[视频切片](https://github.com/zhouxiaoka/autoclip)、[视频工具](https://github.com/heygen-com/hyperframes)、[机器人部署](https://www.ycombinator.com/companies/agency-tool-company)。
- **自建星载通信、钠电产线或基础模型。** 前两项明确高资本，全球大额融资与YC兴趣不能证明适合小团队从零进入。只保留市场观察，不虚构“两周造硬件平台”的MVP。[中科天塔](https://www.nbd.com.cn/articles/2026-12-03/4666799.html)、[钠电列表](https://pitchhub.36kr.com/financing-flash)、[全球资金集中度](https://news.crunchbase.com/venture/november-2026-global-startup-funding-anthropic-ipo-numbers/)、[YC RFS](https://www.ycombinator.com/rfs)。

## 9. 下一步实验

1. **第1—3天：先确认触发事件。** 优先访谈搜索改版和创作者招募团队，取得获授权的查询样本或脱敏申请批次；没有现成流程、负责人或可验收样本就停止。
2. **第4—7天：先用已有工具完成一份交付。** 搜索先用平台预览，申请先用原生风险标记，演示先用ArcDemo，技能先用开源检查。记录真正剩余的人工步骤和错误，而不是继续累加功能。
3. **第8—14天：要求客户裁决并确认是否付费。** 核对误报、处理时间、重复触发频率和一次付费结果；销量、审核通过及欺诈结论不能替代这些可验收指标。
4. **候补方向保持边界。** 重放测试只在虚构动作和隔离环境中进行，未知结果保留未知；渠道资料项目先取得平台回执，不能用关键词推测代替原因。
5. 两周后按实得证据重新评分。本文全部样本数量、潜客列表与实验均为拟议，本期没有发送招募消息、联系评论者或运行这些实验。

## 10. 局限

本期HN只查看七日查询最新100条，GitHub为一个时点的公开榜单，YC只查一个分类和一个公司，不代表完整市场。PH站点发布日与UTC不一致，产品页长期描述与当前发布内容必须区分；票数、Star和评论互动都有选择及缓存偏差。

五条商城记录来自低分筛选，不能计算总体故障率；具名评论仍是主诉，未取得查询、配置、订单或后台回执。整体评级没有复算为算术平均。P2未证实归因错误，P5未证实关键词误判，P1也未证实不同邮箱属于同一人。P6是另一款工具的使用经历，P7与T1同一作者，均不能当作多家企业需求。

部分36氪详情、微信原文及IT桔子不可读，限制已完整列明。致远钠科只有列表证据；中科天塔虽有媒体正文，也没有交割凭证。融资金额与宏观统计不等于采购预算。RFS同版复核不构成新催化剂，目录Active也不证明营收。

所有项目能力和合成实验结果未经本期运行验证。CSV校验、技能清晰度、接口结构与实际业务状态是不同验收对象；有限场景通过不能保证完整安全或所有恢复路径正确。六个机会仍需要授权样本、业务裁决与实际付款才能升级证据等级。

## 11. 本地验证

已执行指定命令并通过：

```bash
RADAR_EXPECTED_DATE="$(date -u +%F)" node scripts/validate-radar.mjs
```

实际输出：`Radar validation passed: 6 opportunities, 6 themes, 32 dataset rows`。

补充检查通过：六维分数上限、加总及降序；32个唯一条目编号与报告对应；UTC日期、固定七日HN窗口及GitHub三窗覆盖；README今日链接置顶，历史列表完整保留。`git diff --check`通过。结构和一致性检查不证明市场需求、来源陈述或商业结果。

本次仅修改`src/data/radar.json`、本报告及`README.md`；未提交、推送、部署或启动服务。
