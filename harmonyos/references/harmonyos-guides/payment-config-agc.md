---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5be15906ac47faf585dbda820d2ee84f53a6c594b1662581249504580c031da8
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/6QKGizt2TDe3TOWDcHyqlQ/zh-cn_image_0000002826512833.png?HW-CC-KV=V1&HW-CC-Date=20261201T092043Z&HW-CC-Expire=31536000000&HW-CC-Sign=A489AB1DE83D00EEA35998CEAB58C7CA889885FE6510F5D497C0B95ED74F20F2)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/O811ohRUT1-UL4uv1KRTqA/zh-cn_image_0000002798152838.png?HW-CC-KV=V1&HW-CC-Date=20261201T092043Z&HW-CC-Expire=31536000000&HW-CC-Sign=279A4BDFD2F50B217887CDFA2E68CCF13FF9490541AF671A33E47757E0A08647)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/8EmFUDKyRhuJh-hVMbYpCA/zh-cn_image_0000002797992910.png?HW-CC-KV=V1&HW-CC-Date=20261201T092043Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F8E85C87E9D723E5473B3B4214D7D7F54404896C8B8BC1BC257B4CD054A2944)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/3pyE8bMuRZi1I62njdag_Q/zh-cn_image_0000002826632777.png?HW-CC-KV=V1&HW-CC-Date=20261201T092043Z&HW-CC-Expire=31536000000&HW-CC-Sign=80D029A2B84513422FD21C76FF6D08BF20291F9DB30555480D3E8A1969D5FB3F)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/TQzE_6leRTW55lV1BE-c6A/zh-cn_image_0000002826512835.png?HW-CC-KV=V1&HW-CC-Date=20261201T092043Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABDEA1439612DCC74ED826CAF6FC9B007FAC632BB229A1428C35DE5E374A10E5)
