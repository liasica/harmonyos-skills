---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:44+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d9ce551a3c348820cd66f38acf57d6bb8eb448aa36a2966a6745b9964dd3e11f
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/1hcWoqbZTpOpSE7oHKtdNg/zh-cn_image_0000002838524941.png?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFFC836196E6CC84CE61D79B58FD7EAC38279C019D1C2336DE81D2E43C58CF00)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/mfG66xLiTEWx1JP0mvx3dw/zh-cn_image_0000002810525038.png?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=91DB682EC4E1CB3F4948C471D3D9808F42BBD5F5C6555C9C92956AEAAA92A712)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/2LCiGxgDQmKvVewKhmhoqQ/zh-cn_image_0000002838484971.png?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BCBE6A3CE00E303D33C466433AFFCF5299FB799F440E0D20D533AA23E3DE54)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/rsbCf9WRS7WDU7OHkM-uOw/zh-cn_image_0000002810365044.png?HW-CC-KV=V1&HW-CC-Date=20261218T232844Z&HW-CC-Expire=31536000000&HW-CC-Sign=A92C19CBB3B34FD3D91D9EFDEE67745E79CFE65084B1307F3FAD1D5141CBA6C5)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
