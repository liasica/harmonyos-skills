---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-member-scene-update
title: 更新会员卡
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 会员卡 > 开发场景 > 更新会员卡
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:44+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:36e7edfd189e1d2452f0bda1df292b015edd1eabe8e2fcb3233d5ad23c81fd56
---

当会员卡信息发生变更时，如会员信息修改、权益发生变更等，更新钱包中的会员卡数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/9G9ueT2wSo-GjlOx16-wbg/zh-cn_image_0000002840626223.png?HW-CC-KV=V1&HW-CC-Date=20261225T000044Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1E1D74045801B786B85AAD8C96CD57FD174132996327BEF5141CFF6C135C5CA)

## 服务端开发

开发者服务器通知钱包服务端进行[会员卡数据更新](../harmonyos-references/wallet-rest-api-member.md#会员卡数据更新)，钱包服务端给钱包推送更新通知。
