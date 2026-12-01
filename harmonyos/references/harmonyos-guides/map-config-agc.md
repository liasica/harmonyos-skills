---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:40+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3ee262b9417bf9d69ee3464df0b52c4b82c62bcd50944ecc90138d1bea8e6c12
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/XdVQdytUTvqMeIi4AJevFg/zh-cn_image_0000002797992824.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=28CDD2D27C489C277429F8D5EA6D1B1551F2319EF78D57ADDD49BF809066CC3A)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/6UTuQXsVTNykORY8ImChfQ/zh-cn_image_0000002826632691.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEF2F63C5D1A5B68C44F1499C7AE67B55BA9049EDCD3F18BA6E239D7404C6012)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/9rM74Xn0S3eZj50Yl5BarA/zh-cn_image_0000002826512749.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=695094224E4926B81C421B3AC0E089A68AF84741F709093303E49B1E2763B71A)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/emHVOHsXRdyn1e0yuNLBPA/zh-cn_image_0000002798152754.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EE78988E383783B5A4710D18C83F8C9EC6F9535DFB9A157651CF0DD16DABF0F)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/wDxmPk38QpCIUh3A1Ihxwg/zh-cn_image_0000002797992826.png?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D0143B8FEC70AF2821DE545C5A5418AC562D8637C98DDE3189229628D90EAB1)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/45bFl9JoS12llH9k20s6pw/zh-cn_image_0000002826632693.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECDB9349290B0C14FCD1400F5E4103198CB5B0D877A8E3D889F51B81CE8D4CA6)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/z3ZiD5kBR9uxmWXYMDiXuA/zh-cn_image_0000002826512751.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092040Z&HW-CC-Expire=31536000000&HW-CC-Sign=B86FE335901AA5B5682C516534D1401442D3C2B166ECCCA158E11267B2748D7D)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
