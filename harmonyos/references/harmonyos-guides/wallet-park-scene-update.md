---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-scene-update
title: 更新园区卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 园区卡 > 开发场景 > 更新园区卡
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:55+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:ce01ddf605d03d913d247d1f0b2c5ae160b2de500c7d8398290f0bf6ef3e07b9
---

当园区卡信息发生变更时，如园区卡权限、信息变更等，更新钱包中的园区卡数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/HkyvFqy2QpS2BGTkxYdGmg/zh-cn_image_0000002801308416.png?HW-CC-KV=V1&HW-CC-Date=20261209T043855Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A177D8B538BBF6F0E72B27A75D01060033032566748A8B0B53C5E2DA0CA8593)

## 服务端开发

开发者服务器通知钱包服务端进行[园区卡数据更新](../harmonyos-references/wallet-rest-api-park.md#园区卡数据更新)，钱包服务端给钱包推送更新通知。
