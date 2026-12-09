---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-faq-1
title: 地图不显示
breadcrumb: 指南 > 应用服务 > Map Kit（地图服务） > Map Kit常见问题 > 地图不显示
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:47+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:66e8049e9c442ca8446f0bf92da1fe525776ed96b742ff7f84cc401e4c1afe74
---

**现象描述**

无法加载地图。

**可能原因**

1. 无网络。
2. 应用身份校验失败或地图权限未开通。
3. 未完成基本准备工作。

**处理步骤**

1. 检查是否存在日志：get network status error, code: 201, message:Permission denied。日志存在，说明应用缺少获取网络状态的权限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/dkVO5mY8SQeeDpPrqC5LJg/zh-cn_image_0000002829748099.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=0087603B7ED18CBD63078196338FB75488D02668B508C86C3C0B148801C634CF)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/9CGiKZGuRMKL_HS5ObyyMQ/zh-cn_image_0000002801308244.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=7487A65B43644D519B151170FF8090429FEB1E9B6EF26D1B3B9FDD99040671C4)
2. 请检查应用日志中是否存在日志：The app does not have map permission。日志存在，说明应用身份校验失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/vl_7TNSIRpS1BEmBr5u95g/zh-cn_image_0000002801148304.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4683037148C7192228BA74DB4D7D216EB41B69B7A2958CB055EF40997BFF8F8)

   查看com.huawei.hms.mapservice进程日志，检查是否存在该日志：App authentication failed. code: 1002600003。参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/HhFVNfTLTPye6uKMIWWRcQ/zh-cn_image_0000002829708159.png?HW-CC-KV=V1&HW-CC-Date=20261209T043847Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA926C785CC8D9B010A7E7B20D9B5C193F48BC45174721A18BAD1E126F4B224A)
3. 请参考“[应用开发准备](application-dev-overview.md)”检查是否完成基本准备工作。
