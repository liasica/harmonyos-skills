---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler-filesystem
title: IO耗时：FileSystem分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > IO耗时：FileSystem分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:42+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:d0262c84457fe4144ae3bc9aff9875388c67890b678e32c8bca8452e63853e6d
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

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/Uc9EooF3TbWQalaqDpbMIg/zh-cn_image_0000002821742793.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=985B1DFD61A7A33A207B2C0CF93925D696E0F3D48637A4BCE9F623AE8D285F2C)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/HexThZmKSN2S88LW_4tlqQ/zh-cn_image_0000002821822787.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D9D648172282ECDBBB15C5524FA7D401EC002BE0F42C6C5B90B8472E32D3A95)Logical Read Bytes：逻辑读的累计次数及字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/9WFW9E79S46E4UgRh0UmHA/zh-cn_image_0000002821822781.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=00170935BCEDEC48801C1386F4C2771DF7CFB6BA6AEEBF146D9FD347568108F2)Physical Write/Read Bytes：物理读写的累计次数和字节数。

框选**APP Name IO**主泳道，通过**Statistics**区域和**Details**区域查看选定时间段内的统计数据。

* Statistics区域：以进程维度展示了选定时间段内IO的统计数据，包括进程信息、IO类型、累计次数、累计字节数、最小时延、最大时延、平均时延、平均方差时延。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/7AZyEYD3TIWOIfZLAKsopA/zh-cn_image_0000002792862882.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=1628EE13D5378A5FC75FD9484428223B3F2297394B041677356E828BFBD0EB80 "单击放大")
* Details区域：展示详细的IO数据，包括开始时间、进程信息、线程信息、IO类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Laz_mkdSTX2HXI9-NJ_wVQ/zh-cn_image_0000002821742773.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=D384E4274A02419A4D0EE6E8C778A0D773F699CF9DFB879D58639F562E72BAD1 "单击放大")

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes展示应用逻辑写的详细数据，Logical Reads展示应用逻辑读的详细数据，Physical Writes/Reads用于展示应用物理读写的详细数据。通过点选子泳道中的条块或框选子泳道，查看特定的统计数据。

* 点选子泳道中的条块，**Slice Detail**区域展示详情数据，包括IO的开始时间、所属进程、所属线程、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/FdP_UCRUQEOeY4zBahItkg/zh-cn_image_0000002793022844.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF9F708AFBAEFF763E1572B9DF5927CB05E94CDEA53676F0EC037FC1E87DD7FB "单击放大")

* 框选子泳道，**Details**详情区查看选定时间段内的详细数据，包括IO的开始时间、进程信息、线程信息、类型、单次时延、单次字节数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/xjgMqRTiSge61q91--Wacg/zh-cn_image_0000002821742785.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=73E6C99E073B265EB340316CDBF7C54C01F2B97E0C99C17614CEFB68EEDF9455 "单击放大")

## 查看整机IO耗时

File System IO泳道显示整机的逻辑读、逻辑写、物理读写累计次数和字节数，具体统计项如下。默认显示所有的统计项，如需取消查看某项数据，可在File System IO泳道的右上角取消勾选。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/W0l40x-mRbajyCtkd8GdhA/zh-cn_image_0000002821742789.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=17E0E51334F8A27771758904E645667E83A05253ACAA87AE26AE54D9536CE5EE)Logical Write Bytes：逻辑写的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/7fSXnUZuSaKNTMvimhgV6Q/zh-cn_image_0000002821742795.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFCD240BD2B789B9C5C9ADEEBB647A9C64DBC704E1373FC92DA606C391876BC6)Logical Read Bytes：逻辑读的累计次数和字节数。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/-3EfGC6kTTie81ZYovBL_A/zh-cn_image_0000002792862876.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=7945BC3F16F7334A47ECB8AEEFAD39637C2D0296C77C679DE7B052170F236F96)Physical Write/Read Bytes：物理读写的累计次数和字节数。

主泳道包括Logical Writes、Logical Reads、Physical Writes/Reads三条子泳道。Logical Writes子泳道展示整机逻辑写的详细数据，Logical Reads子泳道展示整机逻辑读的详细数据，Physical Writes/Reads子泳道展示整机物理读写的详细数据。

框选File System IO主泳道或子泳道，**Statistics**区域以进程维度展示选定时间段内的IO统计数据，包括进程信息、IO类型、次数、字节数、最小时延、最大时延、平均时延、平均方差时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/2EsteI-DT3eiRU60atI98w/zh-cn_image_0000002821742779.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=961D75B4E820A83E996BC8ECA3BA4B01CAA293FB6BE13E993132399CE0549E5B "单击放大")

单击主泳道或子泳道的Statistics区域中任意一行，右侧**More**区域中会显示详情数据，包括IO的开始时间、线程信息、单次时延、单次字节数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/kXdcOU8NQ9arWiOwlPnJOQ/zh-cn_image_0000002793022850.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB18F38C37C2B025BB95033585C070822D6119646D8636260B08B7F7D744DE72 "单击放大")

点选子泳道中的条块，展示条块对应时间区域的整机IO聚合数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DV4ioZFYRBiVbwqiWEKuKg/zh-cn_image_0000002821742777.png?HW-CC-KV=V1&HW-CC-Date=20261230T011642Z&HW-CC-Expire=31536000000&HW-CC-Sign=E737F8984EE787B55AFFE37A4E161673877AE8883E3FBE5A15A79CAEF81D4DCD "单击放大")
