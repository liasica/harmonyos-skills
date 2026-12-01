---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9976fc231f36b7eb26f94820d6d06127b22c5d9f6ad8165930b145c64f05fc2e
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/5FQZNttoS4qVOdrEFkqg3Q/zh-cn_image_0000002826512809.png?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=D47A631A7D542605D94D8E77A7814EFD2F242F3769DF505C2449E23E86825C52)

   请在应用的module.json5文件中配置获取网络状态的权限。

   ```typescript
   {
     "module" : {
       // ...
       "requestPermissions": [
         {
           "name": "ohos.permission.INTERNET",
           "usedScene": {
             "when": "always"
           }
         },
         {
           "name": "ohos.permission.GET_NETWORK_INFO",
           "usedScene": {
             "when": "always"
           }
         }
       ]
     }
   }
   ```

   请检查应用日志中是否存在日志：The network is unavailable。日志存在，说明设备网络存在问题，请检查网络状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/bw4l5B4PTualmb9vmkkI_A/zh-cn_image_0000002798152814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=9904D4BE9D6A186F602EC3AEE912DF0FF75071F194D0B79AD1AABA41A6B54EEB)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/plTLIiJ3TriHcMBUIYsksw/zh-cn_image_0000002797992886.png?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=064CDE1CEA2CEA3D119BC40186DB101B8959F1FE7C2693FB8F87A224A2E95B15)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/UAbvGa8vSbSVVdX9ArBdog/zh-cn_image_0000002826632753.png?HW-CC-KV=V1&HW-CC-Date=20261201T092041Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0874F785389D47C296C6CA231CDF7834A995159823C3BEF43D14E3A6F15C542)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
