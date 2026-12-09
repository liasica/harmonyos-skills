---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ai-profiler
title: 智慧调优
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 智慧调优
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e0d5abd676c26f8f96208db611b61c6d021fd9b2758cf8e569b6942952ab4cfb
---

DevEco Studio的Profiler工具中已集成智慧调优能力，支持通过自然语言交互，分析并解释当前实例或项目中存在的性能问题，帮助开发者快速定位影响性能的具体原因。

从DevEco Studio 6.0.0 Beta1版本开始，支持对Launch冷启动问题和Frame卡顿丢帧问题进行智慧调优分析。

从DevEco Studio 6.0.0 Beta3版本开始，支持对Allocation内存分配问题和Snapshot内存堆快照问题进行智慧调优分析。

从DevEco Studio 6.0.2 Beta1版本开始，增加了OOM内存溢出场景的分析能力，主要包括ArkUI组件、NAPI、闭包等内存问题场景。

从DevEco Studio 6.1.0 Beta1版本开始，增加了Snapshot对比场景的分析能力，主要包括监听事件、动画资源、泄漏次数分析等内存问题场景。

从DevEco Studio 6.1.0 Beta2版本开始，支持在智慧调优中使用和切换模型。

## 操作步骤

1. 首次使用请先根据界面提示完成CodeGenie授权登录。当前支持如下两种开启方式：

   **方式一：**若Launch、Frame、Allocation、Snapshot模板已录制完成，点击**Session**窗口中该条会话上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/tdSxb1eZRLW6xXGfvPgmRg/zh-cn_image_0000002821742665.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DEA8AEAB2C13EF72BB2F52D1E5E236340F7309446460C04886E799739E63DB4 "单击放大")图标，即可开始智慧调优分析。录制方法具体请参考[性能问题定位：深度录制](deep-recording.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_5OeAXahRQ23tXQV5KAEGg/zh-cn_image_0000002821742661.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AB8B4201156047A7ED6E00F3C253D10F899A96A29EC38B57F5043507DDFD632)

   **方式二：**切换至**Assistant**窗口，点击**Create Session**开始录制调优任务；或点击**Open File**按钮导入已有的调优数据文件，当前支持导入的文件类型包括.insight、.heapsnapshot、.rawheap。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/GWSQNGwZTJO2saPTlzStqQ/zh-cn_image_0000002792862756.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF5B86F88DE8CDA9FC4A3FC9407A6C77AD4CACA97EBA52AF90C0B615EC0941FE)
2. 对于方式二，在**Assistant**页面，点击**Create Session**按钮，从**Launch**、**Frame**、**Snapshot**、**Allocation**中选择一个分析模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/FN0PUZ4-SIelBOPOOWQ7jA/zh-cn_image_0000002793022728.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=D58F31B207ED7F1B5236EAA2AF0D0BE768053F61E2F8A1E50627290077647E12)

   使用Snapshot模板对堆快照问题进行分析时，支持在对话框中选择单个Snapshot分析，或选择两个Snapshot进行对比分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/w2X8m73qTZivhlNF0_bPMw/zh-cn_image_0000002792862760.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=484E4356300051EAF22CB15A2DF931648226F8A3C3C51FCF953431AEE69FE3EF)
3. 以Allocation为例，录制新的调优任务或导入本地已有的调优数据模板文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Qdzf9gm8RtG_8fKcSw7cSg/zh-cn_image_0000002792862766.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=A697DDE4C68E9A37F2822C381662699837A09C16678EABCE8F54EE831FA0CD12)
4. 等待AI完成初步分析。左键点击高亮的泳道名称，点击**Analyze**进一步分析该阶段的具体内存信息，点击**View Lane**在右侧查看具体的泳道信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/J1oSYKXsQfecjkXpb5iqug/zh-cn_image_0000002792862754.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE6FBCBA75905FB2CE39BE0601346EE007E7137A17718C42191807076C2D7EAF)
5. 点击**Analyze**后，逐步深入挖掘当前异常场景，找到影响性能的可能原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Ks3CH1RBSQiIFzNdpGBxug/zh-cn_image_0000002793022730.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C0CE0CC79FB5319E57F4ED6F92E505BA54C516492FD11224D53C0748AC1820)
