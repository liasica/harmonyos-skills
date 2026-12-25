---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-generalcard-scene-update
title: 更新通用凭证
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 通用凭证 > 开发场景 > 更新通用凭证
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:45+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:26094a35d1ad14369264ffd73ec6ae6815f360e53dc4db4f57dd6ea1c64a775c
---

当通用凭证信息发生变更时，如预约时间变更、状态更新等，更新钱包中的凭证数据。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/8MsyyefwTUSmYSy0rIHv7A/zh-cn_image_0000002840626223.png?HW-CC-KV=V1&HW-CC-Date=20261225T000045Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFC2C8F84DF77D441BFD05FAFF7B4FAC3B6CB71189CDE56C10AB56991D8D7895)

## 服务端开发

1. 用户进入钱包卡详情页面后，钱包服务器向开发者服务器主动触发[检测更新](../harmonyos-references/wallet-rest-api-public.md#检测更新)。
2. 开发者服务器检测到变化，通知钱包服务器进行[通用凭证数据更新](../harmonyos-references/wallet-rest-api-generalcard.md#通用凭证数据更新)，钱包服务端给钱包推送更新通知。
