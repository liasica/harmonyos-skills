---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-configuration-client-id
title: 配置Client ID
breadcrumb: 指南 > 应用服务 > Health Service Kit（运动健康服务） > 开发准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:36+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:aaab27a49f5c13ab95a867d2957204f53f0575fb8342d8fe9cbaecd893bd7dae
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的“Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/mJX1v2tESSudoVmcCaaEZg/zh-cn_image_0000002810524886.png?HW-CC-KV=V1&HW-CC-Date=20261218T232836Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3791EB99A55B4F88BFE3CDC482EFC91444E5FF36B12FA3570FE4B99BDC5AC0)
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
