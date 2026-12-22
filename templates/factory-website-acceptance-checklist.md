# 外贸工厂官网签约与上线验收清单

这份清单供工厂老板和外贸负责人使用，可直接复制发给内部团队或外包建站方，按阶段逐项打勾验收。

## 一、签约前核对（防后期被锁死）

- [ ] 域名注册在工厂自己名下账号，不挂在外包公司或个人账号下
- [ ] 服务器、CDN 与 Git 代码仓库由工厂持有最高管理员权限
- [ ] 合同明确交付完整源码、设计稿与图片版权，不绑定专有封闭平台
- [ ] 合同写明移动端 [PageSpeed Insights](https://pagespeed.web.dev/) 验收分数下限
- [ ] 明确多语言采用独立 URL 加双向 hreflang，而非前端 JS 翻译插件
- [ ] 明确免费维护期时长、续费标准和后台自主更新产品型号的权限
- [ ] 已有老站的，先用 [外贸老站体检和去留评估](https://modalcube.com/tools/laozhan-pinggu) 确认域名到期、MX/SPF/DMARC 和旧 URL 收录情况，提前准备 301 重定向清单
- [ ] 收到多家外包报价单时，用 [外包报价单分析器](https://modalcube.com/tools/baojia-fenxi) 辅助核对漏项与条款风险（正式签字前由法务或负责人终审）

## 二、信任背书与 2026–2027 出口合规核对

- [ ] About / Certificates 页放真实车间产线照片，无明显图库素材
- [ ] 放上统一社会信用代码、海关信用/AEO 资质查询入口（[海关信用公示平台](https://credit.customs.gov.cn/)）与可验真的 ISO 证书编号（[IAF CertSearch](https://www.iafcertsearch.org/)）
- [ ] 出口欧盟消费品的，产品页满足 GPSR 远程销售要求（制造商名称、地址、邮箱、欧盟责任人、型号与安全警示）
- [ ] 出口机械设备的，建好按型号分类的数字说明书与 DoC 下载中心（满足欧盟机械法规 2023/1230 至少 10 年在线可访问要求）
- [ ] 核查全站英文文案，删掉无第三方权威认证依据的 eco-friendly、green、carbon neutral 等表述（对照欧盟 EmpCo 反漂绿指令）
- [ ] 涉及钢铁、铝、紧固件（CN 7318）等 CBAM 品类的，官网只写可配合提供排放数据，不写「CBAM 认证」

## 三、询盘系统与转化验收

- [ ] 手机端实测从首页 → 产品页 → 提交询盘或 RFQ 询价车全流程无报错
- [ ] 表单已开启 [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) 等防垃圾验证
- [ ] 表单必填项精简，同时保留公司邮箱、预计数量、目标交期或 CAD/PDF 图纸上传字段，过滤无效群发询盘
- [ ] 实测提单后，企业收件箱与备用通知邮箱均在 1 分钟内收到提醒且未进垃圾箱

## 四、上线技术 SEO 与 AI 搜索基线复测

- [ ] [PageSpeed Insights](https://pagespeed.web.dev/) 手机端跑分达标，首页视频未拖慢首屏加载
- [ ] 用 [Screaming Frog](https://www.screamingfrog.co.uk/seo-spider/) 爬全站，无 404 死链、重复标题或 hreflang 双向指向错误
- [ ] 已安装并验证 [Google Search Console](https://search.google.com/search-console/about)、GA4 和 [Microsoft Clarity](https://clarity.microsoft.com/)，确认 GSC 设置中 `Search generative AI` 为 `Include`
- [ ] 上线并被收录后，用 [外贸网站 SEO 和 GEO 检测](https://modalcube.com/check) 跑一次综合基线体检，分别记录 [网站 SEO 排名查询](https://modalcube.com/tools/seo-paiming) 与 [网站 GEO 排名查询](https://modalcube.com/tools/geo-paiming) 的初始数据，后续按季度复测对比
