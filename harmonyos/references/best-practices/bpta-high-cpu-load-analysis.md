---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-high-cpu-load-analysis
title: CPU高负载分析
breadcrumb: 最佳实践 > 功耗 > 应用功耗分析 > CPU高负载分析
category: best-practices
scraped_at: 2026-12-19T07:35:35+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:a47cb293e9f82222e378f7c38e20ee8f506de9acdcccbb6e4be9144d88469c0e
---

## 日志获取

对于CPU高负载问题的分析，需要在Profiler工具中启动Energy模板分析任务，并重现问题场景。

IDE工具中集成了CPU高负载故障的异常检测功能，操作步骤如下：

1. 点击Profiler工具，选择要分析的应用进程，创建一个Energy Session，按照复现路径操作应用，捕获大约15秒的信息。
2. 观察Energy Anomaly泳道，若标注为红色的异常则表示已识别到CPU高负载异常。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/9ft2X2oaTMykUdSwjQ5tJA/zh-cn_image_0000002810392180.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=512F42C2733C25AE0FA6CBE0E0C7B0CDABB5E98A0F9E200CB5662D8CE61A74EE)

   **说明** 

   CPU负载是3秒内的平均负载值。如果线程连续在大核最高频率下运行3秒，负载值将达到100%。当线程在不同的核心、不同的频率下运行，且运行时间不同时，将根据芯片的计算能力和运行时间进行相应的比例折算。
3. 点击下方中的三角形，可展开后直接查看当前函数执行的总时间比较长的函数，可接着分析函数执行时间长的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/Fa2tMLQISSqPTAn6ihBe6g/zh-cn_image_0000002838552123.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EBB07D20B1D0FFF7F391C68ED6356691130B9CE07B25ACE9AFBC4C991000D39)

## 分析思路

CPU高负载问题通常涉及以下三种情况：

1. GC线程负载高。需要通过Allocation和Snapshot模板来分析内存使用情况。
2. UI线程负载高。应通过Trace泳道分析是否存在冗余绘制及组件未复用等问题，主要结合应用主进程、render\_service、RSUniRenderThre以及RSHardwareThread这些管线中的帧率、帧长和未送显情况进行详细分析。
3. 应用侧其他线程负载高。需要借助callstack泳道分析函数栈，排查应用的业务逻辑是否存在异常，是否频繁执行了长耗时任务，或因异常业务逻辑导致了无限循环。

针对上述情况进行详细分析和定位，确认根本原因后进行修复，随后观察功耗和发热情况是否满足性能要求。如不满足，则需重复上述分析和定位过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/caBI757wR12L1HetyTV0-g/zh-cn_image_0000002810552212.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB8F3B6220CB8AC5119AA5585CA78874F9E9D99A07088BBE7FEA96A52958EFDD)

## 分析步骤

### 案例一：应用侧某线程负载过高

某应用使用过程中，边刷视频边查看评论或推荐时，手机发烫严重，关闭应用后逐渐恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/nf9WXqyiSwuZ7wCXLY6Qrw/zh-cn_image_0000002838552117.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AF7092DFD6D6D7878FCCB39EA97792FD420855CC275FFEDE409C78B95BE02CF)

   查看CPU频点情况，通过查看Frequency泳道发现CPU核的频点都很高，CPU调度非常频繁。

   Frequency子泳道：表示CPU频率，鼠标悬浮在Frequency泳道上，可以看到CPU的运行频率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/oU6jiKRqQTOU_BMnnh2GBg/zh-cn_image_0000002838672143.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF3446A0E32E6CB245084226BDB2D653F11FA6D906B2E52BBC237083C9F42D36)

   当所有CPU核频点都较高时，选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用侧的子线程（线程号55523）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Rm5zPQYIQoeRI_F8zD52bg/zh-cn_image_0000002810552204.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=528FCCB8DC2F137E21B0B6077631C7025C6CA48980ABDCB279DC8E37C3F7493D)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用侧的子线程（线程号55523）。需要借助[点击完成时延分析](bpta-click-to-complete-delay-analysis.md)该线程执行的任务，结合函数栈排查业务逻辑是否存在异常。大多情况下都是由于该线程频繁执行长耗时任务或者无限循环逻辑导致的。

