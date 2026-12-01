---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-update
title: 更新会员卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发场景 > 更新会员卡
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:51+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:0dea1d6794a03ea97bace84368ab9422253021f19b600434cfdce29e156fb214
---

当会员卡信息发生变更时，如会员信息修改、权益发生变更等，更新钱包中的会员卡数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/nqkMad_gQk2WhKNIoUvBxA/zh-cn_image_0000002826632931.png?HW-CC-KV=V1&HW-CC-Date=20261201T092051Z&HW-CC-Expire=31536000000&HW-CC-Sign=45F5F1CC509CD233ACB342054561F93686B046EB5A6E77803FED9419DA0C0D44)

## 服务端开发

开发者服务器通知钱包服务端进行[会员卡数据更新](../harmonyos-references/wallet-rest-api-member.md#会员卡数据更新)，钱包服务端给钱包推送更新通知。
