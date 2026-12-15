---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:00ff194bb81309b7e90b7d61ff26d896c3f6fc06491eba8049b9752995a33823
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/YLImdbKQQ4qr7s6P5PQxYw/zh-cn_image_0000002805986846.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=71D85C18BB5F8C50FBB0FF84A9A8B1F07B157A33DA94CBD0FF55B22DC07E98FD)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/1TbfR4ocREm8HVK7up0Ztg/zh-cn_image_0000002834466529.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A951FE7E636226754E602AE373163B0A59208C628BFD2C942983BAEEB6A4AF2)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../service/intents-schema-0000001901962713.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/FqxpauPLTj-aG3LLJWNuRw/zh-cn_image_0000002806146778.png?HW-CC-KV=V1&HW-CC-Date=20261215T145828Z&HW-CC-Expire=31536000000&HW-CC-Sign=918240615D521F46826C39DB50A8F93B7E7D34BB199A72E8308E76D4854C4179)
