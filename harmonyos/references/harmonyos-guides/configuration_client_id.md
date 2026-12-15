---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/configuration_client_id
title: 配置Client ID
breadcrumb: 指南 > 系统 > 硬件 > Wear Engine Kit（穿戴服务） > 手机侧应用开发 > 接入准备 > 配置Client ID
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ad70bdf32f1b211bdc491bd33b8f2502c63c0093faa0d7fbc7ad36bc6525c840
---

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入“开发者管理 > ID、证书和Profile > APP ID > 项目管理”，获取客户端ID中的"Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/QM8BVQYzRCmc48f3s6mnyw/zh-cn_image_0000002806145828.png?HW-CC-KV=V1&HW-CC-Date=20261215T145738Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A0C9C0BF7E7E418301A4659F8C15FEFED9C04259A67CFA75CA21F95E7C9EFC0)
2. 在工程中entry模块的module.json5文件中，新增metadata，配置name为client\_id，value为上一步获取的Client ID的值，如下所示：

   ```json5
   {
     "module": {
       "name": "xxxx",
       "type": "entry",
       "description": "xxxx",
       "mainElement": "xxxx",
       "deviceTypes": [],
       "pages": "xxxx",
       "abilities": [],
       "metadata": [
         // 配置如下信息
         {
           "name": "client_id",
           "value": "xxxxxx"
         }
       ]
     }
   }
   ```
