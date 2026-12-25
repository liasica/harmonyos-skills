---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5c7a48da159d05627e6e1e659413ce305dcbdb9ed93864118f4ee0a8583aef9b
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/zaaqZrJjSGWC_G4sdCH77g/zh-cn_image_0000002812586212.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F46BB3767EA78BFE554CBC6177902E67FF7F7861DB68B621A7D50FB661578B)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/09uF5-uaS-6qCrPMYqJdQg/zh-cn_image_0000002812746216.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5A5790E2195E4D436938F1D77D72552B9DC6844D8CD877B5C3EE003E776CCB5)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/p6hkBvJLT32qqmWJwmNcGA/zh-cn_image_0000002840746059.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=16CDDF6E8F4D5CC426FCF94546D9DEE29B8FECB877C78A990DB8DCFC5A9068F3)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/sEiJ6FU8RfK9nSTJlAeEmg/zh-cn_image_0000002840626069.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE43FBD88BCEB62005FEBADC97F2DBD76D1C4176E27F2730941004E5C193984)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/IDnglepFQcOOL3ZCjtTyxQ/zh-cn_image_0000002812586214.png?HW-CC-KV=V1&HW-CC-Date=20261225T000037Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D47E2B1C333E0800FB1BE66A4497C6AA82B4E5EF155D746709C86E8E07DCBFE)
