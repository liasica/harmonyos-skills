---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-filesystem
title: IO耗时：FileSystem分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > IO耗时：FileSystem分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:711bef25ea54e5b6c3ae25fcf1c24318e6e3eba63bad46c5779f2fef28d44acc
---

## 功能介绍

应用在开发过程中，可能因为线程频繁切换、磁盘负载高等情况导致文件系统IO耗时问题。从26.0.0版本开始，DevEco Profiler新增FileSystem模板，可以结合应用逻辑IO和物理IO的读写耗时、整机（设备上所有应用）逻辑IO和物理IO的读写耗时等情况，定位IO耗时问题。

FileSystem模板支持的泳道包括：APP Name IO、File System IO、Callstack、Frame。本文介绍APP Name IO、File System IO泳道，其他泳道的详细信息请参考对应模板内容。

* Callstack泳道的介绍请参考[基础耗时：Time分析](ide-insight-session-time.md)。
* Frame泳道的介绍请参考[Frame分析](ide-insight-session-frame.md)。

**说明** 

* 任务分析前，需创建FileSystem分析任务并录制相关数据，操作方法可参考[性能问题定位：深度录制](deep-recording.md)，或在[会话区](ide-profiler-session.md)选择**Open File**，导入历史数据。
* 仅应用触发逻辑IO读写时，Callstack泳道才会采集数据。

## 约束与限制

仅支持2in1设备。

## 查看应用IO耗时

APP Name IO泳道显示调测应用的逻辑读、逻辑写、物理读写的累计次数和字节数，具体统计项如下。默认显示所有的统计项，如需取消查看某项数据，可在APP Name IO泳道的右上角取消勾选。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/2XOE4va9SCSOTyxPt-Ropw/zh-cn_image_0000002821742793.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=23200736A0092D463EC9974543EF4D15E1CCBA2B56631F91C771A2BCA516FFF0)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/ve6-IQBvQa-5nvm4D4t-Pg/zh-cn_image_0000002821822787.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=68E4510A414CF398D08DBBBE3153E422EB00C08F63936F67A1CB2CA8B84CAB8C)Logical Read Bytes：逻辑读的累计次数及字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/j4UBXTOpSWOdUQliMIABgg/zh-cn_image_0000002821822781.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=93AD2B64809CA17A3627101953D57EC16DD6282233B271A449BD51514C3AF614)Physical Write/Read Bytes：物理读写的累计次数和字节数。

框选**APP Name IO**主泳道，通过**Statistics**区域和**Details**区域查看选定时间段内的统计数据。

* Statistics区域：以进程维度展示了选定时间段内IO的统计数据，包括进程信息、IO类型、累计次数、累计字节数、最小时延、最大时延、平均时延、平均方差时延。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/0QD7cMeaTEOnpDhg3GC66g/zh-cn_image_0000002792862882.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=917840513D52163212374AA060D02B338D4C0AA2EC6E426F4A7071797251EA95 "单击放大")
* Details区域：展示详细的IO数据，包括开始时间、进程信息、线程信息、IO类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/D_Izp_s4RUe1tXZf1-QhRA/zh-cn_image_0000002821742773.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AAA89308ED50ED4ED2817C4BA076E8FED0A0CFED3086627B53812CD35F3939B "单击放大")

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes展示应用逻辑写的详细数据，Logical Reads展示应用逻辑读的详细数据，Physical Writes/Reads用于展示应用物理读写的详细数据。通过点选子泳道中的条块或框选子泳道，查看特定的统计数据。

* 点选子泳道中的条块，**Slice Detail**区域展示详情数据，包括IO的开始时间、所属进程、所属线程、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/CfOPyLoOSzCizNLxrkCxAw/zh-cn_image_0000002793022844.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B8386B1AAE4EAF1452ABF871D51D7A254B82395AA99D51E7607B6BAB2E96557 "单击放大")

* 框选子泳道，**Details**详情区查看选定时间段内的详细数据，包括IO的开始时间、进程信息、线程信息、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/f68m76_CT_yOrKZG1_-YCA/zh-cn_image_0000002821742785.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0DBD99242655F38659C3EEAE0D9C8878F5B5CA7D812A5AB5EB0C5CBD1B51AED "单击放大")

## 查看整机IO耗时

File System IO泳道显示整机的逻辑读、逻辑写、物理读写累计次数和字节数，具体统计项如下。默认显示所有的统计项，如需取消查看某项数据，可在File System IO泳道的右上角取消勾选。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/3cAIrKCJRJek7MrJFTEWBQ/zh-cn_image_0000002821742789.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4676FED19CD5056B2CF2BF7B4856976A31607E42C02BEAF15F021F6E336EEAD)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/gyYcJc9ORumUqJxUu35cTw/zh-cn_image_0000002821742795.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E08D6EC0D328648CA5A42206101832F52CBB5770DF772480C2B3FB1D43ED8B0)Logical Read Bytes：逻辑读的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/q_rfY2wbTzSwBUUi-F-hGA/zh-cn_image_0000002792862876.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE2B95FA2D6B85C4DB21590121B08DE666BD7DA8754344388A7F053A78222DAD)Physical Write/Read Bytes：物理读写的累计次数和字节数。

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes子泳道展示整机逻辑写的详细数据，Logical Reads子泳道展示整机逻辑读的详细数据，Physical Writes/Reads子泳道展示整机物理读写的详细数据。

框选File System IO主泳道或子泳道，**Statistics**区域以进程维度展示选定时间段内的IO统计数据，包括进程信息、IO类型、次数、字节数、最小时延、最大时延、平均时延、平均方差时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/4hp_af8hS0a0m3jsXWV-7w/zh-cn_image_0000002821742779.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F01393FA2471157326FB732D31DFFE6F97F1A93B6E9B8C0CEF36312C04FAC3C "单击放大")

单击主泳道或子泳道的Statistics区域中任意一行，右侧**More**区域中会显示详情数据，包括IO的开始时间、线程信息、单次时延、单次字节数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/kdRrgBdMRjanxuXKutxsog/zh-cn_image_0000002793022850.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=A306FBBD03462B6B122A5AE6FF5026A66E1E236B37BDCB819B397610F9A6B1FF "单击放大")

点选子泳道中的条块，展示条块对应时间区域的整机IO聚合数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/CYO2oT30R4W_-h2UyPZrNA/zh-cn_image_0000002821742777.png?HW-CC-KV=V1&HW-CC-Date=20261215T145853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5EF76E2D3A3FB65205000359126F4D9722AF580B73EB5A08D6C5FA233EF048 "单击放大")
