---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-develop
title: 开发态快速定位Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 开发态稳定性分析 > 资源泄漏类问题分析 > 开发态快速定位Native泄漏
category: best-practices
scraped_at: 2026-12-08T14:48:54+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:2fb40a198caeef61c0f642a12a5cab34d3826591e1c56ad2ca9451abeeef9d78
---

## 概述

Native内存泄漏是指在C/C++层（通过NDK或系统底层）分配的内存，由于未正确释放而导致的泄漏。本文将通过高频泄漏场景和Native内存泄漏分析案例，帮助开发者快速定位应用中的Native内存泄漏问题。

## 常见泄漏场景

**Native自身异常导致泄漏**

* 基础对象泄漏：使用malloc/new等手动分配堆内存后，因未调用free/delete、提前返回或指针丢失，导致内存无法回收。
* 循环引用：多个shared\_ptr或sptr之间相互持有形成环，导致引用计数无法归零，无法自动析构。
* 生命周期管理不当：通过系统接口申请的原生资源（如文件句柄、NativeWindow、相机会话、编解码器等）在使用完毕后未调用资源对应的释放接口，造成内核或系统服务资源泄漏。
* 过量缓存：为提升性能引入缓存，但未设上限或淘汰策略有缺陷，造成缓存内容持续增长，内存被长期无效占用。
* 业务过载（消费不及时）：生产者持续产生数据，而消费者因逻辑错误、阻塞或处理能力不足停止消费，导致缓冲队列无限积压，内存急剧膨胀。
* 业务过载（资源消耗极大）：业务一次性申请超大块内存，或同时持有多个高消耗资源（如高分辨率解码、模型纹理），超出设备可用内存上限。

**ArkTS引用导致Native泄漏**

* 跨语言导致泄漏：ArkTS对象通过NAPI持有Native对象，因Finalizer缺失、未实现或GC不可达导致Native对象永远无法释放。

## 标准化排查流程

主要有以下两种排查Native泄漏的方式：使用Native Leaks分析和使用Native Heap分析。

* Native Leaks适合检测明确的内存泄漏点（如基础对象泄漏等），可以直接定位到代码位置。部分场景可能检测不到泄漏点。
* Native Heap适合检测复杂泄漏模式（如生命周期管理不当，过量缓存等），需结合调用栈和业务场景分析。

建议优先使用Native Leaks分析，如未检测到泄漏点，则使用Native Heap结合调用栈进行分析。

### 使用Native Leaks分析

1. 复现与日志获取：使用DevEco Studio Profiler的Allocation模板关闭统计模式录制泄漏场景，重复操作多次以复现疑似泄漏问题。
2. 分析泄漏对象：在Native Leaks泳道中定位异常存活的对象。
   * Native Leaks泳道检测到泄漏点：点击查看泄漏对象，分析泄漏对象的调用栈。
   * Native Leaks泳道未检测到泄漏点：参考使用Native Heap分析。
3. 分析调用栈：根据泄漏对象的调用栈，跳转至对应代码调用函数，锁定异常调用点。
4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。
   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](../doccenter-app-quality/bpta-arkts-leak-in-develop.md#arkts内存泄漏分析案例)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认原异常对象不再存活，内存恢复正常且无新增泄漏。

### 使用Native Heap分析

1. 复现与日志获取：使用DevEco Studio Profiler的Allocation模板开启统计模式录制泄漏场景，重复多次操作疑似泄漏场景复现问题。
2. 识别泄漏点：点击Native Heap泳道，在下方详情Call Tree标签页中选择Created & Existing，查看内存占比较高的调用栈。
3. 分析调用栈：优先在调用栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。
4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。
   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](../doccenter-app-quality/bpta-arkts-leak-in-develop.md#arkts内存泄漏分析案例)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认内存曲线回归平稳。

分析整体流程图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/ro0TfGSqRy2AtHis9p12EA/zh-cn_image_0000002829085419.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C9FFED55960E4342490FF71912E41E8281F25E5B41864B84040E4997AE9BFEE "单击放大")

## Native内存泄漏分析案例

### 使用Native Leaks分析

**案例背景**

现象：本案例中，有个场景存在内存泄漏：多次反复操作，应用内存占用持续上涨。

初步判断：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的“阶梯式增长”，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Z2cC0hS4QG6lERjhpkBO1g/zh-cn_image_0000002800685528.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=61D25E1D2904834F07014E6E77F4DB172667AD65CC478248E637864118E40504 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/DtCPmTGsT9ivEUaGmeboPQ/zh-cn_image_0000002800525568.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=205736C35B53857FA604E3AF13FB049EFAA4F2CD7C102C0771C553B0559652CD "单击放大")

### 分析流程

