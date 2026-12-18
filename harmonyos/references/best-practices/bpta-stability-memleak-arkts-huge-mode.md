---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-memleak-arkts-huge-mode
title: 申请超大对象导致OOM故障模式说明
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 稳定性故障模式说明 > 内存泄漏故障模式说明 > ArkTS内存泄漏故障模式说明 > 申请超大对象导致OOM故障模式说明
category: best-practices
scraped_at: 2026-12-19T07:35:38+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:96c7fe24176c7e6088dc2f080b2a5e70fa789ef9f3285349533ca41df25d3f86
---

## 概述

本文旨在指导HarmonyOS应用开发者定位因单次申请超大对象导致的ArkTS OOM（Out of Memory，内存溢出）故障。开发者可通过查看崩溃日志中的Error message进行判断。若显示单次申请对象内存超大，则表明本次OOM由单次申请ArkTS内存过大引发。

## 根因描述

应用代码一次性申请超大内存，致使ArkTS内存超出虚拟机剩余可用堆内存，从而触发ArkTS OOM故障。

**说明** 

OOM故障根因是否为单次申请对象内存过大，无固定判定阈值，取决于应用剩余内存：剩余内存充足时可申请大内存对象，不足时则易触发ArkTS OOM故障。

## 超大对象分配OOM问题分析思路

### 分析步骤

1. 开发者需获取OOM时产生的jscrash日志。运维态可通过[订阅崩溃事件](../harmonyos-guides/hiappevent-watcher-crash-events-arkts.md)获取，开发态可在DevEco Studio -> log -> FaultLog中获取。
2. 查看jscrash日志中的Error message，若申请内存较大，则可能为一次性申请超大内存导致OOM。
3. 查看崩溃日志中Stacktrace的ArkTS崩溃堆栈，定位到具体申请内存的代码位置。崩溃日志示例如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/MNRrNrq8RaeRGRynDdgvlg/zh-cn_image_0000002838550949.png?HW-CC-KV=V1&HW-CC-Date=20261218T233538Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F59CEB502D5FF63AA6143A80F62EE5E5A1AC96B42D62424B85067F9E54353CE)
4. 开发者对申请内存的代码进行优化，避免一次性申请超大内存。

### 关键字

Error message：崩溃日志中Error message部分显示错误信息。若Error message中包含OutOfMemory及AllocateHugeObject字段，且申请内存size超大，可据此确认本次OOM原因为申请超大对象。

## 故障案例分析

### 一次性申请超大对象OOM案例

**问题现象**

开发者单击应用“Allocate huge\_obj”按钮，应用申请超大内存，触发应用进程闪退，系统生成jscrash日志和rawheap二进制快照文件。

**代码示例**

在Index.ets文件中，前端按钮调用HugeObj()函数，在函数中一次性申请500MB内存触发应用进程OOM故障。问题代码如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/71poAiX6TLqbQfKCc2ip-Q/zh-cn_image_0000002810551034.png?HW-CC-KV=V1&HW-CC-Date=20261218T233538Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4B5B4634F5ADAFC0661B64B274CF2B94FE89ABE404B3840D0CCEE25D0A66303)

**问题分析思路**

1. 应用崩溃后，通过[OOM故障事件订阅方式](bpta-overview-of-arkts-memory-leaks-overview.md#section844818101813)获取崩溃日志，崩溃日志如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Wex1WTsYQ9C2dqL4ekOBsQ/zh-cn_image_0000002838670965.png?HW-CC-KV=V1&HW-CC-Date=20261218T233538Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CFAA49C8B45729BEC9A288047186577BCC977B0D014C6B8289C5D038B221C83)

2. 查看崩溃日志中的Reason字段为OutOfMemory，明确应用进程崩溃原因是OOM故障。

3. 查看Error message信息里申请的内存大小，发现应用一次性申请了500MB左右的超大内存，导致堆内存达到上限。

4. 分析Stacktrace崩溃栈信息定位到具体申请内存的ArkTS代码，发现是Index.ets文件第11行申请的内存触发了OOM。

**问题结论与总结**

本次应用崩溃是由于一次性申请了500MB超大内存，应用ArkTS内存超过虚拟机堆内存上限，触发了ArkTS OOM（Out of Memory，内存溢出）故障。通过分析Stacktrace崩溃栈可以定位到申请内存的代码位于Index.ets文件第11行。

**修复建议**

优化内存申请逻辑，避免一次性申请超大内存。开发者可以尝试先申请一部分，在使用完并释放后继续申请。ArkTS内存堆上限较低，如果开发者需要在应用中长期记录大量信息，可以将信息记录在[Ashmem](../harmonyos-references/js-apis-rpc.md#ashmem8)等其他类型内存中。
