---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ca556029f5e4b9561e5e2cf7f351038470314f59fb2c0f9638ccfc73d028b8d3
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/uDd-NlqRTJKoXwVKa0nRQg/zh-cn_image_0000002838524965.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D715E4FDD1C1ADFE3FACA482AF3BEEB0466547D8A566B8A2D0DE651E70EA39AF)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/3DPjUqpDSieVPJuIgZ5G1A/zh-cn_image_0000002810525062.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C85710358F6BAD23C3CE841FCBBEA89E79FD74BC0A4572C2EB226EABDAB41D)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/sArjOPquRZu72sEdeMsNbg/zh-cn_image_0000002838484995.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3BAF31FE4B504D4151DB013EE62343438BC370C3150296C192904DF3413D0BF)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/5jqfzIxSSYiN-smy2A0W8w/zh-cn_image_0000002810365068.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=587241ED07B9833BA475E58885C0BFCE719C746685725F1ED58B13F8F0207E0D)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/YAZ5mp15SuO3L1SalnfMdA/zh-cn_image_0000002838524967.png?HW-CC-KV=V1&HW-CC-Date=20261218T232845Z&HW-CC-Expire=31536000000&HW-CC-Sign=2715C33CA79BCD2C8BF101915AC07884DB9900683EE4AF05C1F638759976A5C8)
