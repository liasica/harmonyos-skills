---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:56+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:2dcfb81718057586d0b7988983b8574d8e421e07f187512b35a8c119b69ede43
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/MB5KVoeTQf6AVxs4UTCvjw/zh-cn_image_0000002826513085.png?HW-CC-KV=V1&HW-CC-Date=20261201T092056Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8817D59C8A31A5C1D1BA3727F5DC9E185D3CA2DCC34A242CE4D4F0F76275302)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/nW4SdkBeQUK1HCSbjfc_gQ/zh-cn_image_0000002798153086.png?HW-CC-KV=V1&HW-CC-Date=20261201T092056Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E733759B043757999055FD0AB3B5C69D3BE8C7D9618BB82571A38CAA101E953)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../service/intents-schema-0000001901962713.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/Uzl5EOOmRkyJg9TmLuimlg/zh-cn_image_0000002797993158.png?HW-CC-KV=V1&HW-CC-Date=20261201T092056Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC346CEADEA5EF3009DA9CA2DF8267DCD331E647D0A754DAD9CC7A8DF5021B2C)
