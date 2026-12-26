---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-configuration-client-id
title: 配置Client ID
breadcrumb: 指南 > 应用服务 > Health Service Kit（运动健康服务） > 开发准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e76bd16dbaef498265ff2f676e911b258e1f538015af6b5a8d4d85e8bba1bc1b
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的“Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/HnZ_LygmRD6AedBuRzIr6g/zh-cn_image_0000002815738988.png?HW-CC-KV=V1&HW-CC-Date=20261226T232856Z&HW-CC-Expire=31536000000&HW-CC-Sign=6657F22AC62C6775CE426BC0C8401D16E2623A6A98C2C4286F29ECC33786B89E)
2. 在工程中entry模块的module.json5文件中，新增metadata，配置name为client\_id，value为上一步获取的Client ID的值，如下所示：

   ```json
   "module": {
     "name": "xxxx",
     "type": "entry",
     "description": "xxxx",
     "mainElement": "xxxx",
     "deviceTypes": [],
     "pages": "xxxx",
     "abilities": [],
     "metadata": [
       {
         "name": "client_id",
         "value": "xxxxxx"
       }
     ]
   }
   ```
