---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:27+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:60388acc5c225f1b1e151d7e2905939410d2b87b5371b83f5e380c568da7a0b1
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/XkNTyZrNRcyJkbyLnFuKbw/zh-cn_image_0000002810524708.png?HW-CC-KV=V1&HW-CC-Date=20261218T232826Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC88DB23D5BFF79AC4E89610CD45F9D98EB8742EA4347074377675669B3FDD23)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/LLbLsIEcQzKlZ_VMmw7c3Q/zh-cn_image_0000002838484641.png?HW-CC-KV=V1&HW-CC-Date=20261218T232826Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA94AED8CCCB03762111AF9EB83298402420C973157E3BAB3A1B448F1B7D334)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/6YU1bGRkS2iEo7lP2pPydw/zh-cn_image_0000002810364714.png?HW-CC-KV=V1&HW-CC-Date=20261218T232826Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD04CC5AC44C44816A115F4F938E7450B3F2F27C12DDFE49E0BA787112275C6F)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/Yp4TYdz8Tr21fYUmYkaSog/zh-cn_image_0000002838484639.png?HW-CC-KV=V1&HW-CC-Date=20261218T232826Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AFDAC59AFCD83669347AAB0D92DC82C80ABEF5B2B576EC793065DF8A1DFCC67)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/ixQXydZVSruE5nZ6qBjMIQ/zh-cn_image_0000002810364712.png?HW-CC-KV=V1&HW-CC-Date=20261218T232826Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A3B54405EEDC14F6F16B265B29819C3B28E9FB1EDAB1BD6B15A4073A33E54AA)
