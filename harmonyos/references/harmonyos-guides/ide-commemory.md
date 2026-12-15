---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory
title: UI组件内存：ComMemory分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > UI组件内存：ComMemory分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:664e6ea5978e000d23507c7ccd6175eb4b2a3a0bf824be502f2725a688a749c4
---

## 功能介绍

从DevEco Studio 6.1.1 Beta1版本开始，DevEco Profiler新增ComMemory模板，可以分析UI界面各组件内存的分配情况，帮助定位UI组件内存泄漏问题。

ComMemory模板支持的泳道包括：Memory、ArkUI Snapshot、ArkTS Snapshot、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory。本文介绍ArkUI Snapshot泳道，其他泳道的详细信息请参考对应模板内容。

* Memory、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory泳道的介绍请参考[基础内存：Allocation分析](ide-insight-session-allocations.md)。
* ArkTS Snapshot泳道的介绍请参考[内存泄漏：Snapshot分析](ide-insight-session-snapshot.md)。

**说明** 

任务分析前，需创建ComMemory分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看组件树和组件信息

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/oitlZczOToC5B-OL2WhQcg/zh-cn_image_0000002821822607.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF4E38D5F45458C956674C802BC507DE2A5D97A34FDD9DB5BB236C3C27FF33F6 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/0wLxesqLSfq1EddQ9aHtIg/zh-cn_image_0000002821742611.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E985B329C6A82221E10B8B2CCFED62B690AA0EB680D4EA1732AC7B34B3638A "单击放大")
2. 在ArkUI Inspector中查看组件树。26.0.0版本新增Show Free-Node Components。

   默认勾选**Show Component Size**和**Show Free-Node Components**，Show Component Size显示各组件的内存占用情况，Show Free-Node Components显示游离组件（未在组件树上的组件）。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/_aSS1rdhSmeYns5Q9wFHXA/zh-cn_image_0000002821822611.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3136485C641625D0D55FD5D2095B1EA060ADC291E05727B34575ACAA66275CD "单击放大")，勾选**Show Recursive Size**，显示各组件为根的子树的内存占用情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/rSSruluUQV2o6iqUTiEACQ/zh-cn_image_0000002821742623.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=63DD629685459E754ED9A19EF3C4AB434283F531EB6F305DB9BD0C1D6B610870)
3. 在ArkUI Inspector中查看组件的信息。
   * 在ArkUI Inspector的**Memory** >**Statistics**中，查看组件的内存统计信息。
     + Current：当前组件ArkTS内存和Native内存的占用情况。
     + ArkTS：当前组件对应的ArkTS堆快照对象的[Retained Size](ide-snapshot-basic-operations.md#li1323381634912)。
     + Native：当前组件新增占用的Native内存。
     + Subtree：当前组件及其子组件的Current内存之和。
     + nativeCount：当前组件存活的Native分配内存个数。
     + arktsCount：当前组件的ArkTS堆快照对象个数。
     + recursive：递归统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/ZVx5KNGSRImYt-5oyAGtgw/zh-cn_image_0000002793022680.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AE09DBA9489E06D6DBD3685F035A0005727C97D98AD3C38A14F874C36E0D74A "单击放大")
   * 在ArkUI Inspector的**Memory** > **Details**中，点击Details中任一项后，打开DevEco Profiler查看显示组件的详情。
     + ShowAllocationDetail：显示当前组件的Allocation详情。
     + ShowSnapshotDetail：显示当前组件的Snapshot详情，系统组件不显示该项。
     + ShowRecursiveAllocationDetail：显示当前组件及其子组件的Allocation详情。
     + ShowRecursiveSnapshotDetail：显示当前组件及其子组件的Snapshot详情。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/pp8fWv77QYujEI3Nyo-Uig/zh-cn_image_0000002821742615.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=2282BE96F1C152649B163E9D92B9192D18E9C4B5BC8B7E3A762E1E72D24C9144 "单击放大")
   * 在ArkUI Inspector的**Memory** > **State****s**中，查看UI组件的状态变量内存。

     memory字段表示该状态变量在对应组件的ArkTS堆快照中的Retained Size，更多请参考[查看UI组件的状态变量](ide-arkui-inspector.md#section19923158103412)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/N9LA0SroQYmrbOzcs1mUmg/zh-cn_image_0000002793022672.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=F70C876C9B76EAA057DBC1331A75D3CC663802EC062C4F2B6F92880D25D10823)
4. 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Pz30kzTkRqWs7NNh9K6Bsw/zh-cn_image_0000002792862702.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6244AE09A5E6A846FFA88F8583E1B6F115A0E1E84000E8A7D7D08222133742)可以将包含内存信息的组件树快照导出到本地。

## .arkli文件对比

从26.0.0版本开始，支持对比.arkli文件，通过对比快速定位异常增多的组件。

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/hX2JzoVJSbqgRvhVxtH9Pw/zh-cn_image_0000002821822619.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC8679E579F19E6D50CE2016444309BEEE4833B3722B255391EEBEF251F598F2 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ElifW0V0SXGmYSPL08HMXQ/zh-cn_image_0000002821822623.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C4313F69C455D454C15C33EA65FFE67504D93596B15D16841395C29C3BBACC "单击放大")
2. 当前打开的.arkli文件作为base文件，在Component Tree下拉框选择的.arkli文件作为Target文件，查看两个.arkli文件的比较结果，从比较结果可查看：新增组件（绿色，如Column）、删除组件（红色，如NavBar）、游离组件（灰色，如JsView），及其子组件新增（绿色，如+1576）和删除个数（红色，如-8）。点击异常增多的组件，在右侧属性面板展示组件所在代码文件，点击可跳转至具体代码。

   **说明** 

   Target文件需要先点击**Open**按钮在ArkUI Inspector中打开，否则在下拉框中选不到。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/qFt5ppBbQDOMPU6mBs4TqQ/zh-cn_image_0000002792862710.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=96DD959B91522E12BE725A7AFE3D577A4E1C448CA6683DEA300522F9A1885D5C)
