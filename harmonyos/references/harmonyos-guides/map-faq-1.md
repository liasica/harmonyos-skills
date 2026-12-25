---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:36+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:46dcb8f21306b1133fccc103c843bcb03d5f7b706ff7bbb967d77dee1220637e
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/wQscHCsSSuiYii8G-F5oKA/zh-cn_image_0000002812586188.png?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=30EAB6C8C38D758443C32C4D6B1810E14A308F4B13C6A3D3EE38468EF7A267D8)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/SmNTrdjjTTaeu5APNFbtNg/zh-cn_image_0000002812746192.png?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B3971409F539473A0ED743B88FD22A0FD21B8BD04AE2CABD75D7BA99733C6E)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/DCBQvrVcRbe-37V0PQyHug/zh-cn_image_0000002840746035.png?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=92951F77CF5725561EBDE50D3A7EA4E5535EF0C5DB4FC83628252FBDBF78F468)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/uZxv24IwQBelwY3WEbcTiA/zh-cn_image_0000002840626045.png?HW-CC-KV=V1&HW-CC-Date=20261225T000036Z&HW-CC-Expire=31536000000&HW-CC-Sign=978BBE9854757CA516A3FACDDBD0973E9184ED360933B3BB898CFB6F1E2AA5E4)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
