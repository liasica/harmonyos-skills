---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-hotel-scene-update
title: 更新酒店房卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 酒店房卡 > 开发场景 > 更新酒店房卡
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:7c44623d425c905035ee71c57815f2a35071b2e1ee7c6f31ca3a0282772ce3d6
---

当用户更换房间时，更新钱包中的房卡数据，自动同步为新房间号，无需重新开卡。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/2tmmtNH7QSGV1bFkN0vYJQ/zh-cn_image_0000002798153000.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=927789D4DEC47142F64FB9F1BF581BA32B819E0CB43D52CD0F6863C6196F7E9D)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[酒店房卡检测更新](../harmonyos-references/wallet-rest-api-hotel.md#酒店房卡检测更新)（每日最多一次）。
2. 开发者服务器检测到变化，通知钱包服务器进行[酒店房卡数据更新](../harmonyos-references/wallet-rest-api-hotel.md#酒店房卡数据更新)。
