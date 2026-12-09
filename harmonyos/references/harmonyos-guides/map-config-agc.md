---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc
title: 开发准备
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > 开发准备
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4b711c86ccc164d43c809c10eed21494121119ef9b1b2844ec1380c6133063e9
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0V9M_S_iQq6ADqkErtZaEA/zh-cn_image_0000002801148242.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8136B815CB2FDCA9463B4574D2F57A9B83C269A00BE938457439DC24A727779F)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/xv3SmKUeQOe4ydV9rOCMmg/zh-cn_image_0000002829708097.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=E17D9390E15049823A7B60AE2F6CEC8830FC9E7A494A9DADE059FE97A9691C2E)
3. 进入“Signing Configs”页面，点击“Enable open capabilities”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/ZHHOfebySFCJ5_PpJAYQKg/zh-cn_image_0000002829748039.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC3580FCEACF5E4494757F949210E6DEACD8FD010C5344B46FE33E43925AE8F)
4. 勾选“Map Kit”选项，点击“OK”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/NOrUxP5kQQ-w1Pbwbtyfog/zh-cn_image_0000002801308184.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC235576008EE120D2EAEA66C278AF95D89D77B14DE4ADBB7BA199CE247A10D)
5. 选择“Apply”应用地图服务配置，点击“OK”完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/HsRv05ZxQvi3taTldz_7gA/zh-cn_image_0000002801148244.png?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B5F48E374F3B311B1472D8CB759B0B70EF441DA33D46CE5436D89F0BB7C3EE2)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择“应用管理”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/qnr4D_TgSWiFejKtN_V8IQ/zh-cn_image_0000002829708099.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=B296612EAEB19499D6AA18D2D0195DFEBE95B563D21422A67D793188BF14C062)
2. 选择开放能力管理，找到“地图服务”开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/WZyM6sbuQBm5xBEpEixv2Q/zh-cn_image_0000002829748041.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043845Z&HW-CC-Expire=31536000000&HW-CC-Sign=F317095C547D1046286E368A5ED7DBB0023637D1CEA17A2CA09D5E01462ED84F)
3. 确认已经开启“地图服务”开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)、[注册设备](../app/agc-help-add-device-0000002283189937.md)、开启"地图服务"后重新[申请调试Profile文件](../app/agc-help-debug-profile-0000002248181278.md)，并完成[手动签名](ide-signing-manual.md)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](ide-publish-app.md)。

     **说明** 

     若使用原有的Profile文件，请确保在申请Profile文件之前已开启“地图服务”。
