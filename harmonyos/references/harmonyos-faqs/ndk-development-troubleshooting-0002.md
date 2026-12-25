---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ndk-development-troubleshooting-0002
title: 下载任务切换到后台下载中断
breadcrumb: FAQ > 应用框架开发 > NDK开发 > NDK开发 > 故障排查 > 下载任务切换到后台下载中断
category: harmonyos-faqs
scraped_at: 2026-12-26T07:53:31+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:3ee10488a806c92b9b2b9894f2e6bbf0c4d7284adb417d56a44a009304983269
---

## 问题现象

应用使用request.downloadFile接口下载大文件，前台下载正常，但是应用切换到后台后下载中断，日志显示任务被暂停。

## 定位过程

根据HiLog日志，进行问题定位。

1. 搜索关键字FOREGROUND、BACKGROUND，如果出现了类似日志且附近有“应用包名”的日志，则说明该应用此时进入了前台或后台，即故障发生点：

   ```txt
   I C01406/render_service/OHOS::RS: RSSurfaceRenderNodeDrawable::OnDraw name:BackgroundBlurView2, the number of total processedNodes: 2
   W C03301/'应用包名'/LIBUV: loop:394697872256, flag:complete, active reqs:100
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: INIT => CONNECT handle f000
   I C01406/render_service/skia: RSHardwareThread::CommitAndReleaseLayers task execute, SurfaceName: [RCDBottomSurfaceNode7030861463553, RCDTopSurfaceNode7030861463553, DisplayNode]
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: CONNECT => CONNECTING handle f000
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: CONNECTING => PROTOCONNECT handle f000
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: PROTOCONNECT => DO handle f000
   W C01719/hiview/ffrt: 24152:FFRTQosApplyForOther:244 tid 59557, Operation not permitted, ret:-1, eno:1
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: DO => DID handle f000
   I C015B0/'应用包名'/NETSTACK: [http_exec.cpp:298] CURL_TRACE: type = 7, data = STATE: DID => PERFORMING handle f000
   E C01719/hiview/ffrt: 73811:DevFFTSOpen:73 open ffts device error, fd= -1, errno=12.
   ```
2. 在故障位置附近发现报错信息为：

   ```txt
   W C01719/hiview/ffrt: 73810:DevFFTSSchedClose:116 close ffts sched device fd:4 code:1001
   W C01719/useriam/ffrt: 24152:FFRTQosApplyForOther:244 tid 59557, Operation not permitted, ret:-1, eno:1
   E C01719/hiview/ffrt: 73811:DevFFTSOpen:73 open ffts device error, fd= -1, errno=12.
   ```

   日志显示：

   * 尝试关闭FFRT设备时失败（fd:4）。
   * FFRTQosApplyForOther报错“Operation not permitted”。
   * DevFFTSOpen失败，返回errno=12（ENOMEM，内存不足）。
3. 且故障点附近日志显示LiveEventBus频繁调用，多个下载任务同时进行。

   ```txt
   -------> LiveEventBusCore get <------
   [LiveEventBus]    postValue:[object Object] observer:[object Object] owner:3
   -------> LiveEventBusCore get <------
   [LiveEventBus]    message received: [object Object]
   -------> LiveEventBusCore get <------
   [LiveEventBus]    postValue:[object Object] observer:[object Object] owner:3
   -------> LiveEventBusCore get <------
   [LiveEventBus]    message received: [object Object]
   -------> LiveEventBusCore get <------
   [LiveEventBus]    postValue:[object Object] observer:[object Object] owner:3
   -------> LiveEventBus get <------
   [LiveEventBus]    message received: [object Object]
   ```
