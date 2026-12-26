---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:01+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5d61786cd03e48fe9e0aadf78d21ddc283df8f682f113d9f2451f3eb5d6b01d2
---

请优先[开通地图服务](map-config-agc.md#开通地图服务)后，再参考“[应用开发准备](application-dev-overview.md)”完成基本准备工作，然后再继续进行以下开发活动。

**说明** 

* 从HarmonyOS 5.0.2(14)版本开始，开发者无需配置公钥指纹和Client ID。
* 从DevEco Studio 6.0.0 Beta5版本开始，支持在DevEco Studio中开通地图服务。

## 开通地图服务

Map Kit提供2种方式开通地图服务：

* 通过DevEco Studio开通地图服务。
* 通过HarmonyOS 开发者中心网站开通地图服务。

方式一：通过DevEco Studio开通地图服务

1. 登录DevEco Studio应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/Kf65yMplS5yZ95Q4yBfIPg/zh-cn_image_0000002843778871.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FBFB85CB93238C62347841E2437EF6AAD11B8B0DA47DC9D02664A91EFF838B9)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/wi70ducqQXGn-pUhCHVkoQ/zh-cn_image_0000002815739080.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ADDFD2975E0407A34D75135E191713D90047A3ABC8F53159847A251B196A090)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/eKzNGooJQWeCkNW3IUlYtQ/zh-cn_image_0000002815579110.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF7FCB227A5B186CB928EF28BA601F10B575E0413EC7536540E2D795E24E69F)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/m7US_gZdSVeMsBQ-cOQDhw/zh-cn_image_0000002843858853.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5DF55AABFF61A9B95B9FDF9A1896DA0D8DF919CCCC890B83B5CE03D624BC957)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/yjlXT-1lTCCO5zVZfHf4ag/zh-cn_image_0000002843778873.png?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5805C95E3FF19F8F896D0AB581BDBCD313CA48416D238E59550FBDA752C7664E)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/ZSbryuTXRP6pMCFL6xcrlw/zh-cn_image_0000002815739082.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A068474169C3CD4658AAE5E557B1424CA2496A20DF65A7E6E5F624CC2A4C76B)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Xk6bAW9PTUu7OzT58gta_A/zh-cn_image_0000002815579112.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232901Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C932EA4D5E6A239871F559EAC8D29F5D7E4EBED0D5AD81D9BF3EC8A45328149)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
