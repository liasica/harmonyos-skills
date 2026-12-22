---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0017
title: OOM内存溢出多场景问题排查与解决
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > OOM内存溢出多场景问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:db0e88ab6abdb0c138abbd9ebcd31724c975b38b50c02e713a87838f6f179ddf
---

## 大对象空间分配超限

### 问题现象

应用使用过程中，经常性闪退和无响应。对JSON.stringify等可能触发OOM的操作进行try-catch处理后，OOM异常仍无法被捕获，应用依然崩溃。

### 定位过程

1. 查看faultlogger目录下的崩溃日志，从日志中可以看出执行AllocateHugeObject函数时抛出OOM异常。老年代和大对象空间初始化时均设定为Heap剩余未分配空间的大小，默认手机设备主线程OldSpaceSize上限接近350MB。所以应用分配的内存超过了350M就会出现OOM。

   ```txt
   Process life time:2688s
   Reason:Signal:SIGABRT(SI_TKILL)@0x01317bbb000035ed from:13805:20020155
   LastFatalMessage:[gc] HandleUncatchableError:590 Out of Memory
   Fault thread info:
   Tid:13805, Name:com.hx.example
   #00 pc 000000000019a3dc /system/lib/ld-musl-aarch64.so.1(raise+228)(952d1375b95e66d7b43a1e752f4866bd)
   #01 pc 000000000014754c /system/lib/ld-musl-aarch64.so.1(abort+20)(952d1375b95e66d7b43a1e752f4866bd)
   #02 pc 00000000005252a0 /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::EcmaVM::HandleUncatchableError()+540)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #03 pc 0000000000524560 /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::BaseHeap::ThrowOutOfMemoryError(panda::ecmascript::JSThread*, unsigned long, std::__h::basic_string<char, std::__h::char_traits<char>, std::__h::allocator<char>>, bool)+872)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #04 pc 0000000000172494 /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::Heap::AllocateHugeObject(unsigned long)+296)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #05 pc 0000000000172570 /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::Heap::AllocateOldOrHugeObject(panda::ecmascript::JSHClass*, unsigned long)+84)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #06 pc 000000000060eef0 /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::ObjectFactory::NewTaggedArrayWithoutInit(unsigned int, panda::ecmascript::MemSpaceType)+196)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #07 pc 0000000000613c0c /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::ObjectFactory::NewTaggedArray(panda::ecmascript::JSTaggedValue)+72)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #08 pc 00000000006c0e4c /system/lib64/platformsdk/libark_jsruntime.so(panda::ecmascript::RuntimeStubs::NewTaggedArray(unsigned long, unsigned int, unsigned long)+116)(4ba0b19dff34c54f62fc9ad6efc9db72)
   #09 pc 0000000000403658 /system/lib64/module/arkcompiler/stub.an(RTStub_CallRuntime+40)
   ```
2. 找到稳定复现场景，通过Snapshot分析模板拍摄内存快照，对比操作前后的内存快照，找到泄漏对象。
3. OOM异常由ArkTS运行时作为UncatchableError抛出，属于不可捕获的错误类型，try-catch无法拦截OOM异常，应用会直接崩溃闪退。

### 分析结论

应用内存溢出，分配的内存超过空间上限。ArkTS的[SharedHeap][1]对大对象的空间分配存在阈值上限，手机设备默认分配的空间上限接近350MB，单次申请的对象超过该上限会触发OutOfMemoryError导致应用闪退。OOM异常由ArkTS运行时作为UncatchableError抛出，try-catch无法捕获该异常，因此即使对JSON.stringify等可能触发OOM的操作进行try-catch包裹，应用仍会崩溃。

### 修改建议

1. 通过[Snapshot分析模板](../harmonyos-guides/ide-insight-session-snapshot.md)拍摄内存快照，对比操作前后的内存快照，判断当前是总内存超出限制还是单次传入对象过大导致OOM，找到泄漏对象后修复内存溢出问题。
2. 单次申请内存较大时，尝试分多次申请，将大数据拆分为小批次，每批次处理完毕后及时释放。
3. 若必须处理数百MB的数据，可将这部分内存放到Native堆，使用Native堆进行存储，通过NAPI只将结果摘要传回ArkTS层。

## 系统升级后OOM崩溃

### 问题现象