4. 结合应用使用的下载接口进行分析。HarmonyOS对下载任务提供两套接口，行为差异较大：
   * [request.downloadFile](../harmonyos-references/js-apis-request.md#requestdownloadfile9)：创建的下载任务属于前台任务，应用切换到后台一段时间后，任务会被系统暂停或失败。
   * [request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)：可指定前台任务或后台任务，后台任务由系统托管，应用退到后台甚至进程被回收后仍继续下载。

## 分析结论

应用未考虑高负载下的处理逻辑进行优化，高并发下载导致手机内存耗尽，下载线程崩溃暂停。若应用使用request.downloadFile接口创建下载任务，则切后台后下载中断属于预期系统行为：该接口创建的下载任务属于前台任务，系统出于功耗与资源管控考虑，会对未申请后台任务资格的应用进行挂起管控，因此日志显示任务被暂停。

## 修改建议

对高并发下的下载场景进行优化，使用TaskPool提供的多任务优先级调度机制，根据业务需求合理设置优先级。参考[应用并发设计](../best-practices/bpta-app-concurrency-design.md)。

若问题由request.downloadFile接口创建的前台任务被系统挂起导致，对于大文件下载（视频、安装包等）这类需要在后台继续完成的场景，推荐改用[request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)接口创建Mode.BACKGROUND后台下载任务。后台任务托管在系统服务层，与应用进程解耦，应用退到后台甚至进程被回收后仍继续下载。任务支持自动重试与断点续传。网络波动时自动暂停，网络恢复后自动续传（需服务器支持断点续传）。下载进度会在通知中心展示。

创建后台下载任务的示例代码如下（基于API 10及以上版本，使用@kit形式导入）：

```ts
import { request, BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';

// 后台大文件下载（请在组件内获取context，确保this.getUIContext().getHostContext()返回UIAbilityContext）
async function backgroundDownload(context: common.UIAbilityContext, url: string, fileName: string): Promise<void> {
  let config: request.agent.Config = {
    action: request.agent.Action.DOWNLOAD,
    url: url,
    title: '正在下载',
    mode: request.agent.Mode.BACKGROUND, // 关键：后台任务，应用切后台/退出后仍继续下载
    saveas: `internal://cache/${fileName}`, // 保存到应用缓存目录
    overwrite: true, // 文件已存在时覆盖
    gauge: true, // 获取下载进度
    network: request.agent.Network.ANY, // WIFI或蜂窝网络均可
    retry: true // 后台任务失败自动重试（默认即为true）
  };

  try {
    let task: request.agent.Task = await request.agent.create(context, config);
    // 记录任务ID，应用重启后可用于恢复任务状态（断点续传）
    let taskId: string = task.tid;

    // 监听下载进度
    task.on('progress', (progress: request.agent.Progress) => {
      console.info(`下载进度: ${progress.processed}/${progress.sizes[0]}`);
    });

    // 监听下载完成
    task.on('completed', () => {
      console.info('下载完成');
      // 任务完成后移除任务记录
      request.agent.remove(taskId);
    });

    // 监听下载失败
    task.on('failed', (progress: request.agent.Progress) => {
      console.error(`下载失败，错误信息: ${JSON.stringify(progress.errors)}`);
    });

    // 启动任务
    task.start((err: BusinessError) => {
      if (err) {
        console.error(`启动下载任务失败, code: ${err.code}, message: ${err.message}`);
      } else {
        console.info('下载任务启动成功');
      }
    });
  } catch (err) {
    let e = err as BusinessError;
    console.error(`创建下载任务失败, code: ${e.code}, message: ${e.message}`);
  }
}
```

后台任务由系统托管，即使应用进程被回收，任务仍在系统层面继续执行。应用重新启动后，可通过之前记录的任务ID恢复对任务的监听。调用[request.agent.show](../harmonyos-references/js-apis-request.md#requestagentshow10)接口根据任务ID查询任务状态，再通过[request.agent.getTask](../harmonyos-references/js-apis-request.md#requestagentgettask11)接口获取任务对象并重新挂载监听回调：

```ts
import { request } from '@kit.BasicServicesKit';

// 应用重启后，通过之前记录的tid恢复任务（tid建议持久化保存，例如写入首选项）
async function resumeTask(savedTid: string): Promise<void> {
  try {
    // 查询任务是否存在
    let taskInfo = await request.agent.show(savedTid);
    console.info(`任务状态: ${JSON.stringify(taskInfo.state)}`);
    // 获取任务对象，重新挂载监听回调即可继续跟踪进度
    let task = await request.agent.getTask(savedTid);
    task.on('progress', (progress: request.agent.Progress) => {
      console.info(`恢复监听，当前进度: ${progress.processed}`);
    });
  } catch (err) {
    // 任务不存在（可能已完成或被清理），需重新创建任务
    console.error('任务不存在，请重新创建下载任务');
  }
}
```

使用后台下载任务时，需要注意以下几点：

* 从API Version 20开始，下载到用户文件（如通过用户文件URI保存到公共目录）的场景必须使用request.agent.Mode.FOREGROUND前台模式，否则任务无法正常创建或执行；下载到应用沙箱目录则不受此限制，仍可使用后台模式。
* request.agent.Config中的priority参数可设置任务优先级，数字越小优先级越高，默认为0，可用于避免大文件任务阻塞小文件下载。
* 如果下载逻辑高度自定义（自建HTTP请求、与服务端私有协议对接），可以保留http.requestInStream自管下载，同时在切后台时通过[Background Tasks Kit](../harmonyos-guides/background-task-overview.md)申请MODE\_DATA\_TRANSFER数据传输类型的长时任务保活。申请长时任务需要先获取通知授权，且系统会校验申请的任务类型与实际业务是否一致；不要尝试通过申请其他类型长时任务（如定位模式）来保活下载，系统会检测CPU使用率和网络流量特征，任务类型与实际业务不符会被挂起甚至终止。
