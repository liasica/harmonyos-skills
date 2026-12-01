---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-kernel-memory-analysis
title: 分析内核态内存
breadcrumb: 最佳实践 > 性能 > 性能分析 > 分析内存占用问题 > 分析内核态内存
category: best-practices
scraped_at: 2026-12-01T17:27:06+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:58e831ae9864517b3672cdece6630e063566f14e9ea4e783523ade4fc6464b7a
---

**DevEco 工具堆内存抓栈功能说明**

DevEco Studio Profiler插件Allocation模板可以帮助用户分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。

## 操作步骤

1. 打开IDE后，选择Profiler。
2. 点击Allocation选项。
3. 点击Create Session创建录制会话。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/b3wwxt-bRgq-2t5yAcKDAw/zh-cn_image_0000002370565340.png?HW-CC-KV=V1&HW-CC-Date=20261201T092706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D513084E2C0E9C1A6CEB1095F38A261D2A2123586799C4B0D45033AB86377B9 "点击放大")
4. 在筛选中勾选Memory。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/2RxKz0heQ5eXuMR3D39uNg/zh-cn_image_0000002404125005.png?HW-CC-KV=V1&HW-CC-Date=20261201T092706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A6D78A39971EFDA2672D2F247D25A5ADBC10DA019FB4B5D09C28BEB5006E56B)
5. 点击按钮开始抓栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/8s9XNFnBRTiD5TECbcXS2w/zh-cn_image_0000002370405452.png?HW-CC-KV=V1&HW-CC-Date=20261201T092706Z&HW-CC-Expire=31536000000&HW-CC-Sign=17FBA1B1DDD35E059B8935205756D5FABD5141055943F974B79608864B5BE362)
6. 录制完成后点击录制的结果，分析Memory中各内存的增长趋势。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/RSxEq-P-SOKzDfEHOtNNBQ/zh-cn_image_0000002404045177.png?HW-CC-KV=V1&HW-CC-Date=20261201T092706Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C8B59741E6ED84913A26592108CE22C02F1BAB888797581042719C38C52A98F "点击放大")

## 内存类型说明

* FilePage Other：应用使用的ashmem（Anonymous Shared Memory，匿名共享内存）；
* GL：应用使用的GPU内存；
* Graph：应用使用的ION（内核内存管理器）内存。

如果这类内存发生增长，往往会导致卡死、花屏等较严重的问题，遇到这类问题，需要尽快修复，具体分析方法见[内存泄漏分析方法](bpta-stability-leak-way.md#section728319329442)中的ashmem、ION内存泄漏分析方法。
