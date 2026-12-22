---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0018
title: 应用多场景异常信号闪退问题排查与解决
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > 应用多场景异常信号闪退问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:07+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:d410a074e12d0b91f729e7b8e22def2dedbaa34b2783c514326251131256f06d
---

## 应用启动出现闪退

### 问题现象

应用启动就会出现闪退，一直无法打开。

### 定位过程

场景一

1. 在hilog日志中搜索关键字kill Reason，找到应用的进程号10300对应的终止记录，可以看到应用被终止的原因是OnRemoteDied。

   ```txt
   05-09 20:40:40.407   952  1197 I C01713/resource_schedule_service/SUSPEND_MANAGER: [(RemoveProcess):463] remove process 20020043_应用包名_10300, processNum: 0
   05-09 20:40:40.407  1547 11114 I C01311/foundation/AppMS: [app_mgr_service_inner.cpp:2679]kill reason=OnRemoteDied, pid=10300
   05-09 20:40:40.407   623 13474 I C02C03/PARAM_WATCHER: [watcher_manager.cpp:504]Agent died 972 10300
   ```
2. 从kill Reason日志向上查找关键字OnRemoteDied，可以看到错误日志是hce on remote died，错误码是3100301。

   ```txt
   05-09 20:40:40.407 11311 11336 E C00301/nfc_service/Nfc_Core: [(UnRegAllCallback:92)]hce is null
   05-09 20:40:40.407   623 13474 W C057C2/param_watcher/IPCObjectProxy: SendObituary 513: handle:51 desc:*.IWatcher 2665647552
   05-09 20:40:40.407 11311 11336 I C00301/nfc_service/Nfc_Core: [(OnRemoteDied:35)]OnRemoteDied, UnRegAllCallback ret=3100301
   05-09 20:40:40.407 11311 11336 E C00301/nfc_service/Nfc_Core: [(RemoveHceDeathRecipient:335)]hce on remote died
   ```

3. 通过错误码可以判断应用注册HCE前未检测设备是否打开NFC。

场景二

1. 查看faultlogger目录下的CppCrash崩溃日志，故障原因是SIGABRT，进程异常终止，LastFatalMessage为Unexpected call: exit(-1)，发生了未预期的exit退出函数调用。

   ```txt
   Reason:Signal:SIGABRT(SI_TKILL)@0x01317c0400007129 from:28969:20020228
   LastFatalMessage:[appspawn_server.c:57]Unexpected call: exit(-1)
   ```
2. 排查堆栈，栈顶是libappspawn\_helper.z.so中exit函数调用了abort函数终止了进程，而exit函数是下一个栈帧libjiagu.so中调用，需要梳理动态库中直接调用exit的业务场景，分析是否有必要直接exit。

   ```txt
   Fault thread info:
   Tid:29027, Name:com.hx.example
   #00 pc 000000000019ca00 /system/lib/ld-musl-aarch64.so.1(raise+228)(f77c0346c0084ebbadf721ea319f5f77)
   #01 pc 0000000000149b70 /system/lib/ld-musl-aarch64.so.1(abort+20)(f77c0346c0084ebbadf721ea319f5f77)
   #02 pc 0000000000001ca4 /system/lib64/libappspawn_helper.z.so(exit+144)(1f3a93bc50a79f539e4c02b5b88b2ee9)
   #03 pc 000000000001dd84 /data/storage/el1/bundle/libs/arm64/libjiagu.so(e2e257836d5f3479377e680f3812454d0cd87a0e)
   #04 pc 00000000001bdcac /system/lib/ld-musl-aarch64.so.1(start+236)(f77c0346c0084ebbadf721ea319f5f77)
   ```

场景三

1. 从faultlogger目录下获取到应用的SysFreeze和JS Crash故障日志，SysFreeze故障原因为LIFECYCLE\_TIMEOUT，搜索崩溃栈，关键字TID:进程ID(PID)，观察到半周期堆栈里有清晰的业务调用信息，阻塞堆栈中信息不完整，Failed to dump，原因是process is dumping当前进程已经在dump当中。

   ```txt
   // LIFECYCLE_HALF_TIMEOUT半周期检测堆栈
   Tid:42239, Name:com.hx.example
   #00 pc 000000000007ae88 /data/storage/el1/bundle/libs/arm64/libapplogrs.so
   #01 pc 000000000007ae74 /data/storage/el1/bundle/libs/arm64/libapplogrs.so
   #02 pc 0000000000e12868 /system/lib64/module/arkcompiler/stub.an(RTStub_PushCallArgsAndDispatchNative+40)
   #03 pc 000000000038959c /system/lib64/module/arkcompiler/stub.an(BCStub_HandleCallthis1Imm8V8V8WithProf+1060)
   #04 at init (xxx|@dp/applog|1.2.16|src/main/ets/AppLogInstance.ts:114:1)
   #05 at initAppLog (xxx|@xxx/applog|1.0.0|src/main/ets/b60.ts:46:1)
   #06 at run (xxx|xxx|1.0.0|src/main/ets/y179/k58/g181.ts:11:1)
   #07 at runSyncTask (xxx|@hpaas/ez_launch_task|4.2.55|src/main/ets/LaunchTaskScheduler.ts:132:1)
   #08 at runTasks (xxx|@hpaas/ez_launch_task|4.2.55|src/main/ets/LaunchTaskScheduler.ts:50:1)
   #09 at confirmStage (xxx|@hpaas/ez_launch_task|4.2.55|src/main/ets/LaunchTaskScheduler.ts:42:1)
   #10 at onUIAbilityCreate (xxx|xxx|1.0.0|src/main/ets/y179/z179.ts:63:1)
   #11 at onCreate (xxx|xxx|1.0.0|src/main/ets/xxxability/DcarUIAbility.ts:77:1)
   // LIFECYCLE_TIMEOUT阻塞堆栈
   Failed to dump normal stacktrace for 42239
   Reason:
   normal stack:process is dumping
   Tid:42239, Name:com.hx.example
   #00 pc 000000000007ce1c /data/storage/el1/bundle/libs/arm64/libapplogrs.so
   #01 pc 0000000000e12868 /system/lib64/module/arkcompiler/stub.an
   #02 pc 000000000038959c /system/lib64/module/arkcompiler/stub.an
   ```
