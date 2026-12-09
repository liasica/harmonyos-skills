---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:b7f704f92fba7a69325f42d89b403c1f0ccf3582fe0a1ba187fa17602a6334b8
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Ppbdjk3sQS6oQGeEc2OdMA/zh-cn_image_0000002829748123.png?HW-CC-KV=V1&HW-CC-Date=20261209T043848Z&HW-CC-Expire=31536000000&HW-CC-Sign=4861BDF412FF31E91CC314FF0E47B016C9F69B1BD626C73371F038E3C8D2C95A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/Nq_C1qt8TZaWufRk3ZrOzQ/zh-cn_image_0000002801308268.png?HW-CC-KV=V1&HW-CC-Date=20261209T043848Z&HW-CC-Expire=31536000000&HW-CC-Sign=90644E3E915A0208E5BC8C98D4F289A1293E48B98E4A8093D38FF6799E23CD29)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/BijtE-NeTrewIrp3__twUw/zh-cn_image_0000002801148328.png?HW-CC-KV=V1&HW-CC-Date=20261209T043848Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA40E2134D276E7310239E76DA8703A1056449BA51E18AC5C0F31CD2B519E5E0)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/fQOS7QBgQBarTjZivUL-fw/zh-cn_image_0000002829708183.png?HW-CC-KV=V1&HW-CC-Date=20261209T043848Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EAEE50D9C39D79D1FEB6D759F5A7420AD5E62C43AC2D38373078C4E06BFDFAA)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/oUn2bT_5SFe-Fqva1mRhWw/zh-cn_image_0000002829748125.png?HW-CC-KV=V1&HW-CC-Date=20261209T043848Z&HW-CC-Expire=31536000000&HW-CC-Sign=780D3629CBD251AB3D2295F25A546B761A6694D8229E208C405D106832AADE6F)
