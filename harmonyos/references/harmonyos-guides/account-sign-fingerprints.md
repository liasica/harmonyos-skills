---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4aa4abf0279bc39a373cb8b9ecaa1e12ca567b1acbc560a9ec604fb10e1796a1
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nA6jsObaQ9OGMnZzgr7NCw/zh-cn_image_0000002801307914.png?HW-CC-KV=V1&HW-CC-Date=20261209T043832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EAB793A62E75DE294537B91ABA942FA670D26CEED6A558D5D5F2219A99B08C5)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ImHP7_CeQSym0AdL04d7hA/zh-cn_image_0000002801147972.png?HW-CC-KV=V1&HW-CC-Date=20261209T043832Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A3AB557327B389B388DCC1F0A3BD762D20A4B081278D38A5994DDA966EB652)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/_Ch3T1tsQcyVs2wMuZeb-w/zh-cn_image_0000002829707827.png?HW-CC-KV=V1&HW-CC-Date=20261209T043832Z&HW-CC-Expire=31536000000&HW-CC-Sign=78A4D153185BD417F6A2CC5D177A3C17046CE1D694EE750A5896B0D0F39E2239)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/C0_1LaoJTUyUau4ynFfJUA/zh-cn_image_0000002801147970.png?HW-CC-KV=V1&HW-CC-Date=20261209T043832Z&HW-CC-Expire=31536000000&HW-CC-Sign=202C6746C08130CE4ABA1EE1FBC09EBF7D5830FFFF958157ABDA1EDB1991D2F2)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/_tLWca_TSl672LPCfxUEaA/zh-cn_image_0000002829707825.png?HW-CC-KV=V1&HW-CC-Date=20261209T043832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA2A549C982C8039133E852BCBC222139297DBE92D3680F1400B5F811B8833C7)
