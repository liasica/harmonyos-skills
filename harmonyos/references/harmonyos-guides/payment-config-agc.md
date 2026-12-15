---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/payment-config-agc
title: 开通支付服务
breadcrumb: 指南 > 应用服务 > Payment Kit（鸿蒙支付服务） > 开发准备 > 开通支付服务
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:16+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:da579992e9ca471df4e21ce28dc4bb8a908f708bb7e44c63dc5dca865eb7b408
---

请先参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作及指纹配置，再继续进行以下开发活动。

**说明** 

1. 后续接入涉及AppID绑定，仅限企业开发者接入。开发者注册后发起实名认证请选择[企业开发者实名认证](../doccenter-getting-started/hdc-edrna-0000002752527889.md)，并且需要准备企业营业执照等必要材料。
2. 每个应用/元服务最多支持添加4个签名证书指纹。
3. **[配置签名信息](application-dev-overview.md#配置签名信息)需选择手动签名**。

## 开通步骤

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)。
2. 点击“开发者管理”，左侧导航栏选择“ID、证书和Profile > APP ID”，进入“APP ID列表”页签，点击右上角“创建”。在打开的“新建APP ID”页面，创建应用及项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/VQHz_xu3SsCyHnGYmFTXoQ/zh-cn_image_0000002805986598.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=62ECA12702072116E7D989C08D7AED71B2E921B12640B99DBF46156F565B25B6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/WDxNAW-PTCmLXPcVPr0vxg/zh-cn_image_0000002834466281.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFA0033276B957884943F1E5D00D21730366F5646A6626275D82C215CB609116)
3. 开通服务，操作路径如下：

   * **元服务**：“应用管理 > 支付与交易 > 鸿蒙支付 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/gRz6H2vUT7i7_AGZut0nvQ/zh-cn_image_0000002806146528.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=F674D269C27AF0ECB18E6E99A9ED4BA1BE493A080D5BC9B0D7C4952DDA1DC3B8)
   * **HarmonyOS应用**：“应用管理 > 盈利 > 鸿蒙支付服务 > 支付服务（非虚拟类）> 立即开通”。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/VVTpkirERW2q9r9RIjhhcA/zh-cn_image_0000002834386287.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1C7FA624E4C86A43563906EA119DD2415388E67CC380078E9C69A8C8C3E9796)
4. 如涉及商户入网，在服务开通后需要为商户号申请绑定AppID，详细参见[商户号绑定AppID](payment-binding-appid-to-merc.md)（如未完成商户入网，可点击“申请支付商户号”先进行商户入网，详细介绍参考[商户入网](payment-merc-regist-apply.md)章节）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/JeRqLlleQy-LM6MSJHsamg/zh-cn_image_0000002805986600.png?HW-CC-KV=V1&HW-CC-Date=20261215T145816Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA1701ECFCFA228E0D7B48043E9414589691303B569968D08BDD8A6515B20A5C)
