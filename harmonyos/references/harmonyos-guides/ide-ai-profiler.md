---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler
title: 智慧调优
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智慧调优
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:27+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:fcdeddfbdf4c8324f63cfd422b6827e5bb0248d42d3b47249636622e3e53fed4
---

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：**若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session**窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/oauQ1iXqQve4qSZDHRzJrQ/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=E494EF00512F2F27079DA4939DA33182B8162B9F73D84C0BFA953821A77920DA "点击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](deep-recording.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/b16v3DKWSo61-ihc69TUOA/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A54C04B2F16CF688B80D599C75D88C57111B4EF8D281C765D91FD1260F1B7A)

   **方式二：**切换至**Assistant**窗口，点击**Create Session**开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/CdS8ymAhQICwJto0O_UNxg/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=660E2B1FDCB2B3C92D6DF5594AA2766B9FD0A464B76B631430D8885908D3272E)
2. 对于方式二，在**Assistant**页面，点击**Create Session**按钮，从**Launch**、**Frame**、**Snapshot**、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/sT3BpGc3TuSvEzxEFioevA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=610C6A92CBE86A8D67376B169FD1C2D135111E429F21E2F5CA6521809C041B9F)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/jcD1T45oRRCWyKJV-rXH2A/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EC383F8A18A1DFC2BE5CA362BD93DCE1CCE1044E664D7DCB8F5D6C66137C480)
3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/7F86yJHDSTuNmcMJGf1JRg/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D228339744A42C0486265CF4694E0AE37C8840F99E7E27A13CEFB45E4F2110)
4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze**进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/VrIEaT1WSTO_ruwD0Nc0KQ/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBCEECE9F6ABCF546316681AF278A55383BB4559A76E4A68C1E3606C4B89A4B5)
5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/BHBaNwOPTfKijTXHlZC9pA/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261201T092127Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB33300AFF8867FBC67B7FF3C1C5B66132C8499A7696DD665079E8E5138296C4)
