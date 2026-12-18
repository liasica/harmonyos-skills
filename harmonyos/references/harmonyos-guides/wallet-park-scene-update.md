---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-scene-update
title: 更新园区卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 园区卡 > 开发场景 > 更新园区卡
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:53+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:96273f8497381a78d702711f96f6c059758afb149af2f7f966cdbe7f0c002ecd
---

当园区卡信息发生变更时，如园区卡权限、信息变更等，更新钱包中的园区卡数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/3onvI1x1RL-j6EF8XVAwnQ/zh-cn_image_0000002810525210.png?HW-CC-KV=V1&HW-CC-Date=20261218T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=61B3E34205A4DCE8781FBBCEAC3E03FAB95832915D6FC9C14AE374F2C744D92B)

## 服务端开发

开发者服务器通知钱包服务端进行[园区卡数据更新](../harmonyos-references/wallet-rest-api-park.md#园区卡数据更新)，钱包服务端给钱包推送更新通知。
