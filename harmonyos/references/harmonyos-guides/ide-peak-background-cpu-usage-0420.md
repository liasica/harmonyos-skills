---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-peak-background-cpu-usage-0420
title: 后台CPU占用峰值
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 后台CPU占用峰值
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:20+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d845b45f9d9b005607d4bb2d7078565a244d92954bcb413df08a60684e4aec05
---

## 规则详情

应用/元服务后台CPU占用峰值：应用/元服务切换到后台等待3min后，开始采集3min内CPU Load < 5%。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --cpuusage <进程pid>命令，获取总的CPU使用率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/jP2Qa2fNS7GZr_fIdzZl4w/zh-cn_image_0000002793023214.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=7552B272DA5CA743CA22D4C4CEE25D12352CA9EEA08314C42A58AA373703227C)

## 计算逻辑

执行多轮测试，取最大值为CPU占用峰值，CPU占用率须小于5%。
