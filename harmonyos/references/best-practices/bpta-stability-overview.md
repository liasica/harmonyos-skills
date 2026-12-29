---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-overview
title: 稳定性概览
breadcrumb: 最佳实践 > 稳定性 > 稳定性概览
category: best-practices
scraped_at: 2026-12-29T10:56:56+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:f156a7f5c2975cdaafb2ce2898e9031f1c782ce183df64f171ef56604b9e4084
---

## 概述

应用稳定性是影响用户体验的重要因素之一，常见的稳定性问题包括：崩溃、应用冻屏、内存泄漏、地址越界等。HarmonyOS提供了完善的稳定性治理框架和丰富的工具，覆盖开发、调试、上线及运维全生命周期。

针对上述常见的稳定性问题，本文后续章节按以下稳定性专题组织：

* **应用崩溃**：介绍CppCrash、JS（JavaScript）Crash、应用查杀、地址越界等应用异常退出问题的检测、分析、优化与案例。
* **资源泄漏**：介绍内存泄漏、线程泄漏、句柄泄漏的检测、分析、优化与案例。
* **应用冻屏**：介绍主线程阻塞/繁忙、ArkWeb进程卡死等冻屏问题的检测、分析、优化与案例。
* **稳定性运维**：介绍如何基于HiAppEvent构建APM（Application Performance Management，应用性能管理）能力、开展崩溃监测实践、完成稳定性事件接入、开展运维态稳定性分析与资源泄漏运维态检测，实现线上故障的闭环治理。
* **通用稳定性检测**：介绍应用体检、DevEco Testing稳定性测试等跨问题类型的通用检测手段。

## 应用崩溃

应用异常退出主要分为CppCrash（Native崩溃信号）、JS Crash（ArkTS未处理异常）、应用查杀（系统资源管控）与地址越界四类。

### CppCrash

CppCrash治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [应用崩溃问题检测方法](../doccenter-app-quality/bpta-stability-runtime-crash-detection.md) | 本文主要介绍基于POSIX（Portable Operating System Interface，可移植操作系统接口）信号的应用崩溃检测原理，说明如何通过DevEco Studio FaultLog、HiAppEvent订阅、hdc（HarmonyOS Device Connector）file recv等方式获取CppCrash日志。 |
| 稳定性分析 | [CppCrash故障模式说明](../doccenter-app-quality/bpta-stability-cppcrash-fault-mode.md) | 本文包含CppCrash故障检测机制及规格说明与SIGSEGV、SIGABRT、SIGBUS、SIGILL、SIGTRAP五类信号的故障模式说明。检测机制部分汇总SIGSEGV、SIGABRT、SIGBUS、SIGILL、SIGFPE、SIGTRAP、SIGSTKFLT、SIGSYS等8类二级根因、31类三级根因。信号模式部分逐类说明SIGSEGV无效内存访问、SIGABRT进程主动终止、SIGBUS非法内存访问、SIGILL非法指令、SIGTRAP断点或陷阱异常等模式。并说明各类信号的日志特征与判定方法，帮助开发者根据日志快速判断崩溃原因。 |
| 稳定性分析 | [CppCrash类问题分析方法](../doccenter-app-quality/bpta-stability-app-crash-cpp-way.md)（开发态） | 本文主要讲解“取日志——看日志——定位行号”的CppCrash分析流程。基于Reason中的信号值确定崩溃类型，结合崩溃地址与寄存器判断栈溢出等问题。再用DevEco Studio堆栈跳转、llvm-addr2line、hstack等工具定位出错源码，并介绍符号表与BuildID的核对方法。 |
| 稳定性分析 | [运维态高效处理应用崩溃](../doccenter-app-quality/bpta-app-crash-in-operation.md) | 本文主要介绍APMS（Application Performance Management Service，应用质量管理服务）平台的标准化崩溃排查闭环。配置崩溃监控告警规则，按崩溃率、崩溃次数、影响设备数筛选Top崩溃问题。基于堆栈自动聚类、AI（Artificial Intelligence，人工智能）分析与下钻分析逐层定位，修复验证形成闭环。 |
| 稳定性优化 | [CppCrash类问题优化建议](../doccenter-app-quality/bpta-stability-cpp-crash-opt.md) | 本文给出10条CppCrash编码优化建议。以正误代码对照方式覆盖STL（Standard Template Library，标准模板库）容器并发加锁、智能指针判空与独占管理、lambda引用捕获等常见易错点。还包括信号处理函数约束、禁止返回局部变量引用等，从源头预防CppCrash。 |
| 稳定性优化 | [稳定性编码规范](../doccenter-app-quality/bpta-stability-coding-standard.md) | 本文提供NDK（Native Development Kit）ArkTS侧、Node-API、C++、libuv、易错API五类编码规范及DevEco Studio静态检测编码规范。内容覆盖指针与内存操作、Node-API生命周期与参数获取、libuv Requests/Handles使用。同时覆盖视效、媒体、ArkUI、IPC（Inter-Process Communication，进程间通信）等易错系统API的用法。并介绍用DevEco Studio集成的Clang-Tidy等静态检测能力自动检查编码规范，按规范编码可降低崩溃风险。 |
| 稳定性案例 | [CppCrash类问题案例](../doccenter-app-quality/bpta-scenario-stability-cppcrash.md) | 本文汇总7个典型CppCrash案例的完整分析与修复过程。包括空指针解引用、多线程竞争（env释放后仍有线程继续使用）、内存访问类崩溃、生命周期问题等。另含SIGABRT类崩溃、反汇编分析定位、ILL\_ILLPACCFI指针校验异常等案例。 |

