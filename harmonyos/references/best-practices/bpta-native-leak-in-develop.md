---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-native-leak-in-develop
title: 开发态快速定位Native泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 开发态稳定性分析 > 资源泄漏类问题分析 > 开发态快速定位Native泄漏
category: best-practices
scraped_at: 2026-12-01T17:27:14+08:00
doc_updated_at: 2026-11-09
content_hash: sha256:c01019f54bde917fcaff749a8b96de791ffbd9641a611861893563f8e1524f05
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
   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](bpta-arkts-leak-in-develop.md#section1596252143114)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认原异常对象不再存活，内存恢复正常且无新增泄漏。

### 使用Native Heap分析

1. 复现与日志获取：使用DevEco Studio Profiler的Allocation模板开启统计模式录制泄漏场景，重复多次操作疑似泄漏场景复现问题。
2. 识别泄漏点：点击Native Heap泳道，在下方详情Call Tree标签页中选择Created & Existing，查看内存占比较高的调用栈。
3. 分析调用栈：优先在调用栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。
4. 代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。
   * 业务逻辑无异常：则为ArkTS引用导致Native泄漏，参考[ArkTS内存泄漏分析案例](bpta-arkts-leak-in-develop.md#section1596252143114)。
   * 业务逻辑存在异常：修改相关代码。
5. 修复与验证：修改代码后，重复步骤1～2，确认内存曲线回归平稳。

分析整体流程图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/KxWfaB-mRl6bbDVrTMaX5Q/zh-cn_image_0000002747227797.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D95788B46ABE3A04205FB1C8673FCD93FCFC7DE837D13096B49F405180056C2 "点击放大")

## Native内存泄漏分析案例

### 使用Native Leaks分析

**案例背景**

现象：本案例中，有个场景存在内存泄漏：多次反复操作，应用内存占用持续上涨。

初步判断：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的“阶梯式增长”，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/kjdCC_vwSU2yrKYIcayyfA/zh-cn_image_0000002717617758.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=73AE355CF3D226644F03F69C4BBD253938A125760166FA2EDDD5185781A5F957 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/WU6FRb1ASwK6EKq29-eMOA/zh-cn_image_0000002747297713.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85F698CD030663D4845FB9CE7786B37D5C7C6F40C90571CB10E41B84068CC7C "点击放大")

### 分析流程

1. 通过Native Leaks录制泄漏内存对象

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/VJ90ruWhRLWsCW0StCM5jA/zh-cn_image_0000002747217627.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BCCFDFAB36410DB52363F310BFD75E2657B5AA2FE711A2AF04B89D18CB69E2D "点击放大")

   2. 录制Native Leaks需要关闭统计模式，同时开启录制异步栈（便于追溯到业务代码）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/-WpVvltWSKOSFDN3RMKpzg/zh-cn_image_0000002717777682.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=00E704A513D6F2AA92D2D27DDB695F01B505411CB008A6343E2B26FB7CB4A585 "点击放大")

   3. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/6BLdM7SyTY2AqS0FOkl-cA/zh-cn_image_0000002717617762.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC0AA74EBC0FBD80D20CB73E87570E4C4E9ECD3FAFEE6F57C7FFB0721F94732C "点击放大")
2. 查看泄漏对象
   1. 查看Native Leaks泳道，泳道中“X”表示检测点存在泄漏对象。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/l7Zqn4VYS_iRqtGDi_jc-Q/zh-cn_image_0000002747297715.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE9211B53816C9DCB6C6A3F209673FD8AEFBD3728CBC94D772830F2FBD383E5B "点击放大")
   2. 点击“X”，底部详情区域点击任意一行调用栈帧，查看泄漏对象详情。Symbol Name显示格式：线程名（内存地址）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/WONKqch-S6CjHFExVu_ctA/zh-cn_image_0000002747217629.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=E49026933D911693A683CFA85DE73484D628E573D098CD2D00F03E3AA93CCE54 "点击放大")