1. 通过Native Leaks录制泄漏内存对象

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/vuBZIPDRQ7euVb28kG75OA/zh-cn_image_0000002800685512.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=956DE361B333E7461A5261D1963625056E16F7AFE10D7025EE24637BA1DEA7B3 "单击放大")

   2. 录制Native Leaks需要关闭统计模式，同时开启录制异步栈（便于追溯到业务代码）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/o8s5iXCUTMW1GniooZnQsQ/zh-cn_image_0000002800525574.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0A9623130820AD515781BD045A3D2B0F876ECD8787351EDEF0202A069FE5248 "单击放大")

   3. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/CoEJfS-AQSmJ68YLpCWkYQ/zh-cn_image_0000002829205367.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=55963EDAA4D5582EAE73BDBDD9B80C4176787BB872B85AFD420E995A0C3DCB64 "单击放大")
2. 查看泄漏对象
   1. 查看Native Leaks泳道，泳道中“X”表示检测点存在泄漏对象。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/NCpno1WxRlC0kOBSZu51CA/zh-cn_image_0000002829085435.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F957AE5ED4048A6152134629D33D6C3C8155E6C67C65DE0E8929C0BEC418CA4 "单击放大")
   2. 点击“X”，底部详情区域点击任意一行调用栈帧，查看泄漏对象详情。Symbol Name显示格式：线程名（内存地址）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/0W3IN_5kTpW4dvmPSwDWww/zh-cn_image_0000002829205375.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=54069BAA5996EA37444F081E39A2FE5EABE9027FEFE60F168DE4A56CB6608050 "单击放大")
3. 分析泄漏对象调用栈

   根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/QudCrrWeTVKKXfUSFzVlbQ/zh-cn_image_0000002829085441.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5872CEB841E823E4413927F72F28F477235046F46BCFA2BF321578136148AF1 "单击放大")

### 优化修复

1. 修改代码增加free方法释放内存。
2. 重新运行应用，再次使用Allocation录制内存分配栈。
3. 重复多次操作泄漏场景。
4. 验证结果：
   * 内存曲线无明显上涨，每次退出后回落至基线。
   * Native Leaks未检测到异常泄漏对象，泄露问题已修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ShJM635LR0mYdSx1VtQ_OA/zh-cn_image_0000002829205361.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=C829123823E499702390EB135727B8830BD483732CD5D12A9669BEFE3795F677 "单击放大")

### 使用Native Heap分析

**案例背景**

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Native Heap内存占用呈现“阶梯式持续增长”趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的“阶梯式增长”，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/T9sweamQQlumfJTPcBwv7A/zh-cn_image_0000002829085433.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=71F90900007ECBCFE89116350FF147519B06BB11019497F25016E0CE4EBB73CA "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/qMEsT6UbR8KK7MT3OPiY4w/zh-cn_image_0000002800685518.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82B925C3180BBDFCE0CD1A68D142FAD477709D7BE604F54F03FEC585DCD5C21 "单击放大")

**分析流程**

**步骤1：通过Allocation录制泄漏场景**

1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/dh8yGQz6RLGFhd7HjzygxA/zh-cn_image_0000002800525558.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=474F2EC4575C4FD77A855886262E02F4CAFB998320A642BD0145A09C3BCE457B "单击放大")

2. 开启统计模式，同时开启录制异步栈（方便追溯到业务代码）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/WSIT87gAREeaLkgwk-aOag/zh-cn_image_0000002800685504.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=278B235CBA247A807F1C622FE9B7D78F2B7444DBB0EA3CF7A7CF03F340BEDDCE "单击放大")

3. 点击按钮启动录制并复现问题场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/RRnOnLHOTQCYoJOg5AkWQw/zh-cn_image_0000002829205373.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=46DD05C2A722FFFB27B3F3CA5BDE710F98EF9A3B225EBC8C076103D850525666 "单击放大")

**步骤2：查看内存分配栈**

1. 框选All Heap中的Native Heap子泳道。
2. 在下方详情区的“Statistics”页签中选择Created & Existing。
   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/8XBV5lCuTja0F_K2pc7LnQ/zh-cn_image_0000002800685522.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CDB8985F02C3A2522D0086B2A0E2114BD1D24EDCFCA144D02A87B950B0AF76D "单击放大")

3. 切换到“Call Trees”页签，该部分数据展示了详细的内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/IRYhUKrbR4mrrE1lzdDmEA/zh-cn_image_0000002829085421.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A453D70D969342EA2B035643C6570CEE9BBFA1AFC1DCE58F1239AE077735CB3 "单击放大")

**步骤3：分析内存分配栈**

优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

* Category中亮色代表开发者调用栈，其中绿色代表ArkTS栈帧，橙色代表Native栈帧；灰色代表系统调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/9EF4GQrSSH-V4E8KS3NcWw/zh-cn_image_0000002829085425.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C12346CF768A32238B9B36D6293309D350AFDF645DC7E961CB220A2ACCF654 "单击放大")

### 优化修复

1. 修改代码增加free方法释放内存。
2. 重新运行应用，再次使用Allocation录制内存分配栈。
3. 重复多次操作泄漏场景。
4. 验证结果：
   * 内存曲线无明显上涨。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/P7zs6j6wQgie1cujAP7X0g/zh-cn_image_0000002829205383.png?HW-CC-KV=V1&HW-CC-Date=20261208T064854Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF0DCEE96131DA5BCD8712CF97B558736D443691C26C8799C3C65B494BFB06D "单击放大")
