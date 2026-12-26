---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:59+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5d022b3aaa49c90a66c19d068e475e8cf3b826d33e886659686ba3cd3c27e7ac
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/dHRgtZe1TfyPy1HC7ADjug/zh-cn_image_0000002843778789.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CBE0F960293A1A5D8FCC975B329E1ED5D22F9242C273F7CAD9C911B1F32DEDC)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/rHbeYuRiSHel8N-GmD_jTw/zh-cn_image_0000002815738998.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CEE87053C8B5789F94755AB080D71B4CDFDF273F29A98A66C2743C2BE342F37)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/n3ZIjvWoTf2bi5F7dm5PnA/zh-cn_image_0000002815579028.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=128E7C6C76739463F9A99EF123583F7450C9E15DC63A681E9E8B50E61C0FF3B8)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/eiFMpOheTamxDDCEKLHg_g/zh-cn_image_0000002843858771.png?HW-CC-KV=V1&HW-CC-Date=20261226T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=35F36C3831A2314BA0E3799D7B081A2857F79EB023A7142AF402B76C93F4E4A3)