### JS Crash

JS Crash治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [应用崩溃问题检测方法](../doccenter-app-quality/bpta-stability-runtime-crash-detection.md) | 本文主要介绍系统捕获ArkTS/JS未处理异常并生成JS Crash日志的原理。说明日志中错误类型、错误信息、调用栈、进程内存等结构化字段，以及如何通过HiAppEvent订阅获取JS Crash日志。 |
| 稳定性检测 | [方舟多线程检测](../doccenter-app-quality/bpta-stability-ark-runtime-detection.md) | 本文主要介绍方舟多线程检测能力。通过比对当前线程与虚拟机中JS线程的ID，检测非JS线程调用Node-API接口、跨线程使用env等误用行为。约95%的Node-API接口仅允许在JS线程调用，误用会在开发阶段提前暴露“ecma\_vm cannot run in multi-thread”类致命错误。 |
| 稳定性检测 | [使用方舟异常信息增强检测](../doccenter-app-quality/bpta-stability-ark-exception-detection.md) | 本文主要介绍如何通过Diagnostics勾选Enhanced Error Info或命令行方式开启异常信息增强。丰富ArkTS加载Native模块（so库，即shared object共享库）失败时的报错信息，便于快速定位so库加载类问题。 |
| 稳定性分析 | [JS Crash故障模式说明](../doccenter-app-quality/bpta-stability-jscrash-fault-mode.md) | 本文汇总Cannot read property of undefined、is not callable、类型转换失败、Can not get Prototype on non ECMA Object、Unexpected text in JSON、Stack overflow、is not initialized等7类高频故障模式，说明各类模式的日志特征、根因分析与定位方法。 |
| 稳定性分析 | [JS Crash类问题分析方法](../doccenter-app-quality/bpta-stability-app-crash-js-way.md) | 本文主要讲解JS Crash类问题的开发态分析方法。区分四种StackTrace场景：可直接跳转源码、SourceMap转换失败、SourceMap未初始化、栈顶为方舟运行时。用SourceMap与堆栈轨迹分析工具还原Release包的混淆堆栈，找到出错源码。 |
| 稳定性分析 | [运维态高效处理应用崩溃](../doccenter-app-quality/bpta-app-crash-in-operation.md) | 本文主要介绍应用上线后借助APMS平台处理JS Crash的方法。平台按堆栈关键行自动聚类，结合AI分析给出的根因与修复建议，按崩溃率、影响设备数筛选Top问题，高效定位解决。 |
| 稳定性优化 | [JS Crash类问题优化建议](../doccenter-app-quality/bpta-stability-js-crash-opt.md) | 本文主要介绍JS Crash类问题优化建议。生产环境归档保存SourceMap，遇到JS Crash先用堆栈轨迹分析还原混淆堆栈。通过errorManager注册错误观测器捕获JS异常，实现崩溃时进程不退出的兜底预防。 |
| 稳定性优化 | [稳定性编码规范](../doccenter-app-quality/bpta-stability-coding-standard.md) | 本文提供NDK ArkTS侧、Node-API、易错API使用、DevEco Studio静态检测等稳定性编码规范。重点介绍可选链判空等预防JS Crash的编码要点，覆盖视效、媒体平台、ArkUI、IPC、图形、方舟运行时等易引发JS Crash的API用法。按规范编码并配合静态检测自动检查，可预防JS Crash。 |
| 稳定性案例 | [JS Crash类问题案例](../doccenter-app-quality/bpta-scenario-stability-jscrash.md) | 本文汇总8个典型JS Crash案例的分析与修复方案。包括undefined属性读取、方法不可调用（混淆、自定义so未加载等）、taskpool序列化失败、变量未初始化等。另含Error类、OutOfMemoryError、非ECMA对象取原型、JSON解析异常等案例。 |

