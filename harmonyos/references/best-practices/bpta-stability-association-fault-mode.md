---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-association-fault-mode
title: 组合使用过大导致内存泄漏故障模式说明
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 稳定性故障模式说明 > 内存泄漏故障模式说明 > RSS内存泄漏故障模式说明 > 组合使用过大导致内存泄漏故障模式说明
category: best-practices
scraped_at: 2026-12-29T10:56:58+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:a02fa2fea33101db4bf55bf5ce6ea2e05334ca73a7ebc70ac01e917563c741fd
---

## 概述

NativeHeap过大、匿名映射过大、文件映射过大等单类问题各自未必触发RSS泄漏管控。这些单类问题叠加累积后极易突破系统阈值，同样会引发RSS内存泄漏。本文聚焦于此类组合内存过大场景，为开发者提供分析方法与优化建议。

## 问题分析思路

### 运维态问题分析思路

开发者可以参考[基础日志分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#基础日志分析方法)分析轻量化Smaps维测日志，将所有内存按照内存类别（Category）聚类并按照总内存占用排序，选取TOP3占用的内存类型作为本次问题分析的重点。结合[内存栈日志获取方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志获取方法)获取到的内存栈日志后，还可以按照[内存栈日志分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志分析方法)对调用栈进行分析并找到优化点。

**说明** 

如果怀疑的内存类型为NativeHeap堆内存，还可以参考[运维态问题分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#运维态问题分析方法)中提供的思路进行分析。

### 开发态问题分析思路

如果应用发生了RSS内存泄漏，参考[开发态问题分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#开发态问题分析方法)找到占比TOP3的内存类型。然后根据[内存栈日志分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志分析方法)分析录制后的内存调用栈，确定可疑内存泄漏点。

## 案例分析

为直观展示组合过大导致内存泄漏的问题定位方法，下文结合NativeHeap与匿名映射组合过大导致内存泄漏的负向案例介绍了开发态与运维态下的问题分析过程。

### 案例：NativeHeap与匿名映射组合过大导致内存泄漏

此负向案例为应用NativeHeap内存过大与匿名映射组合过大，系统检测到应用发生RSS内存泄漏后在前台管控此应用，最终造成应用闪退故障。

**运维态分析思路**

* 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，在沙箱中接收到故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
* 在故障日志中找到关键字LOGGER\_MEMCHECK\_SAMPLIFY\_SMAPS\_INFO，并读取数据如下：

  ```screen
  LOGGER_MEMCHECK_SAMPLIFY_SMAPS_INFO
      Size         Rss        Swap                Category      Counts    Name
       512           0          52       arkts-static heap           2    [anon:ArkTs Static Object Space]
       512           0         288       arkts-static heap           2    [anon:ArkTs Static Non Movable Space]
   4150716     2253640       18176          AnonPage other          61    [anon]
   1778944         120         804             ark ts heap          19    [anon:ArkTS Heap]
      3328         232        2380             ark ts heap           4    [anon:ArkTS Heapnon movable space]
       512           8           8             ark ts heap           2    [anon:ArkTS Heapread only space]
       256           4          44             ark ts heap           1    [anon:ArkTS Heapshared non movable space]
       256          28          20             ark ts heap           1    [anon:ArkTS Heapshared read only space]
     40960           0       40480             ark ts heap           1    [anon:ArkTS Heapshared huge object space]
      6144         292        5740             ark ts heap           1    [anon:ArkTS Heapappspawn space]
      1792         236        1196             ark ts heap           6    [anon:ArkTS Heapsemi space]
      2560         188        1540             ark ts heap           8    [anon:ArkTS Heapshared appspawn space]
       256         104         120             ark ts heap           1    [anon:ArkTS Heapshared old space]
  33554432           0         120          arkweb-pa heap           5    [anon:partition_alloc]
       148         144           4          FilePage other           4    /system/bin/appspawn
        36          20          16             native heap           1    [anon:native_heap:meta]
      2180        1852          20                     .so           4    /system/lib/ld-musl-aarch64.so.1
      2992          60          20          AnonPage other           1    [anon:ld-musl-aarch64.so.1.bss]
        28           8          12                     .so           4    /system/lib64/chipset-sdk-sp/libclang_rt.ubsan_minimal.so
         4           0           4          AnonPage other           1    [anon:ArkTS Code:/etc/abc/framework/arkCommon.abc]
     34844         980        1020             native heap          21    [anon:native_heap:jemalloc meta]
   7391744     3783808      989812             native heap          16    [anon:native_heap:jemalloc]
       284         256           8                     .so           4    /system/lib64/chipset-sdk-sp/libunwinder.z.so
         8           8           0          AnonPage other           1    [anon:libunwinder.z.so.bss]
        84          80           0                     .so           4    /system/lib64/chipset-sdk-sp/libhitrace_meter.so
         4           4           0          AnonPage other           1    [anon:libhitrace_meter.so.bss]
  ......
  ```
* 分析Smaps维测日志，并按照Category列进行聚类，对每种类型的Rss列、Swap列求和，得到每种内存类型的申请总量，经过排序发现占比最大的为NativeHeap堆内存（占用约4.5GB）和匿名映射内存（占用约2.1GB）：

  ```screen
     Size         Rss        Swap                Category      Counts    Name
   4150716     2253640       18176          AnonPage other          61    [anon]
  ......
     34844         980        1020             native heap          21    [anon:native_heap:jemalloc meta]
   7391744     3783808      989812             native heap          16    [anon:native_heap:jemalloc]
  ......
  ```
* 优先分析占用最高的NativeHeap堆内存，参考[内存栈日志获取方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志获取方法)获取轻量化NMD维测日志以及内存调用栈后，按照[运维态问题分析思路](../doccenter-app-quality/bpta-stability-nativeheap-fault-mode.md#运维态问题分析思路)进行下一步分析：

  + 分析以下NMD维测日志得出：402653184字节的内存共申请了4831838208字节，导致应用NativeHeap堆内存过大。

    ```screen
    ******************************
    LOGGER_MEMCHECK_SAMPLE_NMD_INFO
                size       allocated         nmalloc         ndalloc
                   8          380464          335069          287511
                  16          595840          234006          196766
                  32         4292576          288151          154008
                  48         7271040          310762          159282
                  64         7685056          567100          447021
                  80         4250640          106810           53677
                  96         1257792           32049           18947
                 112         1301552           14495            2874
                 128         2095232           27505           11136
                 160          770080            9013            4200
       ......
              393216          393216               3               2
              458752          458752               1               0
              524288         1048576               3               1
              655360          655360               6               5
              917504          917504               2               1
             1048576         2097152               3               1
             1835008         1835008               2               1
             8388608         8388608               2               1
           402653184      4831838208              12               0
    ************ endl ************
    ```
  + 参考[内存栈日志分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志分析方法)选中Native Heap泳道并找到内存申请异常的内存及其调用栈如下图所示。从图中可以看出这份内存栈共申请了12次402653184字节大小的内存块，总共申请了4.5GB内存，恰好与分析NMD维测日志得到的结果一致，进一步证实此调用栈为泄漏的内存栈。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/oLn6LaiiTcuDwP4g1VPrdg/en-us_image_0000003600201779.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CF5EF96797050DCF2F0F7C9A2B06E95B8CD633B1A561CE017E6CAEBB76C0C3)
  + 分析内存调用栈指向的代码段，发现应用正在循环申请超大内存但是未释放，最终导致NativeHeap内存占用过大。内存调用栈指向的代码段如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-ZCCpGxoSQO8E7IcxQta3A/en-us_image_0000003600082291.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A17C7DDDAF2E5B5919D652625E34C3EFC10EEAE8B7E648AEAEA1BBB2C7C752)
* 再分析占用第二大的匿名页内存，并找到匿名映射过大的原因，具体步骤如下：

  + 参考[内存栈日志分析方法](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md#内存栈日志分析方法)选中VM:others泳道并按Bytes列从大到小排序，找到内存申请异常的内存及其调用栈如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/EtFdFEHfSsWjxQuBTPyktw/en-us_image_0000003600142238.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9E2362DEB5F6F9AA5D6984AC55AA0F1AE1B7BFAC35035FA295E4BEBB469461E)
  + 分析内存调用栈指向的代码段，发现应用通过Native层MmapMemoryLeak()函数申请一次超大匿名页内存且未释放。累计申请过多导致匿名页内存过大。内存调用栈指向的代码段如下图所示：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ZX7dgK9CQMuXK8lEPJVp0Q/en-us_image_0000003600201780.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=3670FC0D8D59B219CA3DEE0B79C5FEA77E0EDC1034F989191F421CC2AE4D5F21)

**开发态分析思路**

对于开发态存在的问题，开发者大致能够推断出当前出现RSS内存泄漏的测试场景。尝试复现此场景并使用DevEco Studio中Profiler工具的Allocation功能抓取内存异常增长点。具体分析步骤如下：

* 完成录制后，单击下图1处Memory的options按钮展开观察内存类型，并在下图2处选择除了GL、Graph外的所有内存复选框。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/jy438tL3SN2phEKN5pjVvw/en-us_image_0000003600082292.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=640EB1FF1981FC6F1EEC13C39963648B30D7E43523D1293C26840E0C8EC0DF83)
* 展开Memory泳道，观察每个时刻各子类型内存占比与增长趋势如下图：Native Heap和AnonPage Other两个泳道存在明显增长趋势，应该优先排查这两处内存是否存在泄漏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/mwZVvSsHQHyVqIVhX_WnvA/en-us_image_0000003600142239.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E098FC0E2B5966C21EB74F1715B5EFA547F1729BB1E8852CFA8AF4B75A1920F)

