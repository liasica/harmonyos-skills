---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-memory-anti-regression
title: 分析内存劣化问题
breadcrumb: 最佳实践 > AI使能 > 分析内存劣化问题
category: best-practices
scraped_at: 2026-12-19T07:35:31+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:ac307707d61830f50f95691ca4152d9f700654bcd5e58e8c314c903f8068cd03
---

## 概述

在应用的持续迭代过程中，随着新功能的不断添加和代码库的演进，应用的内存占用可能会逐渐增大。这种内存占用的增长即为**内存劣化**。内存劣化会导致应用启动变慢、运行卡顿，还可能引发系统频繁杀应用、OOM（Out Of Memory）崩溃等问题，严重影响用户体验。

与内存泄漏分析不同，内存劣化分析的核心是**版本对比**：通过对应用的新旧两个版本在相同场景下采集内存数据，对比分析内存占用的差值，定位导致内存增长的根因，从而推动开发者进行针对性优化。

HarmonyOS提供了完整的内存分析工具链，包括[hidumper](../harmonyos-guides/hidumper.md)、[hiprofiler](../doccenter-capabilities/hiprofiler.md)、[DevEco Profiler](../doccenter-app-quality/bpta-optimization-overview.md#section2012922312284)等。结合这些工具，开发者可以系统地完成内存劣化问题的检测、分析和优化闭环。

## 工具介绍

[hmos-memory-anti-regression](https://matrix.openharmony.cn/#/skillSquare/details?id=6ab135ee7aa1da07b3d9ab0c)是基于HarmonyOS提供的内存分析工具链构造的内存防劣化分析skill，支持数据采集、归因分析、版本对比到深度根因定位的全流程自动化。

## 实现原理

内存防劣化分析skill的实现围绕“**环境检查 → 双版本采集 → 分别归因 → 差值对比 → 深度定位 → 综合报告**”的核心思路展开，各部分如下：

* [环境检查](bpta-memory-anti-regression.md#环境检查)：检查hdc、应用安装、工具可用性。
* [数据采集](bpta-memory-anti-regression.md#数据采集)：双版本分别采集htrace过程态数据与showmap/smaps/heapsnapshot等瞬时数据。
* [归因分析](bpta-memory-anti-regression.md#归因分析)：对每个版本执行htrace→db转换、归因数据生成。
* [对比分析](bpta-memory-anti-regression.md#对比分析)：对比双版本归因结果，识别Top10劣化SO。
* [深度分析](bpta-memory-anti-regression.md#深度分析)：按劣化SO的type\_name分发到ArkTS Heap/Native Heap/SO\_SIZE-HAP smaps深度分析。
* [综合报告](bpta-memory-anti-regression.md#综合报告)：合并对比报告与深度分析结果，匹配案例库，输出总体防劣化分析报告。

内存防劣化分析的整体流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/gmQLmUVfQXGYB-VAp_eVXg/zh-cn_image_0000002810551580.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2D09EF6EDA5BA7BE4BEC6DF0BD3CC3F005022FDB84816E2D5C69347E1E0936)

### 环境检查

**工具检查**

开始分析前，需要确保以下工具可用：

| 工具 | 用途 | 获取方式 |
| --- | --- | --- |
| hdc | 设备通信与命令执行 | 随DevEco Studio安装，或单独下载[hdc](../harmonyos-guides/hdc.md) |
| hiprofiler\_cmd | 过程态内存数据采集（htrace） | 随DevEco Studio安装 |
| hidumper | 瞬时内存数据采集（showmap/smaps/heapsnapshot） | 系统自带，通过hdc shell调用 |
| trace\_streamer | htrace转SQLite .db文件 | 随DevEco Studio安装，或从[smartperf](https://gitcode.com/openharmony/developtools_smartperf_host/releases)下载 |

**设备与应用检查**

通过hdc确认设备在线。内存防劣化分析需准备**两个版本**的安装包（.hap）以供对比。

### 数据采集

内存劣化分析的核心是版本对比，采集流程必须保证两个版本的**场景、时长、操作路径完全一致**，否则差值无意义。内存数据分为**过程态**和**瞬时**两类，分别使用不同工具采集：

| 数据类型 | 采集工具 | 数据性质 | 用途 |
| --- | --- | --- | --- |
| htrace | hiprofiler\_cmd | 过程态 | 记录堆内存分配的调用栈信息 |
| showmap | hidumper --mem --prune | 瞬时 | 获取总内存使用情况 |
| smaps | hidumper --mem-smaps <pid> | 瞬时 | 获取指定进程的详细内存使用情况，该命令会累加相同内存段的内存值 |
| heapsnapshot | hidumper --mem-jsheap <pid> -T <pid> | 瞬时 | 获取指定进程所有JS线程的虚拟机堆内存 |
| dmabuf | cat /proc/<pid>/mm\_dmabuf\_info | 瞬时 | DMA buffer分配详情 |

**采集模式**

| 模式 | 适用场景 | 流程 | 复现时机 |
| --- | --- | --- | --- |
| 冷启动 | 分析应用启动阶段内存 | 杀应用 → 启动hiprofiler\_cmd → 清空hilog缓冲区 → sleep 3s → 启动应用 → 执行劣化场景复现 → 等待采集完成 | 应用拉起后即可开始操作 |
| 运行态 | 分析应用运行期间内存 | 应用已运行 → 启动hiprofiler\_cmd → 等待采集完成 | hiprofiler\_cmd启动后立即开始操作 |

### 归因分析

对每个版本分别执行归因分析：

1. 从showmap/meminfo/dmabuf\_info聚合生成meminfo.xlsx。
2. htrace通过trace\_streamer.exe转换为db后执行归因分析，提取native hook事件，按SO完整路径归入分类体系，将原始采集数据转换为可读的内存归因报告。

其中：

* **meminfo**：基于showmap/smaps/dmabuf\_info聚合的瞬时内存分类汇总，按Native Heap、.so、ArkTS Heap、HAP、DMA等类别统计各部分内存占用，反映某一时刻的内存构成。
* **Topdown**：基于meminfo各类别总量与htrace数据，按内存类别自顶向下拆解为可拆解内存/空闲服务/分配器碎片，量化每个类别的trace归因覆盖率与碎片率。

每个版本归因分析后输出：

| 文件 | 说明 |
| --- | --- |
| 汇总.xlsx | 汇总归因结果，含size/ratio |
| Topdown报告.xlsx | 按内存类别的内存总体概览 |
| 详细数据.xlsx | 每条SO的type级明细 |
| dma\_detail.xlsx | DMA buffer详情 |
| meminfo.xlsx | 瞬时内存分类汇总 |

### 对比分析

对比两个版本的Topdown和汇总表，生成对比报告，识别内存劣化源。对比分析生成Top10的内存劣化SO详情，包括SO名称和劣化type\_name明细。

**Top10劣化SO分发**

Top10劣化SO详细记录各个Top10劣化SO的type\_name明细汇总，是深度分析的输入。根据每个SO的劣化type\_name明细，将其分发到对应的深度分析步骤：

| 该SO的type\_name明细 | 分发步骤 |
| --- | --- |
| 包含ARKTS\_HEAP | ArkTS Heap分析 + Native Heap分析 |
| 不含ARKTS\_HEAP，且不全是SO\_SIZE/HAP/DMA | Native Heap分析 |
| 全是SO\_SIZE/HAP/DMA | 不分发到Native Heap分析（DMA为gralloc/dmabuf分配、SO\_SIZE/HAP为文件映射，均不经malloc，htrace中无对应调用栈）。含DMA的SO须生成DMA调用栈火焰图，单独挂DMA章节 |
| 包含SO\_SIZE/HAP | SO\_SIZE/HAP smaps对比分析（可叠加） |
| 仅含DMA（无SO\_SIZE/HAP） | 归因走DMA对比分析（dma\_detail.xlsx按buf\_type/buf\_name拆解）；同时生成DMA调用栈火焰图 |

### 深度分析

根据Top10劣化SO的分发结果，对触发条件的步骤分别执行深度分析。

**ArkTS Heap深度分析**

**分析方法**：

1. 输入两个版本的.heapsnapshot文件，提取内存对象最短引用链。
2. 对比两个版本的内存对象最短引用链，定位导致内存增长的对象引用链。
3. 针对增长的最短引用链确认归属模块，并结合sourceMap将引用链解析到.ets源码行号。
4. 输出GROWN（已增长）/NEW（新增）引用链报告，包含delta\_kb、对象数、责任侧分类。

**Native Heap深度分析**

**分析方法**：

1. 根据两个版本的db文件对每个劣化SO的调用栈进行聚类，生成调用树。
2. 对比新旧版本的调用树，差分出内存增量。
3. 通过addr2line将地址解析为源码行号（用户须显式提供需要带debug符号版本的SO）。
4. 生成前后对比火焰图，直观展示内存分配变化。

**SO\_SIZE与HAP smaps对比分析**

**分析方法**：

1. 对比两个版本的smaps文件。
2. 按Pss差值降序排列，定位内存增长最大的SO/HAP。
3. 分析根因（如新增代码段、数据段增大、未裁剪的调试符号等）。

### 综合报告

综合对比报告与深度分析结果，匹配案例库，输出总体内存劣化分析报告，包含以下内容：

1. **深度分析**：ArkTS Heap/Native Heap/SO\_SIZE-HAP smaps各自的深度分析结果。
2. **Topdown总览对比**：各内存类别总量差值。
3. **汇总表对比**：层级结构差值明细。
4. **Top10劣化SO**：劣化源排序（含案例匹配回填的故障归因）。
5. **DMA对比分析**：DMA buffer变化。
6. **劣化点汇总**：按差值排序的劣化源列表，含根因和分析步骤。
7. **案例匹配**：按案例库逐劣化源匹配，产出《案例匹配报告》，匹配成功的故障模式回填Top10章节。

案例匹配成功时，可调用优化skill执行代码优化、构建验证与内存复测对账，该部分依赖外部skill输出。

## 使用方法

### 前置条件

* 已安装DevEco Studio（含hdc、hiprofiler\_cmd、trace\_streamer）
* 已安装Python 3.10+（含Hypium依赖）
* 设备已通过hdc连接
* 准备好应用的两个版本安装包（.hap）

### 快速开始

**1. 安装**

将skill仓库克隆到对应Agent的skill目录，例如：~/.config/opencode/skill/。也可从[格物平台](https://matrix.openharmony.cn/#/skillSquare/details?id=6ab135ee7aa1da07b3d9ab0c)获取。下图为安装成功效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/h9herHdAQk-AWfBgPJHR2Q/zh-cn_image_0000002838551503.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=2053B8A0A0E689C3B507165B3B5636A106EF383ABEF1161E7A974CAB28EEA2D1)

**2. skill启动**

skill安装结束后可以通过Agent触发内存防劣化分析，提供以下信息即可启动。触发词包括：内存对比、防劣化、htrace采集、Topdown、smaps、hidumper、hiprofiler、heapsnapshot、Native Heap、ArkTS Heap、版本对比。

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| 应用包名 | 待分析应用的bundle name | com.example.myapp |
| 双版本安装包 | 基线版本与当前版本安装包路径 | /path/to/app\_14.8.10.hap /path/to/app\_14.8.30.hap |
| 登录预制（可选） | 部分应用需要先完成登录、注册等前置操作才能进入正常可用状态，是否需要由应用决定，以能够完成劣化场景复现为前提。支持手动执行和脚本自动化执行两种方式，自动化执行需提供Hypium脚本名及路径 | --login-scenario LoginCase --login-scenario-dir /path/to/project/ScenarioSetup.py |
| 劣化场景复现（可选） | 劣化场景复现支持手动执行和脚本自动化执行两种方式。自动化执行需要提供Hypium场景脚本名及路径 | --scenario ScenarioName --scenario-dir /path/to/project/ScenarioReplay.py |

深度分析阶段还可提供以下可选产物以提升归因精度：

| 产物 | 可选性 | 作用 | 适用步骤 | 示例 |
| --- | --- | --- | --- | --- |
| 新版本sourceMap | 可选 | 将ArkTS Heap引用链的.ts行号解析为.ets源码行号，精确定位开发者代码。编译后生成，路径一般位于entry/build/default/outputs/default/mapping/sourceMaps.map | ArkTS Heap分析 | /path/to/project/entry/build/default/outputs/default/mapping/sourceMaps.map |
| 新版本debug SO（带符号版本） | 可选 | 通过addr2line将Native Heap调用栈地址解析为源码行号；未提供时偏移量保留，标注“待补充符号”。编译后位于entry/build/default/intermediates/cmake/default/obj/arm64-v8a/ | Native Heap分析 | /path/to/project/entry/build/default/intermediates/cmake/default/obj/arm64-v8a/ |
| 新版本应用源码工程路径 | 可选 | 供案例匹配核查规则读取源码（如worker数量、@Concurrent分布、loadUrl调用等）；也可辅助定位SO分配点 | ArkTS Heap / Native Heap / SO\_SIZE分析 + 案例匹配 | /path/to/project/ |

在Agent窗口中输入：对bundle name为com.example.myapp的应用执行防劣化分析，新旧版本的hap包路径为/path/to/app\_14.8.10.hap和/path/to/app\_14.8.30.hap，登录预制的脚本为/path/to/project/ScenarioSetup.py，劣化场景复现的脚本为/path/to/project/ScenarioReplay.py。

以下为可选提供的信息：源码路径为/path/to/project/，新版本sourceMap路径为/path/to/project/entry/build/default/outputs/default/mapping/sourceMaps.map，新版本debug SO路径为/path/to/project/entry/build/default/intermediates/cmake/default/obj/arm64-v8a/。

内存防劣化分析skill的使用方法概览如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/i38hkR2JR-6WbyLc6qwl8w/zh-cn_image_0000002810391576.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAB515A7896A922903E54B8E9935780C4359967D19E7C0752C3283E1FC07C521)

**3. 执行环境检查和数据收集分析**

环境检查通过后，根据提示信息与Agent交互并完成劣化场景的复现。比如Agent提示开始收集，完成两个版本的应用的数据收集后即可自动完成后续分析流程。采集交互过程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Wm7dRw1WTGyrjS1skwvUZQ/zh-cn_image_0000002810391570.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=33AC1D4E291E3928F4A1713FE90E840850C0FAA9D7A9DCDC4620AF8367DF9D57)

根据深度分析的结果Agent可能会询问可选产物的路径，根据实际情况选择提供与否即可，最后将生成对比报告。

**4. 生成产物**

| 产物 | 路径 | 说明 |
| --- | --- | --- |
| 采集数据 | output/<app>\_<版本号>/ | htrace + showmap/smaps/heapsnapshot |
| 归因报告 | output/<app>\_<版本号>/analysis/ | 汇总.xlsx + Topdown报告.xlsx + 详细数据.xlsx |
| 对比报告 | output/对比报告\_<旧版本号>\_vs\_<新版本号>.html | 深度分析结果 + Topdown对比 + Top10劣化SO |

## 案例分析

以下案例使用防劣化skill对“新增Native栈”劣化场景，执行双版本冷启动内存对比分析。参考：[新增Native栈内存劣化前后对比](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/MemoryDegrade)。

**测试版本**：旧版Avs新版B，当前案例应用不涉及登录预制操作，只需要在收集应用拉起后执行劣化场景的复现。

**采集方式**：双版本冷启动采集，根据提示分别对旧版A和新版B执行htrace过程态数据采集 + showmap/smaps/heapsnapshot等瞬时数据采集。

采集流程：杀应用 → 启动hiprofiler\_cmd → 清空hilog缓冲区 → sleep 3s → 启动应用 → 执行劣化场景复现 → 等待采集完成 → 采集瞬时数据。两版本使用完全相同的采集参数。

数据收集结束后，产物齐全时后续步骤无需人工处理交互，自动完成内存劣化分析生成对比报告.html文件，主要包含以下内容：

### 内存劣化分析结果

**深度分析结果**

以两版本的heapsnapshot产物为输入，ArkTS Heap深度分析结果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/AcQMLsTfTuizMBvWXblauA/zh-cn_image_0000002838551495.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6ADBFD2E32635A21D4A7F034D89AF6B065B15E45E163AD6B7FE8B345D528C1)

ArkTS Heap增量极小，非本次劣化主因。

Native Heap深度分析结果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/dG2pd1dUQiqWG8xqpmQdqQ/zh-cn_image_0000002838671511.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB1AB8D494F3B8414343F79AC1DA5479ACE7FCFA6E125E99011307D8AB8C521)

劣化类型：新增Native Heap分配。

B版新增NAPI模块libnativestacknew.so的Init()→AllocOnLoad()在VSync驱动的JS RequireNapi加载该模块时执行了一次56MB malloc（存活未释放）。

libace\_compatible.z.so的+55.20MB root delta即此同一调用栈在ace帧路径上的归因。

SO\_SIZE与HAP smaps对比分析结果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/SykdCeDqSG2ARTLstpgSUQ/zh-cn_image_0000002838551493.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F7487B24DE12ABA0BEB4DB9B9199E5BFB3F0FFF957FB568B3A55C594FFB1189)

**Topdown总览对比**

Topdown总览对比如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/xVENCS2JTeSAat6nAPHn1w/zh-cn_image_0000002810391574.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7AB23DB25D90C566DFB2BD0403F863E607D416427C0418D52FB3D1476F10B69)

总内存差值+66.02MB，劣化显著。主要来源为Native Heap（+49.72MB）。

**汇总表归因**

汇总表归因从领域和层级两个维度对双版本内存差值进行归因：

* **汇总表一层领域对比**：按一层领域（三方自研代码、UI、系统SDK、语言运行时、WEB等）统计新旧版本内存占用差值，快速定位劣化最大的领域。
* **汇总表层级结构**：在一层领域下按二层领域、SO、type\_name逐层展开，展示每个SO各type\_name的差值明细，定位到具体劣化SO及其内存类别。

**Top10劣化SO与分发**

以SO为键累加各type\_name差值得到总差值，排除虚拟分类后按总差值降序取前10，标注各type\_name明细差值。Top10劣化SO分析如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/yyQ360iES9GWnPHCcKJVXw/zh-cn_image_0000002810551576.png?HW-CC-KV=V1&HW-CC-Date=20261218T233531Z&HW-CC-Expire=31536000000&HW-CC-Sign=060B036DF995DC73CC987742A9819FE56B51F9C8CDA945BDE3DF4071921D7AE6)

根据Top10劣化SO的type\_name明细，将各SO分发到ArkTS Heap、Native Heap、SO\_SIZE/HAP smaps等深度分析步骤。

**综合劣化点汇总**

合并各深度分析步骤的结果，按差值排序汇总所有劣化源，包含劣化SO、差值、根因和对应分析步骤。

## 示例代码

* [新增Native栈内存劣化前后对比](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/MemoryDegrade)