### 应用查杀

应用查杀治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [应用被终止问题检测方法](../doccenter-app-quality/bpta-stability-runtime-appkilled-detection.md) | 本文主要介绍应用查杀问题的检测方法。应用消耗CPU、内存等系统资源过多或整机低内存时，系统会按规则查杀应用。系统在触发查杀处打点，应用可通过HiAppEvent订阅应用终止事件获取包名、前后台、查杀原因等信息。 |
| 稳定性分析 | [应用被查杀类问题分析方法](../doccenter-app-quality/bpta-stability-app-killed-way.md) | 本文主要介绍应用查杀类问题的分析方法。可通过Ability的onCreate()回调的LastExitReason字段，或HiAppEvent订阅APP\_KILLED事件获取查杀原因。分析时按LowMemoryKill、OomKiller、ResourceLeak等查杀原因对照相应的处理策略。 |

### 地址越界

地址越界治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [地址越界类问题检测](../doccenter-app-quality/bpta-stability-ram-detection.md)（开发态） | 本文系统介绍开发态地址越界检测能力：先概述检测能力并归纳地址越界经典问题类型，再讲解各检测工具原理。对比ASan（AddressSanitizer，影子内存+红区）、HWASan（HWAddressSanitizer，指针Tag硬件校验）、MemDebug、GWP-ASan（采样检测）四种检测能力的原理、性能开销与适用场景。分篇说明ASan、HWASan、GWP-ASan的使能方式与插桩验证方法。可检测heap-buffer-overflow、use-after-free、double-free、stack-buffer-underflow等异常类型，并附适配常见问题解答。 |
| 稳定性检测 | [地址越界类问题检测方法](../doccenter-app-quality/bpta-stability-runtime-address-sanitizer-detection.md)（运维态） | 本文主要介绍运维态地址越界类问题的检测方法。应用运行在用户设备上时，通过HiAppEvent订阅地址越界事件。如GWP-ASan采样检测到越界时记录事件并使进程崩溃，可及时发现线上踩内存问题。 |
| 稳定性检测 | [使用UBSan检测未定义行为](../doccenter-app-quality/bpta-stability-ubsan-detection.md) | 本文主要介绍UBSan（Undefined Behavior Sanitizer）的使用方法。通过编译插桩检测内存对齐错误、bool取值非法、数组索引越界、整数溢出、除零等未定义行为。日志以“文件：行：列：runtime error”形式精确定位代码位置。 |
| 稳定性检测 | [使用TSan检测线程问题](../doccenter-app-quality/bpta-stability-tsan-detection.md) | 本文主要介绍TSan（ThreadSanitizer）的使用方法。通过编译器插桩+运行时库检测数据竞争（Data Race）、死锁与双重解锁等锁错误、条件变量误用等多线程问题。报告包含内存地址、线程ID与创建栈、读写类型和大小等信息。 |
| 稳定性分析 | [地址越界故障模式概述](../doccenter-app-quality/bpta-stability-sanitizer-overview-fault-mode.md) | 本文将地址越界问题归纳为内存越界访问、内存释放后访问、内存重复释放、内存释放地址异常、文件句柄非法关闭、未定义异常访问、数据竞争异常访问七类故障模式。并给出各故障模式与HWASan、ASan、GWP-ASan、TSan、UBSan、fdsan（file descriptor sanitizer，文件描述符异常检测）等检测能力的匹配矩阵，帮助开发者根据崩溃现象定界根因方向。 |
| 稳定性分析 | [地址越界类问题分析方法](../doccenter-app-quality/bpta-stability-address-illegal-way.md) | 针对“崩溃栈常是受害者栈而非第一现场”的难题，本文给出六步定位方法论。六步依次为问题类型分析、场景分析、内存特征分析（内存大小、踩点偏移、踩值特征）、用例规模部署、HWASan天网部署和日志分析。 |
| 稳定性分析 | [开发态快速定位应用崩溃](../doccenter-app-quality/bpta-locate-application-crashes.md) | 本文主要介绍开发态快速定位踩内存崩溃的标准化流程。流程为复现取CppCrash日志、开HWASan重编运行、开BinXO捕获三方库so越界、修复验证。并配套数组越界示例工程，分场景演示本地代码与三方库so越界的捕获方法。 |
| 稳定性优化 | [地址越界类问题优化建议](../doccenter-app-quality/bpta-stability-address-sanitizer-opt.md) | 本文以正误代码对照方式给出三条编码建议。校验Node-API接口返回值避免异常分支越界写入。指针操作前判空、释放后置空并优先使用智能指针。异步任务禁止按引用捕获this，改用enable\_shared\_from\_this+weak\_ptr管理生命周期。 |
| 稳定性案例 | [地址越界类问题案例](../doccenter-app-quality/bpta-scenario-stability-address-sanitizer.md) | 本文以sceneboard无障碍栈UAF（Use After Free，释放后使用）崩溃为例，完整演示踩内存问题的定位过程。包括llvm-addr2line与llvm-objdump解析、gdb确认成员偏移、内存特征与规模推算、HWASan天网捕获写已释放缓冲区根因。 |

