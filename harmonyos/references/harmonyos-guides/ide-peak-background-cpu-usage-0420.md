---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-peak-background-cpu-usage-0420
title: 后台CPU占用峰值
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 开发自测试 > 应用与元服务体检 > 附录 > 体检规则 > 后台CPU占用峰值
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:39+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6c5fed2266721299c71b63386462b3e2fd99bdfabe9cbf4e98517ff8214eeadc
---

## 规则详情

应用/元服务后台CPU占用峰值：应用/元服务切换到后台等待3min后，开始采集3min内CPU Load < 5%。

## 检测逻辑

1. 执行hdc shell。
2. 执行hidumper --cpuusage <进程pid>命令，获取总的CPU使用率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/40PpQf4qQEq8i2-2nA9p7w/zh-cn_image_0000002793023214.png?HW-CC-KV=V1&HW-CC-Date=20261230T011639Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CA86A463895F0F4DFBA41602684124BDA46DFE93AF2437C623A13AED006329E)

## 计算逻辑

执行多轮测试，取最大值为CPU占用峰值，CPU占用率须小于5%。
