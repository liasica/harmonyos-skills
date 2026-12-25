---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:49+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:f6b0c216027ec3b8ada03f238eddff4ac3f0bdeda49e8ca89ea55339d16f9828
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/7eJa9PLYRLOtstxSwqdCnw/zh-cn_image_0000002812586460.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=46902BB0B24EDB1D8A42A973AF3D4AB9BDD544F0EFAE4741DFC369553F5287FC)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/k-N3POnKQAqNRIoNa7G54w/zh-cn_image_0000002812746466.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A459A512DC313C4BDC4C1D38C2BF81C01F896140ED975C6FC036991D6D6B20F)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../doccenter-celia/intents-schema-0000002762846649.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/3iVD9GAUQuCJElE4CklWPA/zh-cn_image_0000002840746307.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C0D803B8AE62B8125F55D93CC9D2381FA588E64ECEE5F0EF87ACC98C13DC34)
