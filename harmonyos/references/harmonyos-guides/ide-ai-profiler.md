---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler
title: 智慧调优
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智慧调优
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:56+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c11d76786e9a1d7e208215127129c9ef9958638cb9c68ef4ea67207b48b01fee
---

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：**若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session**窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ux8YhQ4DSdaQIpOfePNfrw/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=88F21E70C223383E2C106DB4A4BAE53DC33D7AF73D90F72475EF0E67BBE32D1C "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](deep-recording.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/QvO-GX7iRVeHBEGa_v0G7g/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BC733AC98A9CA02DFBC120DE1D37F1673206E7C7AED6758D7EF7FCBACE337CF)

   **方式二：**切换至**Assistant**窗口，点击**Create Session**开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Mm_EHnCURvSY4gi_-SMg6g/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=83F75DDC0FA792F096C372107F42FF44E0F1FBCC2A4393E1E5DDC9167C13692D)
2. 对于方式二，在**Assistant**页面，点击**Create Session**按钮，从**Launch**、**Frame**、**Snapshot**、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/oqiTgu4sTvyM6P-ZUgpKKA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=8203E67C0953337E5A7DB2E1AE4782D8A564F5B6B1F319701E32B055B0AA12F7)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/K6KsQDfGTUCgF8j70ZkzSA/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F5F7B2B12390B757324DD91630730D6F14FD5F4D73777E645B8419911374139)
3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Bgx4I94GQXuJCvfAlazF4A/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=25DADDD20954DAE2D747FBD8252B6B6BF466FCA95DD136E2E02DF5536D9B034B)
4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze**进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/-uIgnNFuSUeWXiP2P60cwg/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1EAF4FC279E09C2393075C4A677F280D85BD4C8AB17D35388E006300C247ED0)
5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/S9XN5aSqTqikJ8tISXe5wQ/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261210T084756Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE7BE6F02732B997F6FFE817E0A798964D8C421661FE94F7CF44F057616C5594)
