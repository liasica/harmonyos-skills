---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-smart-step-into
title: 智能步入
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 智能步入
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:35fd914e69629aaa815596d90ee38a9e947e09fdfa6497814e1dab9eea1cf419
---

进行C++调试时，当前代码行有多个函数调用时，开发者可以使用Smart Step Into功能![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/El0w6_TjSZSoTXenPH5JUg/zh-cn_image_0000002821822455.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EA2230C925953F1A7916380DBAD5873BEED973F3CB2F437AB0A330509FA5E50)直接Step Into到其中某一个函数的实现中。

## 操作步骤

通过点击调试窗口“entry-Native”调试器下的Debugger窗格中的按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/sHjXsY8_ROWInokrTMZp3w/zh-cn_image_0000002793022516.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=09ACE183C6506213F35F8ED0E820952E99BAF88A3742ADD4A2EEFB07810D572B)（或使用快捷键**Shift+F7**）触发Smart Step Into功能后，DevEco Studio会将当前代码中可以进行跳转的函数进行高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/JqrSUZEGTKeJaOLv_4XC6w/zh-cn_image_0000002793022520.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=0394A4E8B9332BB2070A346818C6D93C5174CCEE3E344D38F646CB0A930CAD7B "点击放大")

开发者点击需要跳转的函数，程序会运行到目标函数的实现内。

**说明** 

已经执行完毕的函数不会高亮显示。
