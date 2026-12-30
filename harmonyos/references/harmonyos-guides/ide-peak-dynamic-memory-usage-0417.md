---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-peak-dynamic-memory-usage-0417
title: 动态内存峰值占用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 动态内存峰值占用
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:39+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:47cb1ec335c8d37bce65e67f4c468e332152cb06852fc37c4f831638e7d2d914
---

## 规则详情

应用/元服务完成操作后，各类应用在后台的内存占用峰值应≤1300MB；应用完成操作后切换到后台，静置3min以后采集内存占用。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/uI0mYViYRLKvfpCRW5jMNA/zh-cn_image_0000002792863758.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C97A7CC1D3E71276CD6C3569F7CA0E61C0E0DEA58967F0F1F4D6993A964B674)

## 计算逻辑

执行多轮测试，取最大Pss值为内存占用峰值，内存占用须小于1300MB。
