---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0015
title: 扫码及相机流时序异常问题排查与解决
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > 扫码及相机流时序异常问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:8c08bb7dab157d76edb8b55ddb51b9e296a914892d7e257a944d8b24da80fdbd
---

## customScan时序异常导致闪退

### 问题现象

打开扫一扫，扫描二维码，应用闪退。第二次调用相机扫码时无法拉起相机，出现session资源竞争。

### 定位过程

1. 从faultlogger目录下获取到应用的CppCrash故障日志，故障信号是SIGSEGV(SEGV\_MAPERR)，异常信息为@0x0000000000000010 probably caused by NULL pointer dereference，无效内存访问。崩溃堆栈不是应用进程，从堆栈内容可以看出是libcustomscan\_napi.z.so自定义扫码服务出现异常。

   ```txt
   Tid:33257, Name:OS_FFRT_3_19
   #00 pc 0000000000031e58 /system/lib64/module/hms/core/scan/libcustomscan_napi.z.so(HMS::HuaweiScan::CustomScan::Stop()+96)(983ce02b64616cda1c46b3c96e40d256)
   #01 pc 0000000000022ba4 /system/lib64/module/hms/core/scan/libcustomscan_napi.z.so(Stop(napi_env__*, napi_callback_info__*)::$_5::__invoke(uv_work_s*) (.cfi)+120)(983ce02b64616cda1c46b3c96e40d256)
   #02 pc 00000000000129a4 /system/lib64/platformsdk/libuv.so(uv__ffrt_work+52)(25c5e130ae25e495771607adc70da044)
   #03 pc 000000000006ab8c /system/lib64/ndk/libffrt.so(ffrt::CPUWorker::Run(ffrt_executor_task*, int)+488)(932202bdb3c2fcf4efadf8730f620e8)
   #04 pc 000000000006b3c0 /system/lib64/ndk/libffrt.so(ffrt::CPUWorker::RunTask(ffrt_executor_task*, ffrt::CPUWorker*)+128)(932202bdb3c2fcf4efadf8730f620e8)
   #05 pc 000000000006b750 /system/lib64/ndk/libffrt.so(ffrt::CPUWorker::WorkerLooperDefault(ffrt::WorkerThread*)+232)(932202bdb3c2fcf4efadf8730f620e8)
   #06 pc 000000000006b258 /system/lib64/ndk/libffrt.so(ffrt::CPUWorker::Dispatch(ffrt::CPUWorker*)+144)(932202bdb3c2fcf4efadf8730f620e8)
   #07 pc 000000000006b1b0 /system/lib64/ndk/libffrt.so(ffrt::CPUWorker::WrapDispatch(void*)+28)(932202bdb3c2fcf4efadf8730f620e8)
   #08 pc 00000000001bade8 /system/lib/ld-musl-aarch64.so.1(start+236)(e9ff207f4340aee156e36fdd8af0ab22)
   ```
