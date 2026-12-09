---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-peak-dynamic-memory-usage-0417
title: 动态内存峰值占用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 动态内存峰值占用
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:20+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0c347b75c610deb59bda41bc14c7b0c1f617efbe9e0ea729071828fbca7d28c6
---

## 规则详情

应用/元服务完成操作后，各类应用在后台的内存占用峰值应≤1300MB；应用完成操作后切换到后台，静置3min以后采集内存占用。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --mem <进程pid>命令，获取如图Pss字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/OKrTJp61RKm2O5KjNlTejA/zh-cn_image_0000002792863758.png?HW-CC-KV=V1&HW-CC-Date=20261209T043920Z&HW-CC-Expire=31536000000&HW-CC-Sign=9483AE6DB5AFEE16F948B7FCBFB661844972C2B1770D03313CFC6CB9DA45C395)

## 计算逻辑

执行多轮测试，取最大Pss值为内存占用峰值，内存占用须小于1300MB。
