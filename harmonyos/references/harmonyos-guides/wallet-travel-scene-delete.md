---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-delete
title: 删除出行凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 开发场景 > 删除出行凭证
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f2fa8c6ede1242017cfdac4c3b529ce0943a68f0a37556836fb67d0eb9ecdac0
---

用户主动删除，将出行凭证从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Fcg4V-2LTFGamYSjkoSqhw/zh-cn_image_0000002812586368.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E45ADB104BC692EAA4E6FF4AC26F1BF615AAC0EC12EA413833BB0C3A27EB210)

## 服务端开发

删除出行凭证的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[出行凭证更新](../harmonyos-references/wallet-rest-api-travel.md#出行凭证数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```
