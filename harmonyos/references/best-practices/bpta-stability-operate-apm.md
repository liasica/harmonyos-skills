---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-operate-apm
title: APM能力建设
breadcrumb: 最佳实践 > 稳定性 > 稳定性运维 > APM能力建设
category: best-practices
scraped_at: 2026-12-16T17:15:29+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:f0959f7064564a2638b42c4c6eaa2d7ce4462b6ad5ea7637a4958dcb7a7c7e92
---

APM作为应用性能管理平台，可线上监控应用质量。系统提供采集质量数据的能力，开发者可以收集这类数据构建APM平台。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/_gME2viRR5mpLMU9rrXngg/zh-cn_image_0000002807782942.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13F771F2875F8FC1F426F01095A929399F1662E5C7D7FCBE21E8440B0AED3F8)

本文主要介绍如何通过[@ohos.hiviewdfx.hiAppEvent(应用事件打点)](../doccenter-references/api/js-apis-hiviewdfx-hiappevent.md)订阅接口采集系统事件。其中，系统事件是指应用运行期间，应用进程发生的性能、功耗、稳定性等故障，HiAppEvent会将这些故障通过事件返回给开发者。

## HiAppEvent系统事件订阅能力

当前HiAppEvent支持的各种系统事件介绍、检测原理、事件参数对象params包含的字段说明，具体请查阅各种系统事件的介绍。

[崩溃事件介绍](../harmonyos-guides/hiappevent-watcher-crash-events.md)

[应用冻屏事件介绍](../harmonyos-guides/hiappevent-watcher-freeze-events.md)

[资源泄漏事件介绍](../harmonyos-guides/hiappevent-watcher-resourceleak-events.md)

[地址越界事件介绍](../harmonyos-guides/hiappevent-watcher-address-sanitizer-events.md)

[主线程超时事件介绍](../harmonyos-guides/hiappevent-watcher-mainthreadjank-events.md)

[任务执行超时事件介绍](../harmonyos-guides/hiappevent-watcher-apphicollie-events.md)

[应用终止事件介绍](../harmonyos-guides/hiappevent-watcher-app-killed-events.md)

[启动耗时事件介绍](../harmonyos-guides/hiappevent-watcher-app-launch-event.md)

[滑动丢帧事件介绍](../harmonyos-guides/hiappevent-watcher-scroll-jank-event.md)

[CPU高负载事件介绍](../harmonyos-guides/hiappevent-watcher-cpu-usage-high-event.md)

[24h功耗器件分解统计事件介绍](../harmonyos-guides/hiappevent-watcher-battery-usage-event.md)

[音频卡顿事件介绍](../harmonyos-guides/hiappevent-watcher-audio-jank-event.md)

**说明** 

external\_log返回的路径是沙箱目录，非真实物理路径，应用有权限访问自己的沙箱目录，参考[应用沙箱目录](../harmonyos-guides/app-sandbox-directory.md)。external\_log日志空间受限，应用处理完日志文件后请及时删除。

### 系统事件订阅机制

应用调用HiAppEvent接口订阅系统事件，并生成一个共享目录。当应用进程发生故障，DFX系统抓取相关信息生成事件和日志，分享到应用共享目录。HiAppEvent监听到有事件发生回调给应用。

原理如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Jv2ccTFISH67E688-1GsVg/zh-cn_image_0000002835662943.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE0026947561A568261EAD6A40EC86040BE4842698772269B178BD772F23BBBE)

**说明** 

发生崩溃、卡死和地址越界故障时，应用会退出，所以需要在应用下次启动时才能获取到相应系统事件。

## HiAppEvent系统事件订阅方法

### 订阅接口使用方法

HiAppEvent提供addWatcher()接口可以订阅系统事件，支持三种订阅方式。

方式一：设置回调条件triggerCondition，实现onTrigger()回调，满足回调条件自动触发回调。

方式二：未设置回调条件参数，使用事件订阅返回的holder对象主动获取系统事件。

**说明** 

主动获取系统事件，由于系统事件可能未生成或者日志信息未抓取完成，可能查询为空，可以尝试多次调用查询接口。

方式三：实现onReceive()回调，监听到订阅的事件生成后实时回调。

ArkTS接口参考[hiAppEvent.addWatcher()](../harmonyos-references/js-apis-hiviewdfx-hiappevent.md#hiappeventaddwatcher)，C/C++接口参考[OH\_HiAppEvent\_AddWatcher()](../harmonyos-references/capi-hiappevent-h.md#oh_hiappevent_addwatcher)。

### 参数扩展接口使用方法

HiAppEvent提供setEventParam()接口可以在系统事件中添加自定义参数，当前支持在崩溃和卡死事件中增加自定义参数。ArkTS接口参考[hiAppEvent.setEventParam()](../harmonyos-references/js-apis-hiviewdfx-hiappevent.md#hiappeventseteventparam12)。

使用接口完成参数键值对赋值。以在订阅崩溃事件中添加自定义参数为例，ArkTS接口示例代码如下：

```screen
import { hiAppEvent, hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "test_data": 100,
};
/* Add custom parameters for crash events */
// domain.OS represents operating system level events
// event.APP_CRASH specifies the type of subscription crash event
hiAppEvent.setEventParam(params, hiAppEvent.domain.OS, hiAppEvent.event.APP_CRASH).then(() => {
  hilog.info(0x0000, 'testTag', `HiAppEvent success to set event param`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'testTag', `HiAppEvent code: ${err.code}, message: ${err.message}`);
});
```

## HiAppEvent系统事件订阅方案设计

以崩溃采集为例，可参考如下设计：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/PWYBD5xXQwGpPjhdukut3g/zh-cn_image_0000002835942945.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54A12F786FD5DDC5D6323D8F5D80D16E9ADA5B3980E21E4A7DBE1AF2B98D32C)

1. APM代码早于业务代码。
2. 应用启动阶段注册ErrorManager()，可以捕获JS异常，发生JsError崩溃时进程不会退出。参考[错误管理开发指导](../doccenter-capabilities/errormanager-guidelines.md)。
3. 在ErrorManager回调中执行takeNext()接口获取JsError崩溃事件。
4. 应用发生CPP Crash异常退出，下次启动获取NativeCrash崩溃事件。
5. 获取的崩溃信息可以持久化存储，上传后再删除，避免上传失败导致数据丢失。
6. 日志管理，external\_log日志处理后（比如上传后）及时清理。
