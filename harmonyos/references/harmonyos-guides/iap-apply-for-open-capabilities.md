---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:39+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:3e00c8c45a2f56f8f4e7efa0ab0fe2dfca93be865d103405d4e6ec48d1462d98
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/ZkJK79XqRJiqx4FuWxrZAQ/zh-cn_image_0000002838524799.png?HW-CC-KV=V1&HW-CC-Date=20261218T232839Z&HW-CC-Expire=31536000000&HW-CC-Sign=23D3819AA5FC3640EBFE506A3748754A4EF1AD5FB570BF054623915157245BF5)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/s3RsYbHxTQOoYWgS9klZTg/zh-cn_image_0000002810524896.png?HW-CC-KV=V1&HW-CC-Date=20261218T232839Z&HW-CC-Expire=31536000000&HW-CC-Sign=7097A918546D323C8F102890D4C221D4CECC27C08E2ABBF3D6FFBB68A44101FE)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/k7eKrIYhTgClTrmv1sptmg/zh-cn_image_0000002838484829.png?HW-CC-KV=V1&HW-CC-Date=20261218T232839Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E66E411CBECF7D5C86374A5CB0425DAD4A3B9FF17D9011F6C30F704C723499)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/u1sEDsNGQ8Sj_uQifD9dGg/zh-cn_image_0000002810364902.png?HW-CC-KV=V1&HW-CC-Date=20261218T232839Z&HW-CC-Expire=31536000000&HW-CC-Sign=068AEB6F9BD57C53DF6755897D460AFEC8F6B0B15A3336F05C47598CA3DC01F6)
