---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-scene-update
title: 更新园区卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 园区卡 > 开发场景 > 更新园区卡
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:b5043a42f35d336ba780e3d38e0ad64b5ea04d5156b98cd46d40e6b3f52551cf
---

当园区卡信息发生变更时，如园区卡权限、信息变更等，更新钱包中的园区卡数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/-ZSysdgnS9m7SaiR1_Algw/zh-cn_image_0000002798152986.png?HW-CC-KV=V1&HW-CC-Date=20261201T092050Z&HW-CC-Expire=31536000000&HW-CC-Sign=68DEB25B7398B9D64E9C32FB9428C290000C7C796FAC618F2C3CC4491A8717B7)

## 服务端开发

开发者服务器通知钱包服务端进行[园区卡数据更新](../harmonyos-references/wallet-rest-api-park.md#园区卡数据更新)，钱包服务端给钱包推送更新通知。
