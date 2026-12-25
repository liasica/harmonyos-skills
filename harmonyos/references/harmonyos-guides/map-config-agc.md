---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:35+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fbba1942362aef86a6707f5b9737bf87a24fab2e79cf6e11d1a6582b39e876de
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/fWTds8TqTNmnSe9rI1QHlg/zh-cn_image_0000002840745973.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=741E11518FA2271921196920827C7DCA722F9EEEDA83C9F7210FF251077E951F)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/qXrnsyH6STeAo2UyMl-Ndw/zh-cn_image_0000002840625983.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=1088F92D160A4D70472E090D49D37C4CF0BC9F4C70764D4A9F48BCBB22A202D0)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/sRUnlcHpRH206TgCv-6-NQ/zh-cn_image_0000002812586128.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=195A3462960A166B03905E37A1E368CFFF9EF156AA6077CDB888297A5A5FE388)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Y9D-gHuARIew8pboCACUag/zh-cn_image_0000002812746132.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=366C122E6606912B75A1565B75FDACF06A126E2352DEC337254F8786A96D91A4)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/wzLRbn1KSq2ecPaPq6n9cQ/zh-cn_image_0000002840745975.png?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=64DD20445FA629C5263B22393BF499C98A332536A046128512B8587A80CE6621)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ShupJZTwRqiKUckGaiJr9w/zh-cn_image_0000002840625985.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AFC7042B152C84DDD43DE2D8272E5018E1A6580C7E50D22F87F284FEA6CDAA8)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/NLJkuB3RR4W8_Rso5IwjhA/zh-cn_image_0000002812586130.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000035Z&HW-CC-Expire=31536000000&HW-CC-Sign=821FF80FB18D59A2ECF7D33AF3D2B40E472FE64AB1583A3C49EB35B9B1D0E9B1)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
