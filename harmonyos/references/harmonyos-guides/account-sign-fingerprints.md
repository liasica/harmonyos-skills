---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:22+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2c03d932f6224af53e26fdc017126de23e3230858d7b88ed469fff81b6496edb
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/m4862oLaQW-E5OlxHnVtGw/zh-cn_image_0000002812745860.png?HW-CC-KV=V1&HW-CC-Date=20261225T000022Z&HW-CC-Expire=31536000000&HW-CC-Sign=291A8EB15EC3065080E1D10583E924649B1397B42453B33E201A0C635F4532AD)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/1eV1vlb9So2bHg7TFmWlUQ/zh-cn_image_0000002840745703.png?HW-CC-KV=V1&HW-CC-Date=20261225T000022Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6E669983503531693FDAD3AD92DF257A7AC4EDC3636FA3C92CE9F20A5950D3F)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ndU9neBRSLGSVNeT13KGEQ/zh-cn_image_0000002840625715.png?HW-CC-KV=V1&HW-CC-Date=20261225T000022Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04965FC808C62F8A81046B5DDC39BF4137E9513FB864A4CD9062ECEF88AF3A3)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/3iNbL1ycTjG7nPbAKmItzg/zh-cn_image_0000002840745701.png?HW-CC-KV=V1&HW-CC-Date=20261225T000022Z&HW-CC-Expire=31536000000&HW-CC-Sign=15C0A4D25DC00220886B7C7E7CA8958ADE09D72CBDBD139EDD3905C8A185EEF1)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/9HueFFDFRB6KZGIV1t8V_g/zh-cn_image_0000002840625713.png?HW-CC-KV=V1&HW-CC-Date=20261225T000022Z&HW-CC-Expire=31536000000&HW-CC-Sign=727564C821E34386820723C02E7B02E694370E1E05483B911B092780A45AD482)
