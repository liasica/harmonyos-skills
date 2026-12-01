---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-dma-leak-in-develop
title: 开发态快速定位DMA泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 开发态稳定性分析 > 资源泄漏类问题分析 > 开发态快速定位DMA泄漏
category: best-practices
scraped_at: 2026-12-01T17:27:13+08:00
doc_updated_at: 2026-11-09
content_hash: sha256:9c6882114a251a75c4327bf8c35b4f99ab1f57ac5883895a5abb807be1be2b9e
---

## 概述

在HarmonyOS中，DMA内存是指由DMA驱动分配的、支持多进程和多硬件之间共享访问的RAM内存（特别说明，DMA内存与ION内存是同一概念）。应用一般通过系统开放的ArkUI、图形和媒体的相关接口间接使用DMA内存。例如ArkUI中的XComponent、Image和Web组件，图形相关的ImageNative和NativeBuffer，以及AvCodec的编解码，图片的PixelMap接口等。当应用占用的DMA内存超过阈值时，即认为应用发生DMA内存泄漏。

本文将通过高频泄漏场景和DMA内存泄漏分析案例快速定位应用DMA泄漏的问题。

## 常见泄漏场景

应用通常通过系统提供的ArkUI、图形和媒体接口间接使用DMA内存（详见：[应用DMA内存泄漏故障模式说明](bpta-stability-app-dmaleak-fault-mode.md)），常见场景包括：

* **Image控件泄漏或缓存过多**

  应用程序中的Image控件未正确释放DMA内存，引发DMA内存泄漏，最终引发系统图像服务异常或应用崩溃。
* **ArkWeb控件泄漏导致内存泄漏**

  应用程序中的ArkWeb控件未正确管理ArkWeb控件的生命周期或缓存策略，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **使用Surface的NDK接口分配内存未释放导致内存泄漏**

  应用程序中，Surface的NDK接口分配的DMA内存未释放，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **XComponent组件泄漏或者缓存过多导致内存泄漏**

  应用程序中的XComponent组件未正确释放DMA内存，或组件缓存无限增长，引发DMA内存泄漏，最终引发系统异常或应用崩溃。
* **视频软硬编解码器API接口使用不当导致内存泄漏**

  应用程序中的视频软硬编解码器API接口使用不当导致视频解码/编码时分配的DMA内存未释放，引发DMA内存泄漏，最终引发系统异常或应用崩溃。

## 标准化排查流程

1. 复现与日志获取：使用DevEco Studio Profiler的Allocation模板开启统计模式录制泄漏场景，重复3-5次操作疑似泄漏场景以复现问题。

2. 识别泄漏点：点击All Anonymous VM中的VM:ION子泳道，在下方详情Call Tree标签页中选择Created & Existing，查看内存占比较高的调用栈。

3. 分析调用栈：优先在调用栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。

4.代码审查：结合调用栈，梳理相关代码中的内存持有逻辑，定位泄漏根因。

* 业务逻辑未发现异常：参考[附录：查看进程中DMA内存信息](bpta-dma-leak-in-develop.md#section53218913389)并结合DMA内存信息分析。
* 业务逻辑存在异常：修改相关代码。

5.修复与验证：修改代码后，重复步骤1，确认内存曲线回归平稳。

标准化排查流程整体流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/hap4WMMZRXyGpBEU1duEog/zh-cn_image_0000002675100563.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F34468E37BDDC18AC32862A9D79815E034CB930752A7078EA8D7A8CE66C247D "点击放大")

## DMA内存泄漏分析案例

### 案例背景

**现象**：本案例中，通过反复操作复现问题场景，观察到应用Graph内存占用呈现“阶梯式持续增长”趋势。

**初步判断**：使用Allocation统计模式录制内存上涨过程，观察Memory泳道中的Graph曲线，呈现出典型的“阶梯式增长”，确认存在DMA内存泄漏。

* **Graph子泳道**：应用使用的DMA内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/A_VxGYFDRR-Jc9RURBDc8Q/zh-cn_image_0000002675020711.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B64411C9B59D65554E648EC7D35AB982CA1648F4667C061D9ACF4C3C3C2A00E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/FhCHvwM2Twm_pnFJxmwVxg/zh-cn_image_0000002645100760.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=C99249C56C8AB8E8A3D5C5A13B320D250C75BA0E6A088DAEA512A98148F330F7 "点击放大")

### 分析流程

