---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:585b8e2d0e697cfa34f35cdc08aff7c9fe42fa17b9ed202bcbd0ca03d29efba7
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/8GBSF7P_ToG_P0p2PwgCIQ/zh-cn_image_0000002829747957.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=364EAA2B12B58E861433185E4C7B03F7C0F529D94900CB64837C318286F2786C)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/T6X1V5UzS-6MmXthCStGoQ/zh-cn_image_0000002801308102.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DAED9644DEAAA53745E5C0326C7FB00B919B51258768539A5AB84E4B3369F7C)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/0sXfXznMQjOMxIC4WYcLJA/zh-cn_image_0000002801148160.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=81D76941598E20B69F077AEF4064FE5EB51E04FD945D2906E786B59B70035810)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/DmTFAmypT5-HMFCg_6Sg7A/zh-cn_image_0000002829708015.png?HW-CC-KV=V1&HW-CC-Date=20261209T043843Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1CBC03501813B23C8079192E523ABEADDFC499A3E5BA05C2DC0308D1005516)
