---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-performance-guide-reading
title: 性能概览
breadcrumb: 最佳实践 > 性能 > 性能概览
category: best-practices
scraped_at: 2026-12-16T17:15:21+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:6b39473d1b5c63a89eafcfde15b116ee10b8d86b42d1beba4b6e751be27b8444
---

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/FsCKbeGOQLWSjLI8JDBhaQ/zh-cn_image_0000002835662323.png?HW-CC-KV=V1&HW-CC-Date=20261216T091521Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CF92CFDA504711D8AC1CEB826A2E1E35DBC83955DFC51C3B27345D6B3BCD8B)

性能调优贯穿于HarmonyOS应用开发的整个生命周期中。开发前有性能最佳实践和指南等赋能套件让开发者快速上手学习。开发过程中有性能工具开发套件覆盖应用开发各阶段。应用开发完成上架后有专业的性能测试工具检测应用性能指标。本文重点介绍应用开发过程中使用性能工具与性能优化文章定位分析性能问题流程，目前DevEco Studio主要集成了四种性能工具，在不同的开发阶段各有侧重，主要分为性能问题检测类工具和性能问题分析类工具。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/mVW53XJARiaQcwsVGAZskA/zh-cn_image_0000002835942323.png?HW-CC-KV=V1&HW-CC-Date=20261216T091521Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F0FAF6A64F084AF05D992AD2C487CC288E6E8D5F4042CCCBB7308FC2A9DC8A)

## 性能工具集定位分析性能问题流程

体检工具和代码检查工具联动：针对共性问题触发代码白盒检查，通过性能规则精确发现开发者开发过程中引入的性能问题，并给出具体的修改建议和范式。

体检工具和调试&调优工具联动：部分不能通过具体规则拦截的性能问题，跳转到调试&调优工具进行分析，分析并行化、组件耗时、页面层次等具体问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/oU1Dr62LQUSB2kvN1gTnQA/zh-cn_image_0000002807502332.png?HW-CC-KV=V1&HW-CC-Date=20261216T091521Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DB12F597B4EA217DC1699C1E21DAAFC297E7F63396900A2BAB2A9111BF62106)

1. 检测发现性能问题，在代码编辑阶段可以使用Code Linter代码检查工具对代码进行单个文件或者文件夹进行静态代码扫描；同时在应用功能开发完成后，在运行态可以使用应用体检工具检测应用运行过程中的性能问题。
2. 以应用体检工具为主，对于动态运行检测发现的性能问题，提供三种修复问题的路径：

   * 根据跳转的官网性能指导来修改发现的性能问题。
   * 根据检测结果的问题页面，触发该页面源文件的Code Linter静态性能检查，根据静态检查结果跳转到官方最佳性能实践指导修复性能问题。
   * 根据检测结果的过程性能文件，跳转到DevEco Profiler导入该文件深入分析，定位发现性能瓶颈点。

## 解决应用性能问题的策略

构建以体检工具为主，调优工具为辅的性能工具集，通过应用体检发现问题并给出修复建议。

### 滑动卡顿丢帧和时延类问题

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/MiFRpWUXRtCVuggnC0daxQ/zh-cn_image_0000002807782322.png?HW-CC-KV=V1&HW-CC-Date=20261216T091521Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C3A0CC1519D994CACE6545AECAF9A1DDAAB41B1D7CA387F5F57991BB0E3913D)

应用体检工具AppAnalyzer目前集成了场景化体检、规则体检和上架前体检，对于滑动卡顿丢帧和时延类性能问题，这类问题的定位思路如下：

* 打开应用体检工具和应用、连接设备，选择体检场景或者自定义选择性能检查项，点击开始执行应用体检。
* 执行检测过程分为自动检测和手动检测，手动体检需要根据提示完成手动操作应用。应用体检工具会自动分析发现应用执行过程中的性能问题，将检测结果呈现给用户，用户重点关注未通过项。
* 查看报告里面的可能故障原因和更多耗时数据，可以获取导致性能问题的原因。点击报告里面部分时间超链接可以拉起Profiler深入分析问题，点击查看截图超链接可以查看操作过程中的截图，点击方法名超链接可以跳转到问题代码，点击优化建议超链接可以获取对应问题的优化建议。根据优化建议优化性能问题后可以再次执行体检过程查看优化后的效果。

### 内存类问题

对于应用的内存类问题，DevEco Profiler提供了[基础内存：Allocation分析](../harmonyos-guides/ide-insight-session-allocations.md)和[内存泄漏：Snapshot分析](../harmonyos-guides/ide-insight-session-snapshot.md)能力：

* [分析ArkTS/JS内存](bpta-arkts-js-memory-analysis.md)：DevEco Studio中Profiler Snapshot模板支持采集堆内存快照和对比功能，且每次采集快照前都会触发垃圾回收（GC），通过对比操作前后的两个堆内存快照，可以直观地识别内存占用的根本原因，分析新增对象是否应被回收，并通过对象引用链找到合适的断点，从而解决问题。
* [分析native内存](bpta-native-memory-analysis.md)：DevEco Studio Profiler插件的Allocation模板，通过对基础库的malloc，free等函数进行插桩记录，可以抓取native内存分配释放记录，包括大小和堆栈等数据，用以分析native内存的占用问题。