2. 排查hilog日志中customScan接口的调用情况，可以看出应用调用时序有问题，[customScan.init](../doccenter-references/api/scan-customscan-api.md#customscaninit)->[customScan.stop](../doccenter-references/api/scan-customscan-api.md#customscanstop)->[customScan.release](../doccenter-references/api/scan-customscan-api.md#customscanrelease)->[customScan.start](../doccenter-references/api/scan-customscan-api.md#customscanstart)同步调用，start创建完相机会话被release接口释放了，导致scan is not initialized。

   ```txt
   // requestCameraPermission请求相机权限
   01-16 15:40:01.091 27147 27147 I A0FF00/com.hx.example/VisionCamera: [Permission], checkAccessToken ohos.permission.CAMERA begin
   01-16 15:40:01.092 27147 27147 I A0FF00/com.hx.example/VisionCamera: [Permission], checkAccessToken permission:ohos.permission.CAMERA = 0
   01-16 15:40:01.092 27147 27147 I A0FF00/com.hx.example/VisionCamera: CameraDevice:, getCameraPermissionStatus:granted
   // customScan.init()初始化自定义界面扫码，加载资源
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [InitScan:413] customScan.init is called
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [InitScan:426] camera granted
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [ParseVector:248] begin ParseVector
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [InitScan:433] formatVec size 13
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [ParseScanOptions:97] codeformat 8191
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [ParseScanOptions:107] end ParseScanOptions
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [InitScan:453] end InitScan
   // customScan.stop()暂停扫码相机流
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [Stop:545] customScan.stop is called
   // customScan.release()释放扫码相机流
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [Release:604] customScan.release is called
   // customScan.start()启动扫码相机流
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [StartCustomScan:359] customScan.start is called
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [Init:161] scan hi_analytics already init
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [CheckStartParam:215] init scan
   01-16 15:40:01.129 27147 27147 I C05506/com.hx.example/ScanFramework: [CustomScan:54] CustomScan Constructor
   01-16 15:40:01.129 27147 33257 I C05506/com.hx.example/ScanFramework: [operator():574] scan stop
   01-16 15:40:01.129 27147 33257 I C05506/com.hx.example/ScanFramework: [ResetEvent:59] Reset camera event
   01-16 15:40:01.129 27147 33257 I C05506/com.hx.example/ScanFramework: [Stop:644] Session Stop
   01-16 15:40:01.129 27147 33269 E C05506/com.hx.example/ScanFramework: [operator():633] scan is not initialized
   ```
3. 排查customScan的代码逻辑，stop、release、start三个是异步接口，不能一起调用，否则会因为时序问题导致crash。第二次调用相机过程中，若第一次ReleaseCaptureSession还在异步线程中执行释放，则存在session资源竞争，导致无法拉起相机。

### 分析结论

customScan的stop、release、start等接口调用出现了时序问题，存在session资源竞争，导致应用闪退或无法拉起相机扫码。

### 修改建议

调整customScan接口调用的时序，建议将初始化操作放在onPageShow中，释放操作放在onPageHide中，参考文档自定义界面扫码[开发步骤](../harmonyos-guides/scan-customscan.md#开发步骤)。按照[业务流程](../harmonyos-guides/scan-customscan.md#业务流程)排查各接口调用时序，保证不存在资源竞争的情况。

## 频繁进出页面相机流时序异常

### 问题现象

频繁进出扫码页面时，报错1000500001（Camera restart camera session failed），相机重启会话失败。

### 定位过程

排查页面生命周期管理代码与回调执行时序，结合hilog日志中stop、release、start调用与页面回调的时序对应关系，发现频繁进出页面时，相机流生命周期管理存在三处时序缺陷：

* 释放与启动竞争（主因）：页面消失回调中await stop + await release需要时间完成，快速重进页面时直接调start，不等release完结，相机会话重启失败。
* 重进页面只start不init：release之后必须重新init才能start，否则start内部重建会话失败。
* 延迟定时器未清理：闪光灯和相机初始化的setTimeout未在页面退出时清除，页面已release后仍执行相关操作导致报错。

同时排查发现，[NavDestination](../harmonyos-guides/arkts-navigation-architecture.md#navdestination子页面容器)转场动画期间新旧组件实例会并行存在。

### 分析结论

频繁进出页面时，相机流生命周期管理的释放与启动竞争、release后未重新init、延迟定时器未清理三处时序缺陷叠加Navigation转场动画期间新旧组件实例并行存在的行为，导致跨实例资源竞态，报错1000500001。

### 修改建议

针对频繁进出页面场景，需进一步做以下改造：

1. 将lifecycleChain、activeCount、isCameraActive改为static共享成员，实现跨实例互斥。

   ```ts
   private static lifecycleChain: Promise<void> = Promise.resolve();
   private static activeCount: number = 0;
   private static isCameraActive: boolean = false;
   private pendingTimerIds: number[] = [];  // 实例私有
   private trackTimer(id: number) { this.pendingTimerIds.push(id); }
   private clearAllPendingTimers() {
     this.pendingTimerIds.forEach((id) => clearTimeout(id));
     this.pendingTimerIds = [];
   }
   ```
2. 页面显示回调中先重置消失标志，再挂链执行init+start（幂等检查isCameraActive）。

   ```ts
   onComponentDidAppear() {
     if (this.didDisappeared) {
       this.didDisappeared = false;  // 重置时机提前到挂链时刻
       ScanCode.activeCount++;
       const delayMs = this.needDelayInitCamera ? 1200 : 0;
       const delay = new Promise<void>((resolve) => {
         const t = setTimeout(() => { clearTimeout(t); resolve(); }, delayMs);
         this.trackTimer(t);
       });
       ScanCode.lifecycleChain = ScanCode.lifecycleChain.then(async () => {
         await delay;
         if (this.didDisappeared) { return; }  // 延迟期间本实例又消失了
         if (ScanCode.isCameraActive) { return; }  // 其他实例已启动相机流，幂等跳过
         this.handleInitScan();  // release后必须重新init
         this.reInitCamera();
         ScanCode.isCameraActive = true;
       });
     }
   }
   ```
3. 页面消失回调中activeCount--，仅当归零才挂release任务；链任务内再次校验activeCount和isCameraActive。

   ```ts
   async onComponentDidDisappearAwait() {
     this.didDisappeared = true;
     this.releaseFlashLight();
     this.clearAllPendingTimers();
     ScanCode.activeCount--;
     if (ScanCode.activeCount <= 0) {
       ScanCode.lifecycleChain = ScanCode.lifecycleChain.then(async () => {
         if (ScanCode.activeCount > 0) { return; }  // 链执行时又有实例激活
         if (!ScanCode.isCameraActive) { return; }  // 已释放，幂等跳过
         await this.customScanStopAwait();
         await this.customScanReleaseAwait(false);
         ScanCode.isCameraActive = false;
       });
     }
     await ScanCode.lifecycleChain;
   }
   ```
4. 在[NavDestination](../harmonyos-guides/arkts-navigation-architecture.md#navdestination子页面容器)上注册[onWillDisappear](../harmonyos-references/ts-basic-components-navdestination.md#onwilldisappear12)承接释放，时序有保证，不依赖转场动画完成。

   ```ts
   NavDestination() {
     XComponent({ id: 'camera_stream', type: XComponentType.surface, libraryname: 'napi' })
       // ...
   }
   .onWillDisappear(() => {
     // 不依赖转场动画，时序有保证
     if (this.releaseCameraPerfFlag) {
       this.onComponentDidDisappearAwait();
     }
   })
   .onShown(() => { this.onComponentDidAppear(); })
   .onHidden(() => { this.onComponentDidDisappearAwait(); })
   ```
5. handleInitScan中闪光灯定时器加页面状态守卫，句柄存入pendingTimerIds可被清理。

   ```ts
   if (ScanUtils.getScanFlashMemoryStatus() && !this.initFlash) {
     const timerId = setTimeout(() => {
       if (!this.didDisappeared && !this.isStopped) {
         this.openFlashLight();
       }
       this.initFlash = true;
     }, 1000);
     this.trackTimer(timerId);
   }
   ```
6. startCallback增加1000500001重试机制（最大重试次数内重新init+start）。

   ```ts
   private retryScanTimes: number = 0;
   private static readonly MAX_RETRY_SCAN_TIMES: number = 2;
   private startCallback: AsyncCallback<Array<ScanResult>> =
     async (error: BusinessError, result: Array<ScanResult>) => {
       if (error) {
         if (error.code === 1000500001 && this.retryScanTimes < ScanCode.MAX_RETRY_SCAN_TIMES) {
           this.retryScanTimes++;
           ScanCode.lifecycleChain = ScanCode.lifecycleChain.then(async () => {
             if (ScanCode.isCameraActive) { return; }
             this.handleInitScan();
             this.reInitCamera();
             ScanCode.isCameraActive = true;
           });
           return;
         }
         this.retryScanTimes = 0;
         ScanCodeUtils.onScanResultError(error);
         return;
       }
       this.retryScanTimes = 0;
       // ...
     }
   ```
7. 连续扫码改用[customScan.rescan](../harmonyos-references/scan-customscan-api.md#customscanrescan)，避免反复stop/start相机。
