---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-kernel-memory-analysis
title: 分析内核态内存
breadcrumb: 最佳实践 > 性能 > 性能分析 > 分析内存占用问题 > 分析内核态内存
category: best-practices
scraped_at: 2026-12-08T14:48:47+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:f2c7e5684b537a61c023ee316a76d7e9f03d6575cf6faf9b5b4a6a19e6f54291
---

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。
2. 点击Allocation选项。
3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/sBHl5Kb9T9C8b73vWgb9-w/zh-cn_image_0000002829343329.png?HW-CC-KV=V1&HW-CC-Date=20261208T064847Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B1F86FB5164C182B5D8498886BE37D1D4974900F7E92906FDD314A3BCFE8BEF)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/bz2LIvGJTb61zl0OpLjHYw/zh-cn_image_0000002829303281.png?HW-CC-KV=V1&HW-CC-Date=20261208T064847Z&HW-CC-Expire=31536000000&HW-CC-Sign=19BDB1E234C94E5DE126C16B08DE74313CA641EB677CE3409CCFC3F6AADA2121)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/FJnoKyNHR6-E9Z8TIAXXAQ/zh-cn_image_0000002800943400.png?HW-CC-KV=V1&HW-CC-Date=20261208T064847Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EAAB9F7A97F3CF39E72974F8A95FF0E1D160A16BAF8E18F1F8D6FF1711C08B4)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/XmDtTyu7S4SJUMa5a_xatA/zh-cn_image_0000002800783472.png?HW-CC-KV=V1&HW-CC-Date=20261208T064847Z&HW-CC-Expire=31536000000&HW-CC-Sign=2878D04E99917AF0CC1D849065F5BA2C2B0AB8C2091A8616BE877F97564A949D)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；
* GL：应用使用的GPU内存；
* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](../doccenter-app-quality/bpta-stability-leak-way.md#section728319329442)中的ashmem、ION内存泄漏分析方法。
