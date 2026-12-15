---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:14+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a6a86ac8ca75ef0fd58d757ed38d4a1e4eb233e65a290893bca8e6c7a4bd4393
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/Ktevo-PVQLuVUjDU_qLXLA/zh-cn_image_0000002806146442.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7311382D0D92DCCAEFAB2849DB0C6BB46D410D854A4A8693DB57E898839F727)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/L_dsgtvWSca-hiIOlQ78Gg/zh-cn_image_0000002834386201.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DF80F4E9D70CDBD5961F388CBD6F87A1FA7DBCB2F598A2FB3F73B5C73FA38A3)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/ogwfXZH2SM-JZGg1FJexbQ/zh-cn_image_0000002805986514.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA94E3BE1C004501BC6873F09DB14108FDA40BC08B684CB553203D1775724FF7)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/csXh0UpgRpus2l4Vo1R-FQ/zh-cn_image_0000002834466197.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2BC972CB1526ED0A148272A6D66F71FBEDBA9319BE9736FCC3764111DFD40D)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/P2sgz9kdQt2Xmw7xn64Pqw/zh-cn_image_0000002806146444.png?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=13808827241262AF2A335517B55F4BA08A3EAF690CDF43389FE9385911D64229)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/re1lxaTZRgeLlQdwXCC0vQ/zh-cn_image_0000002834386203.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=320B9F6C05E46D516A70CFAA1515B5F65FFF4B2B7E56EDEF5DE710E79C5CE897)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/o_DQRFH_SpibFfGV1Qq4Lw/zh-cn_image_0000002805986516.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145814Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E4D116918EBFCBBE99CDE22A3229C5618097BE8E0873DA58CF4E1A425C81B56)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
