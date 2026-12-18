---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-habit-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 习惯推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:59+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:da32bf3403f4297b9862a37336707f1c6286170cac80c24261f8bc069d4b512f
---

## 典型场景

当前习惯推荐可在小艺建议入口分发，在不同垂域中，填充功能详细参数或内容的逻辑不同，主要典型场景可分为常用接续、常用复访、常用推新三类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/2SYL9lywRcOlQV_8Ojm9Fg/zh-cn_image_0000002838525209.png?HW-CC-KV=V1&HW-CC-Date=20261218T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=4626FF7F1D4D96B6188505DC0A9A6B4D8A5963A354ED5E65827B077F198ED8B8)

以常看视频续播为例，系统预测当前用户使用华为视频的播放视频功能概率较高，会选择用户最近观看且还没看完的视频内容来补充功能细节，在小艺建议中以模板卡形式推荐展示，用户点击卡片后，实现一步跳转进应用的视频播放页。

## 卡片展示效果

意图框架提供各垂域习惯推荐在小艺建议中展示使用的标准模板卡片，开发者无需开发展示卡片。在展示模板上，会展示应用/元服务名称与logo和内容必要信息，比如音乐名、音乐图片，这类参数需要开发者共享到系统。

以下为播放歌曲-习惯推荐的卡片示例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/_BZYVj2RR963B_SGHb-2Aw/zh-cn_image_0000002810525306.png?HW-CC-KV=V1&HW-CC-Date=20261218T232859Z&HW-CC-Expire=31536000000&HW-CC-Sign=02977B79A4E6E97C70BE60ED5CB68658EBF90A6939BCE2C0E94D2B5FD825B0AC)
