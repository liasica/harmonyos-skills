---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-high-cpu-load-analysis
title: CPU高负载分析
breadcrumb: 最佳实践 > 功耗 > 应用功耗分析 > CPU高负载分析
category: best-practices
scraped_at: 2026-12-29T10:56:55+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:714ed7a3946acdaf911b743853691fc318c0b80ada90dc70fecd0a54f20f743a
---

## 日志获取

对于CPU高负载问题的分析，需要在Profiler工具中启动Energy模板分析任务，并重现问题场景。

IDE工具中集成了CPU高负载故障的异常检测功能，操作步骤如下：

1. 点击Profiler工具，选择要分析的应用进程，创建一个Energy Session，按照复现路径操作应用，捕获大约15秒的信息。
2. 观察Energy Anomaly泳道，若标注为红色的异常则表示已识别到CPU高负载异常。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/GuiIQ5j1Q9-9Vn-DHEZI8w/en-us_image_0000003600082167.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=0299A14F2A42A8953E8F276842610E93582414382EB122B27312E366CF918890)

   **说明** 

   CPU负载是3秒内的平均负载值。如果线程连续在大核最高频率下运行3秒，负载值将达到100%。当线程在不同的核心、不同的频率下运行，且运行时间不同时，将根据芯片的计算能力和运行时间进行相应的比例折算。
3. 点击下方中的三角形，可展开后直接查看当前函数执行的总时间比较长的函数，可接着分析函数执行时间长的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/zYVijb4pRgOW6xOreJngSA/en-us_image_0000003600142114.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=E06B4709C90B8E99ACEB998E2B68BE99C62040C3B8AF6B87BE51F38DF2FC98E4)

## 分析思路

CPU高负载问题通常涉及以下三种情况：

1. GC线程负载高。需要通过Allocation和Snapshot模板来分析内存使用情况。
2. UI线程负载高。应通过Trace泳道分析是否存在冗余绘制及组件未复用等问题，主要结合应用主进程、render\_service、RSUniRenderThread以及RSHardwareThread这些管线中的帧率、帧长和未送显情况进行详细分析。
3. 应用侧其他线程负载高。需要借助callstack泳道分析函数栈，排查应用的业务逻辑是否存在异常，是否频繁执行了长耗时任务，或因异常业务逻辑导致了无限循环。

针对上述情况进行详细分析和定位，确认根本原因后进行修复，随后观察功耗和发热情况是否满足性能要求。如不满足，则需重复上述分析和定位过程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/2QtO-Bc1TNWMIotKci4wxg/en-us_image_0000003600201656.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE8E140AE4A2A01510195F609094E85CF8B9C45BACDB5BEAC28098F52B9C2D30)

## 分析步骤

### 案例一：应用侧某线程负载过高

某应用使用过程中，边刷视频边查看评论或推荐时，手机发烫严重，关闭应用后逐渐恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/PPpXFV_cQ8660aeqsSREGw/en-us_image_0000003600082168.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E1FE9932B63B56FE75079E2184E8A67019FEDB247415A5B584932FA37AFFA8F)

   查看CPU频点情况，通过查看Frequency泳道发现CPU核的频点都很高，CPU调度非常频繁。

   Frequency子泳道：表示CPU频率，鼠标悬浮在Frequency泳道上，可以看到CPU的运行频率。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/PyO_6oxGQpqVSSuLqIbpSw/en-us_image_0000003600142115.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA0E3DCD9FA3E077107F407A63978DCD76F79F161112720FD2EBB4C71BBCE66)

   当所有CPU核频点都较高时，选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用侧的子线程（线程号55523）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/zXD0Hc0_T5mxI6DJNIbRCw/en-us_image_0000003600201657.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E12CD1691D6F2A66550E2F6E679B4F2A703D4B3A9F149C88FCC4DE4950A092)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用侧的子线程（线程号55523）。需要借助[点击完成时延分析](bpta-click-to-complete-delay-analysis.md)该线程执行的任务，结合函数栈排查业务逻辑是否存在异常。大多情况下都是由于该线程频繁执行长耗时任务或者无限循环逻辑导致的。

### 案例二：GC线程负载过高

