---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording
title: 性能问题定位：深度录制
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定位：深度录制
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:a68bf7ed0e1bc80932898ac3513c1e999d5c0c71ca7150f210ab6ea227139401
---

## 功能介绍

开发者可针对不同的性能问题场景选择不同模式的分析任务，对应用/元服务进行深度分析。当前支持以下调优场景：

* Frame：主要用于深度分析应用/元服务的卡顿丢帧原因。
* Launch：主要用于分析应用/元服务的启动耗时，分析启动周期各阶段的耗时情况、核心线程的运行情况等，协助开发者识别启动瓶颈。
* Snapshot：支持多次拍摄ArkTS堆内存快照，分析单个内存快照或多个内存快照之间的差异，定位ArkTS的内存问题。
* Allocation：主要用于应用/元服务内存资源占用情况的分析，可深度采集内存相关数据，直观呈现不同分类的内存趋势，提供内存实例分配的调用栈记录，深入分析内存问题。
* ArkUI：主要用于定位由于组件耗时、页面布局、状态变量更新导致的卡顿问题。
* ComMemory：主要用于定位UI组件内存占用情况。
* Energy：主要用于应用/元服务的能耗异常分析。
* ArkWeb：主要用于定位web应用加载和丢帧问题。
* Network：主要用于定位http协议栈网络信息诊断，用于网络请求分段耗时分析。
* Concurrency：主要用于显示并行并发应用的实际运行情况，用于帮助优化并行并发代码。
* GPU：主要识别GPU利用率低以及执行图形和计算工作负载性能瓶颈的根本原因。
* Time：主要用于改进函数执行效率的分析，深度录制函数调用栈及每帧耗时等相关运行数据，并完整展现ArkTS到Native的跨语言调用栈，支撑Native API典型问题分析。
* CPU：通过深度采集CPU内核相关数据，直观地呈现出当前选择调优应用/元服务进程的CPU使用率、CPU各核心时间片调度信息、CPU各核心频率信息、CPU各核心使用率信息、系统各进程的CPU使用情况、线程状态及Trace信息等。
* FileSystem：可以结合应用逻辑IO和物理IO的读写耗时、整机（设备上所有应用）逻辑IO和物理IO的读写耗时等情况，定位IO耗时问题。

## 启动深度录制

1. [打开DevEco Profiler](ide-profiler-layout.md)，选择场景模板，创建会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/LfEQF4wGR8evvEoK-Bb5Xg/zh-cn_image_0000002821742731.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA13FCB5DBD791F6ECC21CAFDC470D95F9098E7CD344A7B1BE4C9B08829F1A4)：在设备列表中选择设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/MK_DjHoWTjabwPLpmHjwgw/zh-cn_image_0000002792862824.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30AC72766C66FE24C047EEBD39E0B6E8B047C1DBC8504F60007B4BB90E167FB)：在进程列表中选择要调测的应用（可以是正在运行的应用，也可以是已安装但未启动的应用）。从26.0.0版本开始，支持将前台应用展示在进程列表中Running Applications的最上方。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/6xIcmS1FRUiKDw0sU1uifw/zh-cn_image_0000002821742737.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D375308B07A2B2EFD0B4F997E801300E95171F5DC0214F8523BB53160B59BC7)：在主界面的新建任务区域，单击要创建的场景调优分析任务类型，并单击“Create Session”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/RwUM2ynPQ6yfK7icbByb-A/zh-cn_image_0000002821742739.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEE67F95867C4AEF234543169CF86D7CE5C1F7746C433A9E9C7BF6EAD1179B6D "单击放大")
2. 配置并确认会话环境。在录制详情区域![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/5Bl8BEDKTs-Vhgbt7HzT5w/zh-cn_image_0000002793022794.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFC9D9E041F9A0652BDE864E28C32F74B1433B610CFD74D0D1B87E81D38B8E19)，工具控制栏上有很多小图标，鼠标放上去会有一些功能提示，可以添加一些录制选项，各泳道区域也有下拉框选项，下拉选择不同的设置可以调整录制功能。具体请参考[数据区](ide-profiler-data.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/QhSoUJ_7TUmWAR2yw8eF2A/zh-cn_image_0000002792862840.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC08792B9D229377F1468B9CE62C61C5A72B821AA86DB6E2F14D481F709FE67A)
3. 启动录制，复现性能劣化场景。

   单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/9hT5YmypRV6wBq34p7iSiA/zh-cn_image_0000002792862826.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=74DD38107C78EFD35959DB10E280DA34A9C06A727AB4F4DC6B7F48C674D9E7DC)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/6q6qPlgVROOACCv1MWoMzQ/zh-cn_image_0000002821822737.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E52439CD944A79EBAA2EEA9BA5DCC703066D4A54B2354A3D173180DC6F9290)，启动录制。在调优设备操作APP，执行要验证的操作，等待任务状态由“initializing”变为“recording”。录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/kLuBpNBBSWuw5m1X3sPBaQ/zh-cn_image_0000002821822745.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D47B56F2B16C55241555A12FC1DC4704040BFB91DF5FFD5494ED17E5C555FBF "单击放大")
4. 性能劣化场景完成，停止录制。

   单击停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/WUhBBhMdRP-HDxuGuScsEA/zh-cn_image_0000002793022804.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7CB08F31CCE5D0961E621E3BCB66EC6F9170FF7745DF65467FB51D1478F089B)，进入数据解析阶段，泳道任务状态由“analyzing”变为“rendering”时解析结束，右侧调优详情区域显示具体调优内容。解析过程可能包含大量的数据，请耐心等待解析完成。

   **说明** 

   若录制结束后，ArkTS Callstack、Callstack、All Heap & Anonymous VM、All Heap、All Anonymous VM、ArkTS Allocation等泳道显示No Data，在泳道名称处可将光标悬浮于三角告警图标处，查看泳道报错的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/hAzGZi_7TgGN86mQyq3sgQ/zh-cn_image_0000002821822747.png?HW-CC-KV=V1&HW-CC-Date=20261217T232737Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C6819D824FCA84E0A66B3C74C9C5FDB0213B09F3EDFB7561B407E70D94FC1C1 "单击放大")
