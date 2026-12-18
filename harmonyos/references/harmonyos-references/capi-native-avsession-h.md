---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-avsession-h
title: native_avsession.h
breadcrumb: API参考 > 媒体 > AVSession Kit（音视频播控服务） > C API > 头文件 > native_avsession.h
category: harmonyos-references
scraped_at: 2026-12-19T07:33:37+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:ecaae11dde259aa4b2677a47bd4cccc70a9cdb2cc10fdda57580a2d5ba0c894f
---

## 概述

媒体会话定义，可用于设置元数据、播放状态信息等操作。

**引用文件：** <multimedia/av\_session/native\_avsession.h>

**库：** libohavsession.so

**系统能力：** SystemCapability.Multimedia.AVSession.Core

**起始版本：** 13

**相关模块：** [OHAVSession](capi-ohavsession.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md) | OH\_AVSession | 定义播控会话对象。播控会话对象可以使用[OH\_AVSession\_Create](capi-native-avsession-h.md#oh_avsession_create)方法创建。 |
| [OH\_AVCastController](capi-ohavsession-oh-avcastcontroller.md) | OH\_AVCastController | 声明投播控制器对象。投播控制器对象可以使用[OH\_AVSession\_CreateAVCastController](capi-native-avsession-h.md#oh_avsession_createavcastcontroller)方法创建。 |

### 函数

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnCommand)(OH\_AVSession\* session, AVSession\_ControlCommand command, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_oncommand) | OH\_AVSessionCallback\_OnCommand | 通用的执行播控命令的回调。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnFastForward)(OH\_AVSession\* session, uint32\_t seekTime, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_onfastforward) | OH\_AVSessionCallback\_OnFastForward | 快进的回调。参数seekTime单位为毫秒(ms)。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnRewind)(OH\_AVSession\* session, uint32\_t seekTime, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_onrewind) | OH\_AVSessionCallback\_OnRewind | 快退的回调。参数seekTime单位为毫秒(ms)。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnSeek)(OH\_AVSession\* session, uint64\_t seekTime, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_onseek) | OH\_AVSessionCallback\_OnSeek | 进度调节的回调。参数seekTime单位为毫秒(ms)。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnSetLoopMode)(OH\_AVSession\* session, AVSession\_LoopMode curLoopMode, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_onsetloopmode) | OH\_AVSessionCallback\_OnSetLoopMode | 设置循环模式的回调。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OnToggleFavorite)(OH\_AVSession\* session, const char\* assetId, void\* userData)](capi-native-avsession-h.md#oh_avsessioncallback_ontogglefavorite) | OH\_AVSessionCallback\_OnToggleFavorite | 收藏的回调。 |
| [typedef AVSessionCallback\_Result (\*OH\_AVSessionCallback\_OutputDeviceChange)(OH\_AVSession\* session, AVSession\_ConnectionState state, AVSession\_OutputDeviceInfo\* outputDeviceInfo)](capi-native-avsession-h.md#oh_avsessioncallback_outputdevicechange) | OH\_AVSessionCallback\_OutputDeviceChange | 设备变化的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_Create(AVSession\_Type sessionType, const char\* sessionTag, const char\* bundleName, const char\* abilityName, OH\_AVSession\*\* avsession)](capi-native-avsession-h.md#oh_avsession_create) | - | 创建会话对象。 |
| [AVSession\_ErrCode OH\_AVSession\_Destroy(OH\_AVSession\* avsession)](capi-native-avsession-h.md#oh_avsession_destroy) | - | 销毁会话对象。 |
| [AVSession\_ErrCode OH\_AVSession\_Activate(OH\_AVSession\* avsession)](capi-native-avsession-h.md#oh_avsession_activate) | - | 激活会话。 |
| [AVSession\_ErrCode OH\_AVSession\_Deactivate(OH\_AVSession\* avsession)](capi-native-avsession-h.md#oh_avsession_deactivate) | - | 取消激活媒体会话。 |
| [AVSession\_ErrCode OH\_AVSession\_GetSessionType(OH\_AVSession\* avsession, AVSession\_Type\* sessionType)](capi-native-avsession-h.md#oh_avsession_getsessiontype) | - | 获取会话类型。 |
| [AVSession\_ErrCode OH\_AVSession\_GetSessionId(OH\_AVSession\* avsession, const char\*\* sessionId)](capi-native-avsession-h.md#oh_avsession_getsessionid) | - | 获取会话ID。 |
| [AVSession\_ErrCode OH\_AVSession\_SetAVMetadata(OH\_AVSession\* avsession, OH\_AVMetadata\* avmetadata)](capi-native-avsession-h.md#oh_avsession_setavmetadata) | - | 设置媒体元数据。 |
| [AVSession\_ErrCode OH\_AVSession\_SetPlaybackState(OH\_AVSession\* avsession, AVSession\_PlaybackState playbackState)](capi-native-avsession-h.md#oh_avsession_setplaybackstate) | - | 设置播放状态。 |
| [AVSession\_ErrCode OH\_AVSession\_SetPlaybackPosition(OH\_AVSession\* avsession, AVSession\_PlaybackPosition\* playbackPosition)](capi-native-avsession-h.md#oh_avsession_setplaybackposition) | - | 设置播放位置。 |
| [AVSession\_ErrCode OH\_AVSession\_SetFavorite(OH\_AVSession\* avsession, bool favorite)](capi-native-avsession-h.md#oh_avsession_setfavorite) | - | 设置收藏状态。 |
| [AVSession\_ErrCode OH\_AVSession\_SetLoopMode(OH\_AVSession\* avsession, AVSession\_LoopMode loopMode)](capi-native-avsession-h.md#oh_avsession_setloopmode) | - | 设置循环模式。 |
| [AVSession\_ErrCode OH\_AVSession\_SetRemoteCastEnabled(OH\_AVSession\* avsession, bool enabled)](capi-native-avsession-h.md#oh_avsession_setremotecastenabled) | - | 请求启用远程投播。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterCommandCallback(OH\_AVSession\* avsession, AVSession\_ControlCommand command, OH\_AVSessionCallback\_OnCommand callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registercommandcallback) | - | 注册通用播控的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterCommandCallback(OH\_AVSession\* avsession, AVSession\_ControlCommand command, OH\_AVSessionCallback\_OnCommand callback)](capi-native-avsession-h.md#oh_avsession_unregistercommandcallback) | - | 取消注册通用播控的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterForwardCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnFastForward callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registerforwardcallback) | - | 注册快进的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterForwardCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnFastForward callback)](capi-native-avsession-h.md#oh_avsession_unregisterforwardcallback) | - | 取消注册快进的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterRewindCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnRewind callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registerrewindcallback) | - | 注册快退的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterRewindCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnRewind callback)](capi-native-avsession-h.md#oh_avsession_unregisterrewindcallback) | - | 取消注册快退的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterSeekCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnSeek callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registerseekcallback) | - | 注册进度调节的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterSeekCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnSeek callback)](capi-native-avsession-h.md#oh_avsession_unregisterseekcallback) | - | 取消注册进度调节的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterSetLoopModeCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnSetLoopMode callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registersetloopmodecallback) | - | 注册设置循环模式的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterSetLoopModeCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnSetLoopMode callback)](capi-native-avsession-h.md#oh_avsession_unregistersetloopmodecallback) | - | 取消注册设置循环模式的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterToggleFavoriteCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnToggleFavorite callback, void\* userData)](capi-native-avsession-h.md#oh_avsession_registertogglefavoritecallback) | - | 注册收藏的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterToggleFavoriteCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OnToggleFavorite callback)](capi-native-avsession-h.md#oh_avsession_unregistertogglefavoritecallback) | - | 取消注册收藏的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_RegisterOutputDeviceChangeCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OutputDeviceChange callback)](capi-native-avsession-h.md#oh_avsession_registeroutputdevicechangecallback) | - | 注册设备变化的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_UnregisterOutputDeviceChangeCallback(OH\_AVSession\* avsession, OH\_AVSessionCallback\_OutputDeviceChange callback)](capi-native-avsession-h.md#oh_avsession_unregisteroutputdevicechangecallback) | - | 取消注册设备变化的回调。 |
| [AVSession\_ErrCode OH\_AVSession\_AcquireSession(const char\* sessionTag, const char\* bundleName, const char\* abilityName, OH\_AVSession\*\* avsession)](capi-native-avsession-h.md#oh_avsession_acquiresession) | - | 获取已经存在的媒体会话对象。当不再使用媒体会话对象时，调用[OH\_AVSession\_Destroy](capi-native-avsession-h.md#oh_avsession_destroy)进行释放。 |
| [AVSession\_ErrCode OH\_AVSession\_CreateAVCastController(OH\_AVSession\* avsession, OH\_AVCastController\*\* avcastcontroller)](capi-native-avsession-h.md#oh_avsession_createavcastcontroller) | - | 创建投播控制器对象。当投播控制器对象不再使用时，调用[OH\_AVCastController\_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)进行释放。 |
| [AVSession\_ErrCode OH\_AVSession\_StopCasting(OH\_AVSession\* avsession)](capi-native-avsession-h.md#oh_avsession_stopcasting) | - | 停止当前投播并断开设备连接。 |
| [AVSession\_ErrCode OH\_AVSession\_AcquireOutputDevice(OH\_AVSession\* avsession, AVSession\_OutputDeviceInfo\*\* outputDeviceInfo)](capi-native-avsession-h.md#oh_avsession_acquireoutputdevice) | - | 获取当前输出设备。 |
| [AVSession\_ErrCode OH\_AVSession\_ReleaseOutputDevice(OH\_AVSession\* avsession, AVSession\_OutputDeviceInfo \*outputDeviceInfo)](capi-native-avsession-h.md#oh_avsession_releaseoutputdevice) | - | 释放输出设备对象。 |

## 函数说明

### OH\_AVSessionCallback\_OnCommand()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnCommand)(OH_AVSession* session, AVSession_ControlCommand command, void* userData)
```

**描述**

通用的执行播控命令的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| [AVSession\_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | 播放命令。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OnFastForward()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnFastForward)(OH_AVSession* session, uint32_t seekTime, void* userData)
```

**描述**

快进的回调。参数seekTime单位为毫秒(ms)。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| uint32\_t seekTime | 快进时间，单位为毫秒(ms)。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OnRewind()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnRewind)(OH_AVSession* session, uint32_t seekTime, void* userData)
```

**描述**

快退的回调。参数seekTime单位为毫秒(ms)。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| uint32\_t seekTime | 快退时间，单位为毫秒(ms)。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OnSeek()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSeek)(OH_AVSession* session, uint64_t seekTime, void* userData)
```

**描述**

进度调节的回调。参数seekTime单位为毫秒(ms)。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| uint64\_t seekTime | 跳转后的位置，单位为毫秒(ms)。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OnSetLoopMode()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnSetLoopMode)(OH_AVSession* session, AVSession_LoopMode curLoopMode, void* userData)
```

**描述**

设置循环模式的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| [AVSession\_LoopMode](capi-native-avsession-base-h.md#avsession_loopmode) curLoopMode | 当前的循环模式。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OnToggleFavorite()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OnToggleFavorite)(OH_AVSession* session, const char* assetId, void* userData)
```

**描述**

收藏的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| const char\* assetId | 需要切换收藏状态的媒体资源ID。 |
| void\* userData | 传递的用户数据。 |

### OH\_AVSessionCallback\_OutputDeviceChange()

```c
typedef AVSessionCallback_Result (*OH_AVSessionCallback_OutputDeviceChange)(OH_AVSession* session, AVSession_ConnectionState state, AVSession_OutputDeviceInfo* outputDeviceInfo)
```

**描述**

设备变化的回调。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* session | OH\_AVSession实例指针。 |
| [AVSession\_ConnectionState](capi-native-avsession-base-h.md#avsession_connectionstate) state | 输出设备的连接状态。 |
| [AVSession\_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md)\* outputDeviceInfo | 输出设备信息。请勿单独释放outputDeviceInfo指针。当不再需要时，应通过调用OH\_AVSession\_ReleaseOutputDevice来统一释放。 |

### OH\_AVSession\_Create()

```c
AVSession_ErrCode OH_AVSession_Create(AVSession_Type sessionType, const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)
```

**描述**

创建会话对象。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AVSession\_Type](capi-native-avsession-base-h.md#avsession_type) sessionType | 会话类型[AVSession\_Type](capi-native-avsession-base-h.md#avsession_type)。 |
| const char\* sessionTag | 应用设置的会话自定义标签。 |
| const char\* bundleName | 创建会话的包名。 |
| const char\* abilityName | 创建会话的Ability组件名。 |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\*\* avsession | 返回的媒体会话对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：服务器内部错误。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数sessionType无效。  2. 参数sessionTag为nullptr。  3. 参数bundleName为nullptr。  4. 参数abilityName为nullptr。  5. 参数avsession为nullptr。 |

### OH\_AVSession\_Destroy()

```c
AVSession_ErrCode OH_AVSession_Destroy(OH_AVSession* avsession)
```

**描述**

销毁会话对象。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_Activate()

```c
AVSession_ErrCode OH_AVSession_Activate(OH_AVSession* avsession)
```

**描述**

激活会话。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_Deactivate()

```c
AVSession_ErrCode OH_AVSession_Deactivate(OH_AVSession* avsession)
```

**描述**

取消激活媒体会话。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_GetSessionType()

```c
AVSession_ErrCode OH_AVSession_GetSessionType(OH_AVSession* avsession, AVSession_Type* sessionType)
```

**描述**

获取会话类型。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_Type](capi-native-avsession-base-h.md#avsession_type)\* sessionType | 返回的会话类型。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数sessionType为nullptr。 |

### OH\_AVSession\_GetSessionId()

```c
AVSession_ErrCode OH_AVSession_GetSessionId(OH_AVSession* avsession, const char** sessionId)
```

**描述**

获取会话ID。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| const char\*\* sessionId | 返回的会话ID。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数sessionId为nullptr。 |

### OH\_AVSession\_SetAVMetadata()

```c
AVSession_ErrCode OH_AVSession_SetAVMetadata(OH_AVSession* avsession, OH_AVMetadata* avmetadata)
```

**描述**

设置媒体元数据。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVMetadata](capi-ohavsession-oh-avmetadatastruct.md)\* avmetadata | 设置媒体元数据信息。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数avmetadata为nullptr。 |

### OH\_AVSession\_SetPlaybackState()

```c
AVSession_ErrCode OH_AVSession_SetPlaybackState(OH_AVSession* avsession, AVSession_PlaybackState playbackState)
```

**描述**

设置播放状态。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_PlaybackState](capi-native-avsession-base-h.md#avsession_playbackstate) playbackState | 播放状态。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数playbackState是无效的。 |

### OH\_AVSession\_SetPlaybackPosition()

```c
AVSession_ErrCode OH_AVSession_SetPlaybackPosition(OH_AVSession* avsession, AVSession_PlaybackPosition* playbackPosition)
```

**描述**

设置播放位置。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_PlaybackPosition](capi-ohavsession-avsession-playbackposition.md)\* playbackPosition | 播放位置对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数playbackPosition为nullptr。 |

### OH\_AVSession\_SetFavorite()

```c
AVSession_ErrCode OH_AVSession_SetFavorite(OH_AVSession* avsession, bool favorite)
```

**描述**

设置收藏状态。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| bool favorite | 收藏状态，true表示收藏，false表示取消收藏。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_SetLoopMode()

```c
AVSession_ErrCode OH_AVSession_SetLoopMode(OH_AVSession* avsession, AVSession_LoopMode loopMode)
```

**描述**

设置循环模式。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_LoopMode](capi-native-avsession-base-h.md#avsession_loopmode) loopMode | 循环模式。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数loopMode是无效的。 |

### OH\_AVSession\_SetRemoteCastEnabled()

```c
AVSession_ErrCode OH_AVSession_SetRemoteCastEnabled(OH_AVSession* avsession, bool enabled)
```

**描述**

请求启用远程投播。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| bool enabled | 是否启用远程投播。true表示启用，false表示不启用。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_CODE\_SESSION\_NOT\_EXIST：会话不存在。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_RegisterCommandCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback, void* userData)
```

**描述**

注册通用播控的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | 播控的控制命令。 |
| [OH\_AVSessionCallback\_OnCommand](capi-native-avsession-h.md#oh_avsessioncallback_oncommand) callback | 控制命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_CODE\_COMMAND\_INVALID：控制命令无效。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterCommandCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterCommandCallback(OH_AVSession* avsession, AVSession_ControlCommand command, OH_AVSessionCallback_OnCommand callback)
```

**描述**

取消注册通用播控的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_ControlCommand](capi-native-avsession-base-h.md#avsession_controlcommand) command | 播控的控制命令。 |
| [OH\_AVSessionCallback\_OnCommand](capi-native-avsession-h.md#oh_avsessioncallback_oncommand) callback | 控制命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_CODE\_COMMAND\_INVALID：控制命令无效。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterForwardCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback, void* userData)
```

**描述**

注册快进的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnFastForward](capi-native-avsession-h.md#oh_avsessioncallback_onfastforward) callback | 快进命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterForwardCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterForwardCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnFastForward callback)
```

**描述**

取消注册快进的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnFastForward](capi-native-avsession-h.md#oh_avsessioncallback_onfastforward) callback | 快进命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterRewindCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback, void* userData)
```

**描述**

注册快退的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnRewind](capi-native-avsession-h.md#oh_avsessioncallback_onrewind) callback | 快退命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterRewindCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterRewindCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnRewind callback)
```

**描述**

取消注册快退的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnRewind](capi-native-avsession-h.md#oh_avsessioncallback_onrewind) callback | 快退命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterSeekCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback, void* userData)
```

**描述**

注册进度调节的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnSeek](capi-native-avsession-h.md#oh_avsessioncallback_onseek) callback | 跳转命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterSeekCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterSeekCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSeek callback)
```

**描述**

取消注册进度调节的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnSeek](capi-native-avsession-h.md#oh_avsessioncallback_onseek) callback | 跳转命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterSetLoopModeCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback, void* userData)
```

**描述**

注册设置循环模式的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnSetLoopMode](capi-native-avsession-h.md#oh_avsessioncallback_onsetloopmode) callback | 设置循环模式命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterSetLoopModeCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterSetLoopModeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnSetLoopMode callback)
```

**描述**

取消注册设置循环模式的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnSetLoopMode](capi-native-avsession-h.md#oh_avsessioncallback_onsetloopmode) callback | 设置循环模式命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterToggleFavoriteCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback, void* userData)
```

**描述**

注册收藏的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnToggleFavorite](capi-native-avsession-h.md#oh_avsessioncallback_ontogglefavorite) callback | 收藏命令的回调。 |
| void\* userData | 指向通过回调函数传递的应用数据指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterToggleFavoriteCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterToggleFavoriteCallback(OH_AVSession* avsession, OH_AVSessionCallback_OnToggleFavorite callback)
```

**描述**

取消注册收藏的回调。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OnToggleFavorite](capi-native-avsession-h.md#oh_avsessioncallback_ontogglefavorite) callback | 收藏命令的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_RegisterOutputDeviceChangeCallback()

```c
AVSession_ErrCode OH_AVSession_RegisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)
```

**描述**

注册设备变化的回调。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OutputDeviceChange](capi-native-avsession-h.md#oh_avsessioncallback_outputdevicechange) callback | 设置设备变化的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_UnregisterOutputDeviceChangeCallback()

```c
AVSession_ErrCode OH_AVSession_UnregisterOutputDeviceChangeCallback(OH_AVSession* avsession, OH_AVSessionCallback_OutputDeviceChange callback)
```

**描述**

取消注册设备变化的回调。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVSessionCallback\_OutputDeviceChange](capi-native-avsession-h.md#oh_avsessioncallback_outputdevicechange) callback | 设置设备变化的回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数callback为nullptr。 |

### OH\_AVSession\_AcquireSession()

```c
AVSession_ErrCode OH_AVSession_AcquireSession(const char* sessionTag, const char* bundleName, const char* abilityName, OH_AVSession** avsession)
```

**描述**

获取已经存在的媒体会话对象。当不再使用媒体会话对象时，调用[OH\_AVSession\_Destroy](capi-native-avsession-h.md#oh_avsession_destroy)进行释放。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| const char\* sessionTag | 应用设置的会话自定义标签。 |
| const char\* bundleName | 应用包名。 |
| const char\* abilityName | 应用的Ability组件名。 |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\*\* avsession | 用于接收OH\_AVSession的变量指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_CODE\_SESSION\_NOT\_EXIST：会话不存在。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数sessionTag无效。  2. 参数bundleName无效。  3. 参数abilityName无效。  4. 参数avsession为nullptr。 |

### OH\_AVSession\_CreateAVCastController()

```c
AVSession_ErrCode OH_AVSession_CreateAVCastController(OH_AVSession* avsession, OH_AVCastController** avcastcontroller)
```

**描述**

创建投播控制器对象。当投播控制器对象不再使用时，调用[OH\_AVCastController\_Destroy](capi-native-avcastcontroller-h.md#oh_avcastcontroller_destroy)进行释放。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [OH\_AVCastController](capi-ohavsession-oh-avcastcontroller.md)\*\* avcastcontroller | 指向用于接收投播控制器OH\_AVCastController的变量的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_CODE\_SESSION\_NOT\_EXIST：会话不存在。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数avcastcontroller为nullptr。 |

### OH\_AVSession\_StopCasting()

```c
AVSession_ErrCode OH_AVSession_StopCasting(OH_AVSession* avsession)
```

**描述**

停止当前投播并断开设备连接。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_CODE\_SESSION\_NOT\_EXIST：会话不存在。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：参数avsession为nullptr。 |

### OH\_AVSession\_AcquireOutputDevice()

```c
AVSession_ErrCode OH_AVSession_AcquireOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo** outputDeviceInfo)
```

**描述**

获取当前输出设备。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md)\*\* outputDeviceInfo | 指向用于接收输出设备信息AVSession\_OutputDeviceInfo的变量的指针。不可以单独释放outputDeviceInfo指针。当不再使用outputDeviceInfo时，调用[OH\_AVSession\_ReleaseOutputDevice](capi-native-avsession-h.md#oh_avsession_releaseoutputdevice)进行释放。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_SERVICE\_EXCEPTION：会话服务异常。  AV\_SESSION\_ERR\_CODE\_SESSION\_NOT\_EXIST：会话不存在。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数outputDeviceInfo为nullptr。 |

### OH\_AVSession\_ReleaseOutputDevice()

```c
AVSession_ErrCode OH_AVSession_ReleaseOutputDevice(OH_AVSession* avsession, AVSession_OutputDeviceInfo *outputDeviceInfo)
```

**描述**

释放输出设备对象。

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_AVSession](capi-ohavsession-oh-avsession.md)\* avsession | 媒体会话对象。 |
| [AVSession\_OutputDeviceInfo](capi-ohavsession-avsession-outputdeviceinfo.md) \*outputDeviceInfo | 应当释放的输出设备。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AVSession\_ErrCode](capi-native-avsession-errors-h.md#avsession_errcode) | AV\_SESSION\_ERR\_SUCCESS：函数执行成功。  AV\_SESSION\_ERR\_INVALID\_PARAMETER：  1. 参数avsession为nullptr。  2. 参数outputDeviceInfo为nullptr。 |
