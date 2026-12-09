---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-scene-delete
title: 删除通用凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 开发场景 > 删除通用凭证
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:538124c5f403b1cb018e9882d7658bf4f2f88d0bb5a96515aebc95d7bd7eddcc
---

用户主动删除，将通用凭证从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/WD6otaWuRN2NX9mM7c1aew/zh-cn_image_0000002829748279.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6C55A4091014536B8B97F80CBB861224184E50DAE5A30BBF11A22EADC368BB8)

## 服务端开发

删除通用凭证的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[通用凭证更新](../harmonyos-references/wallet-rest-api-generalcard.md#通用凭证数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```
