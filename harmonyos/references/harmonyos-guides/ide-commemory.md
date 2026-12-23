---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-commemory
title: UI组件内存：ComMemory分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > UI组件内存：ComMemory分析
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:49+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a645d75b7158177b9cb16b25a8ab10d0a4d5de68b4aa9f084f6fb6e8d5a9cfae
---

## 功能介绍

从DevEco Studio 6.1.1 Beta1版本开始，DevEco Profiler新增ComMemory模板，可以分析UI界面各组件内存的分配情况，帮助定位UI组件内存泄漏问题。

ComMemory模板支持的泳道包括：Memory、ArkUI Snapshot、ArkTS Snapshot、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory。本文介绍ArkUI Snapshot泳道，其他泳道的详细信息请参考对应模板内容。

* Memory、All Heap & Anonymous VM、All Heap、All Anonymous VM、System Resources、Graphic Memory泳道的介绍请参考[基础内存：Allocation分析](ide-insight-session-allocations.md)。
* ArkTS Snapshot泳道的介绍请参考[内存泄漏：Snapshot分析](ide-insight-session-snapshot.md)。

**说明** 

任务分析前，需创建ComMemory分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。

## 查看组件树和组件信息

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/_vE2kLOzScqXR1MFGue4YQ/zh-cn_image_0000002838591655.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EC3AE5BA71BEF35465F8AC79BB1BBEF9897923F2411AAF8EC9361B7F6260010 "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/RQLJ7DnzQUCQvJuXxPk80g/zh-cn_image_0000002838711671.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B84CBC6A34AB4044ABD96C2C2EC1B680B65319F981F1F44C2289F8AE2DC7005 "单击放大")
2. 在ArkUI Inspector中查看组件树。26.0.0版本新增Show Free-Node Components。

   默认勾选**Show Component Size**和**Show Free-Node Components**，Show Component Size显示各组件的内存占用情况，Show Free-Node Components显示游离组件（未在组件树上的组件）。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/lY2faBZdTIaLi5DjPAhPFg/zh-cn_image_0000002810591748.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F9ED77171EA41D7B3388A5F7437DDB028D80A7C9E37828ED869EAE9E2CD1320 "单击放大")，勾选**Show Recursive Size**，显示各组件为根的子树的内存占用情况。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/imqBXphQRPq2s_1o2GErmA/zh-cn_image_0000002810591744.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=95D228891B1714DADE9CB9B2361C9E83BDA7278CBB1A1B410282DBD7E4EE785E)
3. 在ArkUI Inspector中查看组件的信息。
   * 在ArkUI Inspector的**Memory** >**Statistics**中，查看组件的内存统计信息。
     + Current：当前组件ArkTS内存和Native内存的占用情况。
     + ArkTS：当前组件对应的ArkTS堆快照对象的[Retained Size](ide-snapshot-basic-operations.md#li1323381634912)。
     + Native：当前组件新增占用的Native内存。
     + Subtree：当前组件及其子组件的Current内存之和。
     + nativeCount：当前组件存活的Native分配内存个数。
     + arktsCount：当前组件的ArkTS堆快照对象个数。
     + recursive：递归统计信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/OOAmETI8SVSeoClZo79sSw/zh-cn_image_0000002838591663.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CB7A28ECEF92ADC0FC84CE9A055E0090B25325C941D144F8CD24F8989019AD1 "单击放大")
   * 在ArkUI Inspector的**Memory** > **Details**中，点击Details中任一项后，打开DevEco Profiler查看显示组件的详情。
     + ShowAllocationDetail：显示当前组件的Allocation详情。
     + ShowSnapshotDetail：显示当前组件的Snapshot详情，系统组件不显示该项。
     + ShowRecursiveAllocationDetail：显示当前组件及其子组件的Allocation详情。
     + ShowRecursiveSnapshotDetail：显示当前组件及其子组件的Snapshot详情。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/AhH9SCENSxG24CGJ5etmhA/zh-cn_image_0000002838591659.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=93770CD0AD8DEC674C0D20C800B9B85ECEA0283E18E2C30A71411D3A47074AA0 "单击放大")
   * 在ArkUI Inspector的**Memory** > **State****s**中，查看UI组件的状态变量内存。

     memory字段表示该状态变量在对应组件的ArkTS堆快照中的Retained Size，更多请参考[查看UI组件的状态变量](ide-arkui-inspector.md#section19923158103412)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/iCvw6ahvTyq18Tu7o75ePg/zh-cn_image_0000002810431742.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=196C9467A1A0A2B6EBD7D852A1266512CD65530CAC56AE37B9B313C215DE0799)
4. 在中间栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/vVKHV0MJS7-lYLCM8obx0Q/zh-cn_image_0000002838711675.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA9364BBDE9BA77E0389E1F897CEA897795E8C1764B58F9D871789CB444813E8)可以将包含内存信息的组件树快照导出到本地。

## .arkli文件对比

从26.0.0版本开始，支持对比.arkli文件，通过对比快速定位异常增多的组件。

1. 开始录制后观察**Memory**泳道的内存使用情况，在需要定位的时刻单击任务左上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/5VXwUhweRNaojUuE3Woq8w/zh-cn_image_0000002810591740.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0CCF615960E0AB8CE94CA38D34A518AD1D580AAA88E237B9087F93813A6B6D "单击放大")启动一次快照，一次快照完成后会在**ArkUI Snapshot**泳道出现紫色区块。

   **Details**区域显示当前快照的详细信息，点击**Open**，将在[ArkUI Inspector](ide-arkui-inspector.md)中打开相应的.arkli文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/7ZPisD3ARiS1qdWVLcooyQ/zh-cn_image_0000002810431752.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2E767EEFEEDFE1373131B93E2B16C3460BC430391281C0AE71E40E0D0615E72 "单击放大")
2. 当前打开的.arkli文件作为base文件，在Component Tree下拉框选择的.arkli文件作为Target文件，查看两个.arkli文件的比较结果，从比较结果可查看：新增组件（绿色，如Column）、删除组件（红色，如NavBar）、游离组件（灰色，如JsView），及其子组件新增（绿色，如+1576）和删除个数（红色，如-8）。点击异常增多的组件，在右侧属性面板展示组件所在代码文件，点击可跳转至具体代码。

   **说明** 

   Target文件需要先点击**Open**按钮在ArkUI Inspector中打开，否则在下拉框中选不到。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/rfpQmCXQRg-ZHOHDc-yUjA/zh-cn_image_0000002838711677.png?HW-CC-KV=V1&HW-CC-Date=20261223T001549Z&HW-CC-Expire=31536000000&HW-CC-Sign=9441A61D7638A26B2380BD0B9B0C12EDF9A3FF54BF6A61736287296F4F08CE1E)
