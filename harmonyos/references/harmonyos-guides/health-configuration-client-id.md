---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-configuration-client-id
title: 配置Client ID
breadcrumb: 指南 > 应用服务 > Health Service Kit（运动健康服务） > 开发准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:34+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5344fe9662a8a2a573c8497a814b163b7879797f21b1d698a593210a3ff9ee0c
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的“Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/YpGm4dKuR2-8rQEFQfiJTw/zh-cn_image_0000002798152662.png?HW-CC-KV=V1&HW-CC-Date=20261201T092034Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ECDFEED4D96E638B6D7EDA1262F151A9299BDD82A19B04F9A46C4F99BA59104)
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
