---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-parallel-stacks
title: 堆栈可视化
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 堆栈可视化
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:94fa5d6e9207d78efb4663442fe531297bf6cae56db3546702ec6644b4bc60fa
---

在native调试窗口中，点击**Layout Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/qE05TQfCSK2Go8Pyzr6p5A/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDEB014DF33E2C509E6B453FA14F6B031BA012ABEC5FE25FF742264F3FA2C1CC)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/jAG6k2BmQ3ahwpvqJNZXrw/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FC48981CFDA6776F392F6168B48CE523425A59628CF614AEB70EAE9650E106C)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/mfC3WmufSfGopmdfoPjjeA/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5A5A97DFBB2D523B717CD410494B98A0F4A86A22E8DACFF0332D288BDFD262E)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/JqgTwAuFRs2VKGn2mEU0JQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261201T092117Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F5F3AD4AA873BB8AF44DC3942E2565DB06AC90D513B8E97A33AEB9D6277541)
