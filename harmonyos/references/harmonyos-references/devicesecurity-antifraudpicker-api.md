---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-antifraudpicker-api
title: AntifraudPicker（反诈选择器）
breadcrumb: API参考 > 系统 > 安全 > Device Security Kit（设备安全服务） > ArkTS API > AntifraudPicker（反诈选择器）
category: harmonyos-references
scraped_at: 2026-12-27T07:31:31+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:65bb42b5268012e9192418c083411a29d2b4ba18968dfde00d5e7cd00d36e336
---

本模块提供获取诈骗消息、诈骗通话记录的接口，应用可以获取选择的消息或通话记录数据，以支撑反诈业务。

**起始版本：** 5.0.3(15)

## 导入模块

```typescript
import {antifraudPicker} from '@kit.DeviceSecurityKit';
```

## AntifraudMessageOptions

获取诈骗消息的请求参数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| maxSelectNumber | number | 否 | 是 | 最大可选项数。如果不传，则默认为50。取值范围为1~50，小于1或者大于50会抛出错误信息，错误码[401](errorcode-devicesecurity-antifraudpicker.md#section401-参数检查失败)。 |

## SingleAntifraudMessageInfo

单条诈骗消息信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| senderNumber | string | 否 | 否 | 消息发送方号码。 |
| receivingTime | number | 否 | 否 | 消息接收时间戳，单位：毫秒。 |
| messageContent | string | 否 | 否 | 消息内容，最长17152个字符。 |
| senderName | string | 否 | 否 | 发送方名称。 |
| senderPlace | string | 否 | 否 | 消息发送方号码归属地。 |
| messageType | string | 否 | 否 | 消息类型。'0' ：短信，'1'：彩信。 |
| mmsSubject | string | 否 | 是 | 彩信主题。该字段仅当消息类型为彩信时生效。 |
| mmsAttachments | [MmsAttachmentInfo](devicesecurity-antifraudpicker-api.md#mmsattachmentinfo)[] | 否 | 是 | 彩信附件信息列表。该字段仅当消息类型为彩信时生效。 |

## MmsAttachmentInfo

彩信附件信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| attachmentType | number | 否 | 否 | 彩信附件类型。  -1：彩信未下载；  0：smil文件；  1：图片；  2：视频；  3：音频；  4：联系人卡片；  5：主题；  6：幻灯片；  7：文本；  8：位置。 |
| uri | string | 否 | 否 | 附件URI。 |

## AntifraudMessageResult

诈骗消息结果。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| messageInfo | [SingleAntifraudMessageInfo](devicesecurity-antifraudpicker-api.md#singleantifraudmessageinfo)[] | 否 | 否 | 诈骗消息结果列表。 |

## SingleAntifraudCallLogInfo

单条诈骗通话记录信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| callerNumber | string | 否 | 否 | 来电方号码。 |
| receivingTime | number | 否 | 否 | 接听通话的时间戳，单位：毫秒。 |
| callLogType | number | 否 | 否 | 通话记录类型。0：来电，1：拨出。 |
| callerName | string | 否 | 否 | 来电方名称。 |
| callDuration | number | 否 | 否 | 通话时长，单位：毫秒。 |

## AntifraudCallLogResult

诈骗通话记录结果。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| callLogInfo | [SingleAntifraudCallLogInfo](devicesecurity-antifraudpicker-api.md#singleantifraudcallloginfo)[] | 否 | 否 | 诈骗通话记录列表。 |

## AntifraudCallLogOptions

获取诈骗通话记录的请求参数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| maxSelectNumber | number | 否 | 是 | 最大可选项数。如果不传，则默认为50。取值范围为1~50，小于1或者大于50会抛出错误信息，错误码[401](errorcode-devicesecurity-antifraudpicker.md#section401-参数检查失败)。 |

## selectFraudMessage

selectFraudMessage(context: common.Context, options?: [AntifraudMessageOptions](devicesecurity-antifraudpicker-api.md#antifraudmessageoptions)): Promise<[AntifraudMessageResult](devicesecurity-antifraudpicker-api.md#antifraudmessageresult)>

拉起诈骗消息选择器，并获取用户选择的诈骗消息信息。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.USE\_FRAUD\_MESSAGES\_PICKER

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | 应用上下文。 |
| options | [AntifraudMessageOptions](devicesecurity-antifraudpicker-api.md#antifraudmessageoptions) | 否 | 请求参数。如果不传，则最大可选项数默认为50。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AntifraudMessageResult](devicesecurity-antifraudpicker-api.md#antifraudmessageresult)> | Promise对象，返回诈骗消息结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-devicesecurity-antifraudpicker.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error.  Possible causes:  1. Mandatory parameters are left unspecified.  2. Incorrect parameter types.  3. Parameter verification failed. |
| 1017100001 | Unknown error. |
| 1017100002 | The device type is not supported. |

**示例：**

```typescript
import { antifraudPicker} from '@kit.DeviceSecurityKit';
import { BusinessError} from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { common} from '@kit.AbilityKit';

const TAG = "AntifraudPickerJsTest";

// 请求获取诈骗消息信息，并进行业务处理
let options: antifraudPicker.AntifraudMessageOptions = {
  maxSelectNumber: 5
};
try {
  hilog.info(0x0000, TAG, 'SelectFraudMessage begin.');
  let context = this.getUIContext().getHostContext();
  const result: antifraudPicker.AntifraudMessageResult = await antifraudPicker.selectFraudMessage(context, options);
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(0x0000, TAG, 'SelectFraudMessage failed: %{public}d %{public}s', e.code, e.message);
}
```

## selectFraudCallLog

selectFraudCallLog(context: common.Context, options?: [AntifraudCallLogOptions](devicesecurity-antifraudpicker-api.md#antifraudcalllogoptions)): Promise<[AntifraudCallLogResult](devicesecurity-antifraudpicker-api.md#antifraudcalllogresult)>

拉起诈骗通话记录选择器，并获取用户选择的诈骗通话记录信息。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.USE\_FRAUD\_CALL\_LOG\_PICKER

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.0.3(15)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | 应用上下文。 |
| options | [AntifraudCallLogOptions](devicesecurity-antifraudpicker-api.md#antifraudcalllogoptions) | 否 | 请求参数。如果不传，则最大可选项数默认为50。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AntifraudCallLogResult](devicesecurity-antifraudpicker-api.md#antifraudcalllogresult)> | Promise对象，返回诈骗通话记录结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-devicesecurity-antifraudpicker.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error.  Possible causes:  1. Mandatory parameters are left unspecified.  2. Incorrect parameter types.  3. Parameter verification failed. |
| 1017100001 | Unknown error. |
| 1017100002 | The device type is not supported. |

**示例：**

```typescript
import { antifraudPicker} from '@kit.DeviceSecurityKit';
import { BusinessError} from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { common} from '@kit.AbilityKit';

const TAG = "AntifraudPickerJsTest";

// 请求获取诈骗通话记录信息，并进行业务处理
let options: antifraudPicker.AntifraudCallLogOptions = {
  maxSelectNumber: 5
};
try {
  hilog.info(0x0000, TAG, 'SelectFraudCallLog begin.');
  let context = this.getUIContext().getHostContext();
  const result: antifraudPicker.AntifraudCallLogResult = await antifraudPicker.selectFraudCallLog(context, options);
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(0x0000, TAG, 'SelectFraudCallLog failed: %{public}d %{public}s', e.code, e.message);
}
```

## AntifraudAppOptions

获取诈骗应用的请求参数。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.1.1(19)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| maxSelectNumber | number | 否 | 是 | 最大可选项数。如果不传，则默认为50。取值范围为1~50，小于1或者大于50会抛出错误信息，错误码[401](errorcode-devicesecurity-antifraudpicker.md#section401-参数检查失败)。 |

## AntifraudAppResult

诈骗应用结果。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.1.1(19)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| appInfo | [SingleAntifraudAppInfo](devicesecurity-antifraudpicker-api.md#singleantifraudappinfo)[] | 否 | 否 | 诈骗应用列表。 |

## SingleAntifraudAppInfo

单条诈骗应用信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.1.1(19)

| **名称** | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| applicationName | string | 否 | 否 | 应用程序的名称。 |
| bundleName | string | 否 | 否 | APP包名。 |
| versionCode | number | 否 | 否 | 应用版本编码。 |
| versionName | string | 否 | 否 | 应用版本名称。 |
| installTime | number | 否 | 否 | 应用安装时间戳，单位：毫秒。 |
| appId | string | 否 | 否 | 应用ID。 |
| label | string | 否 | 否 | 应用名称，为用户视角的应用名称，如”时钟”。 |
| installSource | string | 否 | 否 | 应用程序的安装来源，支持的取值如下：  - pre-installed表示应用为第一次开机时安装的预置应用。  - ota表示应用为系统升级时新增的预置应用。  - recovery表示卸载后再恢复的预置应用。  - 安装来源的格式为包名表示应用由此包名对应的应用安装。  - unknown表示应用安装来源未知。 |

## selectFraudApp

selectFraudApp(context: common.Context, options?: [AntifraudAppOptions](devicesecurity-antifraudpicker-api.md#antifraudappoptions)): Promise<[AntifraudAppResult](devicesecurity-antifraudpicker-api.md#antifraudappresult)>

拉起诈骗应用选择器，并获取用户选择的诈骗应用信息。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**需要权限：** ohos.permission.USE\_FRAUD\_APP\_PICKER

**系统能力：** SystemCapability.Security.Antifraud

**起始版本：** 5.1.1(19)

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.Context](js-apis-inner-application-context.md) | 是 | 应用上下文。 |
| options | [AntifraudAppOptions](devicesecurity-antifraudpicker-api.md#antifraudappoptions) | 否 | 请求参数。如果不传，则最大可选项数默认为50。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AntifraudAppResult](devicesecurity-antifraudpicker-api.md#antifraudappresult)> | Promise对象，返回诈骗应用结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[ArkTS API错误码](errorcode-devicesecurity-antifraudpicker.md)**。**

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 1017600001 | Unknown error. |
| 1017600002 | The device type is not supported. |
| 1017600003 | Parameter verification failed. |

**示例：**

```typescript
import { antifraudPicker} from '@kit.DeviceSecurityKit';
import { BusinessError} from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { common} from '@kit.AbilityKit';

const TAG = "AntifraudPickerJsTest";

// 请求获取诈骗应用信息，并进行业务处理
let options: antifraudPicker.AntifraudAppOptions = {
  maxSelectNumber: 5
};
try {
  hilog.info(0x0000, TAG, 'SelectFraudApp begin.');
  let context = this.getUIContext().getHostContext();
  const result: antifraudPicker.AntifraudAppResult = await antifraudPicker.selectFraudApp(context, options);
} catch (err) {
  let e: BusinessError = err as BusinessError;
  hilog.error(0x0000, TAG, 'SelectFraudApp failed: %{public}d %{public}s', e.code, e.message);
}
```
