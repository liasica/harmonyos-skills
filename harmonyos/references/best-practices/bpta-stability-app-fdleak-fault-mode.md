---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-app-fdleak-fault-mode
title: 应用句柄泄漏故障模式说明
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 稳定性故障模式说明 > 句柄泄漏故障模式说明 > 应用句柄泄漏故障模式说明
category: best-practices
scraped_at: 2026-12-29T10:56:59+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:5241491aec97e9e9d8a5770ada8fb7bf79ac88c1d3d49a4ac796768ffbd65194
---

## 概述

应用运行期间，若存在文件句柄未正常释放、连接池参数配置不合理、IO资源关闭逻辑缺失等问题，容易导致进程句柄数量持续上涨。如果句柄总量突破系统单进程句柄上限（32768个），可能导致进程无法新建文件描述符，无法对外提供服务。本文旨在为开发者梳理句柄泄漏的各种常见根因，并结合实际故障案例，分别讲解运维态与开发态的问题分析思路。本文提供了以下五种类型的句柄泄漏问题分析说明和案例：

* [文件句柄泄漏](bpta-stability-app-fdleak-fault-mode.md#文件句柄泄漏)
* [socket句柄泄漏](bpta-stability-app-fdleak-fault-mode.md#socket句柄泄漏)
* [pipe句柄泄漏](bpta-stability-app-fdleak-fault-mode.md#pipe句柄泄漏)
* [ASHMEM句柄泄漏](bpta-stability-app-fdleak-fault-mode.md#ashmem句柄泄漏)
* [dmabuf句柄泄漏](bpta-stability-app-fdleak-fault-mode.md#dmabuf句柄泄漏)

## 文件句柄泄漏

### 根因描述

文件句柄是用来访问硬盘数据的标识符。文件句柄泄漏根因包括：

* 创建文件句柄后未关闭：开发者通过open()、fopen()等接口创建文件句柄后，由于编码疏忽或业务逻辑复杂，后续流程未能调用close()、fclose()关闭句柄。
* 异常路径导致文件句柄泄漏：在异步回调、异常处理或提前返回的逻辑分支中，跳过了本该执行的close()。
* fork后的文件句柄泄漏：父进程在fork()之前已打开某些文件句柄，且没有设置O\_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。
* ArkTS中的文件对象未释放资源：ArkTS的[fileIo.openSync()](../harmonyos-references/js-apis-file-fs.md#fileioopensync)接口调用之后，没有调用[fileIo.closeSync()](../harmonyos-references/js-apis-file-fs.md#fileioclosesync)关闭文件句柄。

### 问题分析思路

开发者可以参考[运维态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#运维态分析方法)和[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)对句柄泄漏问题进行分析。

### 案例：文件句柄泄漏

本案例模拟了因大量文件句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
2. 参考[句柄基础日志分析方法](bpta-stability-fdleak-fault-mode-overreview.md#section9627141273)分析以下基础维测日志，日志中显示泄漏最多的句柄为/data/storage/el2/log/fdea\_f\*rt，可以确认泄漏的句柄类型为文件句柄。

   ```screen
   *****************************
   Summary:
   Leaked fd:/data/storage/el2/log/fd*ea*_f*rt

   Leaked fd Top 10:
   18002	/data/storage/el2/log/fd*ea*_f*rt
   9001	/data/storage/el2/log/fd*ea*_u*
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   ```
3. 如果获取到了句柄栈，可以按照[句柄栈分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/AN3yKhi8QK2xHY3opCLEEA/en-us_image_0000003600201805.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A9AFFC9CC696CCBA7B079446A08ED7B9C78BBBE36DE484D49F2E03B0AA0D4A)
4. 分析调用栈指向的代码段，发现FileHandleLeakUvWork()函数正在循环申请文件句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/q0xHOHJlTaW8kGpN_HTL5A/en-us_image_0000003600082317.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=746FAC34D45A5B79E21774C60CCA009FE293ECAF6DE8CCFC892DE7F3B79C3AD9)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，可找到泄漏句柄的申请调用栈如下图3处框中所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/mwItrwp5Rrus9Tn1mhyDAw/en-us_image_0000003600142264.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EF4234BB5137AF6B034B94199BDED172138CA71F0767D2A3FB2A96595707EEA)
2. 分析调用栈指向的代码段，发现FileHandleLeakUvWork()函数正在循环申请文件句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/YVX42X7pTMmBgtt_eN2NTQ/en-us_image_0000003600201806.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA9145E63562335C8FD5EDA6E7CC495343A20B6AF7F9FB6FD7C13308B4E2EFDC)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* ArkTS开发过程中使用fileIo.openSync()获取句柄，使用完后必须调用fileIo.closeSync()释放句柄。

## socket句柄泄漏

### 根因描述

socket句柄一般为访问网卡、网络连接的标识符。socket句柄泄漏根因包括：

* 创建socket后没有关闭：开发者通过socket()等接口创建句柄后，由于编码疏忽或业务逻辑复杂，后续流程未能调用close()关闭句柄。
* select/poll/epoll中socket句柄泄漏：开发者将socket添加到多路复用器（如epoll）监听事件，但在socket关闭时忘记从epoll中移除。
* fork后的socket句柄泄漏：父进程在fork()之前已打开某些socket句柄，且没有设置O\_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](bpta-stability-fdleak-fault-mode-overreview.md#section9627141273)对日志中的top10进行分析，如果类型为socket的句柄数量最多，那么可以将当前句柄泄漏问题定位为socket泄漏问题。

```text
Leaked fd Top 10:
20008	socket
10	eventpoll
8	eventfd
8	pipe
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
2	/dev/kmsg
```

除了使用运维态问题分析方法中展示的通用方法外，socket作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```text
ProcessName ProcessID Fd inode PeerTid
xample.dfx_test 6611 3 7883 592
xample.dfx_test 6611 25 7883 592
xample.dfx_test 6611 29 17361 2136
xample.dfx_test 6611 31 7883 592
xample.dfx_test 6611 50 17417 927
xample.dfx_test 6611 51 17425 1657
xample.dfx_test 6611 54 17411 1657
```

开发者可以通过以下方法分析socket基础维测日志缩小排查范围：

1. 查看本应用所占用的socket句柄，日志经过pid过滤，每一行表示一个socket句柄。
2. 查看inode和对端进程，两方进程通信持有的inode相同，PeerTid一般就是对端进程的pid。如果出现大量相同PeerTid，可以通过命令行或者流水日志搜索获取该pid对应的进程，再结合业务逻辑，追踪到相应代码。
3. 关注应用代码中是否使用socket()等接口创建socket句柄，排查其生命周期是否存在泄漏。

参考[句柄栈日志获取方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈日志获取方法)获取到句柄栈日志后，开发者可以参考[句柄栈分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈分析方法)进行下一步定位。

**开发态问题分析思路**

如果应用发生了socket句柄泄漏，可以参考[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：socket句柄泄漏

本案例模拟创建大量socket句柄未释放引发的句柄泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
2. 参考[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)，根据以下基础维测日志确认泄漏的句柄类型为socket。

   ```screen
   Leaked fd Top 10:
   4990	socket
   10	eventpoll
   8	eventfd
   8	pipe
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   2	/dev/kmsg
   ```
3. 参考[问题分析思路](bpta-stability-app-fdleak-fault-mode.md#问题分析思路-1)，分析详细日志中inode、PeerTid等数据，可进一步缩小排查范围。
4. 如果获取到了句柄栈，可以按照[运维态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#运维态分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/jV4qjZrUTVq9bNV8gK7vBw/en-us_image_0000003600082318.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB13B3CF9F90AE3CDC48F90F5995EB436F4FEADD9CE532D44A792947036D6D65)
5. 分析调用栈指向的代码段，发现SocketFDLeak()函数正在循环调用CreateSocketAndLeak()函数，后者会申请socket句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/rAtez98sSnidzxtpC9PPTA/en-us_image_0000003600142265.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6443BCC97A4BBBBD5F3D149A84A080E0E4A10C1930CA9B9504BFE8A50DA4E11)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/x9oVn9dDTJ2EfXxRg2e_bw/en-us_image_0000003600201807.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9F64CCC3198E19B1366B55B21AF6FD40182AB6C4605A16F7F77002212A47112)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/IlHPnuH-QK-09OasMwGcpQ/en-us_image_0000003600082319.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4DEAAB6F24FB3DFA0648501ADA95F16E11A860C73DB5C8F01F473A9C09AC2B)
2. 分析调用栈指向的代码段，发现SocketFDLeak()函数正在循环调用CreateSocketAndLeak()函数，后者会申请socket句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/jtdUS0YCSDGp4WgbWGjBCw/en-us_image_0000003600142266.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E5DFF1EB7E2FB4EE7E384120BCCF6B98459ACD7EF300C0981941A07D34146DC)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/SUxZlquxREOy4VPYWfUkWg/en-us_image_0000003600201808.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=9363414695B95ED00025EA39792AFA875A7F6CB6202726920CB07B73D742B77D)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* epoll场景的socket句柄使用结束后，应当按照顺序，先调用epoll\_ctl(epfd, EPOLL\_CTL\_DEL, fd, NULL)从事件监听器中移除，再调用close(fd)关闭句柄。
* 当参数错误或资源不足时，清理所有已分配资源。

## pipe句柄泄漏

### 根因描述

pipe句柄是一种单向通信管道，依托于内核中的环形缓冲区，常用于实现轻量级的进程间通信（IPC）。pipe句柄泄漏根因包括：

* 创建pipe后没有关闭：开发者通过pipe()、pipe2()等接口创建句柄后，因编码疏忽或业务逻辑复杂，未能在后续流程中调用close()予以释放，导致句柄残留。
* 异常路径绕过关闭逻辑：在异步回调、异常处理或提前返回等分支中，本应执行的close()意外跳过，从而造成泄漏。
* fork后的pipe句柄泄漏：父进程在fork()之前已打开某些pipe句柄，且没有设置O\_CLOEXEC标志，子进程即使不使用这些句柄，也被迫继承导致泄漏。
* popen使用后未配对pclose：通过popen()创建的管道流，若忘记调用pclose()进行清理，同样会产生句柄泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为pipe的句柄数量最多，那么可以将当前句柄泄漏问题定位为pipe句柄泄漏问题。

```screen
Leaked fd Top 10:
20008	pipe
10	eventpoll
8	eventfd
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
2	/dev/urandom
```

除了使用运维态问题分析方法中展示的通用方法外，pipe作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```screen
ProcessName ProcessID Fd PipeName inode MaxUsage NumAccounted RingSize
xample.dfx_test 20767 5 / 6943 16 16 16
xample.dfx_test 20767 7 / 6943 16 16 16
xample.dfx_test 20767 12 / 8564 16 16 16
```

开发者可以通过以下方法分析pipe基础维测日志来缩小排查范围：

1. 查看本应用所占用的pipe句柄，日志经过pid过滤，每一行表示一个pipe句柄。
2. 对于命名pipe句柄，可以进行排查，如果大量句柄PipeName相同，则可以根据名称定位到主要泄漏点。
3. 关注应用代码中是否使用pipe()和pipe2()等接口创建pipe句柄，排查其生命周期是否存在泄漏。

参考[句柄栈日志获取方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈日志获取方法)获取到句柄栈日志后，开发者可以参考[句柄栈分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈分析方法)进行下一步定位。

**开发态问题分析思路**

如果应用发生了pipe句柄泄漏，可以参考[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：pipe句柄泄漏

本案例模拟了因大量pipe句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
2. 参考[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)分析以下基础维测日志，可以确认泄漏的句柄类型为pipe。

   ```screen
   Leaked fd Top 10:
   20008	pipe
   10	eventpoll
   8	eventfd
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   2	/dev/urandom
   ```
3. 如果获取到了句柄栈，可以按照[运维态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#运维态分析方法)提供的步骤依次分析，通过下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/v_5vywgpTaKOZSGcjElvDg/en-us_image_0000003600082320.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CBCEEC90D94CC2EDEB184429B9FA77D5ACBEB5713EE21F6E9A7ACEC91B39DBA)
4. 分析调用栈指向的代码段，发现PipeFDLeak()函数正在循环申请pipe句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Dmui3dqyQbu1zM7wXPNv7g/en-us_image_0000003600142267.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=EADF7A4C69D591B942A3DD0703447495F24E1CDB91AB4D1C2A77DC2E88FD90A0)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)提供的步骤完成录制后，并依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/B6eG_C9UT_iXw_hamRI3KQ/en-us_image_0000003600201809.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3865EA9DB5BCC6A8A16EDC4048AC5F86C8086D636DD07D5ACFBEE3EB3BB1759)
2. 分析调用栈指向的代码段，发现PipeFDLeak()函数正在循环申请pipe句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/TX4i9uISR62F7qpWZKsFJg/en-us_image_0000003600082321.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=B202B2B7FC73DA4EF19AEFABFF40048CF73A148DA5F9B356C0AE36F1E3499ED9)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 关闭事件监听之前，检查事件描述符是否已经释放。

## ASHMEM句柄泄漏

### 根因描述

ASHMEM句柄：匿名共享内存句柄，用于大量数据的跨进程通信（IPC）。ASHMEM句柄泄漏根因包括：

* 未正确关闭文件描述符：创建ASHMEM区域后未及时调用close()释放句柄，导致系统资源泄漏。
* 异常处理不完善：代码执行中发生异常或进入错误分支时，未能清理已分配的资源，致使句柄残存。
* ArkTS开发中的典型遗漏：使用Ashmem.[create()](../harmonyos-references/js-apis-rpc.md#create9-2)后未调用[closeAshmem()](../harmonyos-references/js-apis-rpc.md#closeashmem8)，或使用[createPixelMap()](../harmonyos-references/arkts-apis-image-imagesource.md#createpixelmap7)后未执行对应的释放操作（如[release()](../harmonyos-references/arkts-apis-image-pixelmap.md#release7)），从而造成内存与句柄双重泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为ASHMEM的句柄数量最多，那么可以将当前句柄泄漏问题定位为ASHMEM句柄泄漏问题。

```screen
Leaked fd Top 10:
20001	ashmem
10	eventpoll
8	eventfd
8	pipe
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
```

除了使用运维态问题分析方法中展示的通用方法外，ASHMEM作为特殊类型句柄，会有进程详细的维测信息输出如下所示，分析方法可参考[ASHMEM内存基础维测日志分析方法](../doccenter-app-quality/bpta-stability-ashmemleak-fault-mode-overreview.md#ashmem内存基础维测日志分析方法)。

```screen
Process ashmem detail info:
---------------------------------------------------------------------------------
Process_name	Process_ID	Fd	Cnode_idx	Applicant_Pid	Ashmem_name	Virtual_size	Physical_size	magic
audio_server	832	17	328231	832	dev/ashmem/PolicyVolumeMap	722	4096	2
composer_host	1467	20	328281	1659	dev/ashmem/hdi_smq	135168	135168	20
composer_host	1467	21	328281	1467	dev/ashmem/hdi_smq	135168	135168	21
composer_host	1467	41	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	131
composer_host	1467	47	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	23
composer_host	1467	48	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	32
composer_host	1467	50	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	25
composer_host	1467	53	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	22
composer_host	1467	60	328281	1465	dev/ashmem/gralloc_shared_attr	4096	4096	4392
```

此外，针对ASHMEM句柄泄漏问题，可参考[句柄栈日志获取方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈日志获取方法)提取句柄申请调用栈日志，进而结合[句柄栈分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈分析方法)定位到申请句柄的具体代码位置。

**开发态问题分析思路**

如果应用发生了ASHMEM句柄泄漏，可以参考[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)，尝试按场景复现并使用DevEco Studio中Profiler工具的Allocation功能定位句柄泄漏问题。

### 案例：ASHMEM句柄泄漏

本案例模拟了因大量ASHMEM句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

1. 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
2. 参考[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)，根据以下基础维测日志，可以确认泄漏的句柄类型为ASHMEM。

   ```screen
   Leaked fd Top 10:
   20001	ashmem
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   ```
3. ASHMEM基础维测日志提供了申请的各个节点信息，可参考[问题分析思路](bpta-stability-app-fdleak-fault-mode.md#根因描述-3)分析ASHMEM句柄的具体使用业务，缩小排查范围。
4. 如果获取到了句柄栈，可以按照[运维态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#运维态分析方法)提供的步骤依次分析，通过单击下图1处导入句柄栈文件，再依次单击下图2-4处，筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/-q3sBGyJRFCMvzlmXtpIHg/en-us_image_0000003600142268.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1080DC853F909A9DBAFF9351D8DA4248CFE5511B3E07D83BA4934D6AE372FAB)
5. 分析调用栈指向的代码段，发现AshmemFDLeak()函数正在循环调用AshmemCreate()函数，之后又进入AshmemOpenLocked()函数申请ASHMEM句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/nPdq1G3YTYaYweb1K7yWEA/en-us_image_0000003600201810.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=8173681B394CE0A28C13516BA55E4A22A5879E3E3267938E63568D1B1FA24A67)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/xgNnoeYYTCqx7R5gOj5Clw/en-us_image_0000003600082322.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C250F67343E1DA0053D25249EB06D50992C59A93D2782A7231A20A48C969E82)

**开发态问题案例分析思路**

1. 按照[开发态分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#开发态分析方法)提供的步骤完成录制后，依次单击下图1、2处，可找到泄漏句柄的申请调用栈如下图3处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/0boTVRt_RZScYZUrQq96gA/en-us_image_0000003600142269.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F39005C0C2805E464E62F5C2360B0AFF06A641F8127B9A84D113B73D0850F91)
2. 分析调用栈指向的代码段，发现AshmemFDLeak()函数正在循环调用AshmemCreate()函数，之后又进入AshmemOpenLocked()函数申请ASHMEM句柄，且未释放，最终导致了句柄泄漏，调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/zry0fwGxSZ6fCop9JA3JNQ/en-us_image_0000003600201811.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C83EC5AE1B47C2E8763F432F0E38EC176C520F3F37212C50EC8455771CE981)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/cOga4IDwSFGApY6qOm9iCw/en-us_image_0000003600082323.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=45216DEEB88E83CC4379688FEF27D877CBC58F92788AFA66EC600DEBE1803F59)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 规范使用Ashmem.create()函数，在调用该函数创建共享内存区域后，必须建立严格的配对机制及时释放。
* 使用完毕后及时释放PixelMap资源，PixelMap通常使用量较大，因此在不再需要渲染或处理图像数据时，应立即调用其释放接口。

## dmabuf句柄泄漏

### 根因描述

dmabuf句柄：硬件直接访问内存的句柄。dmabuf句柄泄漏根因包括：

* 未正确关闭文件描述符：创建dmabuf区域后未及时调用close()释放句柄，导致系统资源泄漏。
* 异常处理不完善：代码执行中发生异常或进入错误分支时，未能清理已分配的资源，致使句柄残留。
* ArkTS开发中的典型遗漏：使用[OH\_NativeBuffer\_Alloc()](../harmonyos-references/capi-native-buffer-h.md#oh_nativebuffer_alloc)后未调用[OH\_NativeBuffer\_Unreference()](../harmonyos-references/capi-native-buffer-h.md#oh_nativebuffer_unreference)，或使用[createPixelMap()](../harmonyos-references/arkts-apis-image-imagesource.md#createpixelmap7)后未及时释放，导致dmabuf句柄大量堆积，造成资源泄漏。

### 问题分析思路

**运维态问题分析思路**

开发者可以根据[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)对日志中的top10进行分析，如果类型为dmabuf的句柄数量最多，那么可以将当前句柄泄漏问题定位为dmabuf句柄泄漏问题。

```screen
Leaked fd Top 10:
32698	dmabuf
10	eventpoll
8	eventfd
8	pipe
7	socket
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
3	/dev/null
3	/sys/kernel/debug/tracing/trace_marker
```

dmabuf作为特殊类型句柄，会有进程详细的维测信息输出如下所示：

```screen
Process 	pid     	fd      	size_bytes	ino     	exp_pid 	exp_task_comm	buf_name	exp_name	buf_type	leak_type	ahost-cpid	ahost-iova	ahost-usage
xample.dfx_test	28812   	67      	130965504	7899    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	69      	130965504	5397    	37152   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-32188836-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	71      	130965504	7900    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	73      	130965504	7901    	28812   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	76      	147456  	7902    	28812   	xample.dfx_test	srcImageSize-192x192-pixelMapSize-192x192-streamsize-5386-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	77      	131563520	5398    	1428    	allocator_host	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-3422437-mimetype-jpeg	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
xample.dfx_test	28812   	80      	130965504	8829    	37152   	xample.dfx_test	srcImageSize-7008x4672-pixelMapSize-7008x4672-streamsize-32188836-mimetype-png	mm_heap_helpers	pixelmap	pixelmap	28812   	0       	0
```

开发者可以先参考[DMA内存基础日志分析方法](../doccenter-app-quality/bpta-stability-dmaleak-fault-mode-overreview.md#dma内存基础日志分析方法)找到可疑的dmabuf句柄，并分析对应的组件以及关联的业务场景，以缩小排查范围。

通过[句柄栈日志获取方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄栈日志获取方法)获取到栈日志后，开发者还可以按照以下步骤进行分析，定位至泄漏点：

1. 单击下图1处Open File按钮导入句柄栈日志。
2. 选择VM:others泳道，如下图2处，其对应的是dmabuf句柄信息。
3. 单击下图3处Call Trees查看句柄申请调用栈。
4. 单击下图4处选择Created & Existing，筛选申请并且未释放的句柄及其调用栈。
5. 找到申请异常的dmabuf句柄及其调用栈，如下图5、6处框选的内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/vykg9IK2R_OAIwrDEbiF1Q/en-us_image_0000003600142270.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=E368F233BF99181F66C422CA6DF84F52CA4776F21C2896861387C4944A84C1C5)

**开发态问题分析思路**

如果应用发生了dmabuf句柄泄漏，推荐开发者使用DevEco Studio中Profiler工具的Allocation功能抓取句柄的异常增长点。

1. 确认问题为句柄泄漏后，开发者可以使用DevEco Studio中Profiler工具的Allocation功能抓取句柄数量和申请调用栈，使用方法可参考[基础内存：Allocation分析](../harmonyos-guides/ide-insight-session-allocations.md)。
2. 启动录制后，不断尝试复现发生过句柄泄漏的场景。
3. 录制完成后，可参考上文运维态分析思路对句柄泄漏点进行定位。

### 案例：dmabuf句柄泄漏

本案例模拟了因大量dmabuf句柄未释放引发的泄漏故障。系统检测到应用发生了句柄泄漏后，在后台管控了此应用，再次打开时，应用冷启动。

**运维态问题案例分析思路**

如果开发者在运维态遇到此问题，可以按照如下步骤进行分析：

1. 通过订阅[资源泄漏事件](../harmonyos-guides/resource-leak-events.md)，当应用发生句柄泄漏故障时，开发者可以在沙箱中获取到句柄泄漏相关的故障日志/data/storage/el2/log/resourcelimit/RESOURCE\_OVERLIMIT\_XXXX\_XXXX.log。
2. 参考[句柄基础日志分析方法](../doccenter-app-quality/bpta-stability-fdleak-fault-mode-overreview.md#句柄基础日志分析方法)分析以下基础维测日志，可以确认泄漏的句柄类型为dmabuf。

   ```screen
   Leaked fd Top 10:
   32698	dmabuf
   10	eventpoll
   8	eventfd
   8	pipe
   7	socket
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-dwr
   5	/data/storage/el2/base/files/hiappevent/databases/ap*ev*nt.db-wal
   3	/dev/null
   3	/sys/kernel/debug/tracing/trace_marker
   ```
3. 如果获取到了句柄栈，可以按照[问题分析思路](bpta-stability-app-fdleak-fault-mode.md#问题分析思路-4)中的运维态分析思路提供的步骤依次分析，通过下图1处导入句柄栈文件，再依次单击下图2-4处，可筛选出泄漏的调用栈如下图5、6处所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/273TuN2ZS063nZ1osjiG-w/en-us_image_0000003600201812.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=E208AAD11CA041C529DE4202484B9851FCF069D0236CC1A59B792CA45BDE8E5C)
4. 分析调用栈指向的代码段，发现应用InitLeak()函数正在循环调用ResourceFactory::CreateResource()函数，之后又进入DmaBufResource::Acquire()函数，申请dmabuf句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/tllaVXSFQ5-J3AYkJhhIxw/en-us_image_0000003600082324.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=E427487BCC563A1E6CEF3E83D4966407FB6AB0034A4F693654155285F0FEF5CF)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/r68MZRMDQ2q3YQ7z18QllA/en-us_image_0000003600142271.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=970AF2AEB03A31939F8397B2BA93C7B77A5AE9140D8D0F115609306D2E953390)

**开发态问题案例分析思路**

如果开发者在开发态遇到此问题，可以按照如下步骤进行分析：

1. 按照[问题分析思路](bpta-stability-app-fdleak-fault-mode.md#问题分析思路-4)中开发态问题分析思路提供的步骤完成录制，并依次单击下图1、2处，在下图3处可找到泄漏句柄的申请调用栈。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/onRh9ChrQvWj1QiXgQ9Slg/en-us_image_0000003600201813.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=71168E8FDD442851D5A3B7C3C3E53BF0A997F057F52C831B7DDD14D5F2CF1A2E)
2. 分析调用栈指向的代码段，发现应用InitLeak()函数正在循环调用ResourceFactory::CreateResource()函数，之后又进入DmaBufResource::Acquire()函数，申请dmabuf句柄，且未释放，最终导致了句柄泄漏。调用栈指向的代码段如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/VkmKiIKPSJCqksFjAMM_5w/en-us_image_0000003600082325.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=97207DF0C37E848E38A2EEEDB9F9F40C2B4375ABBD03F876AE2C90C61F107C28)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/WVEWOKUgSOKfyDcZyIjRzg/en-us_image_0000003600142272.png?HW-CC-KV=V1&HW-CC-Date=20261229T025658Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2BBAE79E68A5C7F501EA6BDC0062926732C44D6D1C5ED4B40E82405F5E02426)

**修复建议**

* 遵循RAII原则，利用对象的生命周期管理资源。
* 确保所有控制流路径都执行资源清理代码，优先使用语言特性保证资源释放。
* 规范使用NativeBuffer类的相关函数，在创建NativeBuffer实例后，严格对应其生命周期进行管理，确保在不再需要缓冲区数据时，正确调用销毁或释放接口。
* 使用完毕后及时释放PixelMap资源，PixelMap通常使用量较大，因此在不再需要渲染或处理图像数据时，应立即调用其释放接口。
