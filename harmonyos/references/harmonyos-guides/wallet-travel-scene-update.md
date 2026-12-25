---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-travel-scene-update
title: 更新出行凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 出行凭证 > 开发场景 > 更新出行凭证
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:db8678b5f131a4ec9a83d8057f77abd28b24dc824014f8963e16f6690e995293
---

当出行凭证信息发生变更时，如登机口变更、延误信息等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/JN7Ch-IwSJ69jia3Wsk3zA/zh-cn_image_0000002840626223.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=E142BDB8AB95368ACC9E06E3C4FEF2420AAE8135179BB352C2D90C6651776199)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](../harmonyos-references/wallet-rest-api-public.md#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[出行凭证数据更新](../harmonyos-references/wallet-rest-api-travel.md#出行凭证数据更新)，钱包服务端给钱包推送更新通知。
