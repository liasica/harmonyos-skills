---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/gestures-share-open
title: 打开设备侧隔空传送开关
breadcrumb: 指南 > 应用服务 > Share Kit（分享服务） > 隔空传送 > 打开设备侧隔空传送开关
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:43+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:ac2f09d5ccc591c0d193e9a3bd1154bfd245299f4daa77cb1948fffcdd23bd94
---

使用隔空传送功能前，需要先打开隔空传送开关。

开启路径：设置 > 系统 > 快捷启动和手势 > 隔空传送。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/fxPPQ8n9Q52yUlELgVOLfg/zh-cn_image_0000002840626193.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A2DD20A1F1EE42375CE543024BD52FDE2A1D4D795094B7D56FD6D25B427FA1)

## 隔空传送与隔空截屏的联动

隔空传送与隔空截屏使用相同的手势触发，开关是否开启影响如下：

| 隔空传送开启 | 隔空传送关闭 |
| --- | --- |
| 隔空截屏开启：图库场景传输原图；其他场景传送截屏。  隔空截屏关闭：图库场景传送原图；其他场景无截屏，不传送。 | 隔空截屏开启：仅截屏，不传送。  隔空截屏关闭：无截屏，不传送。 |

当隔空传送和隔空截屏开关同时开启，且当前界面已注册隔空传送事件时，用户抓取握拳会同时触发隔空传送和隔空截屏，此时隔空传送的卡片下方同步出现保存截屏的提示（首次默认不保存）。

用户可手动勾选“保存截屏至本机”，则传送的同时截屏图片会被保存至图库。系统会记录本次选择结果，并作为下次操作的默认值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/AzztogeyReCPuyUPYkKyIQ/zh-cn_image_0000002812586338.png?HW-CC-KV=V1&HW-CC-Date=20261225T000043Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB16D4A4B64AF89D55C1AC70C0533FEFB151D95547D5A258A3A30795F8B70D4)
