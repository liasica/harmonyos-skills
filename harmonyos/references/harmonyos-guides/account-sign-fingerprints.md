---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:48+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:701a6b11260baf246a5f6f0627bd382a55479b74f5e7052285e3336c710f6807
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/rJddo_5wQRui64qKBkI9aQ/zh-cn_image_0000002815738810.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ECC6CA36B45A17225F48BC85A1BC9A3DF298C8F263B725F996DEAB39364D1BC)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/GxLP16acTTqsyAUYRRNAbw/zh-cn_image_0000002815578840.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=15E8656971A58FF8EEE52CFC63AC62C1652A7DD7C6F15FD1DD5188CADA1EF487)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/fMt3tC1USDeV6FJtzQSUXg/zh-cn_image_0000002843858583.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=7068BADD4A283C313BDBCCBD0F1CA1CE664176ED155C228678C66C836288AA26)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ctN242wVRFS2ANzVELo7IA/zh-cn_image_0000002815578838.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB8070412C45DFC5FF0E5DE83E3DC6F99C1FAE48907473D7DC67721575A993A3)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/z8HAsNAFT-itDJPpFtbQaw/zh-cn_image_0000002843858581.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=045904FB56EBE49C9CA2F7DA69ACF3B1B9234ED0F6C8E7C7C2F65D2FF20DB61E)
