---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-search-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 本地搜索方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:17+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:e327b8e7bccd22916d62700b0a319391dd1254be145649cc1c10e53677dd128a
---

## 典型场景

**功能搜索：** 开发者将应用内的功能接入Intents Kit后，在小艺搜索入口，搜索对应功能名或者应用名，可以将应用内功能直接搜出，比如视频应用接入“会员中心”功能后，用户可通过搜索应用名或功能名搜出具体功能，点击后直接拉起应用中的功能页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/vB3pVflPTjePjpo5H1hL1g/zh-cn_image_0000002815739436.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=D509F682705BEBF1A8363E8C2867330C5EF251282BBD758BBEB27E3801E3BF53)

**内容搜索：** 以音乐为例，当用户在使用应用时，应用可以将音乐数据通过端侧API共享到意图框架，这里的音乐数据可以是用户收听过的歌曲，或是应用预测用户感兴趣的歌曲，那么后续用户在小艺搜索入口中搜索歌名时，系统将会在应用共享数据中检索对应内容，并使用模板卡片展示内容结果。当用户点击对应卡片热区时，可以跳转进具体音乐播放页或者后台执行播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/6bXxEQrCRVeEqPegazG53Q/zh-cn_image_0000002815579466.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F340DAE3260381E77D493877E44B3C0E578ADD0F186E0D00A50F15EF18D2A69)

## 卡片展示效果

意图框架提供各垂域在小艺搜索展示使用的标准模板卡片，开发者无需开发展示卡片。

模板卡片包含应用/元服务和内容必要信息，比如歌曲名称、歌曲封面图、歌曲描述，这类参数需要开发者共享到系统。各垂域适用的风格卡片不同，以实际特性场景要求为准。以下为歌曲本地搜索的模板卡样式的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/AloSaoUyR3KvodYuK_1LMw/zh-cn_image_0000002843859209.png?HW-CC-KV=V1&HW-CC-Date=20261226T232917Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CD479919B1647FBF031AD1B3F19604D315884DE13D0D6018BB1BE7EC039530)
