---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-overview-of-jsvm-oom-fault-modes
title: JSVM OOM故障模式概述
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 稳定性故障模式说明 > 内存泄漏故障模式说明 > JSVM OOM故障模式说明 > JSVM OOM故障模式概述
category: best-practices
scraped_at: 2026-12-29T10:56:58+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:e878019399bcc393645bc36c3d904ca72158b0cfca3879090b385668a3602438
---

HarmonyOS JSVM-API（详细参考：[JSVM-API简介](../harmonyos-guides/jsvm-introduction.md)）基于标准JS引擎提供了一套稳定的API，支持创建和销毁引擎、执行JS代码、JS与C++的交互等关键功能，可在应用运行期间直接执行动态加载的JS代码。此外，可将对性能和底层系统调用有较高要求的核心功能用C/C++实现，并将C++方法注册到JS侧，从而在JS代码中直接调用，以提高应用执行效率。

本章提供了使用JSVM-API过程中引发JS引擎OOM（Out Of Memory）问题的分析与定位实践系列文章，旨在系统梳理典型故障场景与诊断方法，引导开发者在编码中建立良好的内存使用习惯。共有如下两篇：

* [JS对象被Native持有导致内存泄漏故障模式说明](bpta-jsvm-oom-js-object-held-by-native.md)：JSVM-API允许开发者通过创建引用、作用域等方式管理JS对象的生命周期，需合理使用这些接口，避免应用运行过程中产生过高的内存峰值。本文列举了五种JSVM-API错误使用的场景，分析JS对象被Native侧引用导致内存不及时释放的问题，并通过堆快照文件展示这些场景的堆内存特征。
* [JS对象长期被JS持有导致内存泄漏故障模式说明](bpta-jsvm-oom-js-object-held-by-js-object.md)：JS引擎通过GC机制保证JS代码执行结束后释放JS对象所占用的内存，若想在JS代码执行过程中及时释放内存，需依靠开发者对JS对象生命周期的管理。本文通过两种场景分析JS对象内存占用过高导致引擎OOM的问题，并通过堆快照文件展示这类情况的堆内存特征。

## JSVM-API JS引擎堆内存简介

JSVM-API引入开源项目V8 JavaScript engine（以下简称V8）作为底层JS引擎，其内存划分为多个核心区域，如下表所示：

| 区域 | 用途 |
| --- | --- |
| 代码空间 | 存储编译后的字节码与机器码 |
| 堆空间 | 动态分配对象（内存管理的核心区域） |
| 栈空间 | 存储函数调用与原始类型 |

**说明** 

堆空间存放JS源码中创建的对象，是内存泄漏问题的高发区域。

### V8堆内存管理（分代模型）

V8的堆内存管理基于**分代假说**：大多数对象的生命周期较短。基于这一假说，堆内存被划分为新生代和老生代两大区域。

**新生代（New Space / Young Generation）**

* **作用**：存放新创建的对象。
* **容量**：默认约1–8MB。
* **特点**：预期对象生命周期短，垃圾回收频率高，速度快。
* **内部结构**：分为相等的两个半空间（From-Space和To-Space），任意时刻仅一半被使用，另一半用于暂存存活对象。

**老生代（Old Space / Old Generation）**

* **作用**：存放经过多次GC后存活的对象。
* **容量**：默认约1.4GB。
* **特点**：对象存活时间长，GC频率低但资源消耗较大。
* **子区域划分**：老生代进一步细分为多个空间，如Old Pointer Space存放包含指针的对象、Old Data Space存放仅包含原始数据的对象、Large Object Space存放体积超过1MB的大对象、Code Space存放JIT编译后的代码、Map Space存放对象布局结构信息。

### 垃圾回收算法

V8会在满足特定条件时触发**垃圾回收**，回收已结束生命周期的JS对象，释放内存，以供后续分配；将未结束生命周期的JS对象转移到老生代，降低内存碎片。

V8提供调整GC的参数与配置，可结合业务对内存或性能进行激进优化。

## OOM

当老生代到达容量上限时会产生OOM问题。

这类内存问题通常使用堆导出技术导出堆内存快照，让开发者能够看到OOM时的堆内存使用情况，辅助定位OOM问题。

### 堆内存快照

快照格式说明：

**heapsnapshot格式**：业界标准的JS堆内存快照格式，可直接导入Chrome浏览器DevTools进行可视化分析。

**rawheap格式**：为解决heapsnapshot格式导出耗时较长的问题，鸿蒙推出了rawheap格式。可使用[js-rawheap-translator工具](../doccenter-capabilities/js-rawheap-translator.md)解析为heapsnapshot文件。

JSVM堆内存快照导出方法：

1. 参考[Heap Snapshot接口使用方法](../doccenter-capabilities/jsvm-debugger-cpuprofiler-heapsnapshot.md#heap-snapshot接口使用方法)，通过JSVM-API [OH\_JSVM\_TakeHeapSnapshot()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_takeheapsnapshot)，导出heapsnapshot格式内存快照。
2. 参考[使用JSVM-API获取堆快照及监控堆内存阈值](../doccenter-capabilities/use-jsvm-threshold-callback.md)，通过JSVM-API [OH\_JSVM\_TakeRawHeapSnapshot()](../harmonyos-references/capi-jsvm-h.md#oh_jsvm_takerawheapsnapshot)，导出rawheap格式内存快照。
3. 参考[查询虚拟机堆内存](../doccenter-capabilities/hidumper.md#查询虚拟机堆内存)，使用命令[hidumper](../doccenter-capabilities/hidumper.md) --mem-heap <pid> --jsvm [--raw] 导出内存快照。其中<pid>为应用进程ID，--jsvm表示执行JSVM堆dump，--raw为非必选参数，表示导出rawheap格式文件，如果使用了该选项，可使用[js-rawheap-translator工具](../doccenter-capabilities/js-rawheap-translator.md)将rawheap格式文件转换为heapsnapshot格式文件。不使用该选项，默认导出heapsnapshot格式文件。

堆内存快照分析方法：

得到heapsnapshot格式文件后，参考[使用DevTools进行网页内存分析](../doccenter-capabilities/use-jsvm-about-analyze-memory-usage.md)，导入Chrome浏览器DevTools进行可视化分析。