## 资源泄漏

资源泄漏分为内存泄漏、线程泄漏、句柄泄漏等类型，本文按这三个主题组织。

### 内存泄漏

内存泄漏治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [内存泄漏类问题检测方法](../doccenter-app-quality/bpta-stability-memleak-detection-overview.md) | 本文主要介绍开发态内存泄漏检测方法，覆盖JS与Native两类内存泄漏。检测手段包括Profiler Memory泳道、Native Allocation分配栈录制、Snapshot两次快照对比与GC（Garbage Collection，垃圾回收）Root引用链分析。其中，Profiler Memory泳道提供PSS（Proportional Set Size）/RSS（Resident Set Size）/USS（Unique Set Size）度量及ArkTS Heap、Native Heap等子泳道拆分。另含JsLeakWatcher开发实践与MallocDispatchTable内存泄漏定制能力指导。前者通过案例演示JS内存泄漏的检测与定位方法。后者支持Hook内存分配函数记录调用栈、统计分配频次、设置阈值告警。 |
| 稳定性分析 | [内存泄漏故障模式说明](../doccenter-app-quality/bpta-stability-memleak-fault-mode.md) | 本文按内存类型拆分内存泄漏故障模式说明，共含8个子主题。可将泄漏定界到ArkTS堆（GlobalHandle/LocalHandle/VMRoot引用、大对象）、RSS（Native Heap、匿名映射、文件页、栈内存、组合使用等5类）、泛PSS、DMA（Direct Memory Access，直接内存访问）、ASHMEM（Anonymous Shared Memory，匿名共享内存）、GPU（Graphics Processing Unit，图形处理器）等内存类型。并覆盖ArkWeb OOM（Out Of Memory，内存溢出）、JSVM（JavaScript Virtual Machine，JS虚拟机）OOM两类OOM故障模式。 |
| 稳定性分析 | [资源泄漏类问题分析](../doccenter-app-quality/bpta-analysis-of-resource-leak-in-develop.md)（开发态） | 本文主要介绍开发态资源泄漏类问题的分析方法，涵盖ArkTS、Native、DMA泄漏的快速定位与其他泄漏类型的日志分析方法。ArkTS泄漏通过内存泳道对比与GC Root引用链分析定位泄漏代码并归纳VMRoot持有、全局对象等常见泄漏场景。Native泄漏覆盖malloc()/new()未释放、sptr（smart pointer，智能指针）循环引用、生命周期管理不当、过量缓存、业务过载等高频场景。DMA泄漏分析Image、ArkWeb、XComponent、编解码器等组件的泄漏场景。另讲解ASHMEM（命名定位PixelMap）、DMA（memleak-kernel日志与系统tag）、fd（file descriptor，文件描述符）、线程等的日志分析方法。 |
| 稳定性分析 | [资源泄漏类问题分析](../doccenter-app-quality/bpta-analysis-of-resource-leak-in-operation.md)（运维态） | 本文主要介绍运维态资源泄漏类问题的分析方法，覆盖ArkTS、Native、GPU内核、fd、DMA、线程六类泄漏的高效处理。每类均依托APMS平台执行标准化排查：配置故障预警规则并按JS\_LEAK、PSS\_MEMORY、FD\_LEAK、THREAD\_LEAK等类型筛选泄漏问题。结合故障模块、发生次数、影响设备数等信息定位高优先级问题。根因定位利用证据链（Top泄漏对象/线程/句柄、持有链分布、创建时原始调用栈等现场数据）分析泄漏原因。修复后验证效果并形成处理闭环。 |
| 稳定性优化 | [资源泄漏类问题优化建议](../doccenter-app-quality/bpta-stability-leak-opt.md) | 本文给出资源泄漏类问题的编码优化建议。覆盖组件销毁时清理定时器、异常分支释放已申请内存（4类易错场景）、fd异常分支及时关闭、控制线程生命周期等方面。并介绍调用setMemoryNameSync()等API为PixelMap绑定名称，提升ASHMEM/ION（一种内核内存分配器，常用于DMA缓冲区）泄漏定位效率。 |
| 稳定性案例 | [资源泄漏类问题案例](../doccenter-app-quality/bpta-scenario-stability-leak.md) | 本文汇总5个典型资源泄漏案例的完整定位与修复过程。案例包括定时器未清理致内存累积引发OOM、bitmapBuffer未释放致PSS持续增长、ION泄漏、dlopen()句柄堆积、HttpClient未释放致线程持续累积等。覆盖内存、句柄、线程三类泄漏。 |

