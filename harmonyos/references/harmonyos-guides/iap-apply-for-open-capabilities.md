---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:646f1dbc0691343990188802884fd7c9fdd09c7abe1d5d633296436d39cbac70
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/sgQnt8wjROaZXldbe8RBpA/zh-cn_image_0000002812586046.png?HW-CC-KV=V1&HW-CC-Date=20261225T000032Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2C3D255C389FF150E7239432471D202F45D63F1C44D86F0F642A24F4085C0BE)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/UvSEehK1Se2rA3cAmlfRXw/zh-cn_image_0000002812746050.png?HW-CC-KV=V1&HW-CC-Date=20261225T000032Z&HW-CC-Expire=31536000000&HW-CC-Sign=772C65FB841368B3922311BCADBF2EA9C98BD088AF1E07DEDEE2F3579B577D70)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/wJfEO4ZERAS5GcjS2XQv9g/zh-cn_image_0000002840745893.png?HW-CC-KV=V1&HW-CC-Date=20261225T000032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B63C85110CC513249AFB726DA9FB2497E7DBD6C45DC348BD06DC7F1495C8D1F)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/wL2Rel55THapDEzFfYGYoQ/zh-cn_image_0000002840625903.png?HW-CC-KV=V1&HW-CC-Date=20261225T000032Z&HW-CC-Expire=31536000000&HW-CC-Sign=48E915C1B35CDECD1E8178E2D1354C24F8A3CAF2FCE424C492AEF91A94B42E9C)