应用升级系统版本后运行过程中发生OOM崩溃，崩溃概率较高，不一定需要进入特定页面，停留在首页或切换到其他页面停留一段时间也会崩溃。Release包不会崩溃但运行不够流畅，Debug调试包在升级前的系统版本上无此问题。

### 定位过程

1. 查看崩溃日志，日志中显示Reason:OutOfMemoryError，HeapRegionAllocator::AllocateAlignedRegion申请256KB堆Region失败。进程RSS约2.1GB，整机Available约4.2GB，排除系统低内存因素，进程启动约135秒即耗尽堆内存。崩溃日志关键信息如下：

   ```txt
   Process life time:135s
   Reason:OutOfMemoryError
   HeapRegionAllocator::AllocateAlignedRegion: allocate 256KB heap region failed
   ```
2. 使用DevEco Studio Profiler的[Snapshot分析模板](../harmonyos-guides/ide-insight-session-snapshot.md)进行内存分析，在复现路径前后各拍一次快照，在Comparison视图对比只增不减的对象。Comparison视图以列表形式展示两次快照中各对象的类型、Count（对象数量）、Retained Size（保留大小）及增减变化，数量与保留大小只增不减的对象即为泄漏嫌疑对象，选中对象后可查看其引用链。同步审查应用中Worker的创建与使用代码，确认postMessage传输的数据是否被长期持有、Worker内部是否有未清理的容器类成员变量。
3. 在Profiler Memory中开启ArkTS Snapshot + Local/Global Handle采样模式抓取快照，筛选Distance=1、直接被LocalHandleRoot/GlobalHandleRoot持有的对象。若应用包名带.ohpm（跨端/混合框架打包特征），需同步检查框架侧NAPI生命周期管理与WebView消息桥是否存在高频通信累积。
4. 获取rawheap文件进行进一步分析。崩溃后从设备拉取该文件，使用[rawheap-translator工具](../harmonyos-guides/rawheap-translator.md)转换为.heapsnapshot，导入DevEco Studio Profiler或Chrome DevTools，按Retained Size排序定位最大的存活对象及其强引用链。若未自动生成，可使用[hidumper](../harmonyos-guides/hidumper.md)命令行工具，通过--mem-jsheap pid [-T tid] --raw获取指定进程或指定JS线程的rawheap文件。
5. 使用Snapshot模板录制并多次对比分析。打开DevEco Studio，点击底部Profiler面板选择目标设备和应用进程，选择Snapshot模板，创建Session。点击录制按钮开始录制，在触发问题场景前点击拍摄一次快照作为基准，多次触发问题场景（建议7次或11次等特殊次数），操作完后退回初始页面再次拍摄一次快照，点击停止按钮结束录制，在Comparison视图对比只增不减的对象。

### 分析结论

应用Worker线程的ArkTS虚拟机JS堆内存耗尽，GC完整执行后仍无空间可分配，具备内存泄漏特征。在Worker线程本地GC回收内存时，GC自身需要分配262144字节（256KB）的内存区域，但此时堆内存已耗尽。

### 修改建议