2. 从mainHandler主线程任务队列信息中观察到，当前执行任务并没有改变，并且两个堆栈中stub.an的指令地址相同，所以可以确定两个的堆栈业务是一致的，应用函数执行时间过长。

   ```txt
   // LIFECYCLE_HALF_TIMEOUT半周期检测堆栈
   mainHandler dump is:
   EventHandler dump begin curTime: 2025-11-08 14:13:52.248
   Event runner (Thread name = , Thread ID = 42239) is running
   Current Running: start at 2025-11-08 14:13:49.750, Event { send thread = 42281, send time = 2025-11-08 14:13:49.742, handle time = 2025-11-08 14:13:49.742, trigger time = 2025-11-08 14:13:49.750, task name = UIAbilityThread:AbilityTransaction, caller = [ui_ability_thread.cpp(ScheduleAbilityTransaction:339)] }
   // LIFECYCLE_TIMEOUT阻塞堆栈
   mainHandler dump is:
   EventHandler dump begin curTime: 2025-11-08 14:13:54.771
   Event runner (Thread name = , Thread ID = 42239) is running
   Current Running: start at 2025-11-08 14:13:49.749, Event { send thread = 42281, send time = 2025-11-08 14:13:49.742, handle time = 2025-11-08 14:13:49.742, trigger time = 2025-11-08 14:13:49.749, task name = UIAbilityThread:AbilityTransaction, caller = [ui_ability_thread.cpp(ScheduleAbilityTransaction:339)] }
   ```
3. SysFreeze阻塞堆栈的process is dumping与JS Crash崩溃有关，进程正是在dump jscrash的日志，随后进程因JS Crash终止，所以SysFreeze阻塞栈导出异常。

   ```txt
   11-08 14:13:52.381  1571 41366 I C02D11/foundation/DfxDumpCatcher: Receive DumpCatch request for cPid:(1571), pid(42239)
   11-08 14:13:52.381  1571 41366 I C02D11/foundation/DfxFaultLogger: FAULT_LOGGERD_CLIENT.RequestSdkDump :: pid: 42239, tid: 0, isJson: 1.
   11-08 14:13:52.383   575   575 I C02D11/DfxFaultLogger: FAULT_LOGGER_SERVER :: faultloggerd.sdkdump.server has processed request for pid: 1571, clientType: 1, and retCode 0
   11-08 14:13:52.546 42544 42544 I C02D11/DfxFaultLogger: Start main function of processdump
   11-08 14:13:52.718   575   575 I C02D11/DfxFaultLogger: FAULT_LOGGER_SERVER :: faultloggerd.crash.server receive request from pid: 42544, clientType: 2
   11-08 14:13:52.718 42544 42544 I C02D11/DfxFaultLogger: unwind key thread dump start
   11-08 14:13:52.718 42544 42544 I C02D11/DfxFaultLogger: GetKeyThreadStack, unwind tid(42239) start.
   11-08 14:13:52.718   575   575 I C02D11/DfxFaultLogger: FAULT_LOGGER_SERVER :: faultloggerd.crash.server has processed request for pid: 42544, clientType: 2, and retCode 0
   // ...
   11-08 14:13:54.965  1571 38090 I C02D11/foundation/DfxDumpCatcher: Receive DumpCatch request for cPid:(1571), pid(42239)
   11-08 14:13:54.965  1571 38090 I C02D11/foundation/DfxFaultLogger: FAULT_LOGGERD_CLIENT.RequestSdkDump :: pid: 42239, tid: 0, isJson: 1.
   11-08 14:13:54.966   575   575 I C02D11/DfxFaultLogger: FAULT_LOGGER_SERVER :: faultloggerd.sdkdump.server receive request from pid: 1571, clientType: 1
   11-08 14:13:54.966   575   575 I C02D11/DfxFaultLogger: Receive dump request for pid:42239 tid:0.
   11-08 14:13:54.966   575   575 E C02D11/DfxFaultLogger: FAULT_LOGGER_SERVICE :: pid(42239) is dumping, break.
   11-08 14:13:54.966   575   575 I C02D11/DfxFaultLogger: FAULT_LOGGER_SERVER :: faultloggerd.sdkdump.server has processed request for pid: 1571, clientType: 1, and retCode 5
   ```
