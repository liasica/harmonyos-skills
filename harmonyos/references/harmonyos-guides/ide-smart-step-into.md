---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smart-step-into
title: 智能步入
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 智能步入
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:3723b464a5cb07af8cb0de47196250f9a99a8547325d7768a4b5036de090bb91
---

进行C++调试时，当前代码行有多个函数调用时，开发者可以使用Smart Step Into功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/xXjhG-tKRBGsH_hUNoQzgw/zh-cn_image_0000002821822455.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=729CD6297EEE05840E472190B4C946809F1DF7DA47C9473EF43CF870642791ED)直接Step Into到其中某一个函数的实现中。

## 操作步骤

通过点击调试窗口“entry-Native”调试器下的Debugger窗格中的按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/FTwHhcWpS_unsvJXQxtEDg/zh-cn_image_0000002793022516.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DA5F0919EB97EDD58912B4FC1C31B999EA7FDCD97E5AE9737733BE33C1FD641)（或使用快捷键**Shift+F7**）触发Smart Step Into功能后，DevEco Studio会将当前代码中可以进行跳转的函数进行高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/Ldg3yRjNScexALU5DZrWGw/zh-cn_image_0000002793022520.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E1FB5080AEB083F7E95A2C337D55BB58EB26B673A77212B6BC94E7E32B63A01 "单击放大")

开发者点击需要跳转的函数，程序会运行到目标函数的实现内。

**说明** 

已经执行完毕的函数不会高亮显示。
