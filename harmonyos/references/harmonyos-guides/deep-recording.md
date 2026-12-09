---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording
title: 性能问题定位：深度录制
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定位：深度录制
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:24+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1404975f64ef1889d7ab339ccfa3154f443d5966dad9abf5cda18def8bbc3ca5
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/MMW_4mOsRieFsxJchrlvnw/zh-cn_image_0000002821742731.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D89256C0D619049B73162B42FF872E209360189FC8118EE52D42AF1724018A)：在设备列表中选择设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/YJKNDkwVT3uI2HOxoUFsAA/zh-cn_image_0000002792862824.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF12756FABAA3FEDDD22A1DC507FC10CB474184D7D909223DFDE995C111A53E4)：在进程列表中选择要调测的应用（可以是正在运行的应用，也可以是已安装但未启动的应用）。从26.0.0版本开始，支持将前台应用展示在进程列表中Running Applications的最上方。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ujwSdh0WS_-L91TEdHx40A/zh-cn_image_0000002821742737.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=53A7B6EDA884B89929514F88C3399AD159ED4BA8A477810B5D20DAA21AD57E23)：在主界面的新建任务区域，单击要创建的场景调优分析任务类型，并单击“Create Session”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/qn3RzQ0JSrWPepj5XfkpnQ/zh-cn_image_0000002821742739.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=81AB9CDEC2A57793B3BD3BFBCF294286F1BD4F62F0509B016381709DA2453130 "单击放大")
2. 配置并确认会话环境。在录制详情区域![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/4AeAcePlS6OllnnLYba0PA/zh-cn_image_0000002793022794.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF7E5450E0E08B66B108974E171B330C8A496ED39E468CB78D7A506D35566F28)，工具控制栏上有很多小图标，鼠标放上去会有一些功能提示，可以添加一些录制选项，各泳道区域也有下拉框选项，下拉选择不同的设置可以调整录制功能。具体请参考[数据区](ide-profiler-data.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/GZXtklfoTMSCwrAoilEENQ/zh-cn_image_0000002792862840.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA74E1C961B020BD8384D88D969E13BBE8939B2D374F53D27D473DA226F8EE5)
3. 启动录制，复现性能劣化场景。

   单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ShmLnEybTKC9TyLzDO0e3Q/zh-cn_image_0000002792862826.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3C3A0D2A9E2D77CDF04ABE3886522C891B840BDAA011283C0E391A8684FA2C)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/Y2vUFWS8TK6-o8QSDCzq6g/zh-cn_image_0000002821822737.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=04AB4F7AC8DFD7F9A28B78194E7BB33F6A59F44C5F89B810588C561030FDA9C3)，启动录制。在调优设备操作APP，执行要验证的操作，等待任务状态由“initializing”变为“recording”。录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/wFWqP6yqSIy3tAhk56bFTA/zh-cn_image_0000002821822745.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=454F6A8A41FCA308F7480FD17106B4C94525002679AAE79DA7C8B338C3A85151 "单击放大")
4. 性能劣化场景完成，停止录制。

   单击停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/6GBN3ZD4TlCrRld9-ZKIDA/zh-cn_image_0000002793022804.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A85C828D32331E1804E5F2AFBDB4785CDF2C3A4C0AE046DB9B4951139EC7824)，进入数据解析阶段，泳道任务状态由“analyzing”变为“rendering”时解析结束，右侧调优详情区域显示具体调优内容。解析过程可能包含大量的数据，请耐心等待解析完成。

   **说明** 

   若录制结束后，ArkTS Callstack、Callstack、All Heap & Anonymous VM、All Heap、All Anonymous VM、ArkTS Allocation等泳道显示No Data，在泳道名称处可将光标悬浮于三角告警图标处，查看泳道报错的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/-slWsGvDR8WkoNfNZjV6mA/zh-cn_image_0000002821822747.png?HW-CC-KV=V1&HW-CC-Date=20261209T043924Z&HW-CC-Expire=31536000000&HW-CC-Sign=312AF8E25B831A01A3EB424C5D92F0AE97404CC67C21C9EFA93805795D83948B "单击放大")