4. 查看JS Crash日志，发现异常原因是主窗调用[getWindowProperties](../harmonyos-references/arkts-apis-window-window.md#getwindowproperties9)时，未能获取到窗口属性。

   ```txt
   Reason:Error
   Error name:Error
   Error message:[window][getWindowProperties]msg: get property info failed
   Error code:1300002
   Stacktrace:
   Cannot get SourceMap info, dump raw stack:
       at calcInitScreenSize (xxx|@xxx/utils|1.0.0|src/main/ets/x/y.ts:141:1)
       at initAndRegisterWindowSizeChange (xxx|@xxx/utils|1.0.0|src/main/ets/x/y.ts:159:1)
       at anonymous (xxx|xxx|1.0.0|src/main/ets/xxxability/DcarUIAbility.ts:179:1)
   ```
5. SysFreeze和JsCrash是同步发生，顺序应该是应用启动卡在onCreate->foregroundTimeout超时->sessionException->触发主窗口销毁->应用调用到getWindowProperties产生JS Crash问题。

   ```txt
   11-08 14:13:54.727  1571 34260 W C01336/foundation/AMS: [UALM1691]LIFECYCLE_TIMEOUT: uid: 20020200, pid: 42239, bundleName: com.hx.example, abilityName: DcarAbility, msg: ability:DcarAbility foreground timeout.
   11-08 14:13:54.769  1571 34260 I C01336/foundation/AMS: [UALM2175]scb call, NotifySCBToHandleException reason: handleForegroundTimeout
   11-08 14:13:54.772  3055  3055 I A04200/com.ohos.sceneboard/WINDOW: SCBSceneSession: on sessionException errorReason: handleForegroundTimeout, shouldSkipKillInStartup: false, needRemoveSession: false needClearCallerLink: true
   11-08 14:13:54.800  3055  3055 I A04200/com.ohos.sceneboard/WINDOW: SCBSpecificScenePanelViewModel --> onDestroyFloatWindowFromSceneSession
   11-08 14:13:54.806  3055  3400 I C04217/com.ohos.sceneboard/WMSAttribute: WindowDestroyNotifyVisibility: in, wid: 66, RSVisible: 0, WindowMode: 1
   11-08 14:13:55.849 42239 42239 W C03F00/com.hx.example/ArkCompiler: [default] [CallForNapi:3949] occur exception need return
   11-08 14:13:55.849 42239 42239 W C03F01/com.hx.example/NAPI: [napi_call_function] pending exception when js function called, print exception info: 
   11-08 14:13:55.849 42239 42239 E C03F00/com.hx.example/ArkCompiler: Error: [window][getWindowProperties]msg: get property info failed
   11-08 14:13:55.850  1571  1571 I C01336/foundation/AMS: [app_exit_reason_helper58]not record extension reason: 2097247
   11-08 14:13:55.850  1571  1571 E C01336/foundation/AMS: [app_exit_reason_helper71]abilityLists empty
   ```

### 分析结论

注册HCE前未检测设备是否打开NFC，接口抛出异常导致应用闪退。

应用主动调用exit()函数终止进程。

函数执行时间过长，导致主线程超时卡死。

### 修改建议

针对注册HCE前未检测NFC场景：

注册HCE前使用[nfcController.isNfcOpen](../harmonyos-references/js-apis-nfccontroller.md#nfccontrollerisnfcopen)先判断NFC状态，NFC未打开时，通过弹窗提示用户前往设置中心打开NFC。

针对应用主动调用exit()终止进程场景：

程序正常运行过程中，直接调用exit或abort强制终止程序，可能会造成内存泄漏，不建议使用，而是应当抛出相关异常错误码。

针对主线程超时卡死场景：

参考文档[主线程耗时操作优化](../best-practices/bpta-time-optimization-of-the-main-thread.md)，当主线程中遇到一些难以避免的耗时操作时，例如同步网络请求、大文件读写、复杂计算、音频处理、数据传输等，可以从以下角度进行性能优化：

* [避免使用耗时接口](../doccenter-app-quality/bpta-time-optimization-of-the-main-thread.md#避免使用耗时接口)，同一接口的不同使用方式存在性能差异，选择耗时更少，性能更优的接口。
* [使用多线程能力](../doccenter-app-quality/bpta-time-optimization-of-the-main-thread.md#使用多线程能力)，可以使用系统自带的Taskpool多线程能力，将耗时任务交由子线程执行，避免主线程的长时间阻塞。

## ReferenceError导致应用闪退

### 问题现象

用户点击应用图标打开应用，打开过程中应用发生闪退。

### 定位过程

打开对应日志查看内容，确定故障原因是ReferenceError。

* 异常信息是：Error message：@Component XXX missing @Provide property with name XXX. Fail to resolve @Consume XXX。

  ```txt
  Error name:ReferenceError
  Error message:@Component XXX missing @Provide property with name XXX.
           Fail to resolve @ConsumeXXX.
  Stacktrace:
     at initializeConsume (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6699:1)
     at Home (entry/src/main/ets/pages/Home.ets:6:1)
     at anonymous (entry/src/main/ets/pages/Index.ets:154:26)
     at updateFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6815:1)
     at observeComponentCreation2 (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6842:1)
     at anonymous (entry/src/main/ets/pages/Index.ets:154:26)
  ```
* 异常信息是：Error message：VideoVerifyView：duplicate @Provide property with name XXX. Property with this name is provided by one of the ancestor Views already. @Provide override not allowed。

  ```tx
  Reason:ReferenceError
  Error name:ReferenceError
  Error message:VideoVerifyView: duplicate @Provide property with name XXX. Property with this name is provided by one of the ancestor Views already. @Provide override not allowed.
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at addProvidedVar (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6673:1)
      at VideoVerifyView (app|app|1.0.0|src/main/ets/pages/scan/view/VideoVerifyView.ts:73:1)
      at anonymous (app|app|1.0.0|src/main/ets/pages/scan/VideoVerifyPage.ts:150:1)
      at updateFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6815:1)
      at observeComponentCreation2 (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6842:1)
      at anonymous (app|app|1.0.0|src/main/ets/pages/scan/VideoVerifyPage.ts:148:1)
      at ifElseBranchUpdateFunction (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4300:1)
      at anonymous (app|app|1.0.0|src/main/ets/pages/scan/VideoVerifyPage.ts:146:1)
      at updateFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6815:1)
      at UpdateElement (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6517:1)
      at anonymous (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6744:1)
      at updateDirtyElements (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:6739:1)
      at rerender (app|app|1.0.0|src/main/ets/pages/scan/VideoVerifyPage.ts:181:1)
  ```

### 分析结论

* 异常信息是：Error message：@Component XXX missing @Provide property with name XXX.Fail to resolve @ConsumeXXX。初始化@Consume变量XXX时，没有定义对应key的@Provide变量，引用一个不存在的变量，框架抛出JS ERROR。
* 异常信息是：Error message：XXXX：duplicate @Provide property with name XXX. Property with this name is provided by one of the ancestor Views already. @Provide override not allowed。名为XXX的@Provide属性重复。具有此名称的属性已有父组件存在。不允许重写@Provide组件。

### 修改建议

* 异常信息是：Error message：@Component XXX missing @Provide property with name XXX.Fail to resolve @ConsumeXXX。检查变量是否存在，若存在则在父组件中定义@Provide变量并赋值。
* 异常信息是：Error message：XXXX：duplicate @Provide property with name XXX. Property with this name is provided by one of the ancestor Views already. @Provide override not allowed。删除/更改重复提供对应@Provide属性的代码。

## TypeError导致应用闪退

### 问题现象

TypeError导致应用闪退。

### 定位过程

故障原因是TypeError：

* 异常信息是Error message:Cannot read property XXX of undefined。

  ```txt
  Reason:TypeError
  Error name:TypeError
  Error message:Cannot read property loadPackage of undefined
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
  at initPageUrl (entry|entry|1.0.0|src/main/ets/h5common/page/H5Page.ts:3:1)
  ```
* 异常信息是Error message:is not callable。

  ```txt
  Reason:TypeError
  Error name:TypeError
  Error message:is not callable
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at forEachUpdateFunction (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4352:1)
      at anonymous (entry|entry|1.0.0|src/main/ets/pages/Child/CaseRepeat.ts:478:1)
  ```
* 异常信息是Error message:Receiver is not a JSObject。

  ```txt
  Reason:TypeError
  Error name:TypeError
  Error message:Receiver is not a JSObject
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at anonymous (entry|entry|1.0.0|src/main/ets/view/webview/BasicWebView.ts:932:1)
      at anonymous (entry|entry|1.0.0|src/main/ets/view/webview/JsBridge.ts:100:1)
      at handlerReturnData (entry|entry|1.0.0|src/main/ets/view/webview/JsBridge.ts:35:1)
      at anonymous (entry|entry|1.0.0|src/main/ets/view/webview/BasicWebView.ts:1148:1)
      at (entry/src/main/ets/pages/base/WebViewTemplatePage.ets:183:7)
  ```
* 异常信息是Error message:Cannot assign to read only property。

  ```txt
  Reason:TypeError
  Error name:TypeError
  Error message:Cannot assign to read only property
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at onPageShow (entry|entry|1.0.0|src/main/ets/pages/Child/VaccSelect.ts:282:1)
  ```

  从异常信息可以看出，变量不是预期的类型。

### 分析结论

* 异常信息是Error message:Cannot read property XXX of undefined。变量不是预期的类型，不能调用对应的属性。
* 异常信息是Error message:is not callable。变量不是预期的类型，不能调用对应的方法。
* 异常信息是Error message:Receiver is not a JSObject。变量不是一个有效的javascript对象。
* 异常信息是Error message:Cannot assign to read only property。变量为只读属性，无法为只读属性赋值。
* 异常信息是Error message:undefined is not iterable (cannot read property Symbol(Symbol.iterator))。不能将undefined当作可迭代对象。

### 修改建议

* 异常信息是Error message:Cannot read property XXX of undefined。在使用变量前进行校验，检查变量是否存在对应的属性。
* 异常信息是Error message:is not callable。检查变量或者this指针是否存在对应的方法。
* 异常信息是Error message:Receiver is not a JSObject。检查传入对象数据是否有误，并做严格的数据校验处理报错。
* 异常信息是Error message:Cannot assign to read only property。为变量赋值前校验是否为只读属性。
* 异常信息是Error message:undefined is not iterable (cannot read property Symbol(Symbol.iterator))。在迭代之前先保证变量是数组可迭代对象，再给默认值防错。

## Error非法参数导致闪退

### 问题现象

Error非法参数导致闪退。

### 定位过程

故障原因是Error：

* 异常信息是：Invalid parameter。

  ```txt
  Reason:Error
  Error name:Error
  Error message:Invalid parameter
  Error code:
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at anonymous (phone|@ohos/fcpush|1.0.0|src/main/ets/push/InitPushSDK.ts:94:1)
  ```

### 分析结论

非法参数抛出异常，应用未处理异常导致闪退。

### 修改建议

对异常入参进行错误处理。

## BusinessError导致应用闪退

### 问题现象

BusinessError导致应用闪退。

### 定位过程

故障原因是BusinessError：

* 故障信息是：e.message: Unexpected Text in JSON: Invalid Token, e.name:SyntaxError。应用捕获SyntaxError后通过BusinessError抛出业务错误。

  ```txt
  Reason:BusinessError
  Error name:BusinessError
  Error message:e.message: Unexpected Text in JSON: Invalid Token, e.name: SyntaxError
  Error code:
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
      at BusinessError (/usr1/hmos_for_system/src/increment/sourcecode/out/generic_generic_arm_64only/general_all_phone_standard/obj/commonlibrary/ets_utils/js_util_module/json/json_js.js:18:1)
      at parse (/usr1/hmos_for_system/src/increment/sourcecode/out/generic_generic_arm_64only/general_all_phone_standard/obj/commonlibrary/ets_utils/js_util_module/json/json_js.js:38:1)
      at anonymous (entry|entry|1.0.0|src/main/ets/pages/tab/home/funResultLayer.ts:1204:1)
      at anonymous (entry|entry|1.0.0|src/main/ets/pages/util/http.ts:379:1)
  ```

### 分析结论

未处理业务错误抛出的异常导致应用闪退。

### 修改建议

参考[堆栈轨迹分析](../harmonyos-guides/ide-release-app-stack-analysis.md)解析堆栈后结合具体代码进行分析，在异常抛出位置使用try-catch捕获并处理异常。

## SyntaxError导致应用闪退

### 问题现象

SyntaxError导致应用闪退。

### 定位过程

故障原因是SyntaxError：

* 异常信息是Error message:Unexpected Text in JSON。这种错误通常发生在调用[JSON.parse](../harmonyos-references/js-apis-json.md#jsonparse)函数时，表示字符串的格式不符合JSON语法规范。

  ```txt
  Reason:SyntaxError
  Error name:SyntaxError
  Error message:Unexpected Text in JSON
  Stacktrace:
  Cannot get SourceMap info, dump raw stack:
     at innerJump (entry|entry|1.0.0|src/main/ets/pages/webview/YQWebView.ts:203:1)
     at innerJump (entry|base_webview|1.0.0|src/main/ets/webview/BaseJsCallNativeImpl.ts:190:1)
  ```

### 分析结论

字符串的格式不符合JSON语法规范。

### 修改建议

检查字符串是不是非JSON格式或者包含特殊字符。

## SIGSEGV空指针导致闪退

### 问题现象

SIGSEGV空指针导致闪退。

### 定位过程

故障信号是SIGSEGV(SEGV\_MAPERR)：

* 异常信息是：Signal:SIGSEGV(SEGV\_MAPERR)@000000000000000000 probably caused by NULL pointer dereference。

  ```txt
  Uid:20020157
  Process name:应用包名
  Process life time:2s
  Reason:Signal:SIGSEGV(SEGV_MAPERR)@000000000000000000 probably caused by NULL pointer dereference
  Fault thread info:
  Tid:18211, Name:1.ui
  #00 pc 0000000000000000 Not mapped
  #01 pc 0000000000429100 /data/storage/el1/bundle/libs/arm64/libsunloginclient.so(16409f4ecdc715f04b938e5ce840a0c704acac30)
  #02 pc 000000000075b0bc /data/storage/el1/bundle/libs/arm64/libsunloginclient.so(16409f4ecdc715f04b938e5ce840a0c704acac30)
  #03 pc 00000000005af6e4 /data/storage/el1/bundle/libs/arm64/libsunloginclient.so(16409f4ecdc715f04b938e5ce840a0c704acac30)
  #04 pc 0000000000568e24 /data/storage/el1/bundle/libs/arm64/libsunloginclient.so(16409f4ecdc715f04b938e5ce840a0c704acac30)
  #05 pc 000000000056901c /data/storage/el1/bundle/libs/arm64/libsunloginclient.so(16409f4ecdc715f04b938e5ce840a0c704acac30)
  ```

### 分析结论

无效内存访问，访问空指针。

### 修改建议

栈顶so库使用[hstack](../harmonyos-guides/ide-command-line-hstack.md)解析崩溃栈后结合具体代码进行分析，排查是否访问了空指针，在访问变量前进行非空校验。

## SIGABRT异常导致闪退

### 问题现象

SIGABRT异常导致闪退。

### 定位过程

故障信号是SIGABRT(SI\_TKILL)：

* 异常信息为空。从崩溃堆栈中可以看出，libestarx\_sdk.so调用了abort函数退出进程。

  ```txt
  Reason:Signal:SIGABRT(SI_TKILL)@0x01317be700007163 from:29027:20020199
  Fault thread info:
  Tid:29027, Name:XXXXXX
  #00 pc 0000000000199168 /system/lib/ld-musl-aarch64.so.1(raise+228)(2869c16473050fa2addbe1ee1a3d23c3)
  #01 pc 0000000000146464 /system/lib/ld-musl-aarch64.so.1(abort+20)(2869c16473050fa2addbe1ee1a3d23c3)
  #02 pc 00000000001182e0 /data/storage/el1/bundle/libs/arm64/libestarx_sdk.so(02a23a55c2e05b8f6f1993b0e68e0c2cc61294c7) <- 调用abort的so库
  #03 pc 0000000000117d20 /data/storage/el1/bundle/libs/arm64/libestarx_sdk.so(02a23a55c2e05b8f6f1993b0e68e0c2cc61294c7)
  ```
* 异常信息是：terminating due to uncaught exception of type XXXX。未处理抛出的异常，跳过ld-musl-aarch64.so和libc++.so等公共基础库，找到异常的抛出位置结合代码进行具体分析。

  ```txt
  Uid:20020169
  Process name:应用包名
  Process life time:18446744073709547675s
  Reason:Signal:SIGABRT(SI_TKILL)@0x01317bc900000a02 from:2562:20020169
  LastFatalMessage:terminating due to uncaught exception of type std::__h::system_error: random_device got an unexpected error: Bad file descriptor
  Fault thread info:
  Tid:2562, Name:线程名
  #00 pc 0000000000199e1c /system/lib/ld-musl-aarch64.so.1(raise+228)(6b9883f518515f73e093bce9a89a2548)
  #01 pc 0000000000146f8c /system/lib/ld-musl-aarch64.so.1(abort+20)(6b9883f518515f73e093bce9a89a2548)
  #02 pc 00000000000adc34 /system/lib64/libc++.so(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #03 pc 00000000000971f8 /system/lib64/libc++.so(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #04 pc 00000000000acef8 /system/lib64/libc++.so(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #05 pc 00000000000afeb8 /system/lib64/libc++.so(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #06 pc 00000000000afe34 /system/lib64/libc++.so(__cxa_throw+124)(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #07 pc 00000000000d1aa4 /system/lib64/libc++.so(std::__h::__throw_system_error(int, char const*)+96)(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #08 pc 00000000000d277c /system/lib64/libc++.so(std::__h::random_device::operator()()+168)(7817a009937816a1f11f1e7673c1e796f9d24b58)
  #09 pc 0000000000015dec /system/lib64/libhuaweiid_native_base.z.so(HMS::HuaweiId::SystemUtil::get_random(unsigned int, unsigned int) (.cfi)+84)(ebd50acd72f8ae96c384ac230dfaab8a) <- 异常抛出位置
  #10 pc 0000000000010acc /system/lib64/libhuaweiid_native_base.z.so(HMS::HuaweiId::HiAppEventUtils::GenerateTransId() (.cfi)+184)(ebd50acd72f8ae96c384ac230dfaab8a)
  #11 pc 0000000000010c08 /system/lib64/libhuaweiid_native_base.z.so(HMS::HuaweiId::HiAppEventUtils::BuildEventKey(int) (.cfi)+52)(ebd50acd72f8ae96c384ac230dfaab8a)
  #12 pc 0000000000029b98 /system/lib64/module/hms/core/libauthentication.z.so(HMS::HuaweiId::NapiAccountCapabilityScheduler::ExecuteCommonRequest(napi_env__*, napi_callback_info__*, bool)+1848)(1e1a51499a827de407d5f0af2731db35)
  #13 pc 000000000003ec44 /system/lib64/platformsdk/libace_napi.z.so(panda::JSValueRef ArkNativeFunctionCallBack<true>(panda::JsiRuntimeCallInfo*)+212)(edf034e044dbf26f955142c343577527)
  #14 pc 0000000000405b2c /system/lib64/module/arkcompiler/stub.an(RTStub_PushCallArgsAndDispatchNative+40)
  #15 at getQuickLoginAnonymousPhone (XXXX|4.0.4|src/main/ets/quickLogin/QuickLoginService.ts:39:1)
  #16 at quickLoginInit (XXXX|4.0.4|src/main/ets/quickLogin/QuickLoginService.ts:18:1)
  #17 at QuickLogin (XXXX|2.2.2|src/main/ets/initialization/sdkinit/QuickLogin/index.ts:0:1)
  #18 at anonymous (XXXX|2.2.2|src/main/ets/entryability/BasicEntryAbility.ts:0:1)
  ```

### 分析结论

* 异常信息为空。so库主动调用abort函数退出进程。
* 异常信息是：terminating due to uncaught exception of type XXXX。未处理抛出的异常导致应用闪退。

### 修改建议

* 异常信息为空。使用[hstack](../harmonyos-guides/ide-command-line-hstack.md)解析崩溃栈后结合具体代码分析调用abort函数是否正常。
* 异常信息是：terminating due to uncaught exception of type XXXX。使用[hstack](../harmonyos-guides/ide-command-line-hstack.md)解析崩溃栈后结合具体代码进行分析，在抛出异常的位置使用try-catch捕获并处理异常。

## SIGILL非法操作码导致闪退

### 问题现象

SIGILL非法操作码导致闪退。

### 定位过程

故障信号是SIGILL(ILL\_ILLOPC)：

* 异常信息是：Signal:SIGILL(ILL\_ILLOPC)@000000000000000000。

  ```txt
  Uid:20020930
  Process name:应用包名
  Process life time:18446744073709072495s
  Reason:Signal:SIGILL(ILL_ILLOPC)@000000000000000000 
  Fault thread info:
  Tid:29089, Name:线程名
  #00 pc 000000000003319c /data/storage/el1/bundle/libs/arm64/libmyjsi.so(1bd9227cd6d2583529a2f406bc718a0a69925f03)
  #01 pc 0000000000045344 /data/storage/el1/bundle/libs/arm64/libmyjsi.so(1bd9227cd6d2583529a2f406bc718a0a69925f03)
  #02 pc 0000000000bb1c60 /data/storage/el1/bundle/libs/arm64/libmyv8.so(v8::internal::MemoryAllocator::SetPermissionsOnExecutableMemoryChunk(v8::internal::VirtualMemory*, unsigned long, unsigned long, unsigned long)+192)(15166f2e78bd7f87)
  #03 pc 0000000000bb19a4 /data/storage/el1/bundle/libs/arm64/libmyv8.so(v8::internal::MemoryAllocator::AllocateAlignedMemory(unsigned long, unsigned long, unsigned long, v8::internal::Executability, void*, v8::internal::VirtualMemory*)+292)(15166f2e78bd7f87)
  #04 pc 0000000000bb1e6c /data/storage/el1/bundle/libs/arm64/libmyv8.so(v8::internal::MemoryAllocator::AllocateUninitializedChunk(v8::internal::BaseSpace*, unsigned long, v8::internal::Executability, v8::internal::PageSize)+152)(15166f2e78bd7f87)
  #05 pc 0000000000bb2778 /data/storage/el1/bundle/libs/arm64/libmyv8.so(v8::internal::MemoryAllocator::AllocatePage(v8::internal::MemoryAllocator::AllocationMode, v8::internal::Space*, v8::internal::Executability)+204)(15166f2e78bd7f87)
  ```

### 分析结论

非法操作码异常，需栈顶so库解析崩溃栈后结合代码进行具体分析。

### 修改建议

结合崩溃栈解析结果和具体代码排查是否执行不被CPU支持的指令，或者尝试执行特权指令。

## 点击跳转三方支付时应用闪退

### 问题现象

用户在收银台页面选择支付方式后，点击“确认支付”时应用出现闪退，直接退到桌面。

### 定位过程

从faultlogger目录下获取到应用的JsCrash故障日志，故障类型是Error，自定义错误类型，故障信息为BusinessError 17700056: The scheme of the specified link is not in the querySchemes.，该错误表明是应用没有正确配置目标应用的scheme，导致跳转时查询不到目标应用的URL scheme。

```txt
Reason:Error
Error name:Error
Error message:BusinessError 17700056: The scheme of the specified link is not in the querySchemes.
Error code:
Stacktrace:
Cannot get SourceMap info, dump raw stack:
    at isApplicationExist (entry|entry|1.0.0|src/main/ets/domain/system/SystemUtils.ts:101:1)
    at anonymous (entry|@hzw/ohos-dsbridge|1.6.0|src/main/ets/entity/BaseBridge.ts:140:1)
    at (entry/src/main/ets/pages/Index.ets:38:7)
```

### 分析结论

应用没有正确配置目标应用的scheme，点击跳转时查询不到目标应用的URL scheme，又没有做异常处理，导致应用出现闪退。

### 修改建议

在拉起三方应用之前，可以先调用[canOpenLink](../harmonyos-references/js-apis-bundlemanager.md#bundlemanagercanopenlink12)判断应用是否存在，如果存在再拉起。相关示例参考文档[使用canOpenLink判断应用是否可访问](../harmonyos-guides/canopenlink.md)中的操作步骤。

## 跳转新页面登录超时闪退

### 问题现象

应用加载新页面时，出现登录超时的弹窗，随后闪退。

### 定位过程

1. 从faultlogger目录下获取到应用的JS Crash故障日志，故障原因是自定义错误类Error，故障信息为Internal error. UI execution context not found，错误码为100001。

   ```txt
   Reason:Error
   Error name:Error
   Error message:Internal error. UI execution context not found.
   Error code:100001
   Stacktrace:
   Cannot get SourceMap info, dump raw stack:
       at gotoLoginPage (entry|entry|1.0.0|src/main/ets/viewmodel/login/QuickLoginManager.ts:474:1)
       at anonymous (entry|entry|1.0.0|src/main/ets/h5common/plugin/JXPluginAlertInfo.ts:94:1)
       at anonymous (entry|entry|1.0.0|src/main/ets/widget/dialog/CustomWindowDialog.ts:67:1)
       at anonymous (entry|entry|1.0.0|src/main/ets/widget/dialog/CustomWindowDialog.ts:89:1)
       at (entry/src/main/ets/h5common/page/H5Page.ets:227:11)
   ```
2. 异常信息UI execution context not found表示没有获取到UI的执行上下文。排查栈顶函数gotoLoginPage是否直接使用了router跳转页面，此情况可能导致[UI上下文不明确](../harmonyos-guides/arkts-global-interface.md#ui上下文不明确)的问题。

### 分析结论

router没有获取到UI的执行上下文，导致页面闪退。

### 修改建议

方式一：

通过使用[Class (UIContext)](../harmonyos-references/arkts-apis-uicontext-uicontext.md)中的[getRouter](../harmonyos-references/arkts-apis-uicontext-uicontext.md#getrouter)方法获取当前UI上下文关联的[Class (Router)](../harmonyos-references/arkts-apis-uicontext-router.md)对象，再通过该对象调用对应方法。可参考[pushUrl](../harmonyos-references/arkts-apis-uicontext-router.md#pushurl)中的示例，此页面路由方式不推荐，建议使用方式二。

方式二：

[组件导航（Navigation）](../harmonyos-guides/arkts-navigation-navigation.md)具有更强的功能和自定义能力，推荐使用该组件作为应用的路由框架。Navigation和Router的差异可参考[Router切换Navigation](../harmonyos-guides/arkts-router-to-navigation.md)指导。

## 跳转到新页面时，应用闪退

### 问题现象

跳转到新页面时，应用出现闪退现象。

### 定位过程

1. 查看faultlogger下的故障日志，故障原因是TypeError类型错误，异常信息是Cannot load property of null or undefined，无法加载空值或未定义的属性。

   ```txt
   Reason:TypeError
   Error name:TypeError
   Error message:Cannot load property of null or undefined
   Stacktrace:
       at anonymous entry (entry/src/main/ets/pages/TestLoadThirdPage.ets:17:25)
       at initialRender entry (entry/src/main/ets/pages/TestLoadThirdPage.ets:27:18)
       at pushUrl (.../foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/jsUIContext_ohos.js:1167:1)
       at anonymous entry (entry/src/main/ets/pages/TestLoadPage.ets:11:43)
   ```
2. 从故障堆栈中可以看到应用在执行pushUrl跳转到新的页面时出现了空值或未定义的属性。
3. 排查应用是否使用router.getParams()获取上一个页面传递过来的参数，但实际页面跳转时传递的参数为空。

   ```txt
   class ParamInfo {
     name: string = '';

     constructor(name: string) {
       this.name = name;
     }
   }

   @Entry
   @Component
   struct TestLoadSecondPage {
     @State message: ParamInfo = this.getUIContext().getRouter().getParams() as ParamInfo;

     build() {
       RelativeContainer() {
         Text(this.message.name)
           .id('LoadUndefinedSecondPageHelloWorld')
           .fontSize($r('app.float.page_text_font_size'))
           .fontWeight(FontWeight.Bold)
           .alignRules({
             center: { anchor: '__container__', align: VerticalAlign.Center },
             middle: { anchor: '__container__', align: HorizontalAlign.Center }
           });
       }
       .height('100%')
       .width('100%');
     };
   }
   ```

### 分析结论

传递的参数为空导致应用闪退。

### 修改建议

在使用[getParams](../harmonyos-references/arkts-apis-uicontext-router.md#getparams)获取传递的参数时需要校验是否为空。

```ts
class ParamInfo {
  name: string = '';

  constructor(name: string) {
    this.name = name;
  }
}

@Entry
@Component
struct TestLoadThirdPage {
  @State message: ParamInfo = this.getUIContext().getRouter().getParams() as ParamInfo ?
    (this.getUIContext().getRouter().getParams() as ParamInfo) : new ParamInfo('Two2');

  build() {
    RelativeContainer() {
      Text(this.message.name)
        .id('LoadUndefinedThirdPageHelloWorld')
        .fontSize($r('app.float.page_text_font_size'))
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        });
    }
    .height('100%')
    .width('100%');
  }
}
```

## 应用切换深色模式时发生闪退

### 问题现象

切换为深色模式时，应用发生闪退。

### 定位过程

1. 确认闪退类型，闪退问题首先排查是否出现JsCrash或者CppCrash，查看faultlogger目录，是否生成了形如jscrash-应用包名或者cppcrash-应用包名的故障日志。
2. 确认闪退原因。

   ```txt
   Error name:Error
   Error message:@Component 'BottomBarView'[41]: ForEach id 104: use of default id generator function not possible on provided data structure. Need to specify id generator function (ForEach 3rd parameter). Application Error!
   Stacktrace:
   at idGenFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4341:1)
   at anonymous (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4353:1)
   at forEachUpdateFunction (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4352:1)
   at anonymous (features/home/src/main/ets/bottombar/BottomBarView.ets:41:40)
   at updateFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt
   ```

从故障日志中可以获取到故障原因和异常信息。

* 故障原因是Error。
* 异常信息是@Component XXX:ForEach id XXX: use of default id generator function not possible on provided data structure. Need to specify id generator function (ForEach 3rd parameter). Application Error!

  ```txt
  Error name:Error
  Error message:@Component XXXX: ForEach id 104: use of default id generator function not possible on provided data structure. Need to specify id generator function (ForEach 3rd parameter). Application Error!
  Stacktrace:
  at idGenFunc (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4341:1)
  at anonymous (/usr1/hmos_for_system/src/increment/sourcecode/foundation/arkui/ace_engine/frameworks/bridge/declarative_frontend/engine/stateMgmt.js:4353:1)
  ```
* 从异常信息可以看出默认的键值生成函数不能处理提供的数据结构，需要自定义键值生成函数。

### 分析结论

提供的数据结构不能被默认的键值生成函数处理。

### 修改建议

确保提供的数据结构能被默认的键值生成函数处理或者自定义键值生成函数，参考文档[使用场景](../harmonyos-guides/arkts-rendering-control-foreach.md#使用场景)。
