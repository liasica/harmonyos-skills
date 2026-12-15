---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-search-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 本地搜索方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:29+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:c94b764225f24a74eac85b77ebf9e03cbc0d9e358ffacdb3e8bf668383001b22
---

## 典型场景

**功能搜索：** 开发者将应用内的功能接入Intents Kit后，在小艺搜索入口，搜索对应功能名或者应用名，可以将应用内功能直接搜出，比如视频应用接入“会员中心”功能后，用户可通过搜索应用名或功能名搜出具体功能，点击后直接拉起应用中的功能页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/wBEIeGQ6QN-4jTMwGpChKw/zh-cn_image_0000002834386561.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD1D8FEF2A4E9110F29DCEF655C3500A0AA544E9E839925413403EA28BB014A)

**内容搜索：** 以音乐为例，当用户在使用应用时，应用可以将音乐数据通过端侧API共享到意图框架，这里的音乐数据可以是用户收听过的歌曲，或是应用预测用户感兴趣的歌曲，那么后续用户在小艺搜索入口中搜索歌名时，系统将会在应用共享数据中检索对应内容，并使用模板卡片展示内容结果。当用户点击对应卡片热区时，可以跳转进具体音乐播放页或者后台执行播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/pQwLSyfBSXCfHuZ9vWAlAw/zh-cn_image_0000002805986872.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CADBEF5700128B752DF0DAC7E3E8892296475A8AD90A0C413D573A2C1EAA629)

## 卡片展示效果

意图框架提供各垂域在小艺搜索展示使用的标准模板卡片，开发者无需开发展示卡片。

模板卡片包含应用/元服务和内容必要信息，比如歌曲名称、歌曲封面图、歌曲描述，这类参数需要开发者共享到系统。各垂域适用的风格卡片不同，以实际特性场景要求为准。以下为歌曲本地搜索的模板卡样式的示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/R7fFOFdBTU-1FoQMWRauEw/zh-cn_image_0000002834466555.png?HW-CC-KV=V1&HW-CC-Date=20261215T145829Z&HW-CC-Expire=31536000000&HW-CC-Sign=285EFB0035E555EF6B8EE3971D5DB3DDAE4C6B7150E20586BCC31684EFA8900D)