3. 分析泄漏对象调用栈

   根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/UwD5Lk1WR9WpcL3Ud5tbDw/zh-cn_image_0000002717777684.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F575CB2BD5105D4A6C0895DA9CFB5A320212187B95705CC3A169776C43384E9 "点击放大")

### 优化修复

1. 修改代码增加free方法释放内存。
2. 重新运行应用，再次使用Allocation录制内存分配栈。
3. 重复多次操作泄漏场景。
4. 验证结果：
   * 内存曲线无明显上涨，每次退出后回落至基线。
   * Native Leaks未检测到异常泄漏对象，泄露问题已修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/ErLFqcZLS5aISEhJXOCwsw/zh-cn_image_0000002717617764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7E416DD5FD82067EB88B6EB24D96D3CC4251E10D217D0EC03A2FEFF0A441545 "点击放大")

### 使用Native Heap分析

**案例背景**

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Native Heap内存占用呈现“阶梯式持续增长”趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Native Heap曲线，呈现出典型的“阶梯式增长”，确认存在Native内存泄漏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/AOGTv1vGT0iy8h0X6OLtuA/zh-cn_image_0000002645100770.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=384868A9E0DBB97C6DBAA3117A2CD5001D479FE39B72F97C58B04B43383C301D "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/DyjElJJgQAyC6rgZvL9tug/zh-cn_image_0000002644940868.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=45465CBBE462D59C9263FBDFD611D47F3E989A3903CC98EC3B741449EF2F6FD8 "点击放大")

**分析流程**

**步骤1：通过Allocation录制泄漏场景**

1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息，memory mapping信息，调用栈信息。这些信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/OTQ2iN0jRICu7-UTITNGgA/zh-cn_image_0000002675100575.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=2983BE4B1E7FB3D2F5AF81249ED77998B9416EC4678D1B1738FF0D3FB65EAC7B "点击放大")

2. 开启统计模式，同时开启录制异步栈（方便追溯到业务代码）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/QiwO2D_2RPO-_fQtAvQgWA/zh-cn_image_0000002675020723.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=000C2B1C76FDF731792F0AA454A7C492760520AE12309CD87C8DDDF49C387703 "点击放大")

3. 点击按钮启动录制并复现问题场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/-G0nwgeIQLe5zHbh-GirEg/zh-cn_image_0000002645100772.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B48C63C2AFBF9BA88C36108AF77BDB8B59784EFFCE3390261BA48ADC27D5040 "点击放大")

**步骤2：查看内存分配栈**

1. 框选All Heap中的Native Heap子泳道。
2. 在下方详情区的“Statistics”页签中选择Created & Existing。
   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/ef_qXiQeT_iaNE_w9BTN_g/zh-cn_image_0000002644940870.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=E68C26185143A278EFCDA93970A9A3E600CF94ACC5DCB9402C03F26A57B1E2C9 "点击放大")

3. 切换到“Call Trees”页签，该部分数据展示了详细的内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/tZ5PXESETI6THH9y6udQdQ/zh-cn_image_0000002675100577.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F5C14135314275B1071505341554C37E5F71B76D9DDB6D8635D1C90700AC65 "点击放大")

**步骤3：分析内存分配栈**

优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码malloc中进行了缓存操作，但未添加free方法释放内存。

* Category中亮色代表开发者调用栈，其中绿色代表ArkTS栈帧，橙色代表Native栈帧；灰色代表系统调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/VJpZ4jNTQuy-LQPusuERsw/zh-cn_image_0000002675020725.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=4578E3F5448CCADEB52136A271F99993E03879EE02E46296322229AB568D82DB "点击放大")

### 优化修复

1. 修改代码增加free方法释放内存。
2. 重新运行应用，再次使用Allocation录制内存分配栈。
3. 重复多次操作泄漏场景。
4. 验证结果：
   * 内存曲线无明显上涨。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/qjGNJG9lTvWF-kG9pmBz9w/zh-cn_image_0000002645100774.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D6EE5635D8E339E6042B38AF3A20EC6DEDBFFE4F857E19843CF1DE209F42DA2 "点击放大")
