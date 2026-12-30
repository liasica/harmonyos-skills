---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler
title: 智慧调优
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智慧调优
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:91f4163b504662a1caeccebdc4527f0921cbd7b407c7e5bceafc551b456ce56a
---

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：**若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session**窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/zrkH_03NQSiheD5KXxp_Aw/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA3A4D1B698A75C853F546F0E0F80C64CC4B561E55B39D4854E225914E0C87F7 "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](deep-recording.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/op_PPkO1Qwme93BxKSglMQ/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F98CE8422A457A8A9D29E14A3F4C920774CA7DE78092EEF8109386161E6ADF5)

   **方式二：**切换至**Assistant**窗口，点击**Create Session**开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/FyCo95unTE-YJXQxkWr7ZA/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F8DC1718C7F01FF068EBDFBD0ED016D521AF926090BCE8A85C46154D9EF102)
2. 对于方式二，在**Assistant**页面，点击**Create Session**按钮，从**Launch**、**Frame**、**Snapshot**、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/CxefCmhoS725MOUVBY-MRg/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E03D19F54C4E1DC6B8A95BB0699C1635B239594A3BDE9D97A364E039A3AF32)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/gTGYXUHxTtqwweNhI4J6Bg/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AC59147CCE4A4B06E7321AF517BFD1A10F7B3E820A6A2D207204621FF22C8A5)
3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/RewOB2T4QHSws9Y7ze09jw/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBA42B5332C9182BB03C9130A7502152DB2CB96B24E5733D564920B5E9E38C8E)
4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze**进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/lGPyE_j0RuyuHCqGX7XAQQ/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DFC08C812F0AD7D67C20B4FFBD51B4674F4E171A2A5B1BB846F0D795F6FE508)
5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/QzKHCy9XR5SYld26V_pUog/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C57870B7CF144435436ED2F37D15495340E8FCB7644F50E3279BDF04B0D9455)
