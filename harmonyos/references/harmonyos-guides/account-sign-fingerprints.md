---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-sign-fingerprints
title: 配置签名和指纹
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 开发准备 > 配置签名和指纹
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:25+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b9c289b66be761ddb1ab7e07fe49a1305a6af14e1ac5e82e4b44f2a4e1c840ec
---

请参考“[应用开发准备](application-dev-overview.md)”章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。
2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](ide-signing-auto.md)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Y2_t2mcfQAm0YPWEnVnIFA/zh-cn_image_0000002798152484.png?HW-CC-KV=V1&HW-CC-Date=20261201T092025Z&HW-CC-Expire=31536000000&HW-CC-Sign=519DCE678D60ACFC877D04A89F84C61465A4F4A5710FBAA2F06230BC594ACAC2)
   * [手动签名](ide-signing-manual.md)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   **注意** 

   **发布阶段**，请参考[发布应用](ide-publish-app.md)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。

   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/IsNWTvePSauPEH-3yOCWlg/zh-cn_image_0000002797992554.png?HW-CC-KV=V1&HW-CC-Date=20261201T092025Z&HW-CC-Expire=31536000000&HW-CC-Sign=42587BB94A4052ACE814391EFEF1DDDFC2A251DAFDA227AF6BEF77DDBA857370)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/KQg9h2H7RpiccPCir-_PPw/zh-cn_image_0000002826632421.png?HW-CC-KV=V1&HW-CC-Date=20261201T092025Z&HW-CC-Expire=31536000000&HW-CC-Sign=03FFAB303361F7D0988E06BC78A4CD10A6BE3AF3327FC84398EF7EA3B3AFB78A)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/Uc1KzwPlTjSAGbOnfzAPpg/zh-cn_image_0000002797992552.png?HW-CC-KV=V1&HW-CC-Date=20261201T092025Z&HW-CC-Expire=31536000000&HW-CC-Sign=C58A73544737E5FA19296FC6F744AFD156E43149760D7D0A73ED19620BFC64F3)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/1ESZwQhTTfGiqno-MYZjRQ/zh-cn_image_0000002826632419.png?HW-CC-KV=V1&HW-CC-Date=20261201T092025Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA80D968D3677F383C546D55A5B507FCCE1E5927CFBAE2121FED075A13F3A12C)
