---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0007
title: 应用稳定性问题定位与故障排查
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > 应用稳定性问题定位与故障排查
category: harmonyos-faqs
scraped_at: 2026-12-26T07:53:16+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:2ffb3bb259929e926edb9bd61d9d79e2e727108b9d4c72b604e6f589a761ac96
---

## 用户打开视频播放时，应用发生闪退

### 问题现象

应用播放视频时，无法播放直接闪退。

### 定位过程

1. 闪退问题首先排查是否出现JsCrash，CppCrash以及AppFreeze文件，查看faultlogger目录，是否生成了形如jscrash-应用包名/cppcrash-应用包名/appfreeze-应用包名的故障日志。如果存在则进入对应日志查看故障信息。
2. 在日志内查看对应信息：

* 故障分类是CppCrash，故障根因是SIGSEGV。

  从故障日志可以看出，栈顶基础库ld-musl-aarch64的调用链sprintf->vfprintf->printf\_core->strnlen，这是在操作格式化字符串到缓冲区，下一个栈帧是libplay\_logic\_library.so，PlayerOption对象执行toString方法，当PlayerOption对象中的成员变量未正确初始化，调用toString方法时，就会在栈顶strnlen函数(计算字符串长度)出现空指针异常。

  ```txt
  Process name:com.hm.example
  Process life time:4832s
  Reason:Signal:SIGSEGV(SEGV_MAPERR)@0x0000007e00000000
  Fault thread info:
  Tid:22654, Name:com.hm.example
  #00 pc 00000000000a4f10 /system/lib/ld-musl-aarch64.so.1(strnlen+16)(2af53e742fb0df4341adb4e9ae0f0054)
  #01 pc 00000000001a6830 /system/lib/ld-musl-aarch64.so.1(printf_core+2180)(2af53e742fb0df4341adb4e9ae0f0054)
  #02 pc 00000000001a5e24 /system/lib/ld-musl-aarch64.so.1(vfprintf+188)(2af53e742fb0df4341adb4e9ae0f0054)
  #03 pc 00000000001a4b84 /system/lib/ld-musl-aarch64.so.1(sprintf+212)(2af53e742fb0df4341adb4e9ae0f0054)
  #04 pc 000000000003f934 /data/storage/el1/bundle/libs/arm64/libplay_logic_library.so(PlayerOption::toString()+404)(2d78355f9595418980b6aace1ea3685860608a19)
  ```
* 故障分类是JsCrash，故障原因是TypeError。

  异常信息是Error message：Cannot read property XXX of undefined。

  ```txt
  Reason:TypeError
  Error name:TypeError
  Error message:Cannot read property length of undefined
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at anonymous (entry|entry|1.0.0|src/main/ets/pages/MediaPlayer.ts:569:1)
  ```

  从异常信息可以看出，变量不是预期的类型。
* 故障分类是AppFreeze。

  从日志中可以看出当前故障模块进程号是：47988，故障原因是THREAD\_BLOCK\_6S(应用主线程卡死)，故障发生的时间点是20240627092725。

  ```txt
  Pid:47988
  Uid:20020143
  Reason:THREAD_BLOCK_6S
  appfreeze: com.hm.example THREAD_BLOCK_6S at 20240627092725
  DisplayPowerInfo:powerState:AWAKE
  ```

  在日志中搜索关键字THREAD\_BLOCK\_3S和THREAD\_BLOCK\_6S，找到Tid:应用进程号,Name:应用包名下的堆栈信息。

  ```txt
  Tid:47988, Name:com.hm.example
  #00 pc 000000000056a540 /data/storage/el1/bundle/libs/arm64/libijkffmpeg.z.so(av_buffer_unref+60)(0e10837e2bdb99cbff68006c6e49e517)
  #01 pc 000000000026364c /data/storage/el1/bundle/libs/arm64/libijkffmpeg.z.so(av_packet_unref+88)(0e10837e2bdb99cbff68006c6e49e517)
  #02 pc 0000000000031524 /data/storage/el1/bundle/libs/arm64/libijkplayer.so(packet_queue_flush+80)(190419e211fa912da795fa2ee2cb02b1685dd3d6)
  #03 pc 000000000003ce60 /data/storage/el1/bundle/libs/arm64/libijkplayer.so(decoder_abort+72)(190419e211fa912da795fa2ee2cb02b1685dd3d6)
  ```

  两个堆栈信息完全一致，堆栈的栈顶为libijkffmpeg.z.so，需要结合代码对该so库进行后续的分析和排查。

### 分析结论

* 故障根因是SIGSEGV。调用so库时产生非法内存访问，导致出现闪退。
* 故障根因是JsCrash-TypeError。异常信息是Error message：Cannot read property XXX of undefined。变量不是预期的类型，不能调用对应的属性，导致JsCrash闪退。
* 故障根因是THREAD\_BLOCK\_6S。故障so库业务时间过长被判定为应用卡死，为了保证系统可恢复，用户能正常使用，系统会杀死应用。

### 修改建议

* 故障根因是SIGSEGV。故障so库使用[hstack](../harmonyos-guides/ide-command-line-hstack.md)解析崩溃栈后结合具体代码进行分析。
* 故障根因是JsCrash-TypeError。异常信息是Error message：Cannot read property XXX of undefined。在使用变量前进行校验，检查变量是否存在对应的属性。
* 故障根因是THREAD\_BLOCK\_6S。故障so库使用[hstack](../harmonyos-guides/ide-command-line-hstack.md)解析崩溃栈后结合具体代码进行分析。

## 应用前后台闪退或退出

### 问题现象

在前台使用过程中，应用出现闪退，或是应用在后台时，程序终止。

### 定位过程

