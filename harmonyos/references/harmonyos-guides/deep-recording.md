---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording
title: 性能问题定位：深度录制
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 使用Profiler进行性能调优 > 性能问题定位：深度录制
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:52+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7c4c016ef337e400e381d5c254ae63774ac0e43b64cd3602a8e7fbb627eccfbc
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/HKryWNRrTfyxWLU2hTvaWQ/zh-cn_image_0000002821742731.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=F274D3DEDEA9829E27991A9E39AF58FA4FFC9B0C6D308A831C8BCB34008D60D3)：在设备列表中选择设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/muIHDuWlT9CmbnqJK50BuA/zh-cn_image_0000002792862824.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=480AAF29C76A5C59BF45117A0B3A0574F876B57E022171F1F41B8EC33208A3D9)：在进程列表中选择要调测的应用（可以是正在运行的应用，也可以是已安装但未启动的应用）。从26.0.0版本开始，支持将前台应用展示在进程列表中Running Applications的最上方。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ysyg9lLQSXy5ZQgbAeVqPQ/zh-cn_image_0000002821742737.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=A93CE8FC3A085E95692397C01D3205C585B6FCE25ADED12F6C3817454984CD7A)：在主界面的新建任务区域，单击要创建的场景调优分析任务类型，并单击“Create Session”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Q9T3JbkmRtuDOmA_t_O8aw/zh-cn_image_0000002821742739.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA40B4782368EEE9282C50362338246C3CB0681B5CB8514E7783F6AA8485E75A "单击放大")
2. 配置并确认会话环境。在录制详情区域![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/sdJPyaRqQICI11CSbNkM6A/zh-cn_image_0000002793022794.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BA4C3FE3B25BDB85878DBCA25896C0C7145AB94C44B652A14A12E926B1B6553)，工具控制栏上有很多小图标，鼠标放上去会有一些功能提示，可以添加一些录制选项，各泳道区域也有下拉框选项，下拉选择不同的设置可以调整录制功能。具体请参考[数据区](ide-profiler-data.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/Z7eNOGYMQuiakCcDaMXwIw/zh-cn_image_0000002792862840.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C25AB4465F0BF5D358CB5C144A2AB4C77B0E5130DAF4696EFA747C7A1B32B9DB)
3. 启动录制，复现性能劣化场景。

   单击任务窗口左上角的 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/foWAD1rvTXGFbLzNobL3dQ/zh-cn_image_0000002792862826.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B4769BDBC6D2D162FA3BBB9964032530D716258280EB70E988995AB26D01468)或左侧的任务列表中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/4I5RvJqqRHmwRrZoO3ahGA/zh-cn_image_0000002821822737.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1A8F36CB98AF5C1F4A97A418A3E659CF8439B134DD6462EA0B857D3B578883A)，启动录制。在调优设备操作APP，执行要验证的操作，等待任务状态由“initializing”变为“recording”。录制过程中整个DevEco Profiler不能再点击其他的模板进行操作，如果想录制其他模板可以结束本次录制重新选择其他模板开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Uis0XIcYTC2yvqd4wue-Eg/zh-cn_image_0000002821822745.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=628689376C4C2D059C9927F7F867C8C4F2950C35BC5086BEEB54D64782D2CED1 "单击放大")
4. 性能劣化场景完成，停止录制。

   单击停止按钮 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/3kBSnFqgSva0xvrQkadeAw/zh-cn_image_0000002793022804.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CD579CB1E29E3B8BC2A4D1C920AFE9D7A28DABA971C2D4B40D74E9DE24672CC)，进入数据解析阶段，泳道任务状态由“analyzing”变为“rendering”时解析结束，右侧调优详情区域显示具体调优内容。解析过程可能包含大量的数据，请耐心等待解析完成。

   **说明** 

   若录制结束后，ArkTS Callstack、Callstack、All Heap & Anonymous VM、All Heap、All Anonymous VM、ArkTS Allocation等泳道显示No Data，在泳道名称处可将光标悬浮于三角告警图标处，查看泳道报错的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/lWjrlWRYQr6Zkoa1rLDjHg/zh-cn_image_0000002821822747.png?HW-CC-KV=V1&HW-CC-Date=20261210T084752Z&HW-CC-Expire=31536000000&HW-CC-Sign=45E215A5C80231B311CC78F46048D86DB958A5DC85405109F2FF764EF0A0C85B "单击放大")