某应用使用期间，屏幕发烫严重，壳温高达40℃；结束应用后，温度自行恢复正常。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。不同应用的应用进程名称不同，一般与应用包名一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/MVOAzNN-T2KTmI7AyIMBig/en-us_image_0000003600082169.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=14D208E582FD8468C55DB2B1D7E60D80A2BE4851F5241D890FB8B32DA72716A6)

   查看CPU频点情况，通过查看Frequency泳道的CPU频率可以看出CPU部分核上频点很高，基本保持在最高频状态运行。即下图中的CPU10、CPU11，其对应的Frequency子泳道基本被填满。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BneH3jyAQo-aSuQyXuVjkw/en-us_image_0000003600142116.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D76B0BF97F9544BD30B6C3CC326C6F3E71AB1F358280EB294C2E2C4A3DAA3B7)

   当部分核频点较高时，选择CPU频点比较高的核对应的Slice子泳道，查看CPU负载来源。即CPU10与CPU11对应的Slice子泳道，通过详情区可以看到CPU负载主要来源于应用进程的OS\_GC\_Thread线程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/lWtdv84aTHSgV5qfPetlJw/en-us_image_0000003600201658.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=36F4FCF71C180A85215AED50579494E35A9CCAC22903E27B0A118C9623617428)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/S2lkzvseRF6JHgQBHXYX6g/en-us_image_0000003600082170.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=8744472148684372FD3F5EDC3FE5FC2D6297C71E1BB4CCDC2281CAE0E2A8AB65)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用进程的OS\_GC\_Thread线程。针对GC线程负载高的情况，需要借助Allocation和Snapshot模板具体分析内存使用情况。详细分析方法参考：[基础内存：Allocation分析](../harmonyos-guides/ide-insight-session-allocations.md)和[内存泄漏：Snapshot分析](../harmonyos-guides/ide-insight-session-snapshot.md)。

### 案例三：UI主线程负载过高

在某应用上进入直播页面进行观看，功耗超100mA，手机温度持续升高。

1. 在Profiler工具中开启Energy模板分析任务并复现问题场景。
2. 观察CPU Core泳道找到运行时长占比比较高的线程，详细分析方法可参考：[CPU活动分析](../harmonyos-guides/ide-insight-session-cpu.md)。

   选择CPU Core泳道，通过下方详情区可以看出，应用进程占比时长较高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/glIH0JqBSTiEyYwW2_CzhA/en-us_image_0000003600142117.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5AD68BA450F11FA0262A1E4C81B3DF0A8C7B7BAF5E4201CABF1B4263287306C)

   查看CPU频点情况，通过查看Frequency泳道发现CPU部分核（CPU10、CPU11）的频点很高，且每个CPU核调度都非常频繁。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/2iYcEd-XQnqaUGN5RB93Lg/en-us_image_0000003600201659.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED414F59612C8BEC0A6BAEAFE31F526A70269C431674174BD876FCBF8799F1D4)

   选择CPU Core泳道，查看CPU负载来源。通过详情区，可以看到CPU负载主要来源于应用UI主线程（线程号43436，与应用进程号一致为主线程）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/aYuBosuyQGevU1_63Ue8zw/en-us_image_0000003600082171.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B163ADCF3744447E3EBFD2A86BAFFE48C344234CFB4C3D3546F89E6E24BC88B)
3. 根据CPU高负载线程类型进行详细排查。本案例中，CPU负载主要来源于应用UI主线程。需要分析UI主线程的Trace泳道判断是否存在冗余绘制及组件未复用等情况。

   找到UI主线程对应的Trace泳道（可以根据应用包名或上一步中的线程号查找）。选择对应的线程泳道，可以看到详情区包含了线程运行状态，选择Thread States，可以看出Running状态占比非常高。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/K6wL9CvlRHSLEQPTTMWqdw/en-us_image_0000003600142118.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=836856904B95B592EC4E4666F887FD6A3DF2188498F0ACCBF377C01475A61276)

   查看Slice List，检查是否存在冗余绘制及组件未复用等情况。选择Slice List，发现id为-1的Image一直在执行绘制任务，Occurrences达到了4万多次。然后借助ArkUI Inspector工具进行排查确认组件是否存在冗余绘制情况。关于ArkUI Inspector的使用可参考：[布局分析](../harmonyos-guides/ide-arkui-inspector.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/nI3V1nGKQwyo8nBbkhWbAw/en-us_image_0000003600201660.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=40B926BB5E8685C35C49A5C144779AEB3F6288DF0D2F1948E4AE214E7AD5BB01)
