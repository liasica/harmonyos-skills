---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler
title: 智慧调优
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智慧调优
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:55+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:29a077f1c219d0ba61f387b2702292ae3e9b1b20514843ddc466a1b60f6431f7
---

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：**若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session**窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/PDc2Z928RROnFmI1eSKfmA/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D7260A0B0AAFE8EA4552600B9615EC92C05F9B2AF58AEE2F51DDBEBD05F2B86 "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](deep-recording.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/u7sTOPGCSraMjGna1_tyIg/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=62672381D4FC7287BD961D4B9C3A7E347E05F75E5AD07A08A9BC0BC79224E37B)

   **方式二：**切换至**Assistant**窗口，点击**Create Session**开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Wxbv5d3xRAKmzCi6373HWQ/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=24E3BB16893DCCE47377B6E418BE3AE5FC411E7CDEF1A32DF11B16421A06A734)
2. 对于方式二，在**Assistant**页面，点击**Create Session**按钮，从**Launch**、**Frame**、**Snapshot**、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/xNNLlzR3Q3aMf_r6LrQ7fA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8B44AD18E4AA45E1C4C387F5F8FFA29C78BA54511DA4EBD868E7EC07678BB1)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/mg4mvM21Q2Op5IF0li1zjQ/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDAE1332A401965A16C46BF2A338A9548BABD204F96E39FD1D3132ABCC47A8A5)
3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/K5qaAycxRrWqsako3U9Jfg/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C95FE7454D366CD3270E323B45B53466BFD33BAB52EF51AA9F4EEBE8A8F070)
4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze**进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/3IK8sH0tQRqtsTHdTwkc_w/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=15BBE6C2C7D269E01EDE86A49D675C4C53A7ED4396B60AC0E07438DE1E172532)
5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/EGpbSNZGT6u_BG5a4OibGQ/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261215T145855Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9FED58BC8B01A6955DCA29E23862440A8EC064653E3E8D63695BBFD6BF07704)