1. 从faultlogger目录下查看并无带有应用包名的故障日志。
2. 从memory\_leak目录下查看并无带有应用包名的故障日志。
3. 在hilog日志下查看故障发生时间日志，搜索kill reason|kill\_reason|kill.\*【应用包名】，发现有带有应用包名的应用被终止。
   * 终止原因是：LowMemoryKill，低内存。priority代表终止优先级，0代表前台应用，从高到低依次终止。

     ```txt
     kill_reason=LowMemoryKill, killing proc[pid=xxx, uid=xxx, procName=com.hx.example, priority=xxx type=x], freedBuf=xxx
     ```
   * 终止原因是：StabilityCheckKill，低内存。

     StabilityCheckKill是6.0新增的memmgr终止机制，区别LowMemoryKill仅包含能快速回收的内存，可以提供给用户态使用。

     ```txt
     KillOneProcessByPid process com.hx.example has been Killed, isAncoApp=0, errno=0, pid=23348, freedSize=5391580 KB, rssKB:222888, rssAnonKB:107760, dmaKB=5164672, gpuKB=119148, pssKB=0, childrenFreedKB=0, useAmsKill=0, amsKillResult=-1, useBrokerKill=0, brokerKillResult=-1, useMemmgrKill=1, memmgrKillResult=0, reason=StabilityCheckKill
     ```
   * 终止原因是：SWAP\_FULL，虚拟内存满。

     同LowMemoryKill，根据priority，从优先级最低的应用进行终止。

     ```txt
     C02699/memmgrservice/MemMgr: KillHelper::WriteKillEvent hisysevent write result=0, send event [FRAMEWORK,PROCESS_KILL], pid=36844, processName=com.hx.example, msg=Kill reason: SWAP_FULL; Current buffer is: 1683456; Freed buffer is: 85436; Killed process [uid is: 20020277, priority is: 382, type is: 3, diffTimeMs is: 1156471], foreground=0
     ```

     参考文档[获取进程内存信息](../best-practices/bpta-retrieve-process-memory-info.md)，找到占用SWAP内存最大的应用，再通过Profiler工具中的Snapshot模板，排查是否存在可疑的泄漏对象。
   * 终止原因是：ILLEGAL\_AUDIO\_RENDERER\_BY\_SUSPEND，后台非法放音。

     ```txt
     C01713/resource_schedule_service/SUSPEND_MANAGER: [(ReportKillAppEvent):267] hisysevent write result=0, send event [FRAMEWORK,PROCESS_KILL], pid=30627, processName=com.hm.example, msg=Kill Reason:ILLEGAL_AUDIO_RENDERER_BY_SUSPEND
     ```
   * 终止原因是：ILLEGAL\_AUDIO\_CAPTURER\_BY\_SUSPEND，后台非法录音。

     ```txt
     C01713/resource_schedule_service/SUSPEND_MANAGER: [(ReportKillAppEvent):277] hisysevent write result=0, send event [FRAMEWORK,PROCESS_KILL], pid=64424, processName=com.hm.example, msg=Kill Reason:ILLEGAL_AUDIO_CAPTURER_BY_SUSPEND, foreground=0
     ```
   * 终止原因是：Power Save Clean，整机切换到省电模式或应急模式。

     ```txt
     C01336/foundation/AMS: [app_exit_reason_data_manager.cpp:220]current bundle name: com.hx.example, tokenId:<private>, reason: 6,  exitMsg: Kill Reason:Power Save Clean, abilityName:EntryAbility isSetReason:1
     ```
   * 终止原因是：CPU Highload，CPU高负载。

     ```txt
     C01716/resource_schedule_service/RESOURCE_QUOTA_CONTROL: [a92ab77a9eb01c1 0 0][KillApplication:158] hisysevent write result=0, send event [FRAMEWORK,PROCESS_KILL], uid=1000080, pid=38811, processName=com.hx.example:render, KillReason=Kill Reason:CPU Highload, Msg=, FOREGROUND=0
     ```
   * 终止原因是：GnssWorkTimeAbnormal，后台长时间定位采集异常。

     ```txt
     [AMSI3358]kill reason=GnssWorkTimeAbnormal
     ```
   * 终止原因是：HandleProcessRunningLockAbnormal，后台异常持有唤醒锁。

     系统检测到应用在后台异常持有内核层唤醒锁（RunningLock），功耗管控模块判定该应用为后台异常持锁并终止其进程。

     ```txt
     C01715/resource_schedule_service/ABNORMAL_EFFICIENCY_MGR: [HandleKernelWakelockAbnormal:216] abnormal wakelock process:OHOS.RunningLock.Background.Task, duration:59650
     C01715/resource_schedule_service/ABNORMAL_EFFICIENCY_MGR: [HandleProcessRunningLockAbnormal:98] HandleProcessRunningLockAbnormal begin, bundleName:com.example.app,duration:59750
     ```

### 分析结论

* 终止原因是：LowMemoryKill，低内存。

  整机运行内存不足，系统在需要内存时杀死应用程序和服务。
* 终止原因是：StabilityCheckKill，低内存。

  整机运行内存不足，系统在需要内存时杀死应用程序和服务。
* 终止原因是：SWAP\_FULL，虚拟内存满。

  应用因为系统SWAP空间不足被系统终止。
* 终止原因是：ILLEGAL\_AUDIO\_RENDERER\_BY\_SUSPEND，后台非法放音。

  应用在后台非法播放音频导致被系统终止。
* 终止原因是：ILLEGAL\_AUDIO\_CAPTURER\_BY\_SUSPEND，后台非法录音。

  应用在后台非法录音导致被系统终止。
* 终止原因是：Power Save Clean，整机切换到省电模式或应急模式。

  因设备开启省电模式或应急模式，导致应用被终止，节省耗电。
* 终止原因是：CPU Highload，CPU高负载。

  CPU负载超出限制，导致应用进程被系统管控终止。
* 终止原因是：GnssWorkTimeAbnormal，后台长时间定位采集异常。

  应用在后台长时间进行定位采集，未申请后台持续定位长时任务，被系统管控终止。
* 终止原因是：HandleProcessRunningLockAbnormal，后台异常持有唤醒锁。

  应用使用了已废弃的RunningLock锁类型，系统休眠后功耗管控会强制终止使用废弃接口的应用，导致应用被终止。

### 修改建议

* 终止原因是：LowMemoryKill，低内存。

  参考文档[分析内存占用问题](../best-practices/bpta-analyze-memory-problem.md)，找出内存占用过高的应用，再使用Snapshot和Allocation工具分析应用内存使用情况，及时释放不必要的内存资源，如需要排查是否存在内存泄漏问题，可参考[内存泄漏类问题检测方法](../best-practices/bpta-stability-memleak-detection-overview.md)。
* 终止原因是：StabilityCheckKill，低内存。

  参考文档[分析内存占用问题](../best-practices/bpta-analyze-memory-problem.md)，找出内存占用过高的应用，再使用Snapshot和Allocation工具分析应用内存使用情况，及时释放不必要的内存资源，如需要排查是否存在内存泄漏问题，可参考[内存泄漏类问题检测方法](../best-practices/bpta-stability-memleak-detection-overview.md)。
