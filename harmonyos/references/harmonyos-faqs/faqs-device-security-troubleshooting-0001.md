---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-device-security-troubleshooting-0001
title: 安全审计API使用问题排查与解决
breadcrumb: FAQ > 系统开发 > 安全 > 设备安全服务（Device Security） > 故障排查 > 安全审计API使用问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:33+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:0ed3f20d76c81553404639b74f7740c612d8c34c55320448479d96891f89e1ba
---

## 安装应用报9568289权限失败

### 问题现象

在HarmonyOS应用开发中，使用安全审计权限安装应用时，可能会遇到9568289错误，提示error: install failed due to grant request permissions failed。

### 定位过程

* 确认当前应用类型为[MDM应用](../harmonyos-guides/mdm-kit.md)还是企业普通应用，非企业应用不可以使用该权限。'ohos.permission.QUERY\_AUDIT\_EVENT'权限在API 12-13时仅面向MDM应用开放；从API 14开始，开放范围变更为企业普通应用。
* 请确认当前设备类型为2in1设备，当前安全审计[支持的设备](../harmonyos-guides/devicesecurity-introduction.md#支持的设备)仅为PC/2in1。

### 分析结论

未申请ohos.permission.QUERY\_AUDIT\_EVENT权限的情况下使用了安全审计能力，或设备与应用类型不符合要求。

### 修改建议

企业类应用应当先申请ohos.permission.QUERY\_AUDIT\_EVENT权限，然后在PC/2in1设备上使用安全审计能力。

## 多审计事件复用client冲突

### 问题现象

在使用Device Security Kit的安全审计能力时，不同的审计事件（例如文件审计和打印审计）复用同一个client进行订阅时是否会产生冲突。

### 定位过程

文件审计和打印审计共用同一个client不会冲突，但安全审计采用统一回调机制下发事件，需要在同一个回调中根据事件ID（eventId）分发到不同的处理逻辑，否则不同审计事件的处理逻辑会混淆。

### 分析结论

复用同一个client订阅不同事件不会产生冲突，但若未在回调中区分事件ID（eventId），则会导致不同审计事件的处理逻辑混淆。

### 修改建议

在同一个回调函数中，根据安全审计事件信息中的eventId字段进行条件判断，将不同的事件分发到不同的处理逻辑中。示例代码如下：

```ts
import { securityAudit } from '@kit.DeviceSecurityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...

let callback = (err: BusinessError, auditEventInfo: securityAudit.AuditEventInfo) => {
  if (err) {
    console.error(`Receive audit event error, code: ${err.code}, message: ${err.message}`);
    return;
  }
  // 根据事件ID分发到不同的处理逻辑
  if (auditEventInfo.eventId === 'FILE_AUDIT_EVENT_ID') {
    // To do handle file audit event.
    console.info('Received file audit event.');
  } else if (auditEventInfo.eventId === 'PRINT_AUDIT_EVENT_ID') {
    // To do handle print audit event.
    console.info('Received print audit event.');
  } else {
    // To do handle other audit events.
    console.info('Received other audit event.');
  }
};

try {
  // 复用同一个client传入多个需要订阅的事件ID
  securityAudit.on('auditEvent', ['FILE_AUDIT_EVENT_ID', 'PRINT_AUDIT_EVENT_ID'], callback);
} catch (err) {
  let error = err as BusinessError;
  console.error(`Subscribe audit event failed, code: ${error.code}, message: ${error.message}`);
}

// ...
```

## 阻断FILE\_OPEN过滤无效

### 问题现象

使用安全审计API阻断FILE\_OPEN事件时，设置PROCESS\_NAME\_EQUAL类型的filter进行过滤无效，且调用deny时间歇报错1012000007。

### 定位过程

阻断类事件的监听需要先添加过滤其他事件的filter，再添加需要监听的事件。仅设置目标事件的filter（如PROCESS\_NAME\_EQUAL过滤pid=2）时，filter实际无效，仍会返回所有事件。需要先添加一个排除其他事件的filter，再添加需要监听的事件filter。

### 分析结论

阻断类事件的监听存在隐藏限制，需要先添加过滤其他事件的filter，再添加需要监听的事件。仅设置目标事件的filter无法生效。报错1012000007也与此相关，修复filter后需要重新检查。

### 修改建议

在监听阻断类事件前，先添加一个排除其他事件的filter，再添加需要监听的事件。示例代码如下：

```ts
import { securityAudit } from '@kit.DeviceSecurityKit';

// 先添加过滤其他事件的filter
let all_filter: securityAudit.Filter = {
  type: securityAudit.FilterType.FILE_PATH_PREFIX,
  isInclude: false,
  values: ['/']
};
securityAudit.addFilter(all_filter);

// 再添加需要监听的事件filter
let target_filter: securityAudit.Filter = {
  type: securityAudit.FilterType.PROCESS_NAME_EQUAL,
  isInclude: true,
  values: ['2']
};
securityAudit.addFilter(target_filter);
```

修复filter后，重新检查deny操作是否仍报错1012000007。

## 进程事件UID无法反查包名

### 问题现象

监听安全审计事件0x01C000008（进程创建和退出）时，多个应用启动后获取到的进程UID相同，使用该UID调用[bundleManager.getBundleNameByUidSync](../harmonyos-references/js-apis-bundlemanager.md#bundlemanagergetbundlenamebyuidsync14)接口查询对应bundleName时，报错17700021: The specified uid is invalid。

### 定位过程

安全审计事件0x01C000008上报的进程信息中，procname或cmdline字段即为对应应用的bundleName，该值直接从bundleName获取。审计事件中上报的UID可能并非应用的有效UID，因此通过该UID调用bundleManager.getBundleNameByUidSync接口时会返回17700021错误。

### 分析结论

安全审计进程创建事件中上报的UID并非应用的有效UID，无法通过bundleManager.getBundleNameByUidSync接口反查bundleName。进程创建事件中的procname或cmdline字段直接包含了bundleName信息，应直接使用该字段获取应用包名。

### 修改建议

直接使用安全审计事件中上报的procname或cmdline字段作为应用包名，无需通过UID反查bundleName。该字段即为应用的bundleName。

## FILE\_OPEN处理卡顿

### 问题现象

在FILE\_OPEN（0x1C001105）事件处理中打开当前文件会卡顿。

### 定位过程

ArkTS层的安全审计客户端性能较差，在处理FILE\_OPEN事件时导致卡顿。在Native层创建客户端可以有效解决该性能问题。

### 分析结论

ArkTS层的安全审计客户端存在语言性能问题，处理FILE\_OPEN事件时出现卡顿。根因为ArkTS的authClient性能较差，在Native层创建客户端可以解决。

### 修改建议

在Native层创建安全审计客户端，使用C API处理FILE\_OPEN事件。示例代码如下：

```
#include "hilog/log.h"
#undef LOG_DOMAIN
#undef LOG_TAG
#define LOG_DOMAIN 0x3200 // Global domain macro
#define LOG_TAG "MY_TAG"  // Global tag macro
#include "DeviceSecurityKit/security_audit.h"

SecurityAudit_AuthClient* client = nullptr;

void sec_handler(const SecurityAudit_Event *events, uint64_t count) {
    if (events == nullptr) {
        return;
    }
    OH_LOG_INFO(LOG_APP, "sec_handler %{public}lu %{private}s", count, events->content);
    if (count > 0) {
        // 默认放通，如需审计敏感信息并决定是否阻断，建议另起线程处理
        HMS_SecurityAudit_Auth(client, events, SECURITY_AUDIT_AUTH_RESULT_ALLOW);
    }
    return;
}

void NewAuthClient(napi_env env, napi_callback_info info) {
    if (canIUse("SystemCapability.Security.SecurityAudit")) {
        // 释放已有client，避免句柄泄漏
        if (client != nullptr) {
            HMS_SecurityAudit_DestroyAuthClient(client);
            client = nullptr;
        }

        int32_t res = HMS_SecurityAudit_NewAuthClient(&client, sec_handler);
        if (res != 0) {
            OH_LOG_INFO(LOG_APP, "NewAuthClient failed! res %d", res);
            return;
        }

        SecurityAudit_Filter excludeFilter;
        const char* excludeRootPath = {"/"};
        excludeFilter.isInclude = false;
        excludeFilter.type = SECURITY_AUDIT_FILTER_TYPE_FILE_PATH_PREFIX;
        excludeFilter.value = &excludeRootPath;
        excludeFilter.valueCount = 1;

        SecurityAudit_Filter includeFilter;
        const char* includeAppSandboxPath = {"/data/app/el2/100/base/com.example.myapplication"};
        includeFilter.isInclude = true;
        includeFilter.type = SECURITY_AUDIT_FILTER_TYPE_FILE_PATH_PREFIX;
        includeFilter.value = &includeAppSandboxPath;
        includeFilter.valueCount = 1;

        res = HMS_SecurityAudit_AddAuthEventFilter(client, SECURITY_AUDIT_AUTH_EVENT_FILE_OPEN, &excludeFilter);
        if (res != 0) {
            OH_LOG_INFO(LOG_APP, "AddAuthEventFilter excludeFilter failed! res %d", res);
            return;
        }

        res = HMS_SecurityAudit_AddAuthEventFilter(client, SECURITY_AUDIT_AUTH_EVENT_FILE_OPEN, &includeFilter);
        if (res != 0) {
            OH_LOG_INFO(LOG_APP, "AddAuthEventFilter includeFilter failed! res %d", res);
            return;
        }

        const SecurityAudit_Auth_Event event = {SECURITY_AUDIT_AUTH_EVENT_FILE_OPEN};
        res = HMS_SecurityAudit_SubscribeAuthEvent(client, &event, 1);
        if (res != 0) {
            OH_LOG_INFO(LOG_APP, "SubscribeAuthEvent failed! res %d", res);
        }
    }
}
```

补充说明，回调中默认调用ALLOW放通当前事件。如需审计文件敏感信息并决定是否阻断，建议另起一个线程处理，处理完毕后再调用HMS\_SecurityAudit\_Auth接口给出ALLOW或DENY结果，避免阻塞，提高性能。

## 安装卸载拦截事件字段

### 问题现象

使用安全审计接口订阅应用程序安装拦截事件和应用程序卸载拦截事件时，收到的事件信息内容字段是什么样的？

### 定位过程

安全审计事件订阅后，回调中返回的事件信息采用统一的结构化格式，包含content、eventId和metadata三个主要字段。content字段包含应用包名、调用方应用包名、调用方uid和事件发生时间戳。metadata字段包含元数据版本、事件日期、设备标识符、关联用户ID和事件分类等信息。

### 分析结论

安全审计事件信息采用统一的结构化格式，包含事件内容（content）、事件ID（eventId）和事件元数据（metadata）三部分，各字段含义明确。

### 修改建议

安全审计事件信息内容字段结构如下：

```json
{
  "content": {
    "bundleName": "%s", // 应用包名
    "callingBundleName": "%s", // 调用方应用包名
    "callingUid": %d, // 调用方uid
    "timestamp_utc": %d // 事件发生时间戳
  },
  "eventId": %d, // 事件id
  "metadata": {
    "version": "%s", // 元数据版本（空值未指定）
    "date": "%s", // 事件日期（空值未指定）
    "deviceId": "%s", // 设备标识符（空值未指定）
    "userId": %d, // 关联用户ID（1为系统默认）
    "eventType": %d // 本事件分类（1代表阻断类事件，0代表通知类事件）
  }
}
```

## 重签名失败是否触发拦截

### 问题现象

通过[securityManager.installEnterpriseReSignatureCertificate](../harmonyos-references/js-apis-enterprise-securitymanager.md#securitymanagerinstallenterpriseresignaturecertificate24)安装重签名证书后，未经过重签名的企业应用无法安装，此时重签名校验导致的安装失败，会收到应用程序安装拦截事件吗？

### 定位过程

通过securityManager.installEnterpriseReSignatureCertificate安装重签名证书后，未经过重签名的企业应用安装失败属于重签名校验机制的拦截，与安全审计事件订阅的拦截机制不同，不会触发安全审计的应用程序安装拦截事件。

### 分析结论

重签名校验导致的安装失败不会触发安全审计的应用程序安装拦截事件，两者属于不同的拦截机制。

### 修改建议

不会触发应用程序安装拦截事件。重签名校验失败属于证书校验层面的拦截，与安全审计事件订阅无关。

## 复制粘贴偶发两条write

### 问题现象

使用安全审计API订阅文件事件时，复制粘贴文件偶发会产生2条file\_write事件。

### 定位过程

文件操作并非应用直接对文件操作，会使用中间的SA服务进行文件句柄的授权转义，因此一次复制操作出现多次file\_write等文件操作事件是正常现象。

### 分析结论

文件操作经过中间SA服务进行文件句柄的授权转义，导致一次复制操作产生多次file\_write事件，属于API特性，非缺陷。

### 修改建议

可以根据file\_size区分两条file\_write事件，测试表明会产生一个size=0和size正常的事件。但需注意存在size天生为0的文件（如空的txt文件），且低版本可能只会有1条事件。

## FILE\_READ\_END判断卡顿

### 问题现象

订阅SECURITY\_AUDIT\_AUTH\_EVENT\_FILE\_READ\_END事件后，回调中同步执行敏感文件判断导致被审计应用启动卡顿。

### 定位过程

SECURITY\_AUDIT\_AUTH\_EVENT\_FILE\_READ\_END是同步阻断语义事件，被审计进程的每次文件读操作必须等订阅方在回调内reply\_api应答后才返回。回调在应答前对每个事件同步执行敏感内容判断（内部走[FileGuard](../harmonyos-references/dataguard-fileguard.md#fileguard).openFile跨进程读文件），单事件应答被拖慢至数毫秒。基于Chromium架构的应用启动期产生海量瞬时临时文件读写，这些事件全部命中process\_filter进入回调，逐事件串行调用openFile，其中大量目标文件此刻已被删除，触发file not exist失败且无缓存、反复重试。海量事件叠加单事件毫秒级跨进程I/O，导致文件读全部串行化阻塞，启动被拉长至分钟级。启动期I/O风暴结束后事件量骤降，因此进入应用后使用正常。

### 分析结论

回调内部逐事件同步跨进程I/O是性能瓶颈。被审计应用启动期产生海量文件读事件，每个事件在回调中同步执行跨进程openFile操作，导致文件读串行化阻塞，启动耗时被拉长至分钟级。

### 修改建议

核心思路是把耗时I/O移出同步应答关键路径，并从源头削减事件量。

方案一（推荐）：敏感判断旁路异步复核加结果缓存。应答路径纯内存判定，微秒级完成，启动卡顿根除。首次访问存在短暂放行窗口，需复核后阻断兜底。具体步骤如下：

1. 回调内敏感判断改为"缓存优先加异步复核"——纯内存判定（沙箱/KIA）立即应答；未命中缓存的敏感判断先按非敏感放行应答，转异步复核队列；复核发现敏感后通过策略下发阻断后续访问。
2. 敏感判断结果增加缓存（key为路径加mtime/inode）；openFile失败（file not exist）直接缓存负结果并放行，禁止同一路径重复openFile重试。
3. 扩大path\_filter排除面，追加排除Chromium瞬时临时目录前缀和系统公共文件前缀——这两类文件占启动期事件大头，且不可能承载业务敏感数据。
4. [fileGuard.setKiaFilelist](../harmonyos-references/dataguard-fileguard.md#setkiafilelist)避免重复全量下发，改为去重或增量下发。
5. 事件类型维持FILE\_READ\_END，不要改回FILE\_OPEN（实测OPEN事件量更大，会导致应用完全无法启动）。

过滤器扩展代码示例：

```
const char* path_filter_values[] = {
    "/data/app/", // 应用沙箱
    "/data/app/el2/100/base/com.example.myapplication/haps/electron/temp/", // Chromium瞬时临时文件
    "/data/service/el1/public/", // 系统公共文件（hosts等）
};
path_filter.value = path_filter_values;
path_filter.valueCount = sizeof(path_filter_values) / sizeof(path_filter_values[0]);
```

回调改造代码示例（纯内存判定立即应答，敏感判断走缓存或异步复核）：

```
for (uint64_t i = 0; i < count; ++i) {
    const AuthEventFields fields = ExtractAuthEventFields(events[i]);
    const bool allow_sandbox = IsHmosAppSandboxPath(fields.file_path);
    const bool deny_kia = !allow_sandbox && IsKiaFileForAuthBlock(fields.file_path);
    // 纯内存判断，保留同步
    bool deny_sensitive = false;
    if (!allow_sandbox && !deny_kia) {
        if (SensitiveCacheHit(fields.file_path, deny_sensitive)) {
            // 命中缓存（含"文件不存在/非敏感"负缓存），不再openFile
        } else {
            // 未命中：先放行应答，转异步复核队列（复核完成写入缓存并更新策略）
            EnqueueSensitiveCheckAsync(fields.file_path);
        }
    }
    const bool deny = deny_kia || deny_sensitive; // 敏感判定默认不阻塞应答
    reply_api(&events[i], deny ? SECURITY_AUDIT_AUTH_RESULT_DENY : SECURITY_AUDIT_AUTH_RESULT_ALLOW);
}
```

方案二：保持同步判断，仅做"缓存加快速失败"优化（命中缓存不openFile，file not exist直接负缓存放行）。保持首次访问即阻断的安全语义，但冷缓存时首个文件仍有毫秒级同步I/O，应用启动期仍会有可感知的轻微变慢，幅度远小于现状。

异步复核模式改变了阻断时序，单个文件首次访问时已放行、复核后才阻断后续访问。若安全策略要求"首次访问即同步阻断"，请采用方案二。复核队列需设置上限与丢弃或降级策略，避免极端情况下队列积压。
