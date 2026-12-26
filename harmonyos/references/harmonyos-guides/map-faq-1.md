---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:03+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:676f8f3a9125395c826de36d626a12f3c28e9c8a6ad944965b2b18c64b9f2d1f
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/jt-HmoMMSEK5fFb6bCQgHw/zh-cn_image_0000002815579170.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8A616B0E9DF063B6153F10F63E18AC453DC5E250DEA3E0E710D862F8EAD0674)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/z4aCE5JaTzqC-CivS-bayw/zh-cn_image_0000002843858913.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AD4ABA8296000EC1FF028823CFFD465B753620A0F801184F59C32560B84BDC9)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/eKuX-rYyS3yZR5ek5xE2bA/zh-cn_image_0000002843778933.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4D48DD67DC6DC2008FF1D6987E0B2EC9778D41987F011B4BE9B2350A8864E04)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/EzzTuqhiQDuIuYcajlJ8jA/zh-cn_image_0000002815739142.png?HW-CC-KV=V1&HW-CC-Date=20261226T232903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BFB2A8AFD784CD72F6796CF66DD2F0361FD03F2F941961B72E97F36F3EBB823)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