### 线程泄漏

线程泄漏治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [线程泄漏类问题检测方法](../doccenter-app-quality/bpta-stability-thread-leak-detection.md) | 本文主要介绍线程泄漏类问题的检测方法。通过遍历/proc/[pid]/status统计线程数并超阈值判定泄漏，在开发阶段发现线程只增不减等泄漏隐患。并可用HiDebug.setAppResourceLimit()设置线程数上限（默认700，快速复现可调小）。 |
| 稳定性分析 | [线程泄漏故障模式概述](../doccenter-app-quality/bpta-stability-threadleak-fault-mode-overreview.md) | 本文概述线程泄漏的检测机制与分析思路。检测机制为系统定时轮询扫描与管控策略：后台应用直接管控、前台应用切后台二次校验、冻屏时直接管控。分析思路涵盖RESOURCE\_OVERLIMIT与APP\_KILLED事件订阅方式，以及日志中Top 10线程名、启动时间、全线程瞬时快照等关键字段。 |
| 稳定性分析 | [应用线程泄漏故障模式说明](../doccenter-app-quality/bpta-stability-app-threadleak-fault-mode.md) | 本文将应用线程泄漏根因归纳为缺少退出机制、死锁/IO（Input/Output，输入/输出）阻塞无法退出、短时批量创建超限三类。结合线程死循环不退出等案例解析常见泄漏根因。并演示Profiler Allocation的Threads泳道与Call Trees定位方法。 |
| 稳定性分析 | [运维态高效处理线程泄漏](../doccenter-app-quality/bpta-handling-thread-leaks.md) | 本文主要介绍运维态高效处理线程泄漏的方法。借助APMS平台按问题特征ID聚类，结合Top 10泄漏线程、线程故障模块信息、线程创建原始调用栈三要素证据链。监控、定位并修复线程泄漏。 |
| 稳定性优化 | [资源泄漏类问题优化建议](../doccenter-app-quality/bpta-stability-leak-opt.md) | 本文给出线程泄漏的预防建议。线程创建后必须join()/detach()回收，为线程函数设置退出条件。避免短时批量创建线程，严格控制线程生命周期。 |
| 稳定性案例 | [资源泄漏类问题案例](../doccenter-app-quality/bpta-scenario-stability-leak.md) | 本文汇总HttpClient未调用releaseHttpClient()致Network与Network File Thread线程泄漏、pthread\_create()批量创建线程未join()致线程数超限等典型线程泄漏案例。 |

### 句柄泄漏

