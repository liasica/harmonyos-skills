---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e171f21c84c1102746f4b94a5d753434c9ba5a2a923bed9b40bbc89e80cb6429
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/7ze2v0ghSKOKi2gxT6npAQ/zh-cn_image_0000002838484909.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F051DD8370ACF756CA459A3D6D900A2639E9D516BA275597F90388AE52A0BA3)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/6Msq8fJ7QA62cvKUyV7cRQ/zh-cn_image_0000002810364982.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=B384F6DD28A5B9E8BD1A305F5EC4D792E0F3861A2348D6D980C6995CC5D78820)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/OQRWjqz3QXK6QptpFQnFWA/zh-cn_image_0000002838524881.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=689E913DB1DF80781B8966229F36B34AE4E9C06A69AADE7EF50979C2867CEE84)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/VAIoYOtLQT26gJFSqf62xw/zh-cn_image_0000002810524978.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=051B61C97782D16A42CD387DD9D1A46FF688D8CF8422C8C3ECCB6D559688578B)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/f1LQe8ZCRkepi9CrqC-Qvw/zh-cn_image_0000002838484911.png?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=A75124A062DFD0DAB34F12102E3769DADDBC4D546A665934E747A3216D632EC6)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Kp2DkCgAQxejxpPbz8O3tA/zh-cn_image_0000002810364984.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F02B49E200BE8578FD96E50FBA7812F1041AF15846BAF4B76613D45B3721494)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/XMM4j60SR46dUItd4wa_mA/zh-cn_image_0000002838524883.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232842Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBA15AD8BCBF730EAFC764E41E496F77235C58747F20E7F88A343E71D86C18DB)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
