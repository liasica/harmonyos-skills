---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:15+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a9d610d581787937d3cf3a66bbd1963d10237a6d238be35e5419ece7f95d5240
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/-la5pyjmTl6lf8TB3WcujA/zh-cn_image_0000002805986574.png?HW-CC-KV=V1&HW-CC-Date=20261215T145815Z&HW-CC-Expire=31536000000&HW-CC-Sign=49204864C370714E7BAC80BAC597B856AE0AEA4365E55251882F057400D8D06E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/a-AEbHqkSjaL9zKVNFOV6w/zh-cn_image_0000002834466257.png?HW-CC-KV=V1&HW-CC-Date=20261215T145815Z&HW-CC-Expire=31536000000&HW-CC-Sign=197D4CF78D7D37B094C7AF97023022FE30D7D56381C6FCBF9DFFDC8F60686697)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/_-TMFGvlQjaN-L3X4dmcEQ/zh-cn_image_0000002806146504.png?HW-CC-KV=V1&HW-CC-Date=20261215T145815Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0FBF071FAF35A354DDAF5ACAB4BBFB34FA8FAD267B476490AFB62C468C04C09)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Ff15trCLRQyUtBRDIeVfxw/zh-cn_image_0000002834386263.png?HW-CC-KV=V1&HW-CC-Date=20261215T145815Z&HW-CC-Expire=31536000000&HW-CC-Sign=C798B4FEC4FC7CB9ABE1BE63E814412EFD7D2BB26ACE13607AA7387C2A9F5F2D)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
