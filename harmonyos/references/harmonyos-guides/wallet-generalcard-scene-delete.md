---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-scene-delete
title: 删除通用凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 开发场景 > 删除通用凭证
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:12+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:383d1870837df1ff0530697524de8e13bb9b9a9b24339166227cf905ee6b6bdd
---

用户主动删除，将通用凭证从钱包中移除。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/bwbueviRTNeUinf_F_Gy2w/zh-cn_image_0000002815579350.png?HW-CC-KV=V1&HW-CC-Date=20261226T232911Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF87E05362EF20F0A59FE5B377A2D7808CEC2106AC542C4612351911CC0D402E)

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
