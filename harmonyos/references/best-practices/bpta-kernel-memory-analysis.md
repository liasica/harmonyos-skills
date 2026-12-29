---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-kernel-memory-analysis
title: 分析内核态内存
breadcrumb: 最佳实践 > 性能 > 性能分析 > 分析内存占用问题 > 分析内核态内存
category: best-practices
scraped_at: 2026-12-29T10:56:54+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:93e2bcbab66eff0836f25d615cf0bc4b41151757b89b1736c5f55f47a186aee5
---

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。
2. 点击Allocation选项。
3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/CmD82QetSy21s3ToxzVC8g/en-us_image_0000003600201560.png?HW-CC-KV=V1&HW-CC-Date=20261229T025653Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1FEB9D48C9F3F575966049523D8CC1B178F03198F6ACC3B9E5F2FB68BA9EE7D)
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/dc4_zaYmRIKESAb9lRRdfQ/en-us_image_0000003600082072.png?HW-CC-KV=V1&HW-CC-Date=20261229T025653Z&HW-CC-Expire=31536000000&HW-CC-Sign=B23EE320C6BE8B76443E61EC2006BF2AF610F7FF99AB9596C5ADAA65E085364D)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/eKHdHKBHRqiRq2cNdBHtjQ/en-us_image_0000003600142019.png?HW-CC-KV=V1&HW-CC-Date=20261229T025653Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F45A790FCC378FA48C97E4A528D39002A105F094C1B05639F91C94C126CACB8)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/AnNwll-iQuGuK13wffuoMw/en-us_image_0000003600201561.png?HW-CC-KV=V1&HW-CC-Date=20261229T025653Z&HW-CC-Expire=31536000000&HW-CC-Sign=F865BE77A4F8346C1A297DA4322FCF4F64CBFCB31A408F4425252522A479590B)

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；
* GL：应用使用的GPU内存；
* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](../doccenter-app-quality/bpta-stability-leak-way.md#section728319329442)中的ashmem、ION内存泄漏分析方法。