1. **通过Allocation录制泄漏场景**

   1. 基于DevEco Studio Profiler插件的Allocation模板分析堆内存分配、释放的信息以及调用栈信息。堆内存信息中包括已释放内存和未释放内存。操作步骤如下：启动应用进程，选择Profiler工具 → 选择设备与应用进程 → 选择Allocation模板 → 创建Session → 配置录制选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/v7Sk6FtrQHCKM90GNOBfQQ/zh-cn_image_0000002644940858.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=449673ADDB8707FDADCE0F8DA4DBE491C90D5F38DA21CAF539376C4FE59C7A33)

   2. 开启统计模式，可以打开JS栈记录和异步栈记录开关。由于DMA内存的分配频率相比于NativeHeap的Malloc更低，因此可关闭Malloc采集，减少对DMA内存分析的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/lplLmyvGRIejTI9leWGTgQ/zh-cn_image_0000002675100565.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E1FDB30E436BDD137F7B6DE432A4695B35E618150AABE9661BF0D2A487D6E4 "点击放大")

   3. 点击按钮启动录制并复现问题场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/KYw85SlzSCGx1ieHUe5Jjg/zh-cn_image_0000002675020713.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=668E304FD287C5E1837CF14768DF0F1256C79666E95051FB86A9F2B655C4CAED "点击放大")
2. **查看DMA内存调用栈**

   1. 框选All Anonymous VM中的VM:ION子泳道。

   * VM:ION子泳道：用于显示DMA内存分配数据。

   2. 在下方详情区的“Statistics”页签中选择Created & Existing。

   * All Allocations：框选的时间段的所有分配内存信息。
   * Created & Existing：默认选中，在框选范围的起点之后分配的，且在框选范围的终点之前没有释放的内存数据。
   * Created & Released：在框选范围的起点之后分配的，且在框选范围的终点之前已经释放的内存数据。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/In517Lm7T72KbayyA9GPyA/zh-cn_image_0000002645100762.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=064FA861D24B11926D4753B1AE75C78A7327146CCC3DA4F8D37EDED08482AC1C "点击放大")

   3. 切换到“Call Trees”页签，该部分数据展示了详细的内存分配栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/NQfZsi_WTvy6mJhKtmRR9w/zh-cn_image_0000002644940860.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=73FBF04ACE4CAC7EA29EF9E462F9008468122FC186408C23CFEB76D06DEBA712 "点击放大")
3. **分析DMA内存调用栈**

   优先在内存分配栈信息中寻找占比较高且与业务代码强相关的Symbol Name，即Category中为亮色。根据调用栈分析相关代码（双击跳转源码），排查内存未释放原因。可以看到业务代码中缓存了PixelMap，但未调用release()方法释放内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/lgjqgDjRSh-tP-8zYMuoYg/zh-cn_image_0000002675100567.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C0D9656E79512183F07CC5418DA0BD28ADCCE6CB0B312C173BDF8F9665F25C5 "点击放大")

### 优化修复

1. 修改代码，增加image.PixelMap的release()方法释放内存。
2. 重新运行应用，再次使用Allocation录制内存分配栈。
3. 重复3-5次操作泄漏场景。
4. 验证结果：
   * 每次页面退出后，内存曲线回落至基线。
   * 泄漏问题已修复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/14CX18vRRnuxF0JSST02-w/zh-cn_image_0000002675020715.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C404528E52094F8D81B8DFFEDDD8A769FF6924961FB6945F422A4FAC96AA0AA "点击放大")

## 附录：查看进程中DMA内存信息

1. 查找进程pid。启动应用进程，选择Profiler工具 → 选择设备与应用进程，即可看到进程pid。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/X13AvvmWQlmEtfTHXNG5fA/zh-cn_image_0000002645100764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=F27B49930D9E28468F3F1A1DA788FDFED0DEBE6225AB7BC8BD47E95EE3546F1C "点击放大")

2. 获取到pid后，在终端中执行hdc shell，然后执行命令hidumper --mem pid --show-dmabuf（[查询进程内存](../harmonyos-guides/hidumper.md#查询进程内存)）对比出现DMA泄漏前和DMA泄漏后的DMA内存数据。根据buf\_name和leak\_type排查相关组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/sH3meGD9SeCxGr2uiC0dkg/zh-cn_image_0000002644940862.png?HW-CC-KV=V1&HW-CC-Date=20261201T092713Z&HW-CC-Expire=31536000000&HW-CC-Sign=E213E3BD60AE72129D341D24AB60F816CB4445ECDE63734DCE8887D0F039C0E3 "点击放大")

获取指定pid的DMA内存详细信息，开发者可以根据DMA内存信息中的buf\_name、leak\_type等列定位可疑泄漏组件。