句柄泄漏治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [文件句柄泄漏类问题检测方法](../doccenter-app-quality/bpta-stability-file-handle-detection.md) | 本文主要介绍文件句柄泄漏类问题的检测方法。通过遍历/proc/pid/fd统计句柄数并超阈值判定泄漏（可用HiDebug.setAppResourceLimit()设置fd上限，默认5000）。并可用fileIo.listFile()枚举/proc/self/fd，自检沙箱内句柄。 |
| 稳定性分析 | [句柄泄漏故障模式概述](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md) | 本文覆盖文件、socket、pipe、ASHMEM、dmabuf（DMA buffer）五类句柄泄漏模式。说明基于Leaked fd Top 10、Top Dir 10聚类定界二级根因的日志分析方法，以及灰度采集、OH\_HiDebug\_StartProfiler()主动采集等句柄栈获取途径。 |
| 稳定性分析 | [运维态高效处理FD资源泄漏](../doccenter-app-quality/bpta-efficiently-handle-fd-leaks.md) | 本文主要介绍运维态高效处理fd资源泄漏的方法。借助APMS平台按最大泄漏数排序的证据链（Top 10句柄名称、句柄栈与疑似泄漏点、持有链分布）。监控、定位并修复fd资源泄漏。 |
| 稳定性优化 | [资源泄漏类问题优化建议](../doccenter-app-quality/bpta-stability-leak-opt.md) | 本文给出句柄泄漏的预防建议：fd谁申请谁释放、函数各异常分支及时close()、防止double close。 |
| 稳定性案例 | [资源泄漏类问题案例](../doccenter-app-quality/bpta-scenario-stability-leak.md) | 本文汇总dlopen()的so句柄堆积（对象未析构导致fd未释放）、异常分支未关闭fd致句柄持续增长等典型句柄泄漏案例。 |

## 应用冻屏

应用冻屏治理能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [应用冻屏类问题检测方法](../doccenter-app-quality/bpta-stability-runtime-freeze-detection.md) | 本文主要介绍应用冻屏类问题的检测方法。检测基于watchdog 3s/6s判活、用户输入事件超时、UIAbility生命周期超时三个维度。产生THREAD\_BLOCK\_3S/6S、APP\_INPUT\_BLOCK、LIFECYCLE\_TIMEOUT等事件并强制终止进程。支持HiAppEvent订阅FREEZE事件。 |
| 稳定性分析 | [应用冻屏故障模式说明](../doccenter-app-quality/bpta-stability-freeze-fault-mode.md) | 本文包含应用冻屏故障检测机制及规格，以及各根因类型的故障模式说明。另说明日志结构化字段与聚类规则。检测机制从主线程任务队列、用户输入事件、UIAbility生命周期三个维度超时判定并生成AppFreeze日志。故障模式将冻屏根因划分为主线程阻塞（7类）、主线程繁忙（6类）、ArkWeb GPU进程卡死（2类）、ArkWeb Render进程卡死（2类）。共4类二级根因、17类三级根因。 |
| 稳定性分析 | [应用冻屏类问题分析](../doccenter-app-quality/bpta-analysis-of-app-freeze-in-develop.md)（开发态） | 本文主要介绍开发态应用冻屏类问题的分析方法，含3个子主题。排查方法篇按基本信息、eventHandler队列、堆栈、binder、HiLog、trace的顺序分析冻屏日志，区分主线程阻塞与繁忙并定位冻屏原因。栈顶在方舟运行时（libark\_jsruntime.so、libace\_napi.z.so）的定位实践篇按应用、调度、系统库、IO四类组织12个典型案例。快速定位篇介绍THREAD\_BLOCK\_6S、APP\_INPUT\_BLOCK高频冻屏场景的标准化排查流程与分析案例。 |
| 稳定性分析 | [应用冻屏类问题分析](../doccenter-app-quality/bpta-analysis-of-app-freeze-in-operation.md)（运维态） | 本文主要介绍运维态应用冻屏类问题的分析方法。通过APMS平台按冻屏率、冻屏次数、冻屏设备数度量。基于特征ID聚类、Top耗时函数、AI分析与采样栈下钻，配合符号表还原高效定位冻屏问题。 |
| 稳定性优化 | [应用冻屏类问题优化建议](../doccenter-app-quality/bpta-stability-app-freeze-opt.md) | 本文给出应用冻屏类问题的优化建议。包括治理主线程耗时操作（同步IO改为异步并标记loading态）、用lock\_guard自动管理锁并缩小临界区，同时避免高频重复计算、减少GC与控制刷新范围。 |
| 稳定性案例 | [应用冻屏类问题案例](../doccenter-app-quality/bpta-scenario-stability-app-freeze.md) | 本文汇总死锁（lock()后未unlock()）、组件全量刷新致输入回执超时、生命周期同步加载云图阻塞Binder、整机资源高负载等4类典型冻屏案例。并给出各案例的修复方案。 |

