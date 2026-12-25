---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-scene-delete
title: 删除园区卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 园区卡 > 开发场景 > 删除园区卡
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:44+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:0ed3b034b5796fa2ae835b2e4dfaea36a170ee4c2b1bc7f98c9ce71abdb421c9
---

用户主动删除，将园区卡从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/7i4dqA_kRlugXOYHRa6MSA/zh-cn_image_0000002840746207.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33E53ADD0587A7FBD7210975A6CC17346FD483CC824818CFC089E108FA6D57A)

## 服务端开发

删除园区卡的场景主要分为如下两个场景：

* **钱包侧触发删除**

  用户在钱包App中手动删除（包括恢复出厂、退出账号等场景）。
* **开发者客户端侧触发删除**

  用户在开发者客户端中手动删除，开发者客户端请求开发者服务器触发删除。

服务端开发参考[园区卡更新](../harmonyos-references/wallet-rest-api-park.md#园区卡数据更新)，采用PATCH方式进行局部更新，请求体如下：

```json
{
  "fields": {
    "status": {
      "state": "expired"
    }
  }
}
```

## 删除成功回调

当园区卡删除成功之后，钱包App携带删除成功回调请求钱包服务器，钱包服务器通过[NFC相关事件回调通知接口](../harmonyos-references/wallet-rest-api-public.md#nfc相关事件回调通知接口)通知开发者服务器。
