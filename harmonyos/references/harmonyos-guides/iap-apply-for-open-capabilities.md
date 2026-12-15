---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-apply-for-open-capabilities
title: （可选）申请嵌入式收银台开放能力权限
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 基本准备工作 > （可选）申请嵌入式收银台开放能力权限
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:12+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:dd475ba6e5e880d1892edb5d2572e8fca754d955afeb0fb53c9b63f6a8e6bc49
---

如果需要接入[CashierComponent (iap嵌入式收银台组件)](../harmonyos-references/iap-cashier-component.md)，则需要申请对应权限。

## 开放能力申请准备

请先参考[应用开发准备](application-dev-overview.md)完成基本准备工作，再继续以下开放能力准备项。

### 嵌入式收银台

为了提升用户体验，系统对嵌入式收银台服务进行了权限保护。开发者在调用相关接口前，需要先提交“嵌入式收银台”能力开关的申请。只有在申请通过后，才能使用该功能。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，选择“开发者管理”。
2. 选择“ID、证书和Profile > APP ID”，在“选择应用”下拉框中选择需要申请嵌入式收银台功能的应用。
3. 进入“开放能力管理”页签，点击“开放能力申请”，找到“应用内购买服务”，点击“嵌入式收银台”对应的“申请”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/-UMj474eSE-dw-TJthblcw/zh-cn_image_0000002805986432.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F1E8EC73A2861AB0A876DB840A7907A2CCDEA0E588CC7B57BD605553A2A31B7)
4. 参考“申请原因”中的模板，提供申请必需的相关信息，包括应用介绍、使用场景，然后点击“提交”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/g-axUa_WQ3CMDINuJtVgxA/zh-cn_image_0000002834466113.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD02067C519EB07D32B2FDD548EBF50B29F86563D05E202F711004F5C2D4E11)

   返回“开放能力管理”页面，原“申请”变为“申请中”，5个工作日内反馈申请结果，请留意互动中心的“服务开通申请”信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Mo8NfHzPS0-vqf0p1HD9GA/zh-cn_image_0000002806146362.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04339EC0C5FDC6E5BC3D81102E4D72D3B8222F400541AA82B90F95026FEC86C)

   申请通过后，互动中心会发送通知给开发者，同时“申请中”会变为置灰显示的“申请”，至此，应用已成功开启嵌入式收银台开放能力。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/l-rR60g-RDWnWKsbUNgJzQ/zh-cn_image_0000002834386121.png?HW-CC-KV=V1&HW-CC-Date=20261215T145812Z&HW-CC-Expire=31536000000&HW-CC-Sign=69AC41D4BAAA5034D3456F38832FC42A5BF4120F02C68BA33526BCD917325A40)
