---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-carkey-scene-cloud
title: 上传车端数据到DK服务器
breadcrumb: 指南 > 应用服务 > Wallet Kit（钱包服务） > 数字车钥匙 > 开发场景 > 上传车端数据到DK服务器
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:23+08:00
doc_updated_at: 2026-07-28
content_hash: sha256:5ab044d2b9d5158140c68204d19d789f51d5ce3e1e6fe212dcbf44c4af474f55
---

车端可通过钱包提供的通道上传自定义数据，用于获取DK服务器存储的钥匙状态、权限信息等云端数据，钱包作为中间桥梁透传交互数据，提供完整的业务闭环渠道。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/YI9eylbaSs-uk9L2G3qUhQ/zh-cn_image_0000002834466419.png?HW-CC-KV=V1&HW-CC-Date=20261215T145823Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C119FE7455539C99D2B534094A715A579C2F24E736E891CFE4AA906A7E3BD94)

## 典型场景

当车辆的车钥匙**首次**开通且完成认证之后，车端需要上传数据给DK服务器，DK服务器处理之后返回结果给车端。可参考[上传车端数据到DK服务器](../harmonyos-references/wallet-rest-api-carkey.md#上传车端数据到dk服务器)进行适配。
