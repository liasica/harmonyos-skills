---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-gpu
title: GPU活动分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > GPU活动分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:25+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:2f830551bbf5ce2262fdbe1355293ad2a1c356faeeae8d3fa930c48cd1257d1c
---

## 功能介绍

从DevEco Studio 6.0.0 Beta3版本开始，DevEco Profiler提供GPU模板展示不同GPU硬件模块利用率的详细信息，这些信息可用于识别GPU利用率低、执行图形和计算工作负载性能瓶颈的根本原因。

GPU模板支持的泳道包括：Counters、ArkTS Callstack、Callstack、CPU Core、Process。本文介绍Counters泳道，其他泳道的详细信息请参考对应模板内容。

* ArkTS Callstack、Callstack泳道的介绍请参考[基础耗时：Time分析](ide-insight-session-time.md)。
* CPU Core、Process泳道的介绍请参考[CPU活动分析](ide-insight-session-cpu.md)。

## 约束与限制

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 仅支持Phone设备。

## 操作步骤

1. 创建GPU分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)。

   GPU分析任务支持在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/0J_MBnSnRkaS3GgBy_Clvw/zh-cn_image_0000002792862856.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=0964603229640A5594461774564F07AF9DE8426EE7DDB1F907529B2907B5DB99 "单击放大")指定要录制的泳道。单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/EAQiCBPaTYaVCtXbb_l18w/zh-cn_image_0000002821742765.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=7177FD9648CDE10F85E7062280C00919B3E12EB5C4843DCEC7A0B0BF098CD42E "单击放大")按钮，可以设置采样时间间隔（Sampling Interval），可设置范围为1ms~1000ms，默认为10ms。
2. **Counters**泳道显示当前设备GPU的使用率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/MEi1dYetRaGDAhRdnDZRmA/zh-cn_image_0000002821822767.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E5F243BB4DF9DFF5BF4A9C9794E84A3044D36EFBA202B7FF783270ABA0BA2B "单击放大")
3. 将**Counters**泳道展开，**子泳道**显示GPU各项活动信息，包括counters\_gather、GPU执行命令的频率、GPU执行命令的持续时间等。除counters\_gather外，其他子泳道信息可参考[GPU Counters](../Tools-Guides/gpu-counters-0000001886127538.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/GN-ZpQKMRC2ieDB4BEi6tA/zh-cn_image_0000002821742767.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=138607E3E31F0FFD44578DF45F9E71E61A16BC25BDE5458E038474A261459333 "单击放大")
4. **counters\_gather**子泳道显示线程对各CPU核心的占用情况。单击运行状态的时间片段，显示线程在该时间片段的起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态，并且支持跳转到上个或者下个线程运行状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/z9H2D6ArSPeviFwPBCc-1w/zh-cn_image_0000002792862860.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3D2C371EC4640FCDEB574649EB5100B060561FB76FC1404956CA4EAA5EE2B0 "单击放大")
5. 框选**counters\_gather**子泳道，可查看此时间段内的统计信息，包括线程状态统计信息、CPU单线程使用情况、线程中的中载重载数据统计。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/VYpAEwR_QBubeEx_t9_Wow/zh-cn_image_0000002792862862.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=235208AB06B89A351B0A1E304D76EBF038F0DB7D8A9390377A9786F81274A4E3 "单击放大")
