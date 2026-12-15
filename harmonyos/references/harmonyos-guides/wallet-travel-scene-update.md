---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-update
title: 更新出行凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 开发场景 > 更新出行凭证
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:24+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:d04554c928e6b30225033dd0569ea8fffa7d7a500a371e5e85981131e702a233
---

当出行凭证信息发生变更时，如登机口变更、延误信息等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/f1_u5pK4R5ysVuta46vyOQ/zh-cn_image_0000002834386443.png?HW-CC-KV=V1&HW-CC-Date=20261215T145824Z&HW-CC-Expire=31536000000&HW-CC-Sign=B024ED729C03E7F82BB2B733A4CB0F17C0F8C838B144B70503F02C4828DF6671)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](../harmonyos-references/wallet-rest-api-public.md#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[出行凭证数据更新](../harmonyos-references/wallet-rest-api-travel.md#出行凭证数据更新)，钱包服务端给钱包推送更新通知。
