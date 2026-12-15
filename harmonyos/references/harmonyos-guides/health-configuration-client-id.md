---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-configuration-client-id
title: 配置Client ID
breadcrumb: 指南 > 应用服务 > Health Service Kit（运动健康服务） > 开发准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:09+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c6d7e04fcbff41d83297f74bdd4b39bbeb9d3c72821e13bfc9a1f2a5b09714cb
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的“Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/8TtRBhO0QiKS8sUVBpb67g/zh-cn_image_0000002834466103.png?HW-CC-KV=V1&HW-CC-Date=20261215T145809Z&HW-CC-Expire=31536000000&HW-CC-Sign=10207CD1D016525F90859FBA4AA2EA8C7CF4C0B6BF5A6BF38BE32E24100D5FF1)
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
