---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gestures-share-open
title: 打开设备侧隔空传送开关
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 隔空传送 > 打开设备侧隔空传送开关
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:52+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:1d7b79dca11872666281ea19fdd3a3a4b1cebffc7b8ff09681595f6d0191dcd6
---

使用隔空传送功能前，需要先打开隔空传送开关。

开启路径：设置 > 系统 > 快捷启动和手势 > 隔空传送。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/OIcXwN-ASuqQBzhm0OefwQ/zh-cn_image_0000002810365192.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=919E1E9482B1256B0F46833B0083D50F1A78B1893A2D3BC951151C7E1363C769)

## 隔空传送与隔空截屏的联动

隔空传送与隔空截屏使用相同的手势触发，开关是否开启影响如下：

| 隔空传送开启 | 隔空传送关闭 |
| --- | --- |
| 隔空截屏开启：图库场景传输原图；其他场景传送截屏。  隔空截屏关闭：图库场景传送原图；其他场景无截屏，不传送。 | 隔空截屏开启：仅截屏，不传送。  隔空截屏关闭：无截屏，不传送。 |

当隔空传送和隔空截屏开关同时开启，且当前界面已注册隔空传送事件时，用户抓取握拳会同时触发隔空传送和隔空截屏，此时隔空传送的卡片下方同步出现保存截屏的提示（首次默认不保存）。

用户可手动勾选“保存截屏至本机”，则传送的同时截屏图片会被保存至图库。系统会记录本次选择结果，并作为下次操作的默认值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/PbBPlLTnQQ683OaZtsNLpg/zh-cn_image_0000002838525091.png?HW-CC-KV=V1&HW-CC-Date=20261218T232852Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4844CA19B5BC9FB3745E99CDBB35866D5FF84E44070396669015CACE8DE534E)
