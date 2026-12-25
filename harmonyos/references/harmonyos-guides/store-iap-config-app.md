---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-iap-config-app
title: 配置应用
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 数字商品服务 > 启用数字商品服务 > 配置应用
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:24+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:224f51f72140ce64c211d8e6f4c51856dfb4f03317df5e160dbd8ae0702229a7
---

接入数字商品服务前，需要先完成应用的bundleName配置和应用身份信息配置。

## bundleName配置

工程“AppScope/app.json5”下的**bundleName**需要与开发者在[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)中[创建应用](application-dev-overview.md#创建应用)时的包名保持一致。

配置内容示例如下：

```json5
{
  "app": {
    // bundleName需要与开发者在AppGallery Connect中创建应用时的包名保持一致
    "bundleName": "com.example.appgallery.kit.demo",
    // ...
  }
}
```

## 配置应用身份信息

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)平台，在“开发与服务”中选择目标项目，通过“项目设置 > 常规 > 应用”获取目标应用的**Client ID**。

   **说明** 

   * 下图中的APPID可用于服务器API接口请求。
   * 如果开发者应用的compatibleSdkVersion>=14，则接入IAP Kit不要求开发者[添加公钥指纹](application-dev-overview.md#条件必选添加公钥指纹)以及配置应用身份信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/J4YVjy1QRZyzkO0a4-gEiw/zh-cn_image_0000002812745888.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1EAE7D7204DE252147DF1472BE3D187E88CDAF819BF909A04FC91D8A07ED6DE)
2. 在工程“entry/src/main/module.json5”的**module**节点增加如下**client\_id**属性配置，用于数字商品服务接口的应用身份鉴权。

   ```json5
   {
     "module": {
       "name": "entry",
       "type": "entry",
       "description": "$string:module_desc",
       "mainElement": "EntryAbility",
       "deviceTypes": [
         "phone",
         "tablet",
         "2in1",
         "tv",
         "car"
       ],
       // ...
       "metadata": [
         // ...
         {
           "name": "client_id",
           "value": "***"
         }
       ]
     }
   }
   ```
