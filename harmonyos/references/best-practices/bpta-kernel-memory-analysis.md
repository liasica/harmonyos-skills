---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-kernel-memory-analysis
title: 分析内核态内存
breadcrumb: 最佳实践 > 性能 > 性能分析 > 分析内存占用问题 > 分析内核态内存
category: best-practices
scraped_at: 2026-12-16T17:15:22+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:edf1d422ed3fdc980aa05b5d460d5d13416db8c5e95cc98d3ab738be0456d5d0
---

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。
2. 点击Allocation选项。
3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/emQZaqPXR46M5lHiSSg6ag/zh-cn_image_0000002835942419.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7CB289C29651E2E1572FD07CE215531DC16FFB590FBE04A42350F3F2B669CEC)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/gePy70adQX6yrapMbQbNiQ/zh-cn_image_0000002807502426.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=C834C4DD731628172048E1F827689D72FDC4FDE29714FB87D1B1B8277754561E)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rQ0HFLC2SFuL_yP5RRyFRw/zh-cn_image_0000002807782418.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41C99266C6899E5499756D871B07B1B66470B31CAAF42948E64CDC7C7C4CDC7)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/5MabTGC9R_OsnXddMC7tBA/zh-cn_image_0000002835662419.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FDD723BD6275B41A897F83F6E2B684EA770864DD7F4CE3342DB0278C53F2B93)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；
* GL：应用使用的GPU内存；
* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](../doccenter-app-quality/bpta-stability-leak-way.md#section728319329442)中的ashmem、ION内存泄漏分析方法。