* 终止原因是：SWAP\_FULL，虚拟内存满。

  如果后台进程个数太多且无应用内存占比过高，则是系统正常策略，可通过关闭其它应用，保持系统SWAP空间正常避免。

  如果分析出个别应用进程内存泄漏，根据相应场景，参考[资源泄漏类问题优化建议](../best-practices/bpta-stability-leak-opt.md)进行修改。
* 终止原因是：ILLEGAL\_AUDIO\_RENDERER\_BY\_SUSPEND，后台非法放音。

  参考[后台播放音乐](https://gitcode.com/HarmonyOS_Samples/video-player)中的示例，申请长时任务播放音频，禁止不操作或写入静音数据等恶意行为。
* 终止原因是：ILLEGAL\_AUDIO\_CAPTURER\_BY\_SUSPEND，后台非法录音。

  参考[长时任务(ArkTS)](../harmonyos-guides/continuous-task.md)中的示例，在开始录音时开启长时任务，在停止录音时停止长时任务。
* 终止原因是：Power Save Clean，整机切换到省电模式或应急模式。

  系统正常策略，无需修改。
* 终止原因是：CPU Highload，CPU高负载。

  降低应用自身的CPU负载，参考[CPU活动分析：CPU分析](../harmonyos-guides/ide-insight-session-cpu.md)，使用Profiler工具分析CPU资源使用情况，相关案例参考[CPU 高负载分析](../best-practices/bpta-high-cpu-load-analysis.md)。
* 终止原因是：GnssWorkTimeAbnormal，后台长时间定位采集异常。

  参考[如何配置后台持续定位长时任务](faqs-location-28.md)，申请后台持续定位长时任务，使应用在后台可以持续进行定位采集而不被系统管控。
* 终止原因是：HandleProcessRunningLockAbnormal，后台异常持有唤醒锁。

  使用[RunningLock](../harmonyos-references/js-apis-runninglock.md)模块中API23及以上版本提供的新类型锁进行适配，

  替换已废弃的锁类型，避免应用在后台被功耗管控终止。

## 应用刷新页面时出现闪退

### 问题现象

刷新页面时，应用出现闪退现象。

### 定位过程

1. 查看崩溃堆栈，可以发现每次产生崩溃栈都不一样，无规律，预计发生了地址越界问题。

   ```txt
   Process name:com.hx.example
   Process life time:8s
   Reason:Signal:SIGSEGV(SEGV_MAPERR)@0x00424b7474326a9d 
   Fault thread info:
   Tid:63354, Name:com.hx.example
   #00 pc 000000000002b9ec /data/storage/el1/bundle/libs/arm64/libutunnel.so(token_report_handler(int, int, void*)+56)(95e2a68a228022f77283aefa824ad2d9381307a7)
   #01 pc 000000000002aab8 /data/storage/el1/bundle/libs/arm64/libutunnel.so(msg_idle_cb(uv_idle_s*)+32)(95e2a68a228022f77283aefa824ad2d9381307a7)
   #02 pc 000000000001db98 /system/lib64/platformsdk/libuv.so(uv__run_idle+228)(7f3f0c53ff27176dc061e331a1525b34)
   #03 pc 0000000000017000 /system/lib64/platformsdk/libuv.so(uv_run+360)(7f3f0c53ff27176dc061e331a1525b34)
   #04 pc 000000000002abd8 /data/storage/el1/bundle/libs/arm64/libutunnel.so(thread_func(void*)+228)(95e2a68a228022f77283aefa824ad2d9381307a7)
   #05 pc 00000000001bada8 /system/lib/ld-musl-aarch64.so.1(start+236)(c05a4bdaf3657c3186f06e417c4fa802)
   ```

   ```txt
   Process name:com.hx.example
   Process life time:7s
   Reason:Signal:SIGSEGV(SEGV_MAPERR)@0x006b6b5b016cd3c8 
   Fault thread info:
   Tid:44438, Name:com.hx.example
   #00 pc 0000000002ee5f88 /system/lib64/platformsdk/libace_compatible.z.so(87e797bd4d27e4b60838ea50d45176d8)
   #01 pc 00000000008fd07c /system/lib64/platformsdk/libace_compatible.z.so(OHOS::Ace::TaskExecutorImpl::OnPostTask(std::__h::function<void ()>&&, OHOS::Ace::TaskExecutor::TaskType, unsigned int, std::__h::basic_string<char, std::__h::char_traits<char>, std::__h::allocator<char>> const&, OHOS::Ace::PriorityType) const+252)(87e797bd4d27e4b60838ea50d45176d8)
   #02 pc 0000000002ee42ac /system/lib64/platformsdk/libace_compatible.z.so(OHOS::Ace::Framework::JsiXComponentBridge::~JsiXComponentBridge()+272)(87e797bd4d27e4b60838ea50d45176d8)
   #03 pc 0000000002ee4410 /system/lib64/platformsdk/libace_compatible.z.so(OHOS::Ace::Framework::JsiXComponentBridge::~JsiXComponentBridge()+16)(87e797bd4d27e4b60838ea50d45176d8)
   ```
2. 地址越界问题可以通过[使用HWAsan检测内存错误](../best-practices/bpta-stability-hwasan-detection.md)等工具检测出。
3. 开发态配置好HWAsan后，调试当前应用。当程序出现内存错误时，弹出HWAsan log信息，点击信息中的链接即可跳转至引起内存错误的代码处，以下示例可供参考。

   ```txt
   Module name:com.hx.example
   Version:1.0.0
   Pid:36316
   Uid:20020251
   Reason:use-after-free
   ==appspawn==36316==ERROR: HWAddressSanitizer: tag-mismatch on address 0xXXXX at pc 0x0069136867e4
   READ of size 4 at 0xXXXX tags: c4/26 (ptr/mem) in thread T0
       #0 0x69136867e4  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x67e4) (BuildId: d35146dc167c816454c7e906c4aa5fb00d0f5c7d) <-- 故障链接
       #1 0x691368665c  (/data/storage/el1/bundle/libs/arm64/libentry.so+0x665c) (BuildId: d35146dc167c816454c7e906c4aa5fb00d0f5c7d)
       #2 0x5efeabec44  (/system/lib64/platformsdk/libace_napi.z.so+0x3ec44) (BuildId: 37dfa4be8ab42a21d0511559b6a4b6de)
   ```

   ```
   // 错误示例
   static int TestUAF() 
   {
       int* a = new int[2]{1, 2};
       delete[] a; 
       int sum = a[0] + a[1]; // 引起内存错误代码行，使用已经被释放的内存
       return sum;
   }
   ```
4. 也可使用[GWP-ASan](../best-practices/bpta-stability-gwpasan-detection.md#section1343933313819)检测内存错误。GWP-ASan是一种内存分配器功能，支持在性能影响较小的情况下检测内存释放后使用和堆缓冲区溢出问题，适合在正式环境中部署。开启GWP-ASan后，可抓取到use after free错误日志，日志中包含内存块的分配、释放及违规访问的调用栈信息，从而定位到释放后使用的具体调用链。
5. 定位到具体so库后，使用llvm-addr2line工具反解so库偏移地址，定位到具体函数与源码行。使用llvm-addr2line需要确保so文件携带符号表。

### 分析结论

应用访问了不合法的地址导致出现闪退。根因为释放后使用，程序在堆内存已经被free/delete释放后，仍通过旧指针继续访问该内存。

### 修改建议

使用llvm-addr2line反解so库偏移地址，定位到具体函数与源码行后实施修复。使用llvm-addr2line需要确保so文件携带符号表，在build-profile.json5的buildOption/externalNativeOptions中配置参数：

```screen
"arguments": "-DCMAKE_BUILD_TYPE=RelWithDebInfo"
```

同时将build-profile.json5中debugSymbol的strip字段设置为false，参考[异常堆栈解析原理](../harmonyos-guides/ide-exception-stack-parsing-principle.md#section5147812132)。

[使用HWAsan检测内存错误](../best-practices/bpta-stability-hwasan-detection.md)，修复引起内存错误的代码。建议在应用构建中开启[HWAsan](../harmonyos-guides/ide-hwasan.md)并复现崩溃，HWAsan会立即捕获越界写操作并输出踩写源栈信息，直接定位是哪个模块的哪行代码踩写了函数指针。

## ArkTS运行时崩溃定位

### 问题现象

应用在运行过程中突然退出（闪退），或者界面卡死后强制关闭。在开发工具的日志中可以看到明确的崩溃堆栈。此类问题通常由代码逻辑错误、语法不规范或资源操作不当引起。

以下是一段最小化的.ets代码，通过访问undefined对象的属性来触发典型的TypeError类型JsCrash：

```ts
// 文件名：JsCrashDemo.ets
@Entry
@Component
struct JsCrashDemo {
  @State message: string = '点击触发崩溃';

  build() {
    Row() {
      Column() {
        Button(this.message)
          .fontSize(20)
          .fontWeight(FontWeight.Bold)
          .onClick(() => {
            // 模拟场景：尝试读取undefined变量的属性
            let emptyVar: object | undefined = undefined;
            // 下一行代码将抛出TypeError:Cannot read property 'x' of undefined
            console.info(emptyVar.x);
          })
          .width('100%')
          .height(50)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

### 定位过程

定位JsCrash主要依靠系统生成的故障日志，具体步骤如下：

1. **确认崩溃发生时间（HiLog）**。

   连接设备，使用DevEco Studio的Log面板或HiLog文件。当应用闪退时：

   * **输入**：日志搜索关键词PROCESS\_KILL。
   * **输出**：找到类似ProcessManager: PROCESS\_KILL: com.example.app ... reason: JsError的日志，确认崩溃发生的时间点。
2. **提取详细堆栈（FaultLog）**。
   * 方式一：通过DevEco Studio获取日志。DevEco Studio会收集设备/data/log/faultlog/faultlogger/路径下的进程崩溃故障日志到FaultLog中，根据进程名、故障和时间分类显示。获取日志的方法参见：[FaultLog](../harmonyos-guides/ide-fault-log.md)。
   * 方式二：通过hdc获取日志，需打开开发者选项。在开发者选项打开的情况下，开发者可以通过如下命令获取日志至本地。

     ```txt
     hdc file recv /data/log/faultlog/faultlogger 本地路径
     ```

     故障日志文件名格式为：jscrash-进程名-进程UID-毫秒级时间.log。
3. **分析异常类型**。

   JS Crash的故障日志核心在于Stacktrace字段。根据应用运行阶段和编译状态的不同，堆栈信息通常呈现为以下三种形态。正确识别堆栈形态是还原代码现场的关键。

   **场景一：标准JS调用栈（可直接跳转）**

   日志中包含了完整的SourceMap映射信息，能够直接指向源码文件（.ets）。

   **日志特征**：

   * 文件路径清晰，通常为entry/src/main/ets/...。
   * 没有关于SourceMap的报错提示。**示例**：

     ```txt
      Stacktrace:
         at anonymous entry (entry/src/main/ets/pages/Index.ets:18:11)
     ```

   **分析与处理**：

   * **第一现场**：栈顶（第一行）即为崩溃发生的具体代码行。
   * **工具支持**：在DevEco Studio的Log面板或FaultLog界面中，该路径通常显示为**超链接**，点击即可直接跳转到编辑器中的对应源码位置。

   **场景二：Raw Stack（SourceMap映射失败）**

   当系统无法获取或解析SourceMap时，日志将展示编译后的产物代码（通常是转译后的.ts或字节码偏移量），而非源码。

   **日志特征**：

   * 出现关键词：Cannot get SourceMap info, dump raw stack或SourceMap is not initialized yet。
   * 文件路径可能指向构建中间产物（如Index.ts而非Index.ets）。**常见原因**：
   1. **Cannot get SourceMap info**：SourceMap文件丢失或转换失败。
   2. **SourceMap is not initialized yet**：崩溃发生在应用启动极早阶段（如AbilityStage或OnCreate），此时系统SourceMap模块尚未初始化完毕。**示例**：

      ```txt
       Stacktrace:
       Cannot get SourceMap info, dump raw stack:
          at anonymous (entry/src/main/ets/pages/Index.ts:49:49)
      ```

**分析与处理**：

* **行号含义**：此时的行号（如49:49）对应的是编译后的构建产物，**不能**直接对应源码行号。
* **解决方法**：需要结合构建产物中的SourceMap文件（.map）手动进行还原，或检查构建配置确保SourceMap正确生成。

**场景三：NAPI/Native混合栈（含异步追踪）**

当JS代码调用Native（C++）接口（如NAPI模块）发生异常时，堆栈会呈现JS与Native混合的状态。

**日志特征**：

* 栈顶可见.so动态库文件，如libark\_jsruntime.so或libace\_napi.z.so。
* 在ARM64 Debug版本下，可能包含========SubmitterStacktrace========分隔符，用于展示异步任务的来源。**关键字段解析**：
* **libark\_jsruntime.so**：ArkTS运行时库，负责抛出异常。
* **libace\_napi.z.so**：NAPI层，通常是JS调用Native的边界。
* **SubmitterStacktrace**：**异步线程栈追踪**。当崩溃发生在异步线程中，此分隔符下方的堆栈显示了**是谁（哪个主线程代码）提交了这个异步任务**。

  ```txt
  Stacktrace:
  #00 pc ... /system/lib64/platformsdk/libark_jsruntime.so ... (异常抛出点)
  ...
  #06 pc ... /system/lib64/platformsdk/libace_napi.z.so(napi_throw_error+152)
  #07 pc ... /libs/arm64/libentry.so ... <- 【关键点】Native代码中抛出异常的位置
  ...
  ========SubmitterStacktrace======== <- 异步任务提交源
  #00 pc ... libuv.so(uv_queue_work+456)
  ...
  #05 at anonymous (entry|entry|1.0.0|src/main/ets/pages/Index.ts:57:79) <- 【关键点】JS端调用Native函数的源码位置
  ```

  **分析与处理**：

  1. 定位Native错误：查看libace\_napi.z.so下方的一帧（如示例中的libentry.so），这是业务侧C++代码报错的位置。
  2. 定位JS调用点：如果是异步调用崩溃，查看SubmitterStacktrace下方的JS栈（如示例中的#05），定位是哪段JS代码触发了这次Native调用。

### 分析结论

导致JsCrash的原因多种多样。根据日志中的**错误类型（Error name）** 和 **错误信息（Error message）**，可以将问题归纳为以下场景。

异常处理速查表(ArkTS/JS)

| 异常类型 (Exception Type) | 错误场景/报错信息 (Message) | 问题分析 | **解决方案与代码参考** |
| --- | --- | --- | --- |
| **ArkUI状态管理与渲染** | **组件状态/渲染异常** |  |  |
|  | ```screen @Component xxx missing @Provide property with name xxx. Fail to resolve @Consume xxx ``` | 子组件初始化@Consume变量时，祖先组件链中未找到同名的@Provide变量。 | 1. 检查祖先组件是否定义了@Provide('name')。  2. 确保@Consume与@Provide别名一致。  **代码：**@Provide('key') varName: string = '' |
|  | ```screen duplicate @Provide property with name xxx... @Provide override not allowed ``` | 同名@Provide属性在父组件链中已存在，ArkUI 不允许子组件覆盖父组件的 Provide 属性。 | 1. 修改@Provide别名以避免冲突。  2. 若需修改值，请直接修改该变量而非重新定义。  **代码：**@Provide('uniqueKey') ... |
|  | ```screen ForEach id xxx: use of default id generator function not possible... ``` | ForEach渲染复杂对象数组时，默认键值生成器失效，导致 Diff 算法异常。 | ForEach第三个参数必须显式指定键值生成函数。  **代码：**ForEach(this.arr, (item) => {...}, (item) => item.id.toString()) |
|  | Internal error. UI execution context not found(Code: 100001) | 在非 UI 上下文（如纯 TS 文件或异步回调）中调用了依赖 UI 上下文的 API（如全局router）。 | 1. 避免在非 UI 线程/上下文直接操作 UI。  2. 使用getUIContext()或WindowStage。  **代码：**uiContext.getRouter().push(...) |
| **JS/TS 运行时错误** | **类型与对象访问异常** |  |  |
|  | ```screen Cannot assign to read only property ``` | 试图修改被标记为只读的属性。常见于：  1. 修改了被Object.freeze()冻结的对象属性。  2. 修改了严格模式下的只读属性。  3. 修改了底层 Native 对象映射的只读属性。 | 1. 检查属性定义，确认是否需要修改。  2. 若对象被冻结，需先克隆新对象再修改。  **代码：**let newObj = { ...readOnlyObj }; newObj.prop = val; |
|  | ```screen undefined is not iterable (cannot read property Symbol(Symbol.iterator)) ``` | 在需要可迭代对象的场景中使用了undefined。常见于：  1.for (let x of undefined)循环。  2.[...undefined]扩展运算符。  3.const [a] = undefined数组解构。 | 1. 迭代或解构前增加判空保护。  2. 使用短路运算提供默认空数组。 |
|  | ```screen Cannot read property xxx of undefined ``` | 变量值为undefined时尝试读取属性。 | 1. 增加判空逻辑。  **代码：**if (obj) { return obj.xxx } |
|  | ```screen xxx is not initialized ``` | 访问了未显式初始化的变量（通常是类属性或let声明）。 | 确保类属性声明时赋值或在构造函数中初始化。  **代码：**private data: string = '' |
|  | ```screen is not callable ``` | 试图将非函数类型的变量当作函数调用。 | 检查变量类型，确认是否被错误赋值。  **代码：**if (typeof func === 'function') func() |
|  | ```screen Receiver is not a JSObject ``` | 调用对象方法时，this指向（Receiver）不是一个有效的 JS 对象。 | 检查call或apply的传参，或 NAPI 调用时的入参类型。 |
|  | ```screen Cannot convert a illegal value to a Primitive ``` | 在需要原始类型（String/Number）的地方传入了无法转换的对象（如 Symbol 或特定 Object）。 | 显式调用toString()或检查数据类型转换逻辑。 |
|  | ```screen stack contains value, usually caused by circular structure ``` | JSON.stringify或深拷贝时，对象内部存在循环引用。 | 1. 移除循环引用。  2. 使用自定义replacer函数过滤循环引用的属性。  **代码：**JSON.stringify(obj, getCircularReplacer()) |
|  | ```screen Invalid array length ``` | 设置数组长度为负数或超出最大限制 (2^32-1)。 | 检查数组操作逻辑，避免长度计算溢出。  **代码：**if (len >= 0) arr.length = len; |
|  | ```screen Invalid parameter / The parameter invalid ``` | API 调用时传入参数不符合规范（类型错误或取值非法）。 | 查阅 API 文档，校验入参。  **代码：**if (param !== null) api(param) |
|  | ```screen xxx（应用代码自行抛出） ``` | 业务逻辑主动throw new Error()且未被try-catch捕获。 | 增加全局或局部的异常捕获机制。  **代码：**try { ... } catch (e) { ... } |
| **系统组件与框架** | **Web/窗口/路由/资源** |  |  |
|  | ```screen Init error. The WebviewController must be associated with a Web component ``` | 在Web组件绑定WebviewController之前就调用了 controller 的方法。 | 确保Web({ controller: this.controller })渲染完成后再调用方法。  **代码：** 在onPageEnd或Button点击事件中调用。 |
|  | Invalid url/Syntax Error. Invalid Url string | 加载或解析的 URL 格式错误，或长度超限。 | 校验 URL 格式（协议头 http/https），进行 URL 编码。  **代码：**encodeURI(urlString) |
|  | ```screen This window state is abnormal ``` | 尝试操作一个未创建成功或已经销毁的 Window 对象。 | 检查窗口生命周期，操作前判断窗口是否存在。 |
|  | ```screen Invalid resource ID ``` | Unknown Resource，使用了不存在的$r('app.type.name')ID。 | 1. 检查resources目录下资源是否存在。  2.Build->Clean Project清理缓存索引。 |
|  | ```screen Session not config ``` | 多媒体/AVSession 相关操作前未配置会话信息。 | 先调用配置接口初始化 Session。  **代码：**session.createSession(...) |
| **数据与文件系统** | **数据库/JSON/文件** |  |  |
|  | SQLite: Generic error/Already closed(14800014) | SQL 执行错误或操作已关闭的RdbStore/ResultSet。 | 1. 检查 SQL 语法。  2. 确保在close()之后不再使用对象。  3. 检查数据库是否初始化成功。 |
|  | ```screen Column out of bounds ``` | 游标读取列索引越界（Index < 0 或 Index >= ColumnCount）。 | 检查getColumnIndex返回值及循环逻辑。  **代码：**if (idx >= 0) rs.getString(idx) |
|  | ```screen Unexpected Text in JSON: Invalid Token ``` | JSON.parse()解析了非标准 JSON 字符串（如截断、含非法字符）。 | 捕获解析异常，打印原始字符串排查。  **代码：**try { JSON.parse(str) } catch (e) {...} |
|  | No such file or directory/Invalid relative path | 文件路径错误或文件不存在。 | 1. 使用fs.access检查存在性。  2. 使用绝对路径（Context.filesDir）。  **代码：**fs.openSync(path) |
|  | ```screen unterminated entity ref ``` | XML/HTML 解析时遇到未转义字符（如&后未接;）。 | 对特殊字符进行转义（如&->&）。 |
| **NAPI 与 虚拟机** | **Native/内存/底层** |  |  |
|  | ```screen Can not get Prototype on non ECMA Object ``` | NAPI 层试图获取非 JS 对象的原型，通常是指针越界或类型混乱。 | 检查 C++ 侧napi\_get\_prototype的入参合法性。 |
|  | ```screen Service exception. Possible causes... N-API invocation exception ``` | 系统服务异常或 NAPI 状态错误，通常伴随空指针或容器异常。 | 检查 Native 代码逻辑及 IPC 通信参数。 |
|  | Stack overflow(Recursion / Allocation) | 1. 函数无限递归。  2.AllocateHugeObject分配超大内存（如 >256KB）。 | 1. 检查递归终止条件。  2. 避免一次性分配过大对象，使用流式处理。 |
|  | ```screen DecodeURI: invalid character ``` | decodeURI或decodeURIComponent遇到非法编码序列。 | 确保字符串是合法的 UTF-8 编码序列。  **代码：**try { decodeURI(str) } catch... |
| **OOMError** | OutOfMemory when trying to allocate xxx bytes function name: Heap::AllocateHugeObject | 内存溢出 | 1. 检查是否存在内存泄漏（未清理的定时器、闭包）等。  2. 涉及图片加载时，优化大图加载，使用缩略图。 |
| **Error / System** | Failed to register custom schemes | ArkWeb 初始化时序错误。  试图在 WebView 内核已经初始化或运行之后，才去调用注册自定义协议的接口。自定义协议必须在 Web 引擎启动前（即任何 Web 组件渲染前）全局注册一次。 | 将注册代码从组件的生命周期（如aboutToAppear）移至 UIAbility的onCreate方法中。 |

### 修改建议

1. **针对TypeError（Undefined/Null）**。
   * 在访问对象属性前，进行空值判断（if (object) ...）。
   * 检查异步回调中，数据是否在UI渲染前已准备好。
2. **针对SyntaxError / ReferenceError**。
   * 检查IDE中的红色波浪线警告，这些通常是语法错误的直接提示。
   * 确保所有变量在使用前已声明并初始化，特别注意let和const的暂时性死区。
   * ArkUI状态管理（@Provide/@Consume）需严格遵循父子组件层级关系。
3. **针对OOMError**。
   * 避免在主线程加载超大图片或文件。
   * 检查代码中是否存在未清理的监听器或持续增长的数组/Map，导致内存泄漏。
4. **针对RangeError**。
   * 检查递归调用是否有终止条件，避免死循环导致栈溢出。
   * 校验数组索引访问是否越界。
5. **针对自定义Error**。
   * 涉及文件、数据库、窗口操作时，必须使用try-catch包裹代码。
   * 确保Context对象在正确的生命周期内使用，避免在组件销毁再使用Context对象。

## 堆栈解析异常问题

### 问题现象

在HarmonyOS应用开发与维护阶段，应用发生崩溃时，开发者通常会面临堆栈不可读及解析失败的两类典型现象。

第一类现象：设备日志中直接打印“Cannot get SourceMap info, dump raw stack：”的警告提示，随后输出的调用栈仅显示字节码文件的相对路径和行列偏移量，无法显示真实的源码文件名和代码行号。

第二类现象：开发者将获取到的原始堆栈文本输入到DevEco Studio的堆栈解析工具中进行反解析时，工具抛出以下一种或多种错误，并最终提示“重新输入堆栈进行解析。”：

1. Incorrect path format in line X;
2. Failed to find the source file in line X;
3. Failed to find source data in line X;
4. SourceMap error in line X;
5. Failed to find the bundle file in line X;
6. So Error in Line X;

### 定位过程

针对设备日志无映射信息及解析工具报错的问题，需按照以下步骤逐一排查：

第一步：定位设备日志输出原始堆栈的原因。

输入：包含“Cannot get SourceMap info”警告的设备崩溃日志文本。

操作：检查当前运行在设备上的应用安装包所在的编译模式（Release模式或Debug模式），以及工程的构建配置文件。

输出：确认应用以Release模式打包运行，且构建参数中未开启打包SourceMap文件的选项。

第二步：排查解析工具的格式化输入错误。

输入：复制到解析工具界面的原始堆栈文本。

操作：检查抛出“Incorrect path format in line X”对应行的文本。

输出：确认该行文本包含了系统的Logcat时间戳、进程号或信息级别（如[INFO]）等非堆栈前缀信息，导致工具正则匹配失败。

第三步：排查源码文件与数据匹配异常。

输入：清理格式后的纯净堆栈文本，以及本地配置的SourceMap文件。

操作：若提示“Failed to find the source file in line X”或“Failed to find source data in line X”，检查当前使用的SourceMap文件所属的构建版本，与崩溃应用安装包的构建版本是否为同一批次。

输出：确认提供的SourceMap文件与设备实际运行的应用包不是同一次编译构建的产物。

第四步：排查跨模块或共享包的映射缺失。

输入：包含共享包（HAR或HSP）调用路径的堆栈，以及解析工具的映射路径配置列表。

操作：当提示“Failed to find the bundle file in line X”时，检查崩溃堆栈中是否涉及第三方依赖包，并在解析工具配置项中检查是否添加了对应包的映射文件。

输出：确认解析配置中遗漏了相关联的共享包SourceMap目录。

第五步：排查动态库（Native层）解析错误。

输入：C或C++的崩溃地址文本，以及本地配置的动态链接库文件。

操作：当提示“So Error in line X”时，检查配置的库文件是否为编译中间产物目录下的未剥离符号表版本，同时核查设备的处理器架构（如arm64）。

输出：确认配置了错误的已剥离符号表文件，或者本地文件架构与崩溃设备不匹配。

第六步：排查映射文件本身的文件损坏异常。

输入：本地配置的SourceMap文件。

操作：当提示“SourceMap error in line X”时，检查配置路径下的文件是否为标准合法的JSON格式文本。

输出：确认提供的文件已损坏、截断，或者误传入了不支持的文本和压缩包格式。

### 分析结论

在日常开发测试阶段，若需要直接在日志查看崩溃行号，可在对应的构建配置文件中修改编译参数，显式启用SourceMap打包功能（参考背景知识），重新编译安装即可。

在面向线上的生产环境中，**不要**将映射文件打包进发布包。建议将与之绝对对应的SourceMap文件、混淆字典以及未剥离符号表的动态库文件进行归档留存。

在使用分析工具进行离线还原时，需首先人工剔除原始堆栈前的时间戳、进程号等前缀，保持以规范标识符开头的格式。

### 修改建议

堆栈解析异常通常由于“映射信息缺失”或“版本匹配断裂”导致，具体原因汇总如下表：

| 错误信息/现象 | 归属层级 | 根本原因分析 | 触发场景 |
| --- | --- | --- | --- |
| **Cannot get SourceMap info** | ArkTS | 运行环境缺少.map文件。 | Release版本默认不包含SourceMap，系统无法实时还原堆栈。 |
| **Incorrect path format in line X** | 工具端 | 堆栈文本格式不规范。 | 复制日志时混入了非堆栈内容的系统乱码或时间戳前缀。 |
| **Failed to find the source file in line X** | ArkTS | 映射文件内容与日志路径不匹配。 | 提供了错误的模块SourceMap，或者源码路径在编译后发生了变更。 |
| **Failed to find source data in line X** | ArkTS | 版本偏移量不一致。 | 使用了与崩溃应用不同编译批次的SourceMap文件。 |
| **So Error in line X** | Native | 缺少带符号表的库文件。 | 尝试用剥离后的（Stripped）.so文件解析，或ABI架构不匹配。 |
| **Failed to find the bundle file in line X** | ArkTS | 跨模块依赖路径断裂。 | 崩溃发生在引用的HSP/HAR包中，但未加载对应组件的映射表。 |

**FAQ：**

1. **问：为什么不能直接把SourceMap打进Release发布包里？**答：SourceMap文件通常体积较大，会显著增加包大小。同时，它包含了源码结构信息，直接打包发布存在代码泄露的安全风险。因此仅建议在开发、内测阶段开启打包。
2. **问：为什么代码没改，昨天的SourceMap解析不了今天的堆栈？**答：即使代码未动，每次编译生成的字节码偏移量也可能因编译器优化或环境差异而变化。因此，SourceMap必须与构建产物严格一一对应。

## 线程泄漏导致应用闪退

### 问题现象

应用在使用过程中出现闪退。

### 定位过程

1. 从日志中可以看出，应用进程的总线程数达到了703个，超过了阈值700个。

   ```txt
   time: 2024/12/20 23:41:08
   pid: 55855
   vss: 57201248
   rss: 478548
   process: com.hx.example
   summary: 703
   Top 10 Thread Name:
   621 com.hx.example
   9  ThreadPoolForeg
   8  OS_FFRT_3_2
   6  ThreadPoolSingl
   5  OS_GC_Thread
   3  gpu-work-client
   2  OS_NET_HttpWork
   ```
2. 查看应用线程堆栈信息，可以看到线程都处于等锁状态unique\_lock，并且线程全部归属于libpdfservice.z.so库创建\_\_thread\_proxy。

   ```txt
   Tid:2478, Name:com.hx.example
   #00 pc 00000000001b6510 /system/lib/ld-musl-aarch64.so.1(__timedwait_cp+192)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #01 pc 00000000001b8514 /system/lib/ld-musl-aarch64.so.1(__pthread_cond_timedwait+188)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #02 pc 00000000000c1124 /system/lib64/libc++.so(std::__h::condition_variable::wait(std::__h::unique_lock<std::__h::mutex>&)+20)(dfedb06268d7f896c86362ced8e6c5c77e36a0da)
   #03 pc 00000000000e6980 /system/lib64/module/hms/officeservice/libpdfservice.z.so(void* std::__h::__thread_proxy[abi:v15004]<std::__h::tuple<std::__h::unique_ptr<std::__h::__thread_struct, std::__h::default_delete<std::__h::__thread_struct>>, DocumentBaseST::DocumentBaseST(IPDF_Document*)::$_0>>(void*)+324)(d02bcdfd65731d541761e17057ebf133)
   #04 pc 00000000001bac20 /system/lib/ld-musl-aarch64.so.1(start+236)(fbb1eb526bb54f59c5dc4f2521b68e52)
   Tid:3591, Name:com.hx.example
   #00 pc 00000000001b6510 /system/lib/ld-musl-aarch64.so.1(__timedwait_cp+192)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #01 pc 00000000001b8514 /system/lib/ld-musl-aarch64.so.1(__pthread_cond_timedwait+188)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #02 pc 00000000000c1124 /system/lib64/libc++.so(std::__h::condition_variable::wait(std::__h::unique_lock<std::__h::mutex>&)+20)(dfedb06268d7f896c86362ced8e6c5c77e36a0da)
   #03 pc 00000000000951ac /system/lib64/module/hms/officeservice/libpdfservice.z.so(void std::__h::condition_variable_any::wait<std::__h::unique_lock<std::__h::mutex>>(std::__h::unique_lock<std::__h::mutex>&)+108)(d02bcdfd65731d541761e17057ebf133)
   #04 pc 0000000000092dd8 /system/lib64/module/hms/officeservice/libpdfservice.z.so(coro::thread_pool::executor(unsigned long)+156)(d02bcdfd65731d541761e17057ebf133)
   #05 pc 0000000000094d2c /system/lib64/module/hms/officeservice/libpdfservice.z.so(void* std::__h::__thread_proxy[abi:v15004]<std::__h::tuple<std::__h::unique_ptr<std::__h::__thread_struct, std::__h::default_delete<std::__h::__thread_struct>>, coro::thread_pool::thread_pool(coro::thread_pool::options)::$_0>>(void*)+68)(d02bcdfd65731d541761e17057ebf133)
   #06 pc 00000000001bac20 /system/lib/ld-musl-aarch64.so.1(start+236)(fbb1eb526bb54f59c5dc4f2521b68e52)
   Tid:2478, Name:com.hx.example
   #00 pc 00000000001b6510 /system/lib/ld-musl-aarch64.so.1(__timedwait_cp+192)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #01 pc 00000000001b8514 /system/lib/ld-musl-aarch64.so.1(__pthread_cond_timedwait+188)(fbb1eb526bb54f59c5dc4f2521b68e52)
   #02 pc 00000000000c1124 /system/lib64/libc++.so(std::__h::condition_variable::wait(std::__h::unique_lock<std::__h::mutex>&)+20)(dfedb06268d7f896c86362ced8e6c5c77e36a0da)
   #03 pc 00000000000e6980 /system/lib64/module/hms/officeservice/libpdfservice.z.so(void* std::__h::__thread_proxy[abi:v15004]<std::__h::tuple<std::__h::unique_ptr<std::__h::__thread_struct, std::__h::default_delete<std::__h::__thread_struct>>, DocumentBaseST::DocumentBaseST(IPDF_Document*)::$_0>>(void*)+324)(d02bcdfd65731d541761e17057ebf133)
   #04 pc 00000000001bac20 /system/lib/ld-musl-aarch64.so.1(start+236)(fbb1eb526bb54f59c5dc4f2521b68e52)
   ```
3. 若需在复现过程中观测线程数趋势，可在压测前后对比进程线程数：

   ```bash
   hdc shell "ls /proc/<pid>/task | wc -l"
   ```

   也可使用DevEco Studio Profiler（System Resources→Threads泳道）观察线程数是否随操作线性增长。
4. 按线程名聚类锁定泄漏主力线程：

   ```bash
   hdc shell "for t in /proc/<pid>/task/*; do cat $t/comm; done | sort | uniq -c | sort -rn"
   ```
5. 获取创建线程的调用栈（关键步骤）：按[线程泄漏调用栈日志获取方法](../best-practices/bpta-stability-app-threadleak-fault-mode.md)抓取线程申请调用栈，导入DevEco Studio Profiler：Threads泳道→Call Trees→筛选Created & Existing→按Count排序，得到批量创建这些线程的Native调用栈（libxxx.so+偏移），再用符号表/addr2line还原到具体函数。
6. 确认泄漏线程阻塞状态：批量泄漏线程通常处于state=S睡眠阻塞（卡在futex\_wait等待永不到来的任务/条件变量），抽查/proc/<pid>/task/<tid>/status与/proc/<pid>/task/<tid>/stack确认阻塞点。
7. 运维态批量定界：APMS→故障分析→资源泄漏→THREAD\_LEAK页签，按“线程名称+线程堆栈”聚类（上传符号表还原堆栈），对线上THREAD\_LEAK单据同类归并。

### 分析结论

应用创建大量线程且都处于等锁状态导致线程泄漏。

若应用自研Native引擎按“每批任务新建线程”的方式创建线程，任务结束后线程既未退出也未回收（未pthread\_join回收、未pthread\_detach分离），且未使用线程池复用，线程数会随业务操作持续线性堆积，超过系统阈值即触发THREAD\_LEAK上报；线程持续堆积还会不断占用内存等系统资源，资源耗尽后可能导致进程崩溃或被查杀，表现为应用闪退。定位过程章节中的堆栈日志仅用于演示分析方法，实际泄漏线程的归属模块需以抓取的线程创建调用栈为准。

### 修改建议

降低线程池大小，避免大量线程同时存在，更多参考[线程泄漏问题优化建议](../doccenter-app-quality/bpta-stability-leak-opt.md#线程泄漏问题优化建议)。

确保锁得到正确的管理，在异常分支提前返回时释放互斥锁。更多参考[优化建议1：多线程操作锁时，需要合理使用lock\_guard这类自动控制持锁和释放锁的管理方式](../doccenter-app-quality/bpta-stability-app-freeze-opt.md#优化建议1多线程操作锁时需要合理使用lock_guard这类自动控制持锁和释放锁的管理方式)。

若业务按“每批任务新建线程”的方式创建线程，需按以下方式修改：

1. 线程池化改造（根治）：批量创建的线程全部改为有界线程池（固定worker+任务队列），禁止每个任务/每批任务pthread\_create。
2. 线程生命周期配对：确实需要临时线程的，pthread\_create后必须pthread\_join回收，或创建即pthread\_detach；线程入口函数设置退出条件（stop标志/关闭信号/队列关闭即break），确保正常与异常路径都能退出。
3. 线程命名规范：创建线程时统一调用pthread\_setname\_np/prctl(PR\_SET\_NAME)命名，避免未命名线程全部聚成进程名，降低定界效率。
4. 运行时自监控兜底：定期统计/proc/self/task数量，超过内部阈值（建议<300，需低于系统上报阈值）即HiSysEvent打点并dump线程名分布，防止复发。
