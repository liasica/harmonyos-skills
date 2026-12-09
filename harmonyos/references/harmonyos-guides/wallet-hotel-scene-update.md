---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-update
title: 更新酒店房卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 酒店房卡 > 开发场景 > 更新酒店房卡
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:55+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:41901fbc77a6af3f51f5d215f48814af6d7c9366eb9ac18780138bc6ceafe007
---

当用户更换房间时，更新钱包中的房卡数据，自动同步为新房间号，无需重新开卡。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/V8B9ouHuQ4q1kUOZ30yjGw/zh-cn_image_0000002801308430.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=70EB9F86ABFC6493B06BA54C874385CD6235E682DCD465E94EA163B84F3047F8)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[酒店房卡检测更新](../harmonyos-references/wallet-rest-api-hotel.md#酒店房卡检测更新)（每日最多一次）。
2. 开发者服务器检测到变化，通知钱包服务器进行[酒店房卡数据更新](../harmonyos-references/wallet-rest-api-hotel.md#酒店房卡数据更新)。
