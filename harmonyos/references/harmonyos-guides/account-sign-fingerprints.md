---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f27b0cfc1b6d0246ac239cefee6f58cfba81c4bc3a38e06cbcadf8f7cf5c08f8
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/gZ9vZ2lkTFuU2sLcdQZh7w/zh-cn_image_0000002834465925.png?HW-CC-KV=V1&HW-CC-Date=20261215T145801Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA5A25DF3A844AE0A57D7FF7B868F98A04B51CAB823D6E694A6EF7A5E278318B)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/HyggMHVSTueFDe_urZNg1g/zh-cn_image_0000002806146172.png?HW-CC-KV=V1&HW-CC-Date=20261215T145801Z&HW-CC-Expire=31536000000&HW-CC-Sign=63CD7908B31D59B7E519EB7D99FCF0791EA5EFAD4BA1F2ABF22B9037E506C51F)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/gkTD-4P8TtaaVpW5u2aFlw/zh-cn_image_0000002834385931.png?HW-CC-KV=V1&HW-CC-Date=20261215T145801Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB4FB776A1773A5578F0950B280DDF53BB86C20C634F8573755BD7A85DFA6FF5)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/oNK-uGeuSaC8CrCS6KItiA/zh-cn_image_0000002806146170.png?HW-CC-KV=V1&HW-CC-Date=20261215T145801Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E1563BB986320FE95D4236262E8F9CB95721A53EF286BF9F27929E27115229E)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/ofr8WuizRAy8WDR9ewYOSw/zh-cn_image_0000002834385929.png?HW-CC-KV=V1&HW-CC-Date=20261215T145801Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B410E48F8818BAB423F978B6D4473397EF5CFB0293A0A095E9BAC3178895218)