## 稳定性运维

APM是一种用于监测和管理应用程序性能的解决方案。HarmonyOS提供了完善的HiAppEvent机制，帮助开发者上报稳定性、性能等应用事件。开发者可用其建立自身的APM系统，在应用上线后进行故障分析与处理、指标度量、应用质量分析等运维活动。相关能力如下表所示：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [资源泄漏类问题检测方法](../doccenter-app-quality/bpta-stability-runtime-leak-detection.md)（运维态） | 本文主要介绍资源泄漏类问题的运维态检测方法，应用可通过HiAppEvent订阅RESOURCE\_OVERLIMIT事件统一感知内存、fd、线程等泄漏。线上维测能力因泄漏类型而异：虚拟机内存泄漏可订阅获取OOM快照。Native内存泄漏可获取smaps与内存块大小分布信息。fd泄漏可获取句柄数量与聚类结果。线程泄漏可获取全线程瞬时运行栈。另提供HiDebug资源采集API使用指导，通过OH\_HiDebug\_StartProfiler()/OH\_HiDebug\_StopProfiler()采集线上资源分配栈，支持资源问题的自诊断与自闭环。 |
| 稳定性分析 | [运维态稳定性分析概述](../doccenter-app-quality/bpta-runtime-stability-analysis.md) | 本文主要介绍APMS平台“故障指标——故障告警——故障分析——质量报告”全链路质量保障体系。围绕应用崩溃、内存泄漏、应用冻屏三类问题，介绍故障指标多维下钻、阈值告警（邮件/短信/Webhook）与故障聚类。另覆盖根因初判、符号表还原堆栈、大模型AI诊断等运维态分析思路与修复策略。 |
| 稳定性运维 | [APM能力建设](../doccenter-app-quality/bpta-stability-operate-apm.md) | 本文主要介绍基于HiAppEvent的APM能力建设方法。通过采集崩溃、冻屏、资源泄漏、地址越界、启动耗时、滑动丢帧等14类系统事件构建在线运维系统。覆盖triggerCondition()触发、holder主动查询、onReceive()实时回调三种订阅方式。并介绍setEventParam()自定义参数与采集方案设计要点（崩溃类事件需下次启动才能取到、external\_log需及时清理等）。 |
| 稳定性运维 | [崩溃监测实践](../doccenter-app-quality/bpta-crash-monitor-practice.md) | 本文对比HiAppEvent自定义采集与HarmonyOS开发者中心崩溃服务两种方案。前者基于系统API采集结构化数据，可自建上传分析。后者免SDK（Software Development Kit，软件开发工具包）、免代码，提供可视化报告。说明如何围绕崩溃率等关键指标实现线上崩溃监测。并介绍APMS异常管理的开通路径与验证方法。 |
| 稳定性运维 | [稳定性事件接入](../doccenter-app-quality/bpta-stability-operate-event.md) | 本文主要介绍基于HiAppEvent系统级打点机制的稳定性事件接入方法。ArkTS侧用addWatcher()/write()，C/C++侧用OH\_HiAppEvent系列接口，实现故障、统计、安全、行为四类事件对接。覆盖订阅触发、事件包轮询读取、页面按钮打点等完整开发示例。 |

## 通用稳定性检测

除按问题类型组织的专项内容外，HarmonyOS还提供面向应用整体的通用稳定性检测手段，可在开发、测试阶段提前发现稳定性隐患：

| 稳定性分类 | 功能分类 | 功能描述 |
| --- | --- | --- |
| 稳定性检测 | [应用体检](../doccenter-app-quality/bpta-stability-app-analyzer.md) | 本文主要介绍如何在DevEco Studio中对应用与元服务进行体检，发现应用质量与稳定性问题。 |
| 稳定性检测 | [使用DevEco Testing进行稳定性测试](../doccenter-app-quality/bpta-stability-deveco-testing.md) | 本文主要介绍DevEco Testing稳定性测试能力。稳定性基础质量测试检测应用崩溃、资源过载、内存泄漏等异常，建议测试时长8小时。报告含结果统计与检测规则并可导出HTML（HyperText Markup Language，超文本标记语言）。应用探索测试基于专家经验的智能遍历构建应用专属测试模型识别故障。另提供多线程检测、卸载无残留检测、MemDebug内存越界检测等可选能力。 |
