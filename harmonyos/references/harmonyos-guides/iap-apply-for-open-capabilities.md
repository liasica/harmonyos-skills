---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:035872a134477077beb73e692205f41fa7511d09e92aada2d373b63dee084ccb
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/ntyL1-oMSWqyjVL_1-pu4w/zh-cn_image_0000002826512667.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A349B1719E0B1F4A8CEB7882B304729CAFC14B1AA69F5FE7104DD7F6CE2EF16)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/lnn5pA6HRNigf3JlG2qiGA/zh-cn_image_0000002798152672.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=07636284CC47EC853E968511253C02B61C770E11FAEC9B4F9EF9A9BAE1117BDC)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/1Os1Kn5JTEm7lAWHZs4FAg/zh-cn_image_0000002797992744.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD1846712BE86581D056C388A46A50535DB52F83D16CC0B21D5286EEA74D9240)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/AKwyEQmBSjaOGeW2_BiFEw/zh-cn_image_0000002826632611.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E967318F35E6FCC77605EC70B168829519120D2AD90A0F4D2A01CA0E1328128)
