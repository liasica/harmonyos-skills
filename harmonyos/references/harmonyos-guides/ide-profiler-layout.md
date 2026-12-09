---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-layout
title: 界面布局
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > DevEco Profiler调优工具简介 > 界面布局
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:23+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c522f84fd7cf9aa5d8ba0f3e7852c5d1a481c8a07a166c3d7e1786fb3f275c43
---

您可以通过如下三种方式打开Profiler：

**说明** 

* DevEco Profiler工具支持[使用USB连接方式](ide-run-device.md#section171436512424)或[使用无线连接方式](ide-run-device.md#section9315596477)的真机设备进行调优分析，不支持模拟器调优。
* macOS 12及以上系统版本支持使用DevEco Profiler工具。

* 在DevEco Studio顶部菜单栏中选择“View -> Tool Windows -> Profiler”。
* 在DevEco Studio底部/左侧的工具栏中单击“Profiler”。
* 使用“Ctrl+Shift+A”（macOS中为双击“Shift”）打开搜索功能，搜索“Profiler”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/7c53LRgSQ0CFqnPPwb5UrA/zh-cn_image_0000002821743475.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE9E318D6CDE4B80E81A345276D06CD498CF9659CACFB67A974CDFE0A5E2C5E2 "单击放大")

DevEco Profiler工具的界面分为两大区域：

①[会话区](ide-profiler-session.md)：负责调优会话的管理。会话区提供了性能实时监控工具Realtime Monitor来帮助开发者先明确问题场景，完成问题的发现和初步定界。开发者可以在会话区选择待调优的设备、应用及当前应用进程，当前已创建的调优分析任务将在下方以列表的形式展示。

每个会话是一份独立完整的性能数据单位，是由开发者通过一次录制得到的，同一个会话中的各种数据经过工具的处理可以互相关联，而不同会话间的数据，由于来自不同时间段的录制，不会具备关联关系。实时监控本质上也是一种会话，是由实时监控这个场景模板创建的。录制会话时需要注意，确保场景复现完整后再结束该次会话的录制。

同时会话区提供Frame、Launch等一系列场景化分析任务类型，帮助开发者有针对性的采集并展示更多更详细的数据，这些数据将会还原对应场景下的应用运行状况。

②[数据区](ide-profiler-data.md)：负责性能数据的可视化呈现。包含工具控制栏、时间轴、泳道区域、详情区域，通过不同泳道展示，直观展示调优详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/IcBn28emSTe4_VgKHg-grQ/zh-cn_image_0000002793023532.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=909A396990717E37357BE528D9D6B7BD7B3BF9E829EA6B137EB8AAA81AB72011 "单击放大")
