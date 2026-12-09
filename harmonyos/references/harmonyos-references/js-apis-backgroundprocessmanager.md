---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-backgroundprocessmanager
title: "@ohos.resourceschedule.backgroundProcessManager (后台子进程管控)"
breadcrumb: API参考 > 应用框架 > Background Tasks Kit（后台任务开发服务） > ArkTS API > @ohos.resourceschedule.backgroundProcessManager (后台子进程管控)
category: harmonyos-references
scraped_at: 2026-12-09T12:41:23+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:3d6b35fcf592518490ff3a2fe621b5a418749bbc81cfa5be2372ab67e19fbd1e
---

本模块提供了后台子进程管控接口。开发者可以通过本模块接口对子进程进行压制、解压制，避免子进程过多占用系统资源，导致系统使用卡顿。本模块接口仅对通过[OH\_Ability\_StartNativeChildProcess](capi-native-child-process-h.md#oh_ability_startnativechildprocess)接口创建的子进程生效。

**说明** 

本模块首批接口从API version 17开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

```ts
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';
```

## backgroundProcessManager.setProcessPriority

setProcessPriority(pid: number, priority: ProcessPriority): Promise<void>

设置子进程的压制档位，子进程被压制后可获得的CPU资源将会受到限制。如果主进程调度策略发生变化，如从后台切至前台等，子进程会跟随主进程一同变化，子进程如需继续压制，需要重新调用本接口。使用Promise异步回调。

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pid | number | 是 | 需要被压制子进程的进程号，[OH\_Ability\_StartNativeChildProcess](capi-native-child-process-h.md#oh_ability_startnativechildprocess)接口创建子进程后的pid参数，即为子进程进程号。 |
| priority | [ProcessPriority](js-apis-backgroundprocessmanager.md#processpriority) | 是 | 压制档位。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: priority is out of range. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';

let childProcessPid = 33333;
try {
    backgroundProcessManager.setProcessPriority(childProcessPid,
        backgroundProcessManager.ProcessPriority.PROCESS_INACTIVE);
} catch (error) {
    console.error(`setProcessPriority failed, errCode: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## backgroundProcessManager.resetProcessPriority

resetProcessPriority(pid: number): Promise<void>

为子进程解压制，即子进程策略恢复为主进程调度策略。若主进程调度策略发生变化，如从后台切至前台等， 子进程会跟随主进程一同变化，等效于执行一次resetProcessPriority动作。使用Promise异步回调。

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pid | number | 是 | 子进程的进程号，[OH\_Ability\_StartNativeChildProcess](capi-native-child-process-h.md#oh_ability_startnativechildprocess)接口创建子进程后的pid参数，即为子进程进程号。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';

let childProcessPid = 33333;
try {
    backgroundProcessManager.resetProcessPriority(childProcessPid);
} catch (error) {
    console.error(`resetProcessPriority failed, errCode: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## backgroundProcessManager.setPowerSaveMode20+

setPowerSaveMode(pid: number, powerSaveMode: PowerSaveMode): Promise<void>

设置进程的能效模式，使用Promise异步回调。

当应用满足以下条件时，可以设置自身是否进入能效模式：

* 应用未获取系统焦点，未执行音频或界面刷新操作。
* 无法通过框架层获取电源锁。
* 应用需要执行压缩、解压缩、编译等耗时较长的计算任务，不希望这些任务受到显著的CPU资源限制（即被迫进入能效模式）。

**设备行为差异：** 该接口在PC/2in1中可正常调用，在其他设备类型中返回801错误码。

**需要权限：** ohos.permission.BACKGROUND\_MANAGER\_POWER\_SAVE\_MODE

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pid | number | 是 | 进程号。  取值为正整数。 |
| powerSaveMode | [PowerSaveMode](js-apis-backgroundprocessmanager.md#powersavemode20) | 是 | 能效模式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[backgroundProcessManager错误码](errorcode-backgroundprocessmanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 31800002 | Parameter error. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types; 3. PowerSaveMode status is out of range. |
| 31800003 | Setup error, This setting is overridden by settings in Task Manager |
| 31800004 | The setting failed due to system scheduling reasons. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';

let pid = 33333;  // 请开发者替换为实际的进程号
try {
  backgroundProcessManager.setPowerSaveMode(pid, backgroundProcessManager.PowerSaveMode.EFFICIENCY_MODE).then(() => {
    console.info('setPowerSaveMode promise');
  }).catch((err: BusinessError) => {
    console.error(`setPowerSaveMode failed, promise errCode: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`setPowerSaveMode failed, errCode: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## backgroundProcessManager.isPowerSaveMode20+

isPowerSaveMode(pid: number): Promise<boolean>

查询进程是否处于能效模式，使用Promise异步回调。

**设备行为差异：** 该接口在PC/2in1中可正常调用，在其他设备类型中返回801错误码。

**需要权限：** ohos.permission.BACKGROUND\_MANAGER\_POWER\_SAVE\_MODE

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pid | number | 是 | 进程号。  取值为正整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回进程PID是否处于能效模式，返回true表示进程处于能效模式，返回false表示进程未处于能效模式。 |

**错误码：**

以下错误码的详细介绍请参见[backgroundProcessManager错误码](errorcode-backgroundprocessmanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 31800002 | Parameter error. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';

let pid = 33333;  // 请开发者替换为实际的进程号
try {
  backgroundProcessManager.isPowerSaveMode(pid).then((result: boolean) => {
    console.info(`isPowerSaveMode: ${result}`);
  }).catch((err: BusinessError) => {
    console.error(`isPowerSaveMode failed, promise errCode: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`isPowerSaveMode failed, errCode: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## backgroundProcessManager.getPowerSaveMode23+

getPowerSaveMode(pid: number): Promise<PowerSaveMode>

获取进程能效模式。使用Promise异步回调。

**设备行为差异：** 该接口在PC/2in1中可正常调用，在其他设备类型中返回801错误码。

**需要权限：** ohos.permission.BACKGROUND\_MANAGER\_POWER\_SAVE\_MODE

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pid | number | 是 | 进程号。  取值为正整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PowerSaveMode](js-apis-backgroundprocessmanager.md#powersavemode20)> | Promise对象。返回进程能效模式状态。 |

**错误码：**

以下错误码的详细介绍请参见[backgroundProcessManager错误码](errorcode-backgroundprocessmanager.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 801 | Capability not supported. |
| 31800002 | Parameter error. Possible causes:  1. Mandatory parameters are left unspecified;  2. Incorrect parameter types. |

**示例：**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundProcessManager } from '@kit.BackgroundTasksKit';

let pid = 33333;  // 请开发者替换为实际的进程号
try {
  backgroundProcessManager.getPowerSaveMode(pid).then((result: backgroundProcessManager.PowerSaveMode) => {
    console.info(`getPowerSaveMode: ${result}`);
  }).catch((err: BusinessError) => {
    console.error(`getPowerSaveMode failed, promise errCode: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`getPowerSaveMode failed, errCode: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
}
```

## ProcessPriority

子进程压制档位。

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PROCESS\_BACKGROUND | 1 | 该档位相较PROCESS\_INACTIVE压制效果更显著，获取到的CPU资源更少。推荐执行处于后台的图文页面等用户无感知业务的后台子进程时设置该档位。 |
| PROCESS\_INACTIVE | 2 | 推荐正在执行播放音频、导航等用户可感知业务的后台子进程时设置该档位。 |

## PowerSaveMode20+

能效模式。

**系统能力：** SystemCapability.Resourceschedule.BackgroundProcessManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EFFICIENCY\_MODE | 1 | 效率模式，不会跟随系统进入能效模式，进入能效模式后获取到的CPU资源更少。 |
| DEFAULT\_MODE | 2 | 跟随系统，可能会进入能效模式。 |