### 案例二：GC线程负载过高

某应用使用期间，屏幕发烫严重，壳温高达40摄氏度；结束应用后，温度自行恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。不同应用的应用进程名称不同，一般与应用包名一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/YDv6KSAHRoOfhn_p2O683w/zh-cn_image_0000002838552125.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B6B8E9BD714D70A03F3DBE3B97E5C0FAEB4EA60C21231B9C2163E4EE5E5D82F)

   查看CPU频点情况，通过查看Frequency泳道的CPU频率可以看出CPU部分核上频点很高，基本保持在最高频状态运行。即下图中的CPU10、CPU11，其对应的Frequency子泳道基本被填满。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/OOG3wSboShakJGgMFnp0RA/zh-cn_image_0000002838672137.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=358654528A3C3086EF52A44B4E7EF0CF40BCB302F22E0F92C9ADAA001D79296E)

   当部分核频点较高时，选择CPU频点比较高的核对应的Slice子泳道，查看CPU负载来源。即CPU10与CPU11对应的Slice子泳道，通过详情区可以看到CPU负载主要来源于应用进程的OS\_GC\_Thread线程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/_1jXVggHQ-ieFltR7BFVWA/zh-cn_image_0000002810392184.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=336CA8C36435A1A1A614AD150F7A67F55AF2F78E51B3F7AFC70B99E6A2630BA6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/T-kkdVszRLOPYT4MeWibuw/zh-cn_image_0000002838552131.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=330DC209177F028D02E39C5E5A86076A0A838237386D8B6EEB6BC9E04E7FDC64)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用进程的OS\_GC\_Thread线程。针对GC线程负载高的情况，需要借助Allocation和Snapshot模板具体分析内存使用情况。详细分析方法参考：[基础内存：Allocation分析](../harmonyos-guides/ide-insight-session-allocations.md)和[内存泄漏：Snapshot分析](../harmonyos-guides/ide-insight-session-snapshot.md)。

### 案例三：UI主线程负载过高

在某应用上进入直播页面进行观看，功耗超100mA，手机温度持续升高。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/punVkE4FQiqLpa6aOpsMKQ/zh-cn_image_0000002810392186.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FB38E6129ED16B5B644E01BC6B3B36FFEF200E8FAF849F9CBCE072ECF895EDE)

   查看CPU频点情况，通过查看Frequency泳道发现CPU部分核（CPU10、CPU11）的频点很高，且每个CPU核调度都非常频繁。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/ZhdjEoq4Q16v42bPNLQpnQ/zh-cn_image_0000002838672129.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FFE77A3555000522BE14AAD9A888EB723DD8E19F18FD6105F396FF5EF2F06B7)

   选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用UI主线程（线程号43436，与应用进程号一致为主线程）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/coP1MOEeT0m710ZOkwHN7Q/zh-cn_image_0000002838552113.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2A89185A3AF857BB1F67FE6D73E10694A32C50D843AA9DF7BAD259EE88F63B7)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用UI主线程。需要分析UI主线程的Trace泳道判断是否存在冗余绘制及组件未复用等情况。

   找到UI主线程对应的Trace泳道（可以根据应用包名或上一步中的线程号查找）。选择对应的线程泳道，可以看到详情区包含了线程运行状态，选择Thread States，可以看出Running状态占比非常高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/OjV-s0MtRfauCj9q2oO6aA/zh-cn_image_0000002838552107.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=D58A59619FAC56CAE46FCE774D52E84FC957A8D23F78963D488B52B7966A217A)

   查看Slice List，检查是否存在冗余绘制及组件未复用等情况。选择Slice List，发现id为-1的Image一直在执行绘制任务，Occurrences达到了4万多次。然后借助ArkUI Inspector工具进行排查确认组件是否存在冗余绘制情况。关于ArkUI Inspector的使用可参考：[布局分析](../harmonyos-guides/ide-arkui-inspector.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/QRHfpSZ3QoiRs0fKNWGf0w/zh-cn_image_0000002838552115.png?HW-CC-KV=V1&HW-CC-Date=20261218T233534Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBABE9B1AFCB3FC77D8DF287F6FA48E9EA84EB5AF72B3E15FB9B9F074B57C974)
