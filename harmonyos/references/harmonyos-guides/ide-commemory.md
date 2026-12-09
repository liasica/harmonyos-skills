---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory
title: UI组件内存：ComMemory分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > UI组件内存：ComMemory分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:25+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f97d03a2f8c59b9d8d46b61a22a8b2fa064420e256594cb99b5d3c1766fd040a
---

## 功能介绍

从DevEco Studio 6.1.1 Beta1版本开始，DevEco Profiler新增ComMemory模板，可以分析UI界面各组件内存的分配情况，帮助定位UI组件内存泄漏问题。

ComMemory模板支持的泳道包括：Memory、ArkUI Snapshot、ArkTS Snapshot、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory。本文介绍ArkUI Snapshot泳道，其他泳道的详细信息请参考对应模板内容。

* Memory、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory泳道的介绍请参考[基础内存：Allocation分析](ide-insight-session-allocations.md)。
* ArkTS Snapshot泳道的介绍请参考[内存泄漏：Snapshot分析](ide-insight-session-snapshot.md)。

**说明** 

任务分析前，需创建ComMemory分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看组件树和组件信息

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/DYKbzz48RMyOEBufejWKnQ/zh-cn_image_0000002821822607.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5E1AD06332322B24223195115CEC6FB6C034E52AB49B1C60B58990EA8876619 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/h6JOoRbYS7WM0D4JWkpiyA/zh-cn_image_0000002821742611.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE292CB057572498205505A76EEC0CAC5D334593C64E5E8DF048EA3CD3F7413 "单击放大")
2. 在ArkUI Inspector中查看组件树。26.0.0版本新增Show Free-Node Components。

   默认勾选**Show Component Size**和**Show Free-Node Components**，Show Component Size显示各组件的内存占用情况，Show Free-Node Components显示游离组件（未在组件树上的组件）。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/ITvt3k9CQLik-8pLMGsc0g/zh-cn_image_0000002821822611.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=F35B067A2152CDE48B87BEA5E64C3A2CA83C6F19DBE8C4D16997C148AD880F54 "单击放大")，勾选**Show Recursive Size**，显示各组件为根的子树的内存占用情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/S3GSr2AuTt2-vE7HKvlkGA/zh-cn_image_0000002821742623.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=F922FB4F1821D9C0BB97F2C26D2CF85D8969E08E8DDD71287CDA0A76AF16384C)
3. 在ArkUI Inspector中查看组件的信息。
   * 在ArkUI Inspector的**Memory** >**Statistics**中，查看组件的内存统计信息。
     + Current：当前组件ArkTS内存和Native内存的占用情况。
     + ArkTS：当前组件对应的ArkTS堆快照对象的[Retained Size](ide-snapshot-basic-operations.md#li1323381634912)。
     + Native：当前组件新增占用的Native内存。
     + Subtree：当前组件及其子组件的Current内存之和。
     + nativeCount：当前组件存活的Native分配内存个数。
     + arktsCount：当前组件的ArkTS堆快照对象个数。
     + recursive：递归统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/SREv-cWfRyCmES1FSL0GQA/zh-cn_image_0000002793022680.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA3FB08D29A16FB701BCA9BB20B58E5155E241B2C20B65449F25EB1BDAD93EE "单击放大")
   * 在ArkUI Inspector的**Memory** > **Details**中，点击Details中任一项后，打开DevEco Profiler查看显示组件的详情。
     + ShowAllocationDetail：显示当前组件的Allocation详情。
     + ShowSnapshotDetail：显示当前组件的Snapshot详情，系统组件不显示该项。
     + ShowRecursiveAllocationDetail：显示当前组件及其子组件的Allocation详情。
     + ShowRecursiveSnapshotDetail：显示当前组件及其子组件的Snapshot详情。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/HlNwazk7R4CUneEqkNVxxw/zh-cn_image_0000002821742615.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=711988BA3AD7B05C5CC028F384C20325DC831D2DEB77E7F0BD916917095D6EF3 "单击放大")
   * 在ArkUI Inspector的**Memory** > **State****s**中，查看UI组件的状态变量内存。

     memory字段表示该状态变量在对应组件的ArkTS堆快照中的Retained Size，更多请参考[查看UI组件的状态变量](ide-arkui-inspector.md#section19923158103412)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/GVQwivCVRNeHFO3NBs5P5g/zh-cn_image_0000002793022672.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A9B72B2C94168CEDB8F8957CFEFF6D80F531F764330F0CDC19A6A2D3AC0EC27)
4. 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/xeFySH0uS7yIzz-uwPtmzA/zh-cn_image_0000002792862702.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=01D8EDBB6128E46B5A6E1CD879A7F38B9C0F50107B5D93868C3DBD9E1124D857)可以将包含内存信息的组件树快照导出到本地。

## .arkli文件对比

从26.0.0版本开始，支持对比.arkli文件，通过对比快速定位异常增多的组件。

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/K7GyQ8zbTsqly0zKcEkpxg/zh-cn_image_0000002821822619.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=74461EDADC8FDEDD1DFC83B4D7B10E95F2BA308BB2CE1EB1654D716FF9444892 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/QkL0CuoxQ2S0wuaHrM5Pfg/zh-cn_image_0000002821822623.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7111AF9ED96629BEE25E99828E668C439F3E0E6317D957B2EAE7EE2AB0BC4A2 "单击放大")
2. 当前打开的.arkli文件作为base文件，在Component Tree下拉框选择的.arkli文件作为Target文件，查看两个.arkli文件的比较结果，从比较结果可查看：新增组件（绿色，如Column）、删除组件（红色，如NavBar）、游离组件（灰色，如JsView），及其子组件新增（绿色，如+1576）和删除个数（红色，如-8）。点击异常增多的组件，在右侧属性面板展示组件所在代码文件，点击可跳转至具体代码。

   **说明** 

   Target文件需要先点击**Open**按钮在ArkUI Inspector中打开，否则在下拉框中选不到。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/9zOyFy_LSHSN_wLjAFkgyQ/zh-cn_image_0000002792862710.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF785B8204ECF27D9933C2CD844B8EFE8C3C8D7C5969730525297980D84BD4C9)
