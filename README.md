# 工厂官网与制造业出海资源大全 · Awesome Manufacturing Going Global

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![Stars](https://img.shields.io/github/stars/Lowlp86/awesome-gongchang-chuhai?style=social)](https://github.com/Lowlp86/awesome-gongchang-chuhai)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#贡献)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)
![Last update](https://img.shields.io/badge/last%20update-2026--12-blue.svg)

给工厂老板、外贸经理和制造业出海团队用的建站与合规资源清单：按「认证与 2026–2027 法规 → 验厂官方入口 → 询价车 RFQ 与表单 → 3D/CAD 产品目录 → 画册/视频/VR 验厂 → 多语言 → 展会与 2027–2028 大展日历 → 海关与 LinkedIn 获客 → 建站/服务器 → SEO/AI 搜索」排序。全部官方入口、法规日期与工具价格均于 **2026 年 12 月**对照一手页面核实。

[English Summary](README.en.md)

## 为什么整理这份清单

自家做工业品出口，这几年把工厂建站和出海工具基本踩了一遍：手机端打开要七八秒的模板站、Google 长期不收录、hreflang 配错导致多语言互抢权重、外包散伙后拿不回源码和域名。市面上把工厂站真正用得上的合规入口、RFQ 询价车、CAD 展示和避坑经验写全的中文清单不多，就按自己核对过的资料整理成这一份，持续更新。

**2026 年末到 2027 年，制造业出海有两件绕不开的变化：**
1. **小包免税时代结束，B2B 正规贸易门槛抬高**：美国 $800 低值小包免税已自 2025-08-29 起全面暂停，法定于 2027-07-01 终止；欧盟 €150 以下关税豁免已由法规 (EU) 2026/382 取消，自 2026-07-01 起过渡期按每件 €3 征税至 2028-07-01。同时欧盟 CBAM 正式期、新机械法规（2027-01-20）、电池护照（2027-02-18）和反漂绿指令 EmpCo 集中落地。有真实产线、能拿出合规文档的工厂，在官网把资质和规格摊开写清楚，反而比低价代工更有说服力。
2. **海外采购商先用搜索和 AI 查背景再发询盘**：把真实参数、可验真的证书号、10 年可下载的说明书和清晰的询盘流程放在官网上，是同时做好传统 Google SEO 和 AI 搜索引用的基础。

---

## 30 秒选路：你的工厂先做哪一块 · Quick Start

| 你现在的情况 | 先看哪几节 | 核心动作 |
|---|---|---|
| 准备新建或重做工厂英文官网 | 第 ⑨ 节 → 第 ⑩ 节 → 避坑与选型 | 定技术栈（Next.js/Astro 或轻量 WordPress）+ 海外托管/Cloudflare + 合同明确代码与域名归属 |
| 有官网但长期没询盘、收到一堆垃圾广告 | 第 ② 节 → 第 ③ 节 → 第 ⑪ 节 | 补齐验厂三件套、上线 Turnstile 防垃圾或 RFQ 询价车、跑 PageSpeed 测移动端速度 |
| 主攻欧盟市场（机械/金属/电池/消费品/木橡胶） | 第 ① 节（2026–2027 合规表） | 逐项核对 GPSR、CBAM、机械法规 2023/1230、EmpCo 反漂绿和 EUDR 对官网文档的硬要求 |
| 做标准件/零部件/设备，客户常要看图纸 | 第 ③ 节 → 第 ④ 节 → 第 ⑤ 节 | 上支持图纸上传的 RFQ 询价车 + 3D/CAD 在线预览 + 360°/VR 线上验厂 |
| 计划 2027–2028 出国参展 | 第 ⑦ 节 | 查大展排期 + 准备展位扫码落地页和 CRM 名片扫描工具 |

---

## 目录

- [① 工厂官网信任要素与 2026–2027 合规时间表 · Trust Signals & Compliance](#-工厂官网信任要素与-20262027-合规时间表--trust-signals--compliance)
- [② 中国工厂验厂与资质核验官方入口 · Verify a Chinese Factory](#-中国工厂验厂与资质核验官方入口--verify-a-chinese-factory)
- [③ 产品目录、RFQ 询价车与询盘系统 · RFQ Quote Cart & Inquiry System](#-产品目录rfq-询价车与询盘系统--rfq-quote-cart--inquiry-system)
- [④ 3D/CAD 预览与工业零件目录 · 3D CAD Viewer & Parts Catalog](#-3dcad-预览与工业零件目录--3d-cad-viewer--parts-catalog)
- [⑤ 电子画册、视频托管与 VR 线上验厂 · Brochure, Video & Virtual Factory Tour](#-电子画册视频托管与-vr-线上验厂--brochure-video--virtual-factory-tour)
- [⑥ 多语言本地化 · Multilingual & hreflang](#-多语言本地化--multilingual--hreflang)
- [⑦ 展会数字化与 2027–2028 制造业大展日历 · Trade Shows & Lead Capture](#-展会数字化与-20272028-制造业大展日历--trade-shows--lead-capture)
- [⑧ LinkedIn 与海关数据获客 · LinkedIn & Customs Data](#-linkedin-与海关数据获客--linkedin--customs-data)
- [⑨ B2B 独立站建站工具 · B2B Website Builders](#-b2b-独立站建站工具--b2b-website-builders)
- [⑩ 海外服务器与 CDN · Hosting & CDN](#-海外服务器与-cdn--hosting--cdn)
- [⑪ SEO、AI 搜索监测与辟谣 · SEO & AI Search Visibility](#-seoai-搜索监测与辟谣--seo--ai-search-visibility)
- [避坑清单与服务商怎么选](#避坑清单与服务商怎么选)
- [补充资源与可复制模板](#补充资源与可复制模板)
- [常见问题 FAQ](#常见问题-faq)
- [数据来源与核验日期 · Sources](#数据来源与核验日期--sources)
- [贡献 / Star History / License / 关于](#贡献)

---

## ① 工厂官网信任要素与 2026–2027 合规时间表 · Trust Signals & Compliance

海外采购商打开工厂官网，最先核对的是工厂真假、资质是否可验以及能否配合目的国合规文件。

### 第三方检测认证与基础标准

- **[ISO（国际标准化组织）](https://www.iso.org/)**：ISO 9001 质量管理体系（ISO 9001:2026 新版已发布）是多数 B2B 买家的基本门槛。官网只提供标准信息，证书须由认可第三方机构签发并可在第 ② 节的 IAF CertSearch 验真。
- **[CE marking（欧盟官方说明）](https://single-market-economy.ec.europa.eu/single-market/goods/ce-marking_en)**：明确哪些品类必须贴 CE、企业需完成符合性评估与技术文档。注意欧盟规定**禁止给非适用产品加贴 CE 标志**，且 CE 并非欧盟官方安全审批。
- **[EU GPSR 企业义务（Safety Gate 官方页）](https://ec.europa.eu/safety-gate/screen/pages/obligationsForBusinesses)**（法规原文：[Regulation (EU) 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj/eng)）：已自 **2024-12-13** 起适用。第 19 条对远程销售有明确要求：线上报价页须清晰显示制造商名称、邮寄地址与电子地址、欧盟责任人信息（非欧盟制造商必填）、产品型号图片及安全警示。
- **[ECHA（欧盟 REACH / SVHC 查询）](https://echa.europa.eu/)**：涉及化工、塑料、金属表面处理、纺织的工厂必查，高关注度物质（SVHC）不合规会被整柜退运。
- **[SGS](https://www.sgs.com/)** / **[Bureau Veritas（必维）](https://group.bureauveritas.com/)** / **[TÜV SÜD](https://www.tuvsud.com/)** / **[TÜV Rheinland](https://www.tuv.com/)**：欧洲和全球买家普遍认可的第三方检验与认证机构。TÜV 系在机械、电子和汽配领域认可度高；SGS 全球通认但费用偏高，小厂需核算投入。
- **[Intertek](https://www.intertek.com/)** / **[UL Solutions](https://www.ul.com/)**：北美市场核心电气与产品安全认证机构（ETL / UL 标志，均为私营认证机构）。查 UL 证书可用 [UL Product iQ](https://productiq.ulprospector.com/en/search)。
- **[Trustpilot](https://www.trustpilot.com/)** / **[OpenCorporates](https://opencorporates.com/)**：分别用于海外品牌口碑沉淀与全球企业主体查询。
- **[FactoryBase](https://factorybase.ai/)**：面向海外买家的中国供应商尽调档案库，由平台基于公开数据自动整理（支持买家免费查阅和 MCP 接入）；工厂官方认证审核为付费服务。
- **[eu-compliance-gates](https://github.com/rosybloom-studio/eu-compliance-gates)**：免费 MIT 开源的 Python 命令行自检工具（Python 3.9+、零依赖、起步价 0 元），逐条核对欧盟机械法规 (EU) 2023/1230 符合性声明（DoC）所引协调标准能否给予符合性推定（依据 Decision (EU) 2026/2813 的 793 条清单，其中 553 条带限制），并按欧盟 50 吨 / 英国 5 万英镑门槛判断 CBAM 进口记录；局限：只做文件自检，不替代公告机构评估、CBAM 核查或法律意见，适合有欧盟机械或钢铁/铝制品出口、会用命令行的中小工厂和外贸团队。

### 2026–2027 制造业出口关键法规与关税节点（核验日 2026-12-21）

| 法规 / 政策 | 关键生效日期 | 受影响的主要工厂品类 | 对工厂官网与交付文档的具体影响 | 官方入口 |
|---|---|---|---|---|
| **欧盟 CBAM（碳边境调节机制）** | **2026-01-01** 正式期（50 吨年净重门槛）；2027-02-01 售证；2027-09-30 首次年度申报 | 钢铁、铝、水泥、化肥、电力、氢；**紧固件（CN 7318）、钢铁制品（7326）、铝制品（7616）从一开始就在清单内**。扩围至 417 种下游品（2028-01-01）目前为 2026-12-01 政治协议，清单待正式公布 | 准备设施级隐含排放和前体材料监测数据供进口商核查。官网可写「可提供 CBAM 排放数据」，**不要写「CBAM 认证」**（不存在该认证） | [CBAM 主页](https://taxation-customs.ec.europa.eu/carbon-border-adjustment-mechanism_en) · [CBAM Registry 说明](https://taxation-customs.ec.europa.eu/carbon-border-adjustment-mechanism/cbam-registry_en) |
| **欧盟新机械法规 (EU) 2023/1230** | **2027-01-20** 强制取代旧指令 2006/42/EC | 机械设备、安全部件、起重附件、可互换设备、半成品机械及带 AI 安全功能/联网软件的设备 | 允许提供数字说明书，但须在产品预期寿命内且投放市场后**至少 10 年**在线可下载打印（官网应建按型号的说明书与 DoC 下载中心）；勿展示第三方自愿性 CE 证书充当法定合规 | [欧盟机械法规页](https://single-market-economy.ec.europa.eu/sectors/mechanical-engineering/machinery_en) · [NANDO 公告机构库](https://webgate.ec.europa.eu/single-market-compliance-space/notified-bodies) |
| **欧盟 ESPR 与数字产品护照（DPP）** | DPP 注册库 2026-07-20 已上线；**电池护照 2027-02-18 强制**；纺织/铝/轮胎法案计划 2027 Q3–Q4 | 超过 2 kWh 的工业电池、轻型交通电池、电动汽车电池；后续逐步覆盖钢铁、纺织、铝、轮胎、家具 | 提前在官网按产品型号整理材料成分、再生含量与维修拆解页，后续对接二维码与 DPP 注册号 | [DPP 总页](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport_en)，[电池护照](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/batteries_en)，[DPP Registry](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/dpp-registry_en) |
| **欧盟 EmpCo 反漂绿指令 (EU) 2024/825** | **2026-09-27** 已适用 | 直接约束 B2C，但会传导给向欧盟品牌与零售商供货的所有代工厂 | 官网禁止无权威认证依据写 eco-friendly、green、biodegradable、靠碳抵消宣称 carbon neutral，禁止自创环保徽章或把法定合规包装成环保卖点 | [欧盟可持续消费页](https://commission.europa.eu/topics/consumers/consumer-rights-and-complaints/sustainable-consumption_en) · [法规原文](https://eur-lex.europa.eu/eli/dir/2024/825/oj/eng) |
| **欧盟 EUDR（零毁林法规）** | 大中型企业 **2026-12-30**；中小微企业 **2027-06-30** | 木材及木家具、纸浆纸张、橡胶制品、牛/可可/咖啡/油棕/大豆衍生品（印刷品已移出） | 出口木制品、家具、橡胶件的工厂需配合收集原料地块地理坐标与合法性证明 | [EUDR 主页](https://environment.ec.europa.eu/topics/forests/deforestation/regulation-deforestation-free-products_en) · [信息系统说明](https://green-forum.ec.europa.eu/nature-and-biodiversity/deforestation-regulation-implementation/information-system-deforestation-regulation_en) |
| **美国低值小包、CPSC eFiling 与 UFLPA** | De minimis 自 2025-08-29 暂停、**2027-07-01 法定终止**；CPSC eFiling **2026-07-08** 生效（自贸区 2027-01-08） | 全部输美消费品；UFLPA 重点排查铝、钢、铜、锂、烧碱、服装、棉、PVC、多晶硅等供应链 | 官网突出一般贸易整柜与合规溯源能力；消费品出口备齐 CPSC 认可实验室报告与电子证书；FDA 器械注册页面**严禁写 FDA approved**（注册不等于批准） | [CPSC eFiling](https://www.cpsc.gov/eFiling) · [CPSC 实验室库](https://www.cpsc.gov/cgi-bin/labsearch/) · [DHS UFLPA](https://www.dhs.gov/uflpa) · [FCC EAS](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm) · [FDA 器械注册库](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfrl/rl.cfm) |

### 新兴市场准入官方入口（实测可访问）

- **沙特 SABER**：[saber.sa](https://saber.sa/)，沙特强制性产品符合性认证与批次证书平台（产品证书注册费 500 里亚尔；2026-10-01 起 10 项技术法规要求标注供应商名称与商业登记号）。
- **巴西 INMETRO**：[官网](https://www.gov.br/inmetro/pt-br) 与 [ProdCert 认证产品查询](https://prodcert.inmetro.gov.br/prodcert/)，巴西强制认证与认可机构查询入口。
- **墨西哥 NOM**：[PLATIICA 墨西哥官方标准目录](https://platiica.economia.gob.mx/normalizacion/normas-oficiales-mexicanas/)，检索现行强制技术法规 NOM（旧 SINEC 入口常无响应，建议直接用 PLATIICA）。
- **印度 BIS**：[BIS 官网](https://www.bis.gov.in/) 与 [Manakonline 门户](https://www.manakonline.in/)，印度国家标准与强制认证体系入口。

### 工厂官网信任要素自查表

| 模块 | 及格线 | 加分项 |
|---|---|---|
| 工厂实拍 | 真实车间、产线和仓库照片（不用图库素材） | 产线实拍短视频、360° 全景或 Matterport 线上验厂 |
| 资质认证 | ISO / CE / 检测报告扫描件可点开放大 | 附证书编号与官方验真链接（如 IAF CertSearch）、GPSR / CBAM / REACH 配合清单 |
| 产能与案例 | 服务过的行业、出口国家和月产能区间 | 关键设备清单、QC 检验流程、样品交期、近 10 年文档下载中心 |
| 联系信息 | 企业域名邮箱、WhatsApp、真实厂区地址 | 负责人的真人头像、姓名和职位，Google Maps 可定位到厂区 |

---

## ② 中国工厂验厂与资质核验官方入口 · Verify a Chinese Factory

海外买家在打定金前越来越习惯自己查厂。工厂可以直接在官网的 About 或 Certificates 页主动放上**统一社会信用代码、海关 AEO 等级、ISO 证书号**和以下官方验真链接，让客户自己核对：

- **[国家企业信用信息公示系统](https://www.gsxt.gov.cn/index.html)**：市场监管总局主办，免费查企业工商登记、成立年限、经营异常名录和严重违法失信名单（首次访问有环境检测，查询需图片验证码）。
- **[中国海关企业进出口信用信息公示平台](https://credit.customs.gov.cn/)**：海关总署主办，免费查企业是否有真实进出口资质、是否属于 **AEO 高级认证企业**或失信企业，是证明真工厂真出口的有力公开记录（需输入字符验证码）。
- **[IAF CertSearch](https://www.iafcertsearch.org/)**：国际认可论坛（IAF）官方数据库（覆盖 390 万+ 认证记录），按公司名或证书号核验 ISO 证书真伪。免费账号不限搜索次数（每年 30 个企业档案）；注意并非所有认证机构都会上传数据，查不到时需回发证机构官网复核。
- **[信用中国](https://www.creditchina.gov.cn/)**：免费查询公共信用信息、行政处罚记录并下载信用报告（需验证码）。

---

## ③ 产品目录、RFQ 询价车与询盘系统 · RFQ Quote Cart & Inquiry System

工厂站既要让买家看清参数，也要让买家能一次勾选多个型号并上传 CAD 或 PDF 图纸发询价单。

### RFQ 批量询价车（多 SKU + 图纸上传）

普通联系表单一次只能问一个问题。如果产品型号多、买家常批量比价，建议上询价车（Quote Cart）：

- **[Request a Quote for WooCommerce（Addify）](https://woocommerce.com/products/request-a-quote-plugin-for-woocommerce/)**：WooCommerce 官方市场插件，$69/年（2 年 $110.40）。支持独立询价车（多型号、数量、客户期望价）、按角色隐藏价格、导出报价单 PDF，**原生支持文件上传字段**，适合需要客户传 CAD/PDF 图纸的 WordPress 工厂站。局限：绑定 WooCommerce，按年续费。
- **[YITH Request a Quote for WooCommerce](https://yithemes.com/themes/plugins/yith-woocommerce-request-a-quote/)**：有免费版可起步，高级版首年 $79.99（续费 $89.99/年）。隐藏价格加购物车一键变成产品目录，支持规格变体和 PDF 报价单。**局限：默认表单没有原生文件上传**，接收图纸需另购 YITH Uploads 插件或桥接第三方表单。
- **[B2BKing](https://kingsplugins.com/woocommerce-wholesale/b2bking/pricing/)**：WooCommerce 批发与 B2B 全套插件，Startup 首年 $199/年（续费原价 $299.50），Pro 首年 $299/年。适合既要询价车、又要给老客户做分级阶梯价和批发下单表的工厂；纯询盘站用它偏重。

### 单表单、防垃圾、客服与 CRM

- **[WPForms](https://wpforms.com/)** / **[Contact Form 7](https://contactform7.com/)** / **[Gravity Forms](https://www.gravityforms.com/)**：WordPress 常用表单。WPForms 拖拽省心；CF7 免费但需手动配反垃圾；Gravity Forms 纯付费，但在非 WooCommerce 站上做多步骤询盘与图纸上传最顺手。
- **[Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/)**：免费、无感防机器人验证，少打扰真实海外采购商，询盘表单强烈建议默认开启。
- **[Tawk.to](https://www.tawk.to/)** / **[Crisp](https://crisp.chat/)** / **[Tidio](https://www.tidio.com/)**：在线客服三选一。Tawk.to 免费但移动端体验一般；Crisp 免费版够小厂用、界面清爽；Tidio 带 AI 自动应答和分流，适合时差大的工厂接首轮询盘。
- **[HubSpot CRM](https://www.hubspot.com/products/crm)** / **[Zoho CRM](https://www.zoho.com/crm/)**：管理询盘和报价跟进。HubSpot 免费版足够起步但付费档贵；Zoho 性价比高但设置项偏杂。
- **[Calendly](https://calendly.com/)**：让海外买家自助约视频会议或线上验厂时间，免去跨时区反复邮件确认。

> **2026 防假询盘建议**：表单增加「公司邮箱（提示非免费邮箱优先回复）」「预计采购数量/MOQ」「目标交期或图纸上传」三个字段，能直接过滤掉大部分 AI 自动群发询盘和纯套价消息。

---

## ④ 3D/CAD 预览与工业零件目录 · 3D CAD Viewer & Parts Catalog

做标准件、机械部件、紧固件、阀门管件或工业设备的工厂，海外工程师选型时往往先下 CAD 模型，再让采购下询盘。

- **[TraceParts](https://www.traceparts.com/en)**：全球工程师免费下载 CAD 的零件库（约 3.6 亿料号、665 万注册工程师）。零部件厂可付费上架 3D 产品目录并获取下载线索、嵌入自家官网，套餐无公开价需询价；只适合标准系列零件，不适合纯非标定制。
- **[CADENAS eCATALOG 3Dfindit](https://www.cadenas.com/ecatalog/)**（原 PARTcommunity，旧域名现已跳转至 [3dfindit.com](https://www.3dfindit.com/en/)）：参数化零件目录与在线 CAD 配置器，支持 130+ 工程格式、自动生成 PDF 数据表和一键 RFQ，可对接 Salesforce / HubSpot。实施较重且需询价，适合中大型标准件厂商。
- **[`<model-viewer>`（Google）](https://modelviewer.dev/)**：免费开源（Apache-2.0），一行代码在产品详情页嵌入可旋转 3D 模型和手机 AR。缺点是仅支持 glTF/GLB，STEP/IGES 工程文件需先转换，不带尺寸公差标注。
- **[Online 3D Viewer](https://3dviewer.net/)**：免费开源（MIT），浏览器直接打开 **STEP、IGES、STL、3MF、IFC、OBJ** 等工程格式，适合在官网嵌入图纸查看或内部快速看客户发来的模型。
- **[Sketchfab](https://sketchfab.com/plans)** / **[Three.js](https://threejs.org/)**：Sketchfab 托管即嵌（Free 起步，Pro 年付 $15/月，Premium $79/席/月）；Three.js 免费开源（MIT），适合有前端开发团队时自建产品配置器和爆炸图。

---

## ⑤ 电子画册、视频托管与 VR 线上验厂 · Brochure, Video & Virtual Factory Tour

让来不了现场的海外买家，3 分钟看清你的车间规模、设备和规格书，同时别把官网手机端速度拖垮。

- **[Matterport](https://matterport.com/plans)**：3D 实景扫描数字孪生，线上 VR 验厂的主流方案，买家可自己漫游车间并量尺寸。Free 含 1 个空间，Professional 年付 $90/月起（10 个空间，月付 $108）。需专用相机或找拍摄服务，且按空间持续订阅。
- **[Kuula](https://kuula.co/page/pricing)**：轻量 360° 全景漫游，普通全景相机即可拍。Basic 免费，Pro 年付 $20/月（月付 $24），Business 年付 $36/月（支持自定义域名和**密码保护**，适合只想发给意向客户的敏感产线）。
- **[Cloudflare Stream](https://www.cloudflare.com/products/stream/)**：按量视频托管（存储 $5/月/每千分钟，播放 $1/每千分钟），全球 CDN 加速且无推荐广告，嵌入官网比直接嵌 YouTube 更干净、海外打开更稳。
- **[Bunny Stream](https://bunny.net/stream/)**：低成本视频托管，转码免费，存储 $0.01/GB 起、CDN $0.005/GB 起，每月最低 $1，预算敏感的中小工厂首选。
- **[FlipHTML5](https://fliphtml5.com/fliphtml5-pricing.php)**：把 PDF 产品画册转成翻页电子书嵌入官网。免费版带广告，Pro 年付 $149（月付 $15）。**注意：翻页书不利于 Google 收录，核心型号和规格参数仍须用网页 HTML 写出来。**
- **[PDF.js](https://mozilla.github.io/pdf.js/)**：Mozilla 免费开源 PDF 网页渲染库，直接在产品页内嵌预览规格书（TDS/MSDS）和认证证书，不强制买家下载。

---

## ⑥ 多语言本地化 · Multilingual & hreflang

多语言站最容易踩的坑是挂一个前端 JS 翻译插件，Google 抓到的依然是中文，或者 hreflang 配错被判重复内容。

- **[Google 国际化与多语言官方文档](https://developers.google.com/search/docs/specialty/international/localized-versions)**：建多语言站前必读，按官方规范给每个语种配独立 URL 和双向 hreflang。
- **[WPML](https://wpml.org/)** / **[Polylang](https://polylang.pro/)** / **[TranslatePress](https://translatepress.com/)**：WordPress 三大方案。WPML 付费但兼容 WooCommerce 和复杂字段最稳；Polylang 有免费版够基础站用；TranslatePress 支持前台可视化修改，适合业务员自己改词。
- **[Weglot](https://www.weglot.com/)**：几行代码接入，上线最快，但按语种和流量订阅，流量起来后费用较高。
- **[next-intl](https://next-intl.dev/)**：Next.js 站点的主流国际化方案，适合高性能定制工厂站。
- **[DeepL](https://www.deepl.com/)** / **[Crowdin](https://crowdin.com/)**：DeepL 出初稿比普通机翻自然，但**工业专业术语上线前必须由懂行人员或母语校对过一遍**；多语种持续迭代的大团队用 Crowdin 管版本。

---

## ⑦ 展会数字化与 2027–2028 制造业大展日历 · Trade Shows & Lead Capture

### 展位数字化与名片扫描进 CRM

展位放一个直达官网产品目录与 WhatsApp 的二维码，现场扫码录入客户名片当天发跟进邮件，比回国两周后整理一叠纸名片成交率高得多。

- **[Linktree](https://linktr.ee/)**：把官网、产品目录、WhatsApp、公司视频聚合到单个二维码落地页，印在展位背板和名片上。
- **[HubSpot 移动端名片扫描](https://knowledge.hubspot.com/import-and-export/import-contacts-on-the-hubspot-mobile-app)**：HubSpot App 自带名片和二维码扫描，**含免费 CRM 在内的所有套餐可用**，扫完直接建联系人（仅支持 iOS 16+ 和 Android，不支持 iPad）。
- **[HiHello](https://www.hihello.com/pricing)** / **[Blinq](https://blinq.me/pricing)** / **[Popl](https://popl.co/pages/pricing)**：电子名片与胸卡扫描。HiHello 便宜（免费 5 张/月，Pro 年付 $6/月）；Blinq Pro 年付 $16.58/月（展会线索采集模块另加 $500/场）；Popl 面向一年跑多场大展的团队，可识别加密胸卡的印刷文字再补全，需询价。
- **综合查展**：[广交会 Canton Fair](https://www.cantonfair.org.cn/)、[Hannover Messe（汉诺威工业展）](https://www.hannovermesse.de/)、[Messe Frankfurt（法兰克福展览）](https://www.messefrankfurt.com/)、[10times](https://10times.com/)（部分数据需登录）。

### 2027–2028 全球制造业垂直大展日历（官网核验日 2026-12-21）

| 展会 | 覆盖行业 | 下一届日期（官网） | 举办地点 |
|---|---|---|---|
| **[FABTECH](https://www.fabtechexpo.com/)** | 金属成形、焊接、表面处理 | **2027-09-13 ~ 09-16** | 美国芝加哥（McCormick Place） |
| **[EMO Milano](https://emo-hannover.de/en/)** | 金属加工与机床 | **2027-10-04 ~ 10-08**（2029 回汉诺威） | 意大利米兰 |
| **[Big 5 Global](https://www.big5global.com/)** | 建筑与建材（中东） | **2027-11-22 ~ 11-25**（第 48 届） | 阿联酋迪拜（Dubai Exhibition Centre 新馆） |
| **[bauma](https://bauma.de/en/)** | 工程机械与建材机械 | **2028-04-03 ~ 04-09** | 德国慕尼黑 |
| **[Automechanika Frankfurt](https://automechanika.messefrankfurt.com/frankfurt/en.html)** | 汽配与汽车售后 | **2028-09-05 ~ 09-09** | 德国法兰克福 |
| **[IMTS](https://www.imts.com/)** | 制造技术与机床（北美） | **2028-09-11 ~ 09-16** | 美国芝加哥 |
| **[K](https://www.k-expo.com/)**（原 k-online.com） | 塑料与橡胶工业 | **2028-10-18 ~ 10-25** | 德国杜塞尔多夫 |
| **[electronica](https://electronica.de/en/)** | 电子元器件与系统 | **2028-11-14 ~ 11-17** | 德国慕尼黑 |

---

## ⑧ LinkedIn 与海关数据获客 · LinkedIn & Customs Data

建好官网后，用官方贸易数据锁定高增长市场，再通过提单和 LinkedIn 找到真实采购负责人：

- **[UN Comtrade](https://comtrade.un.org/en/)**（原 `comtradeplus.un.org`）：联合国官方免费商品贸易库，按 HS 编码核对各国进口额，决定优先做哪个语种。
- **[ITC Market Access Map](https://www.macmap.org/)** / **[海关总署月度统计](http://english.customs.gov.cn/statics/report/monthly.html)**：分别用于查目标国 HS6 关税及反倾销税率、中国官方分国别与商品月度出口大盘。
- **[ImportYeti](https://www.importyeti.com/)** / **[ImportGenius](https://www.importgenius.com/)**：ImportYeti 免费版查美国海运进口提单（付费 $50/月扩展至美国空运/出口与墨西哥）；ImportGenius 美国数据 $229/月起（年付 $183/月），适合稳定跑量的外贸团队。
- **[LinkedIn Sales Navigator](https://business.linkedin.com/sell/sales-navigator)**：官方精筛采购决策人，Core $119.99/月起（年付约 $90/月），贵但准。
- **[Apollo.io](https://www.apollo.io/)** / **[Hunter.io](https://hunter.io/)** / **[Lusha](https://www.lusha.com/)** / **[Snov.io](https://snov.io/)**：查联系人邮箱与轻量外联（注意 Apollo 免费档已收紧至 75 credits/月且仅限 Gmail）。
- **[Taplio](https://taplio.com/)**：LinkedIn 内容排期与数据分析，适合工厂老板做个人主页长期获客。

> 需要更完整的冷邮件基础设施、2025–2026 送达率红线、WhatsApp 新规、Google Maps 抓取和买家防骗工具，见姊妹清单 **[awesome-waimao-kaifa-kehu](https://github.com/Lowlp86/awesome-waimao-kaifa-kehu)**。

---

## ⑨ B2B 独立站建站工具 · B2B Website Builders

| 工具 | 适合什么厂 | 性能与 SEO | 维护成本 | 选型判断 |
|---|---|---|---|---|
| **WordPress** | 预算有限、想自己随时改内容、要配现成 RFQ 插件 | 看优化，插件装多易变慢 | 中（需管插件和安全更新） | 生态最全，前提是控制插件数量 |
| **Next.js** | 打算长期经营官网、看重移动端速度与定制 | 上限高 | 上线后低，但需要开发 | 追求移动端 90+ 分与长期竞争力的优选 |
| **Astro** | 产品线稳定、偏展示和参数文档的工厂 | 静态优先、加载极快 | 低 | 纯展示型工厂站非常合适 |
| **Webflow** | 看重视觉设计、团队不想碰代码 | 良 | 中（订阅费偏高） | 复杂多语言和 RFQ 逻辑受限 |
| **Shopify** | 需要在线卖样品或小额批发下单 | 良 | 低 | 纯 B2B 询盘站用它偏重且月费持续 |

- **[WordPress](https://wordpress.org/)** / **[Elementor](https://elementor.com/)**：WordPress 招人维护最容易；Elementor 上手快，但复杂页面容易拖慢移动端加载。
- **[Next.js](https://nextjs.org/)** / **[Astro](https://astro.build/)** / **[Strapi](https://strapi.io/)**：现代高性能建站组合，Next.js 或 Astro 做前端，搭配 Strapi 等开源 Headless CMS 给业务员管理产品参数和文档。
- **[Webflow](https://webflow.com/)** / **[Framer](https://www.framer.com/)** / **[Shopify](https://www.shopify.com/)**：分别适合视觉展示、营销落地页和在线样品/批发交易。
- **[外贸老站体检和去留评估](https://modalcube.com/tools/laozhan-pinggu)**：已经有英文老站、不确定该急修还是推倒重做时，免费检查当前建站系统、域名注册商与到期时间、HTTPS、邮件 MX/SPF/DMARC、页面正文渲染、抓取限制与旧 URL 收录状态。局限：仅基于公开网络与索引信号初判，无法审计后台源码和插件冲突，确定改版前仍需导出完整旧 URL 做 301 核对。

---

## ⑩ 海外服务器与 CDN · Hosting & CDN

海外买家访问放在国内主机的官网，首屏加载动辄 5–10 秒，跳出率极高。把网站部署到海外节点并套上 CDN 是最直接的提速手段：

- **[Cloudflare](https://www.cloudflare.com/)**：免费档即可提供全球 CDN、DNS 和基础防护，出海官网标配。
- **[Vercel](https://vercel.com/)** / **[Netlify](https://www.netlify.com/)**：托管 Next.js 与 Astro 静态/边缘站点非常省心，流量大时注意核对带宽计费。
- **[BunnyCDN](https://bunny.net/)**：按量计费、单价低，预算敏感工厂的常用 CDN。
- **[DigitalOcean](https://www.digitalocean.com/)** / **[Hetzner](https://www.hetzner.com/)** / **[Cloudways](https://www.cloudways.com/)** / **[AWS](https://aws.amazon.com/)**：做欧洲市场 Hetzner 性价比突出；不想管 WordPress 服务器运维可选托管平台 Cloudways；没有专职运维团队不建议直接上 AWS。

---

## ⑪ SEO、AI 搜索监测与辟谣 · SEO & AI Search Visibility

让 Google 收录你的型号页、让 Google AI Overviews / AI Mode、ChatGPT、Perplexity 愿意引用你的工厂信息，核心仍是清晰的产品参数、真实案例和技术规范。

### 官方监测工具与 2026 关键更新

- **[Google Search Console](https://search.google.com/search-console/about)**：免费、必装。2026-08-31 起已全球开放 **[生成式 AI 表现报表](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports)**，覆盖 AI Overviews 和 AI Mode；**[2026-12-01 更新](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)**起新增 AI 点击与 CTR，并在 Insights 逐步提供 AI 查询组展示份额（出于隐私不显示单条 AI 查询词）。在设置中可确认 **Search generative AI** 控制开关为默认 `Include`。
- **[Google AI 搜索优化官方指南](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)**（2026-12-02 版）：Google 官方明确指出，面向生成式 AI 搜索的优化仍是 SEO，**不需要为 AI 搜索单独生成特殊标记或专门的文本文件**。
- **[llms.txt 规范（附官方辟谣）](https://llmstxt.org/)**：给大模型阅读的目录文件规范。**截至 2026-12，Google 官方文档明确写明 Google 搜索忽略 `llms.txt`，对其排名和可见性没有正负影响**。如果目标访客含开发者或部分第三方工具可顺手放一份，但不要花钱买「代写 llms.txt 提升 AI 排名」的课程或服务。
- **[Schema.org](https://schema.org/)**：优先做好 `Organization` 和 `Product` 结构化数据标记。**注意：Google 已于 2026-05-07 停止展示 FAQ 富结果并于 2026-06-15 删除了相关文档**，不必再为拿 FAQ 富结果去堆叠 FAQ Schema。
- **[Google Analytics（GA4）](https://marketingplatform.google.com/about/analytics/)** / **[Microsoft Clarity](https://clarity.microsoft.com/)**：GA4 看流量来源与转化，Clarity 免费看海外买家的页面热图和录屏，查清客户在哪一步放弃填表单。
- **[PageSpeed Insights](https://pagespeed.web.dev/)**：免费测手机与桌面速度，工厂站上线前务必用它验收移动端性能。
- **[Bing Webmaster Tools](https://www.bing.com/webmasters/about)**：免费索引监测，Bing 索引同时关联 Copilot 与部分 AI 搜索结果。
- **[网站 GEO 排名查询](https://modalcube.com/tools/geo-paiming)**：免费测试 AI 搜索可见度，输入官网后自动生成 3 道不带公司名的英文采购问题，在 ChatGPT、Gemini 和 Copilot 上各问 3 次，统计提及次数、推荐名次、高频同行和引用来源。局限：大模型输出存在随机波动，单次结果适合做阶段基线对比，不能替代 GSC 生成式 AI 表现报表。

### 关键词与技术审计工具

- **[Screaming Frog](https://www.screamingfrog.co.uk/seo-spider/)**：桌面技术 SEO 爬虫，排查死链、重复标题和 hreflang 错误，免费版支持 500 个 URL（付费 £199/年），中小工厂站够用。
- **[AlsoAsked](https://alsoasked.com/)**：提取 Google 真实搜索提问，用来整理采购商最常问的技术与交期 FAQ。
- **[外贸网站 SEO 和 GEO 检测](https://modalcube.com/check)**：免费一站式基线体检，核验企业官网后自动生成 25 个海外买家搜索词和采购问题，一次查谷歌前 10、必应和雅虎核心词排名、收录情况以及 ChatGPT、Gemini、Copilot 推荐实测。局限：自动生成的通用词包对非标定制或生僻工艺不如人工结合 GSC 筛词精准。
- **[Ahrefs](https://ahrefs.com/)** / **[Semrush（已归属 Adobe）](https://www.semrush.com/)** / **[Ubersuggest](https://ubersuggest.com/)**：Ahrefs 和 Semrush 适合配了专职 SEO 的团队做关键词与竞品外链分析；预算有限可先用 Ubersuggest 起步。
- **[网站 SEO 排名查询](https://modalcube.com/tools/seo-paiming)**：面向未购买 Ahrefs/Semrush 的中小工厂，输入官网自动生成海外买家产品词，免费查谷歌前 30 名、必应和雅虎前 10 名自然排名以及靠前的独立站同行。局限：属于单次抽查工具，不含外链审计和每日自动追踪。

---

## 避坑清单与服务商怎么选

1. **移动端速度过慢**：大量海外采购商在展会或通勤时用手机打开官网，PageSpeed 移动端低于 50 分会直接流失询盘。速度指标必须在建站合同里写清。
2. **假多语言坑 SEO**：前端 JS 翻译、未配独立 URL、hreflang 配错或机翻直出，都会让多语言页面失去自然流量。
3. **官网英文文案踩反漂绿红线**：2026-09-27 欧盟 EmpCo 指令适用后，随意写 eco-friendly、green factory、carbon neutral 却拿不出第三方认证，可能给欧盟品牌客户带来合规麻烦。
4. **以为简单转口就能避开美国高关税**：美国对反规避查得极严。以 2026-11-30 美国商务部终裁为例，用中国原产铝箔在泰国、越南加工的一次性铝容器，如无法提交合格认证且无单独税率，需按中国全国反倾销 287.80% 加反补贴 317.85%（合计 605.65%）缴现金保证金。原产地与供应链合规必须提前核实。
5. **代码、域名和服务器不在自己名下**：合作终止时源码拿不回、域名过户被卡是最难收拾的坑。签合同前明确约定：域名在工厂自己账号下，代码托管在工厂自己的 Git 仓库，服务器由工厂持有。
6. **只放认证图标，不放证书号与验真方式**：海外买家会按证书号去 IAF CertSearch 或发证机构核实，无法点开放大、查不到记录的图标反而拉低信任。

**签建站合同前必问的 6 个问题：**
1. 源码和设计稿最终归谁？托管在谁名下的 Git 仓库和服务器？
2. 手机端 PageSpeed Insights 能保证到多少分？是否写入验收标准？
3. 多语言是独立 URL 加 hreflang，还是前端翻译插件？
4. 上线后增删产品型号、上传规格书 PDF 和证书，我们自己能不能后台操作？
5. 免费维护期多久？期满后年费多少？故障响应时间怎么约定？
6. 签约主体是公司还是个人？付款节点如何与上线验收挂钩？

手里已经收到外包报价单的，也可以先贴进免费的 **[外包报价单分析器](https://modalcube.com/tools/baojia-fenxi)** 逐项检查漏项、源码归属和商务条款风险并生成追问问题（AI 初筛参考，不替代法务审正式合同，粘贴前建议隐去敏感商务信息）。完整的可勾选验收单见 **[`templates/factory-website-acceptance-checklist.md`](templates/factory-website-acceptance-checklist.md)**。

> **关于找建站服务商**：外包前可以先对照这份 [外包建站避坑指南](https://modalcube.com/jianzhan-guide) 过一遍条款。我们厂自己的英文站是找 [模酷（ModalCube）](https://modalcube.com) 用 Next.js 做的，手机端 PageSpeed 跑在 90+，源码托管在我们自己的 Git 仓库、域名和服务器都在自己名下（如想了解建站方案可直接联系他们，微信 **gav1nq**）。

---

## 补充资源与可复制模板

### 官方稳定参考

- **[Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)**：官方基础搜索指南。
- **[Google 多语言与 hreflang 规范](https://developers.google.com/search/docs/specialty/international/localized-versions)**：多语言工厂站上线必核对。
- **[W3C WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)**：检查表单标签、按钮对比度和移动端可用性。
- **[OWASP ASVS](https://asvs.owasp.org/)**：官网含图纸上传、客户登录或经销商门户时的安全验收基线。
- **[B2B 与出口企业 GEO 白皮书（2027 版）](https://modalcube.com/geo-baipishu)**：整理 12 个 AI 搜索平台引用机制，包含 17 个出口行业 68 道英文采购问题在 ChatGPT、Gemini 和谷歌的实测观察结果（属样本观察参考，仍需对照自身 GSC 数据判断）。
- **[外贸工厂官网签约与上线验收清单](templates/factory-website-acceptance-checklist.md)**：可直接复制转发给内部团队或外包建站方的打勾验收表。

### 可复制表格模板

| 模板 | 建议字段 |
|---|---|
| 工厂官网 Brief | 目标市场、主营品类、核心买家类型、现有认证编号、实拍素材清单、语种规划、询盘方式、上线时间 |
| 产品规格页资料表 | 型号、应用场景、关键参数与公差、MOQ、样品/大货交期、适用标准与合规文件（CE/GPSR/CBAM/UL）、CAD/PDF 下载、包装方式 |
| 防垃圾询盘表单字段 | 姓名、公司名、企业邮箱、国家、WhatsApp、产品型号、预计数量、目标交期、CAD/PDF 图纸附件 |
| 上线验收清单 | 移动端速度达标、GSC 验证且 Search generative AI 为 Include、GA4/Clarity 安装、hreflang 校验、Turnstile 防垃圾测试、证书可放大并附验真号、机械类 10 年文档下载页就绪、源码与域名归属确认 |

---

## 常见问题 FAQ

**1. 工厂英文官网选 WordPress 还是 Next.js？**
预算紧、需要立刻上线现成 WooCommerce RFQ 询价车且自己经常改排版，选轻量 WordPress（严格控制插件数量）；看重长期移动端速度、SEO 上限和免插件维护烦恼，选 Next.js 或 Astro。

**2. 2026 年底还有必要专门做 `llms.txt` 吗？**
没有必要为此付费。Google 2026-12 官方指南明确说明 Google 搜索忽略 `llms.txt`。把精力花在写全产品参数 HTML 表格、真实工厂照片、合规文档下载和页面速度上更有效。

**3. 欧盟机械法规 (EU) 2023/1230 2027-01-20 生效，官网要改什么？**
最直接的是建一个结构清晰的「说明书与符合性声明（DoC）下载中心」，按产品型号提供可打印、可下载的数字说明书，并保证在产品预期寿命内且投放欧盟市场后至少 10 年持续可访问。

**4. 我们只做紧固件或金属件，需要管欧盟 CBAM 吗？**
需要。螺栓螺母等紧固件（CN 7318）、其他钢铁制品（7326）和铝制品（7616）从 CBAM 正式期一开始就在覆盖范围内。出口商应提前配合欧盟进口商整理设施级隐含排放和前体材料数据。

**5. 工厂站视频直接嵌 YouTube 好，还是用独立视频托管？**
YouTube 免费，但会加载额外脚本拖慢首屏 LCP，播完还会弹出竞品推荐视频。预算允许的话，官网首页和产线实拍建议用 Bunny Stream（最低 $1/月）或 Cloudflare Stream，YouTube 留着做品牌频道引流。

**6. 客户老要求发 CAD 图纸，放到官网怕同行抄怎么办？**
在官网放无核心内部结构的外形/安装尺寸 STEP 或 glTF 3D 模型（供工程师确认安装尺寸），详细内部装配图通过 RFQ 询价表单核验对方企业邮箱后再发送。

**7. 怎么让第一次来官网的海外买家相信我们是真工厂、不是皮包贸易商？**
把第 ② 节的验厂三件套直接摆出来：统一社会信用代码、海关 AEO/进出口资质查询入口、可验真的 ISO 证书号，再配真实车间实拍或 Kuula/Matterport 360° 全景漫游。

**8. 建站预算大概怎么规划？**
纯展示型轻量站可先控制在几千元到 1–2 万元区间验证询盘；需要定制多语言、高性能 Next.js、RFQ 询价系统与长期 SEO 架构的工厂站，重点盯紧源码归属、移动端速度验收和后续内容自主更新权，不要只比低价。

---

## 数据来源与核验日期 · Sources

以下法规日期、官方文档与工具页面均于 **2026-12-21** 对照一手页面核验（工具价格与政策细则可能随时间变动，请以各官方页面为准）：

- **Google 搜索与 AI 指南**：[GSC 生成式 AI 表现报表 2026-06](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports)、[GSC AI 洞察更新 2026-12](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)、[Google AI 优化官方指南（2026-12-02）](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)、[Search Central 更新日志](https://developers.google.com/search/updates)。
- **欧盟法规**：[CBAM 2023/956](https://eur-lex.europa.eu/eli/reg/2023/956/oj/eng) / [2025/2083](https://eur-lex.europa.eu/eli/reg/2025/2083/oj/eng) / [Council 2026-12-01 下游扩围协议](https://www.consilium.europa.eu/en/press/press-releases/2026/12/01/carbon-border-adjustment-mechanism-council-and-parliament-strike-deal-on-stronger-rules)、[机械法规 2023/1230 合并版](http://data.europa.eu/eli/reg/2023/1230/2023-06-29)、[电池法规 2023/1542](https://eur-lex.europa.eu/eli/reg/2023/1542/oj/eng)、[EmpCo 2024/825](https://eur-lex.europa.eu/eli/dir/2024/825/oj/eng)、[EUDR 2025/2650](https://eur-lex.europa.eu/eli/reg/2025/2650/oj/eng)、[GPSR 2023/988](https://eur-lex.europa.eu/eli/reg/2023/988/oj/eng)、[取消 €150 小包免税 2026/382](https://eur-lex.europa.eu/eli/reg/2026/382/oj/eng)。
- **美国政策与官方门户**：[Federal Register De Minimis 91 FR 37789](https://www.federalregister.gov/documents/2026/06/24/2026-12670/indefinite-suspension-of-the-de-minimis-exemption-for-merchandise-arriving-through-all-modes-other)、[CPSC eFiling 90 FR 1800](https://www.federalregister.gov/documents/2025/01/08/2024-30826/certificates-of-compliance)、[美国商务部铝容器反规避终裁 2026-11-30](https://www.federalregister.gov/documents/2026/11/30/2026-24176/disposable-aluminum-containers-pans-trays-and-lids-from-the-peoples-republic-of-china-final)、[DHS UFLPA](https://www.dhs.gov/uflpa)。
- **展会与工具**：各官网定价页与排期页及 [AUMA FairFinder](https://www.auma.de/en/find-your-fair/) 交叉核对。

---

## 贡献

欢迎提 Issue 或 PR，详见 [CONTRIBUTING.md](CONTRIBUTING.md)：
- 补充干净官方链接与客观优缺点说明；
- 拒绝带 UTM 或返佣参数的推广链接；
- 发现法规更新、工具停服或链接失效，欢迎随时提 Issue。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Lowlp86/awesome-gongchang-chuhai&type=Date)](https://star-history.com/#Lowlp86/awesome-gongchang-chuhai&Date)

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](./LICENSE)

本仓库内容采用 [CC0 1.0 Universal](./LICENSE) 释出到公共领域，可自由复制、修改与商用，无需署名。

---

## 关于

这份清单由 **Leo** 维护，持续更新。

如果你在找能把工厂英文站性能和源码归属一次做到位的团队，可以参考我用过的这家（工厂英文站 / B2B 独立站）：[modalcube.com](https://modalcube.com) · 微信 **gav1nq**。
