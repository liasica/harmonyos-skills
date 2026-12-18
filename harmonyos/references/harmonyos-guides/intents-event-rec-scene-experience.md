---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-19T07:29:00+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:8098c9bc1bb07cb2ff5b5a6894d6cb0555d87a3725cfff668cd8ec8ce01cd772
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/T0kM68i0Tr2r9UyBYvK_lw/zh-cn_image_0000002838525213.png?HW-CC-KV=V1&HW-CC-Date=20261218T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB64608A2C3707658A191469096E41E84BB17358F823A5DCE128F56FEB1E193)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/0CvIfvRBRLepRwTlsQF8dA/zh-cn_image_0000002810525310.png?HW-CC-KV=V1&HW-CC-Date=20261218T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=45DA9A5ADD8884CA940DE0FA2222B8E9DCE226C199C08530582FC04F554F29D4)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../doccenter-celia/intents-schema-0000002762846649.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/4HISOxDzQCyCnilCj2Tx1A/zh-cn_image_0000002838485243.png?HW-CC-KV=V1&HW-CC-Date=20261218T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D69AA6F7239BF0748C97874CBC93DAA8723038F29AE99BA1B3BC72E12D44690)
