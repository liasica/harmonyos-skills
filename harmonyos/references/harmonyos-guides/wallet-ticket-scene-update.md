---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-ticket-scene-update
title: 更新活动/景点门票
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 活动/景点门票 > 开发场景 > 更新活动/景点门票
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:77396171bb8f4993adb5be4911a1430c63a55be630e349ba5f0b2a7abfc0a69e
---

当门票信息发生变更时，如座位变更、入场提醒等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/AZxzEt9vRb65B1Xmo8j06Q/zh-cn_image_0000002840626223.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7135B6424DDA5AB215C067ACF6543789E58F1705EDB6DFBD928B7049B96ED3)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](../harmonyos-references/wallet-rest-api-public.md#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[活动/景点门票数据更新](../harmonyos-references/wallet-rest-api-ticket.md#门票数据更新)，钱包服务端给钱包推送更新通知。
