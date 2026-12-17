---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-gpu
title: GPU活动分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > GPU活动分析
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:38+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:966727d23f9182570c9c69ef32280e9f9d7c3bc80789b84fbe86d98b6c94e8f9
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

   GPU分析任务支持在录制前单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/-YJvqViZQSmraLYJwfX1sw/zh-cn_image_0000002792862856.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C756BA56162F5C24C5CB8EDBEF5A3CEBBFCED36EAA50484FD8845D3BDAADDAA "单击放大")指定要录制的泳道。单击工具控制栏中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/fwI7AsqtQdSPGYAtK160AQ/zh-cn_image_0000002821742765.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1271EF60544D7B9090149A4EECEC33F622375817A332258BC349612FB873861E "单击放大")按钮，可以设置采样时间间隔（Sampling Interval），可设置范围为1ms~1000ms，默认为10ms。
2. **Counters**泳道显示当前设备GPU的使用率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/r6bhJbhxTYa_4XPBdbTI6w/zh-cn_image_0000002821822767.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=043DED6C2901CFF4BB70B59833EE16DFE00F8845F17B8F3B75B73CEE200B620F "单击放大")
3. 将**Counters**泳道展开，**子泳道**显示GPU各项活动信息，包括counters\_gather、GPU执行命令的频率、GPU执行命令的持续时间等。除counters\_gather外，其他子泳道信息可参考[GPU Counters](../Tools-Guides/gpu-counters-0000001886127538.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/7nuPL4MOSDGTUymiGsenbg/zh-cn_image_0000002821742767.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B0008192937DDFDFCFACDA4315DFAA67B0AA76127367268A9201177885665B5 "单击放大")
4. **counters\_gather**子泳道显示线程对各CPU核心的占用情况。单击运行状态的时间片段，显示线程在该时间片段的起始时间、持续时长、运行状态、频率、线程优先级、所属进程、所属线程、上一运行状态、下一运行状态，并且支持跳转到上个或者下个线程运行状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/FPITCpajR6SY883VSolN0A/zh-cn_image_0000002792862860.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=85954699E4F2E18D434B10A9FC59A4B0981B76A7930A100B8E8F55EEDC24A96B "单击放大")
5. 框选**counters\_gather**子泳道，可查看此时间段内的统计信息，包括线程状态统计信息、CPU单线程使用情况、线程中的中载重载数据统计。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/_g5EmEscR2aT2RWUKgLWEQ/zh-cn_image_0000002792862862.png?HW-CC-KV=V1&HW-CC-Date=20261217T232738Z&HW-CC-Expire=31536000000&HW-CC-Sign=6514CC198458C8410291979DC8DFE139018EC0FBB5DA0079797932B49F6353B6 "单击放大")
