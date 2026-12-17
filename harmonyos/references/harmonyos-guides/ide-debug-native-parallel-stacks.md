---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-parallel-stacks
title: 堆栈可视化
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 堆栈可视化
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5dc24dc761ba550bf6e852b823eb076e38c91b88efe3a01f01e67310dc6992f5
---

在native调试窗口中，点击**Layout Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/CJWeSjCoTuOu3Njkay6YDw/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4897331C9C9FFB133AF1C02366A253F2067622850CC9FAF4968514A55676A7B)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/jve6dtmoTqSV1XG4SCN03A/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B39CCE9BBB711CB5B558C4889B4102BF567F8E6FA7AE7F19795F18785181A5)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/VafyjmU3SB6_aU8IctwOLg/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FC9CBBF21D50962E55F5FACC971B6ACBA4CC02E4EAA4951B83F74F42115165A)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/cRzOKE9jTsaWtgdDHtOCzQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=37CAC97A819684C906FB213E54AC155A2BDC2D3667E20EEF19F0E3D0118BACD4)