* 选中Native Heap泳道并找到内存申请异常的内存及其调用栈如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/XjEB0IsST9eV_Jgt2Oayyg/en-us_image_0000003600201779.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=65261AE6A9C980A0B1766B467934B97873A0785E52F4E5325197982B2887804F)
* 分析内存调用栈指向的代码段，发现应用正在循环申请超大内存但是未释放，最终导致NativeHeap内存占用过大。内存调用栈指向的代码段如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/HG981-z8QoK1AVcPP7J_Eg/en-us_image_0000003600082291.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=9095A1971072B846E98F181F6C7DFA72319F28EDDCE43C65227C36B4F4CBD19C)
* 选中VM:others泳道并按Sizes列从大到小排序，找到内存申请异常的内存及其调用栈如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/-dsa4RMfTuaWMHH8DuLHSg/en-us_image_0000003600142238.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8F171B9F6B0AFE4FD58A17BB28012D861BA721D47A668B66C88E62FBD0E7BB9)
* 分析内存调用栈指向的代码段，发现应用通过Native层MmapMemoryLeak()函数申请一次超大匿名页内存且未释放。累计申请过多导致匿名页内存过大。内存调用栈指向的代码段如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/LACdaKHvQpuCwawdC-8LPA/en-us_image_0000003600201780.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF7F57D15AD16B9010DF200D31303C15372D94799CAF76AA6E6EFDF3D74F8276)

**修复建议**

对于NativeHeap堆内存过大：分配与释放必须严格成对匹配，确保每次malloc()或new操作都有对应的free()或delete操作，重置指针前先释放旧内存。同时应借助RAII机制管理异常分支中的资源释放，并减少函数内多处return路径带来的重复释放代码，从源头规避遗漏风险。

对于匿名映射过大：需全面梳理代码执行流，涵盖异常跳转、循环迭代与异步信号上下文，严格保证mmap()与munmap()成对出现，避免内存泄漏。

**说明** 

组合过大导致RSS内存泄漏问题，优先分析内存占用最大的子内存类型，可以参考[RSS内存泄漏故障模式概述](../doccenter-app-quality/bpta-stability-rssleak-fault-mode-overreview.md)定界至具体二级根因，再根据不同的二级根因跳转至对应的故障模式说明查找问题分析方法。
