---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-event-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 事件推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:16+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:b0af7565228f773b0b70bec4871cf4dbc8a72aff47012815710e6d7283fc35fc
---

## 典型场景

**事件推荐典型场景包括：**

* 关注提醒事件（购物车降价、加追更新）
* 订单履行提醒事件（门票、机票、打车、外卖、挂号）
* 核销转化事件（会员、优惠券、话费余额）

各垂域也可根据垂域的实际情况定义具体的事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/_2V6ad3dQqKbMyidl3d6AQ/zh-cn_image_0000002815579442.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF2D9EF8B2BBBAD7EDCD4DF119C5D95E252B8EE3F9A5E733AE5EBF81DA688EF)

以电影开场提醒为例，用户在应用/元服务中购买了电影票，在电影开场前半小时（具体生效时间将根据具体垂域的情况和用户最佳体验确定），用户可在小艺建议入口看到电影取票提醒的卡片，点击卡片可跳转到应用/元服务的订单详情页，用户可在该页面完成电影取票。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/H2tErhKURf2whL6-gsb2uw/zh-cn_image_0000002843859185.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4981CF9B609CEBD759A6F0554E23283BAA8B70D304F651C367BB9FE92340C30)

## 卡片展示效果

意图框架将提供系统标准的事件模板卡片，无需开发者开发，开发者只需按照具体垂域事件的[意图Schema](../doccenter-celia/intents-schema-0000002762846649.md)将事件推送至智慧分发平台服务器即可。各垂域事件卡片样式的示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/brAmUcpkTUOwyBSq3NI5Xw/zh-cn_image_0000002843779205.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3A2AAD6FA5D0AB05EF31427F0B7187A71251CFFE8604D6EECF4641CEFFDA32A)
