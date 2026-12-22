---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-troubleshooting-0004
title: 应用前后台切换后出现通信不可达、网络异常
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 故障排查 > 应用前后台切换后出现通信不可达、网络异常
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:34+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:974ef922c8a5b95f418bed32fab63667d75ff545f777666292260026384623cd
---

## 问题现象

用户在应用内使用网络进行通信时（或者数据传输和文件上传下载），若将应用切换至后台（例如锁屏或进行其他任务），一段时间后切回前台，可能会遇到网络连接中断、无法发送消息或文件下载失败等问题。

另外，在使用SSH、Mosh或SFTP等终端工具执行远程服务器上的持续任务时，将应用退至后台后，系统会挂起应用进程并释放网络连接，导致会话意外中断，远端任务无法持续跟踪或状态丢失。

使用HTTP网络库（如@ohos/axios）发起HTTPS请求时，若应用切换至后台（锁屏或最小化）一段时间后切回前台，在飞行中的请求会以错误码2300028（超时）结束，无response对象返回，且实际耗时远超配置的超时时间。

## 定位过程

1. 以申请长时任务为例，查看[module.json5配置文件](../harmonyos-guides/module-configuration-file.md)中是否有[ohos.permission.KEEP\_BACKGROUND\_RUNNING](../harmonyos-guides/permissions-for-all.md#ohospermissionkeep_background_running)的权限声明，并搜索[startBackgroundRunning](../harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerstartbackgroundrunning)和[stopBackgroundRunning](../harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerstopbackgroundrunning)，检查申请和取消长时任务的逻辑是否完善。
2. 监听on('error')事件，判断连接链路是否异常。在连接异常情况下，发送消息报错2301107 Socket not connected。
3. 对于SSH、Mosh等终端工具类应用，检查是否尝试通过backgroundTaskManager申请长时任务保活。由于TASK\_KEEPING需要系统级ACL特权，DATA\_TRANSFER在低频心跳场景下会被一致性校验拦截，普通三方应用无法通过长时任务机制实现终端会话的长时间后台保活。
4. 对于使用HTTP网络库的场景，可通过hilog过滤以下关键字定位是否为冻结导致的网络失败：Freeze pid（冻结开始）、BreakSocketsPid Destroyed N sockets（Socket被系统中止）、Thaw pid（解冻）、CURLcode result 28（超时结算，对应错误码2300028）。若上述日志满足Freeze pid → BreakSocketsPid → Thaw pid →百毫秒内CURLcode result 28的序列，则确认是冻结导致Socket被中止。亦可通过抓包过滤tcp.flags.reset==1且ip.src为设备IP，按秒聚类统计RST数量，与BreakSocketsPid声明的销毁数进行比对验证。

## 分析结论

由于应用在使用[TCPSocket](../harmonyos-references/js-apis-socket.md#tcpsocket)、[UDPSocket](../harmonyos-references/js-apis-socket.md#udpsocket)等通信时（或者使用相应网络服务进行数据传输或文件上传下载），当应用切换退到后台后，未申请短时任务或长时任务会导致网络资源被冻结和释放。同时，将应用切后台和切回前台，未正确管理对应的通信状态，继续使用之前的TCPSocket、UDPSocket等连接对象和服务器通信，导致出现网络异常。

补充说明，对于SSH、Mosh等终端工具类应用，系统基于功耗与资源调度考量，判定纯粹的终端会话或闲置TCP不属于合法的高优先级后台服务，从而强制回收资源。backgroundTaskManager的长时/短时任务机制无法支撑普通三方应用的长时间网络空载或低频心跳保活需求。

对于使用HTTP网络库发起请求的场景，应用退至后台被冻结时，系统通过StandbyExecutor中止该应用全部Socket，在飞行中的请求连接被系统单方面拆除（发出RST报文）。进程被冻结导致应用收不到错误，readTimeout超时定时器所在线程同样被冻结，超时检查不推进。解锁解冻后，libcurl立即以已超期且连接已中止结算，上报错误码2300028。因此，实际耗时等于冻结时长（从请求开始到解冻），而非配置的readTimeout值。

## 修改建议

* 如果应用有后台使用网络资源的场景，可以在使用该场景时申请短时任务或长时任务，确保网络资源不被冻结和释放。
* 参考[应用前后台切换后重连](../harmonyos-guides/application-network-reconnection.md#应用前后台切换后重连)实现在切回前台后重连。注意重连前需要调用close接口主动断开连接，否则connect连接会报错2301103 Connection aborted：
  1. 结合UIAbility组件生命周期的onForeground和onBackground，在前后台切换时，将应用前后台的状态存储在AppStorage中。
  2. 使用[@StorageProp](../harmonyos-guides/arkts-appstorage.md#storageprop)将AppStorage存储的前后台状态与对应的属性建立单向数据同步。并使用[@Watch](../harmonyos-guides/arkts-watch.md)监听状态变量的变化，当前后台状态变化后，关闭或重新连接。
* 对于SSH、Mosh等终端工具类应用，建议采用"服务端会话托管+客户端前台断线秒连"的架构设计，放弃在客户端侧申请后台保活：
  1. 服务端调整：执行持续任务时，将任务放在持久化的虚拟终端会话（如tmux session）中，而非直接在基础shell内运行。
  2. 客户端生命周期适配：在[UIAbility](../harmonyos-guides/uiability-lifecycle.md)的onForeground生命周期回调中，加入极速重连逻辑，检查是否有因切后台而中断的会话，触发静默重连。
  3. 状态同步：客户端重连后，下发对应的终端附着命令（如tmux attach -t agent\_session），拉取退后台期间的终端输出日志，实现无缝恢复现场。

  ```ts
  // 基于UIAbility生命周期的前台重连逻辑
  import { UIAbility } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  export default class EntryAbility extends UIAbility {
    onForeground(): void {
      // 检查是否有由于切后台而中断的SSH会话
      if (SessionManager.hasDisconnectedSession()) {
        // 触发静默重连
        SessionManager.reconnectAllActiveSessions().then(() => {
          // 重连成功后，发送自动附着命令恢复现场
          SessionManager.executeCommand('tmux attach -t agent_session_1');
        }).catch((err: BusinessError) => {
          hilog.error(0x0000, 'EntryAbility', `Foreground reconnect failed: ${err.message}`);
          // 通过状态变量通知UI组件展示网络异常提示，引导用户手动重连或稍后重试
          AppStorage.setOrCreate('isNetworkError', true);
        });
      }
    }

    onBackground(): void {
      // 主动释放非必要资源，坦然接受即将到来的TCP冻结
    }
  }
  ```

另外，还有以下备选方案：

* 方案A：使用基于UDP的Mosh协议，Mosh协议本身具有状态漫游特性，退后台中断UDP后，切回前台只要向服务端再发包即可立刻恢复连接，无需手动写重连与附着逻辑，但服务端需预装mosh-server。
* 方案B：仅针对SFTP大文件真实传输场景，按规申请dataTransfer长时任务，系统支持，能保证大文件传完，但传输完毕必须立即释放，不能用于SSH心跳保活，否则将被系统拉黑。

根据不同业务场景，还可选择以下后台保活方案：

* IM/推送类应用（需后台接收消息）：使用[Push Kit](../harmonyos-guides/push-kit-introduction.md)推送服务，通知由系统托管触达，用户点击通知拉起应用恢复长连接，重连后从服务端同步离线消息。
* 文件上传/下载：使用Request Kit的[request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)代理任务，由系统托管后台传输，支持状态通知、暂停/恢复。
* 非实时同步（满足联网/充电等条件才执行）：使用[workScheduler](../harmonyos-references/js-apis-resourceschedule-workscheduler.md)延迟任务调度，单次执行建议控制在2分钟内。
* 定时/日历/倒计时提醒：使用[reminderAgentManager](../harmonyos-references/js-apis-reminderagentmanager.md)代理提醒。
* 音视频通话中：申请VOIP类型长时任务，确保通话期间网络资源不被释放。
* 对于使用HTTP网络库（如@ohos/axios）的场景，可通过以下方式规避冻结导致的请求失败：
  1. 在UIAbility的onForeground和onBackground中记录前后台边界时间戳，在axios请求拦截器中记录每个请求的开始时间。
  2. 识别冻结结算：当请求失败且错误码属于传输层错误集合（如2300028、2300052、2300055、2300056），同时满足耗时远超readTimeout（如超过2倍）或请求开始时间早于最近一次回到前台时间，则判定为跨冻结失败。
  3. 命中冻结结算后立即重发一次（不退避、不弹错），此时连接池已被系统清空，重发必然新建连接，通常在1秒内成功。
  4. 对于上报类请求（如埋点、活动日志），改为增量落盘加前台批量上报的outbox模式，在onBackground中只做本地落盘不发网络请求，在onForeground中立即批量补传，从源头消除退后台时的网络请求。

  ```ts
  import axios, { AxiosError, AxiosResponse, InternalAxiosRequestConfig } from '@ohos/axios';

  // 传输层错误码：可能已发出但未拿到响应
  const TRANSPORT_CODES: number[] = [2300028, 2300052, 2300055, 2300056];
  // 幂等方法：可无条件重发
  const IDEMPOTENT_METHODS: string[] = ['get', 'head', 'options', 'put', 'delete'];

  // 前后台边界时间戳
  let lastForegroundAt: number = 0;
  let lastBackgroundAt: number = 0;

  export function markForeground(): void {
    lastForegroundAt = Date.now();
  }

  export function markBackground(): void {
    lastBackgroundAt = Date.now();
  }

  interface FreezeAwareConfig extends InternalAxiosRequestConfig {
    __startedAt?: number;
    __readTimeoutMs?: number;
    __retried?: boolean;
  }

  export const http = axios.create({ timeout: 30000 } as InternalAxiosRequestConfig);

  http.interceptors.request.use((config: InternalAxiosRequestConfig) => {
    const cfg = config as FreezeAwareConfig;
    cfg.__startedAt = Date.now();
    cfg.__readTimeoutMs = cfg.timeout ?? 30000;
    return cfg;
  });

  // 是否跨越了一次后台冻结（解冻瞬间结算）
  function isFreezeSettlement(cfg: FreezeAwareConfig, code: number): boolean {
    if (TRANSPORT_CODES.indexOf(code) < 0) {
      return false;
    }
    const startedAt: number = cfg.__startedAt ?? 0;
    const budget: number = cfg.__readTimeoutMs ?? 30000;
    const elapsed: number = Date.now() - startedAt;
    // A:耗时远超readTimeout，真实超时不可能超这么多
    const overBudget: boolean = elapsed > budget * 2;
    // B:请求开始时间早于最近一次回到前台，说明请求在后台期间发出
    const startedBeforeForeground: boolean = lastForegroundAt > 0 && startedAt < lastForegroundAt;
    return overBudget || startedBeforeForeground;
  }

  http.interceptors.response.use(
    (resp: AxiosResponse) => resp,
    (error: AxiosError) => {
      const cfg = error.config as FreezeAwareConfig | undefined;
      if (!cfg) {
        return Promise.reject(error);
      }
      const code: number = Number(error.code);
      if (cfg.__retried || !isFreezeSettlement(cfg, code)) {
        return Promise.reject(error);
      }
      const method: string = (cfg.method ?? 'get').toLowerCase();
      const isIdempotent: boolean = IDEMPOTENT_METHODS.indexOf(method) >= 0;
      // 非幂等POST必须带幂等键才允许重发
      const hasIdemKey: boolean = !!(cfg.headers && cfg.headers['Idempotency-Key']);
      if (!isIdempotent && !hasIdemKey) {
        return Promise.reject(error);
      }
      cfg.__retried = true;
      cfg.__startedAt = Date.now();
      // 解冻后连接池已被系统清空，重发必定新建连接
      return http.request(cfg);
    }
  );
  ```
