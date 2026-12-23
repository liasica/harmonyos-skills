---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-peak-foreground-memory-usage-0418
title: 前台场景内存峰值占用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 前台场景内存峰值占用
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:3b369c2978e353a50f9595fd4515e40eb72de62cb8b903b5978186c0c1d704da
---

## 规则详情

应用/元服务前台场景峰值内存占用：应用在前台且亮屏使用过程的内存占用应≤1500MB。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/swhhcMJpTJGcIDr-x6hDpQ/zh-cn_image_0000002810591034.png?HW-CC-KV=V1&HW-CC-Date=20261223T001546Z&HW-CC-Expire=31536000000&HW-CC-Sign=94E23B72A38085DBF438FE0BADAAA18BE6A2C9D27B33119DFB9DD372D0BE1AE3)

## 计算逻辑

执行多轮测试，取最大Pss值为占用峰值，内存占用小于1500MB。
