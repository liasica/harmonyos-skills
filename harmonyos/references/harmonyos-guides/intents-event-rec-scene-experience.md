---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:00+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:da586378f277cd01db45b08b4fa65a7dbd7dbf8c7c26344b8f632f503bc1048d
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/gZ18FN2vQ7iskvWHau1SMQ/zh-cn_image_0000002829748373.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D0B78312B5C4B2A931E62A65DC69A6B24E3D7AF430F5153EB01C04A7E48B98)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/XYf6wwKET9S8w2xql1lbzg/zh-cn_image_0000002801308518.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E14BF6AF0D31DE74CA1A05C47E0FE0F0AF6EDB45B8F35BAB2B6BC28F727B70)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../service/intents-schema-0000001901962713.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/4x04k7lTTWuABvl2H1wbng/zh-cn_image_0000002801148576.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CFE7884221EA419EA9EC641F680DD8DF7A90F508AC8BA7B3FAAD102C22C925D)
