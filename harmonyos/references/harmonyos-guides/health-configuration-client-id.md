---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-configuration-client-id
title: 配置Client ID
breadcrumb: 指南 > 应用服务 > Health Service Kit（运动健康服务） > 开发准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:30+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5038d85f61669d04c968078b3e77fd9bf8e0f7988d7f6fec1d9477b9551c2672
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的“Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/oW_2ArJ1TO6Aylpu1VO06Q/zh-cn_image_0000002812746040.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=976557D98B626B2D4383698660F7B4C91B54770DC217E5E4E64FE8BB4605111C)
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
