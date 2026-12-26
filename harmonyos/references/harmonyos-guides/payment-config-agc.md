---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:04+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:1c45277dcd806e79ec813930d648492c316e486c4405e9a2410ae4be5e09e710
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/DMRrwVZRQSGK6mFvNewhGA/zh-cn_image_0000002815579194.png?HW-CC-KV=V1&HW-CC-Date=20261226T232904Z&HW-CC-Expire=31536000000&HW-CC-Sign=14616D7D431C5B4C6AF1B83177F899ACC352D0D22709C11FEF0EE808AD1B87F4)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/w7598vz8StaLzLmmmOfT4Q/zh-cn_image_0000002843858937.png?HW-CC-KV=V1&HW-CC-Date=20261226T232904Z&HW-CC-Expire=31536000000&HW-CC-Sign=816818BB22C2B98018B5D78B7526EBCAFD25C8CCE75941DE7638848085C7C8D7)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/bnNUcaRwS0idu0YdPzop0Q/zh-cn_image_0000002843778957.png?HW-CC-KV=V1&HW-CC-Date=20261226T232904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6482D9169EA18E74460732692C1B54B28F06945E9235178A8DF9268B0E622933)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/_r0Gfh74S3moeVi3OMQPaA/zh-cn_image_0000002815739166.png?HW-CC-KV=V1&HW-CC-Date=20261226T232904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC37EEACCE729BAB5286393B919A9306DC9902C6936A4D5E132C973F0B3485B)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/V9J830VsTjiPnz0YwAVtHQ/zh-cn_image_0000002815579196.png?HW-CC-KV=V1&HW-CC-Date=20261226T232904Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC03C6734EA30F1D263B6D5908DF131ECD0912BFCE104BA2D2F69792A6C6C0A0)
