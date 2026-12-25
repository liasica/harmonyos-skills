---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gameservice-address
title: 配置回调地址
breadcrumb: 指南 > 应用服务 > Game Service Kit（游戏服务） > 附录 > 配置回调地址
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:29+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:8050f004be91780b607dabe2a432bf40e7856ec90589474195432d8877203d10
---

若在关键事件发生时，华为游戏服务器向开发者服务器发送事件通知，请前往AppGallery Connect配置开发者服务器的回调地址。发送通知的接口原型等信息请参见[解绑账号通知](../harmonyos-references/gameservice-unbindplayer-notification.md)接口。涉及的关键事件及对应的处理逻辑如下：

| 关键事件 | 游戏自行实现的处理逻辑 |
| --- | --- |
| 玩家注销华为账号。 | 清理账号数据。 |

在AppGallery Connect配置服务器的回调地址步骤如下：

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，在“开发与服务”下选择项目及项目下的游戏。
2. 左侧菜单选择“构建 > 游戏服务”，在“账号方案接入回调地址配置”配置开发者服务器地址，回调地址要求支持HTTPS协议，且具有合法商用证书，用于华为游戏服务器在发生关键事件时向该地址发送事件通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/iNUbu29RTw-NFSi9k80Dbg/zh-cn_image_0000002812746034.png?HW-CC-KV=V1&HW-CC-Date=20261225T000029Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEDF9912CF3302CFDED38132C2F5A95946DA917450480F0805B9A9EEC2D4EF96)
