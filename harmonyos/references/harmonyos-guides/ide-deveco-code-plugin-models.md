---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models
title: 配置Models
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 操作指南 > 配置Models
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b3368f1c2550d217eea920109ac94f5f152a9e2012cd28a91f9d3c168335dcff
---

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：
   * 点击菜单栏**File > Settings > AI > Models**（鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/pWXiAIMrSsi9V7agNzgYnw/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2A08EE9B8095F4F0E0CC337F3671D4E3AC567588AD576CC566BEDCDF87E0A3A)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/q5wp3CReQPuPXzVzR4HjgQ/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B85F669088573814E402138A3CD63064AC3CDA2C73E2AC25E0ACC04D504AACC)
   * 在输入框的模型下拉框中点击**Add model**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xmx2pK45Q-GXzw4qEWtZTw/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=5756D402E92F5F82235AB6A08071A01519967341AEE04CCB5413787C04A36BBC "单击放大")
2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/4ir0u9WiToKxOMeug79X4A/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB325263EF4FEF635E6529FB4EA6FEFD239E336CF7F7EE91E9ED806B3B0F345 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。
   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm**即可快速接入。
     + **Provider**：必填，服务提供商名称。
     + **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/mCg5DA4OSzWnjUB5yYLWQg/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C952FCD2766C9F76B1C3683D318B8926905618852A0ECD6761D40B224D1C622D "单击放大")
   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm**，模型将被添加到列表中。同时，点击**Add Model**可添加多个model-id和model-name。
     + **Provider Name**：必填，服务提供商名称。
     + **URL**：必填，模型的访问地址。
     + **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     + **API Key**：选填，模型的访问密钥，在提供商网站申请。
     + **model-id**：必填，模型ID。
     + **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/bVRNcyU6Sl2fYbTwTIZ_xg/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B0A89252E70C4E8BA50E06E489B79AE60D8E2F25C34D553D9F783AC2FBAC06)
3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/__iK8OsoTESFuPEJG5UYaw/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=878992077EF98AD1BF11A32760886B47F45EE2ACF4FB0CF7A9B13BB49FA0DB38 "单击放大")
4. 对添加的模型进行编辑或删除。
   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/YtT2n2s0Q8CaEey9qlLFtQ/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB3543DE3C7FE1FF6AB1A9BFC469953958FACAD04C0C1F2FB287250A426EF9BF "单击放大")

     同时，点击**Add model**进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/iUvOUZQyT16T4EyIv6HYVQ/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=453EAABF800251F339E1E9B6F7CB710040834FC3BF042FAF41021EAEDF7F4452 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/EG9_IO9iSci_AKmcesiHOw/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=72A95EE0922C8AD0B111CE0674A847DFEBCF0BB8E3CC7BDC0DEDE00E0254F5AA "单击放大")
5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fq0svJ2sQha1DAr0sylzNA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=991F2C046105AB1FA09E8FF7DF3913DE4BF6001B823CD856162538870A4FCE02 "单击放大")
