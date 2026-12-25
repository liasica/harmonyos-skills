---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-habit-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 习惯推荐方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:49+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:d1e9c6e59962da938c6997ecbaa60493e710251d9dfc3b871ff377ab37c8a829
---

## 典型场景

当前习惯推荐可在小艺建议入口分发，在不同垂域中，填充功能详细参数或内容的逻辑不同，主要典型场景可分为常用接续、常用复访、常用推新三类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/jjEXTBRHTU-mfam-2drF8g/zh-cn_image_0000002812586456.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=119A33613D9A9CA58D9C1A175F8F038541B3B726C181EFD1589EC1885A58504E)

以常看视频续播为例，系统预测当前用户使用华为视频的播放视频功能概率较高，会选择用户最近观看且还没看完的视频内容来补充功能细节，在小艺建议中以模板卡形式推荐展示，用户点击卡片后，实现一步跳转进应用的视频播放页。

## 卡片展示效果

意图框架提供各垂域习惯推荐在小艺建议中展示使用的标准模板卡片，开发者无需开发展示卡片。在展示模板上，会展示应用/元服务名称与logo和内容必要信息，比如音乐名、音乐图片，这类参数需要开发者共享到系统。

以下为播放歌曲-习惯推荐的卡片示例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/TKDPvofZSUC6KsqgzIurPw/zh-cn_image_0000002812746462.png?HW-CC-KV=V1&HW-CC-Date=20261225T000049Z&HW-CC-Expire=31536000000&HW-CC-Sign=C50252436213E423043482FD0794AD71A610DF064E6C005D3AE28673CC266E90)
