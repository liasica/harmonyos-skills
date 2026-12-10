---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-deep-recording
title: 性能问题定位：深度录制
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定位：深度录制
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0ad86b4c61164c6ea26db07a7fc7cea78268f3f79d9ddf665b51ca2402fc468c
---

## 功能介绍

开发者可针对不同的性能问题场景选择不同模式的分析任务，对应用/元服务进行深度分析。当前支持以下调优场景：

* Allocation：主要用于应用/元服务内存资源占用情况的分析，可深度采集内存相关数据，直观呈现不同分类的内存趋势，提供内存实例分配的调用栈记录，深入分析内存问题。
* Time：主要用于改进函数执行效率的分析，深度录制函数调用栈及每帧耗时等相关运行数据，并完整展现ArkTS到Native的跨语言调用栈，支撑Native API典型问题分析。
* Frame：主要用于深度分析应用/元服务的卡顿丢帧原因。

## 启动深度录制

可以通过实时监控（Realtime Monitor）检测各项资源使用情况，识别并界定潜在的性能瓶颈及热点区域后启动深度录制；也可以直接启动深度录制。

1. [使用USB连接方式](ide-hmos-run-device.md)完成设备连接，并启动您想要监测的应用。
2. 通过如下两种方式打开Profiler：

   方式一：在鸿蒙电脑DevEco Studio图标上右键，选择**调优**，打开DevEco Profiler。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/2w8J28pESESiJY8TrRxaPw/zh-cn_image_0000002827191213.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=985CD73F078BE13BACFB12FC6B685B7776AD2A80366C205DDFC70B9E56A74B9D "单击放大")

   方式二：打开DevEco Studio后，在菜单栏点击**运行** > **调优**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/5aZskLs9RAi7FbaNwHcqQA/zh-cn_image_0000002798591372.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FE78F149BA3A7B66428743B46F49EA172036154122E0B4B2E6CAA92038A4F82 "单击放大")
3. 选择待调优的设备、应用或进程，以及选择实时监控的模板后，点击右下角**立即开始**录制，或点击**打开文件**，导入历史数据。

   录制时若设备不止有一个主进程，还存在Extension或者Render进程，那么您需要再手动选择一个您想要监控的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VN_r9Ww6QgWONM6nr1rp_A/zh-cn_image_0000002827031265.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4F949A8430631637FA3A384583DE379D1E4A095951EBE5BF40DFA7878C5DA54 "单击放大")
4. 配置并确认会话环境，录制前单击任务区域启动录制按钮右侧下拉三角可以配置录制参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/h5NHKGM3Sv6mhTMbdNusAw/zh-cn_image_0000002798751290.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F92D2D07C5D54071EB7CBADD4AA9F7C4BA6756A263FAEC80D41E22C827F48538 "单击放大")
5. 启动录制，复现性能劣化场景。

   单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Gb7_DoX2Q_Cy_kwI6NNMSw/zh-cn_image_0000002798751286.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E887905EA92917A19D7F8A35000E48F5EC54DA4FF7095D9A6419481EE0C36CAA)按钮启动录制，等待任务状态由**初始化**变为**录制中**，在调优设备上操作应用，执行要验证的操作，复现设备性能问题。

   录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板，可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/v3loEKsgQgCikxNq4XfhcA/zh-cn_image_0000002798591374.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FB21DD1E7F960A5851E180ED2AA7F1B96AC4699992879C3B30DB21B50226238 "单击放大")
6. 录制场景结束，停止录制。

   单击该任务的停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/EWQ8xAFlQNCgWkqnMqjWaA/zh-cn_image_0000002827031267.png?HW-CC-KV=V1&HW-CC-Date=20261210T084806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1768576745E2A0259C4DE18EE85B1B60F58966B2843942267F0B31E6713824E)，进入数据解析阶段，所有泳道任务状态由**录制中**变为**解析****中**，解析结束后右侧区域会显示具体调优内容。解析过程可能包含大量的数据，需要等待一段时间，请耐心等待解析完成。