1. 排查Worker线程中是否存在长生命周期对象持有大量数据的情况。
2. 审查应用中Worker的创建与使用代码，确认postMessage传输的数据是否被长期持有、Worker内部是否有未清理的容器类成员变量。
3. 检查框架侧NAPI生命周期管理与WebView消息桥（registerJavaScriptProxy、proxy方法回调）是否存在高频通信累积。
4. 获取rawheap文件进一步分析。崩溃后从设备拉取自动生成的rawheap文件，或使用命令行hidumper --mem-jsheap pid [-T tid] --raw获取指定进程或指定JS线程的rawheap文件。获取方式：hdc shell ls -l /data/log/reliability/resource\_leak/memory\_leak/。使用rawheap-translator工具转换为.heapsnapshot，导入DevEco Studio Profiler或Chrome DevTools，按Retained Size排序定位最大的存活对象及其强引用链。
5. 使用DevEco Studio Profiler的Snapshot模板进行多次对比分析，在Comparison视图对比只增不减的对象。
6. 在Profiler Memory中开启ArkTS Snapshot + Local/Global Handle采样模式，抓取快照后筛选Distance=1、直接被LocalHandleRoot/GlobalHandleRoot持有的对象。
7. nolog版本可订阅js\_heap快照，参考[nolog版本订阅js\_heap快照](../harmonyos-guides/hiappevent-watcher-resourceleak-events-arkts.md#nolog版本订阅js_heap快照)。
8. 命令行可启用JsLeakWatcher进行泄漏检测，参考[JsLeakWatcher](../best-practices/bpta-js-leak-watcher.md#section18970171812512)。

## 页面反复进出内存累积OOM

### 问题现象

反复进出同一页面后内存持续累积，最终触发OOM崩溃。页面退出后内存未明显降低，再次进入时数据解析内存逐渐增加，达到一定阈值后应用崩溃。

### 定位过程

1. 查看faultlogger目录下的崩溃日志，日志中显示OldSpace内存耗尽后分配内存失败，抛出OOM异常。关键日志信息如下：

   ```txt
   Reason:OutOfMemoryError
   LastFatalMessage:[gc] HandleUncatchableError:590 Out of Memory
   ```
2. 分析页面退出后数据是否被GC回收。检查页面中构建的数据树在页面退出后是否仍被长寿对象（单例Provider、模块级/静态变量、未解除的回调订阅、闭包捕获、状态管理变量等）持有。
3. 检查页面的[aboutToDisappear](../harmonyos-references/ts-custom-component-new-lifecycle.md)生命周期回调中是否执行了清理操作，确认是否将大数组置为null或空数组，取消数据请求回调/订阅，解除单例或静态变量对页面数据的引用。若未做任何清理，此处即为泄漏点。
4. 使用[Snapshot分析模板](../harmonyos-guides/ide-insight-session-snapshot.md)抓取进出页面前后的内存快照进行对比。抓取前在DevEco Studio内通过“帮助>更改内存设置”调整堆大小上限至6000，防止内存过大无法抓取快照。对比多次进出页面拍摄的快照数据，重点关注数据类对象的Count（对象数量）与Retained Size（保留大小）变化：若对象数量与保留大小随进出页面次数逐轮增长且页面退出后不回落，说明页面数据被长寿对象持有，存在内存泄漏。
5. ArkTS中内存由方舟运行时的HPP GC自动管理，GC采用标记-清除算法，只回收从[GC Root](../harmonyos-guides/gc-introduction.md)不可达的对象。对象仍处于引用树路径上时，即便业务逻辑已不再使用，GC也无法回收。

### 分析结论

页面退出后构建的数据树未被GC回收，被长寿对象（单例Provider、模块级/静态变量、未解除的回调订阅、闭包捕获、状态管理变量等）持有。反复进出页面导致数据逐轮累积，最终OldSpace耗尽触发OOM。释放内存泄漏对象的本质不是手动删除某个对象，而是切断从GC Root到该对象的所有引用链，只要对象仍处于引用树路径上，GC也无法回收。

### 修改建议

1. 排查页面内数据是否及时清理，重点关注内存快照中未销毁对象集中的数据类。
2. 使用[Snapshot分析模板](../harmonyos-guides/ide-insight-session-snapshot.md)抓取前后内存快照进行对比，具体操作可参考[Snapshot模板基本操作](../doccenter-deveco-studio/ide-snapshot-basic-operations.md)。建议抓取前在DevEco Studio内通过“帮助>更改内存设置”调整堆大小上限至6000，防止内存过大无法抓取快照。
3. 在[aboutToDisappear](../harmonyos-references/ts-custom-component-new-lifecycle.md)中解除引用（置null）、注销订阅、清除定时器，让对象变为不可达，由GC自动回收。页面退出后需手动释放，通过断开引用关系来释放被间接持有的其他对象。
4. 状态管理对象装饰器（如[@ObservedV2](../harmonyos-guides/arkts-new-observedv2-and-trace.md)/@Trace）修饰的类对象在不再使用时须及时释放，避免被长期持有导致泄漏。
5. 频繁创建子组件实例时，须在不再使用时销毁旧实例，避免组件实例累积占用内存。
6. 组件绑定的业务数据对象（如列表数据、缓存数据）在不再使用时须及时清理，避免数据对象累积导致内存持续增长。
7. 内存分析相关资料可参考[ArkTS内存分析](../doccenter-app-quality/bpta-arkts-js-memory-analysis.md)。
