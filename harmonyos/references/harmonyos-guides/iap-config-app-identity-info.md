---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/iap-config-app-identity-info
title: 配置应用身份信息
breadcrumb: 指南 > 应用服务 > IAP Kit（应用内支付服务） > 开发准备 > 配置应用身份信息
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:edb5816a9462485bccdbbecf5e5b8656a8250b88ce4a1db737682bbe9e970b61
---

## bundleName配置

在工程“AppScope/app.json5”下的**bundleName**需要与开发者在应用开发准备中[创建应用](application-dev-overview.md#创建应用)时的包名保持一致。

配置内容示例如下：

```json
{
  "app": {
    "bundleName": "com.huawei.***.***.demo"
  }
}
```

## 配置应用身份信息

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击“应用管理”，选择目标应用，在“基础信息”页“OAuth 2.0客户端ID（凭据）”栏获取目标应用的**Client ID**。

   **说明** 

   * 下图中的APP ID可用于服务器API接口请求。
   * 如果开发者应用的compatibleSdkVersion>=14，则接入IAP Kit不要求开发者[添加公钥指纹](application-dev-overview.md#条件必选添加公钥指纹)以及配置应用身份信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/wyLVJVyfRj6iZrhwMVSGbg/zh-cn_image_0000002826512669.png?HW-CC-KV=V1&HW-CC-Date=20261201T092038Z&HW-CC-Expire=31536000000&HW-CC-Sign=A48638CF2F6A73EC00C3278BD12F2DF6D053F3EA8A87CE013AB1D7D6E6B9AA9A)
2. 在工程“entry/src/main/module.json5”的**module**节点增加如下**client\_id**属性配置，用于IAP Kit接口的应用身份鉴权。

   ```json
   {
     "module":{
       "type": "***",
       "name": "***",
       "description": "***",
       "mainElement": "***",
       "deviceTypes": ["***"],
       "metadata": [
         {
           "name": "client_id",
           "value": "***"
         }
       ]
     }
   }
   ```
