---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-wifi-h
title: oh_wifi.h
breadcrumb: API参考 > 系统 > 网络 > Connectivity Kit（短距通信服务） > C API > 头文件 > oh_wifi.h
category: harmonyos-references
scraped_at: 2026-12-09T12:41:58+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:db3767417060cfdc1d89117137130f3c575b2f9a4b1a0debe204b98221e514ef
---

## 概述

定义查询Wi-Fi开关状态、获取设备MAC地址和获取Wi-Fi连接信息的接口。

**引用文件：** <ConnectivityKit/wifi/oh\_wifi.h>

**库：** libwifi\_ndk.so

**系统能力：** SystemCapability.Communication.WiFi.STA

**起始版本：** 13

**相关模块：** [Wifi](capi-wifi.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH\_WifiLinkedInfo](capi-wifi-oh-wifilinkedinfo.md) | OH\_WifiLinkedInfo | 表示Wi-Fi连接信息。此结构体描述当前STA连接的热点信息。  可通过调用 [OH\_Wifi\_GetLinkedInfo](capi-oh-wifi-h.md#oh_wifi_getlinkedinfo) 获取这些信息。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode) | Wifi\_ResultCode | 定义Wi-Fi接口返回值的错误码。 |
| [OH\_WifiLinkType](capi-oh-wifi-h.md#oh_wifilinktype) | OH\_WifiLinkType | 定义Wi-Fi链路类型。 |
| [OH\_WifiConnState](capi-oh-wifi-h.md#oh_wificonnstate) | OH\_WifiConnState | Wi-Fi连接状态。 |
| [OH\_WifiChannelWidth](capi-oh-wifi-h.md#oh_wifichannelwidth) | OH\_WifiChannelWidth | Wi-Fi信道带宽。 |
| [OH\_WifiCategory](capi-oh-wifi-h.md#oh_wificategory) | OH\_WifiCategory | Wi-Fi类别。 |
| [OH\_WifiStandard](capi-oh-wifi-h.md#oh_wifistandard) | OH\_WifiStandard | Wi-Fi标准。 |

### 宏定义

| 名称 | 描述 |
| --- | --- |
| WIFI\_MAX\_SSID\_LEN 33 | [OH\_WifiLinkedInfo](capi-wifi-oh-wifilinkedinfo.md)表示ssid的最大长度，有效字符32，最后一位保留并设置为'\0'。  **起始版本：** 24 |
| WIFI\_MAC\_LEN 18 | [OH\_WifiLinkedInfo](capi-wifi-oh-wifilinkedinfo.md)表示MAC地址或bssid的最大长度，有效字符长度17，最后一位为'\0'。  **起始版本：** 24 |

### 函数

| 名称 | 描述 |
| --- | --- |
| [Wifi\_ResultCode OH\_Wifi\_IsWifiEnabled(bool \*enabled)](capi-oh-wifi-h.md#oh_wifi_iswifienabled) | 查询Wi-Fi开关是否开启。 |
| [Wifi\_ResultCode OH\_Wifi\_GetDeviceMacAddress(char \*macAddr, unsigned int \*macAddrLen)](capi-oh-wifi-h.md#oh_wifi_getdevicemacaddress) | 该接口用于获取设备真实MAC地址。 |
| [Wifi\_ResultCode OH\_Wifi\_GetLinkedInfo(OH\_WifiLinkedInfo \*info)](capi-oh-wifi-h.md#oh_wifi_getlinkedinfo) | 该接口用于获取Wi-Fi连接信息。 |

## 枚举类型说明

### Wifi\_ResultCode

```c
enum Wifi_ResultCode
```

**描述**

定义Wi-Fi接口返回值的错误码。

**起始版本：** 13

| 枚举项 | 描述 |
| --- | --- |
| WIFI\_SUCCESS = 0 | 操作成功。 |
| WIFI\_PERMISSION\_DENIED = 201 | 权限校验失败。 |
| WIFI\_INVALID\_PARAM = 401 | 参数错误。  可能原因：1.输入参数为空指针；2.参数数值超出定义范围。 |
| WIFI\_NOT\_SUPPORTED = 801 | 该功能不支持。由于设备能力有限，无法调用该函数。 |
| WIFI\_OPERATION\_FAILED = 2501000 | 操作失败。  可能原因：服务内部执行失败。 |
| WIFI\_STA\_DISABLED = 2501001 | STA服务未拉起。  可能原因：Wi-Fi未打开。  **起始版本：** 21 |

### OH\_WifiLinkType

```c
enum OH_WifiLinkType
```

**描述**

定义Wi-Fi链路类型。

**起始版本：** 24

| 枚举项 | 描述 |
| --- | --- |
| OH\_WIFI\_LINK\_DISCONNECT = -1 | 未连接。 |
| OH\_WIFI\_LINK\_DEFAULT\_LINK = 0 | 默认链路。 |
| OH\_WIFI\_LINK\_WIFI7\_SINGLE\_LINK = 1 | Wi-Fi7单链路。 |
| OH\_WIFI\_LINK\_WIFI7\_MLSR = 2 | Wi-Fi7 MLSR（Multi-Link Single Radio 多链路单射频）。 |
| OH\_WIFI\_LINK\_WIFI7\_EMLSR = 3 | Wi-Fi7 EMLSR（Enhanced Multi-Link Single Radio 增强型多链路单射频）。 |
| OH\_WIFI\_LINK\_WIFI7\_STR = 4 | Wi-Fi7 STR（Simultaneous Transmit and Receive 同时发送与接收）。 |
| OH\_WIFI\_LINK\_WIFI7\_LEGACY = 5 | Wi-Fi7传统模式。 |

### OH\_WifiConnState

```c
enum OH_WifiConnState
```

**描述**

Wi-Fi连接状态。

**起始版本：** 24

| 枚举项 | 描述 |
| --- | --- |
| OH\_WIFI\_CONN\_SCANNING | 设备正在搜索可用的热点。 |
| OH\_WIFI\_CONN\_CONNECTING | Wi-Fi连接正在建立。 |
| OH\_WIFI\_CONN\_AUTHENTICATING | Wi-Fi连接正在进行认证。 |
| OH\_WIFI\_CONN\_OBTAINING\_IPADDR | 正在获取Wi-Fi连接的IP地址。 |
| OH\_WIFI\_CONN\_CONNECTED | Wi-Fi连接已建立。 |
| OH\_WIFI\_CONN\_DISCONNECTING | Wi-Fi连接正在断开。 |
| OH\_WIFI\_CONN\_DISCONNECTED | Wi-Fi连接已断开。 |
| OH\_WIFI\_CONN\_SPECIAL\_CONNECT | Wi-Fi连接处于特殊状态。 |
| OH\_WIFI\_CONN\_UNKNOWN | Wi-Fi连接建立失败。 |

### OH\_WifiChannelWidth

```c
enum OH_WifiChannelWidth
```

**描述**

Wi-Fi信道带宽。

**起始版本：** 24

| 枚举项 | 描述 |
| --- | --- |
| OH\_WIFI\_WIDTH\_20MHZ = 0 | 20MHz信道带宽。 |
| OH\_WIFI\_WIDTH\_40MHZ = 1 | 40MHz信道带宽。 |
| OH\_WIFI\_WIDTH\_80MHZ = 2 | 80MHz信道带宽。 |
| OH\_WIFI\_WIDTH\_160MHZ = 3 | 160MHz信道带宽。 |
| OH\_WIFI\_WIDTH\_80MHZ\_PLUS = 4 | 双80MHz信道带宽。 |
| OH\_WIFI\_WIDTH\_INVALID = 5 | 无效的信道带宽。 |

### OH\_WifiCategory

```c
enum OH_WifiCategory
```

**描述**

Wi-Fi类别。

**起始版本：** 24

| 枚举项 | 描述 |
| --- | --- |
| OH\_WIFI\_CATEGORY\_DEFAULT = 1 | 默认类别。 |
| OH\_WIFI\_CATEGORY\_WIFI6 = 2 | Wi-Fi6类别。 |
| OH\_WIFI\_CATEGORY\_WIFI6\_PLUS = 3 | Wi-Fi6+类别。 |
| OH\_WIFI\_CATEGORY\_WIFI7 = 4 | Wi-Fi7类别。 |
| OH\_WIFI\_CATEGORY\_WIFI7\_PLUS = 5 | Wi-Fi7+类别。 |

### OH\_WifiStandard

```c
enum OH_WifiStandard
```

**描述**

Wi-Fi标准。

**起始版本：** 24

| 枚举项 | 描述 |
| --- | --- |
| OH\_WIFI\_STANDARD\_UNDEFINED = 0 | 无效的Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11A = 1 | 802.11a Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11B = 2 | 802.11b Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11G = 3 | 802.11g Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11N = 4 | 802.11n Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11AC = 5 | 802.11ac Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11AX = 6 | 802.11ax Wi-Fi标准。 |
| OH\_WIFI\_STANDARD\_11AD = 7 | 802.11ad Wi-Fi标准。 |

## 函数说明

### OH\_Wifi\_IsWifiEnabled()

```c
Wifi_ResultCode OH_Wifi_IsWifiEnabled(bool *enabled)
```

**描述**

查询Wi-Fi开关是否开启。

**起始版本：** 13

**参数：**

| 参数项 | 描述 |
| --- | --- |
| bool \*enabled | - bool类型的指针，用于接收Wi-Fi开关状态值。  等于true表示Wi-Fi开关开启，false表示Wi-Fi开关关闭。  需要传入非空指针，否则会返回错误。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode) | 返回操作结果，详细定义参见[Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode)。  [WIFI\_SUCCESS](capi-oh-wifi-h.md#wifi_resultcode) 查询Wi-Fi开关状态成功。  [WIFI\_INVALID\_PARAM](capi-oh-wifi-h.md#wifi_resultcode) 入参为空指针。  [WIFI\_OPERATION\_FAILED](capi-oh-wifi-h.md#wifi_resultcode) 服务内部执行错误。 |

### OH\_Wifi\_GetDeviceMacAddress()

```c
Wifi_ResultCode OH_Wifi_GetDeviceMacAddress(char *macAddr, unsigned int *macAddrLen)
```

**描述**

该接口用于获取设备真实MAC地址。

**需要权限：** ohos.permission.GET\_WIFI\_LOCAL\_MAC 和 ohos.permission.GET\_WIFI\_INFO

**起始版本：** 21

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*macAddr | 设备MAC地址的字符数组，以'\0'结尾。 |
| unsigned int \*macAddrLen | 为macAddr字符数组分配的内存大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode) | 返回操作结果，详细定义参见[Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode)。  [WIFI\_SUCCESS](capi-oh-wifi-h.md#wifi_resultcode) 成功获取设备MAC地址。  [WIFI\_PERMISSION\_DENIED](capi-oh-wifi-h.md#wifi_resultcode) 权限拒绝。  [WIFI\_NOT\_SUPPORTED](capi-oh-wifi-h.md#wifi_resultcode) 不支持该能力。  [WIFI\_INVALID\_PARAM](capi-oh-wifi-h.md#wifi_resultcode) 输入参数macAddr是空指针。  [WIFI\_OPERATION\_FAILED](capi-oh-wifi-h.md#wifi_resultcode) 内部执行失败。  [WIFI\_STA\_DISABLED](capi-oh-wifi-h.md#wifi_resultcode) Wi-Fi STA模式未启用。 |

### OH\_Wifi\_GetLinkedInfo()

```c
Wifi_ResultCode OH_Wifi_GetLinkedInfo(OH_WifiLinkedInfo *info)
```

**描述**

该接口用于获取Wi-Fi连接信息。

**说明** 

* 当macType是1（设备MAC地址），获取macAddress还需申请ohos.permission.GET\_WIFI\_LOCAL\_MAC权限（API version 8-15仅面向系统应用开放。从API version 16开始，在PC/2in1设备上面向普通应用开放，在其余设备上仍仅面向系统应用开放），无该权限时，macAddress返回为空。
* 如果应用申请了ohos.permission.GET\_WIFI\_PEERS\_MAC权限，则返回结果中的bssid为真实bssid地址，否则为随机设备地址。

**需要权限：** ohos.permission.GET\_WIFI\_INFO

**起始版本：** 24

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH\_WifiLinkedInfo](capi-wifi-oh-wifilinkedinfo.md) \*info | Wi-Fi连接信息结构体。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode) | 返回操作结果，详细定义参见[Wifi\_ResultCode](capi-oh-wifi-h.md#wifi_resultcode)。  [WIFI\_SUCCESS](capi-oh-wifi-h.md#wifi_resultcode) 成功获取Wi-Fi连接信息。  [WIFI\_PERMISSION\_DENIED](capi-oh-wifi-h.md#wifi_resultcode) 权限拒绝。  [WIFI\_NOT\_SUPPORTED](capi-oh-wifi-h.md#wifi_resultcode) 不支持该能力。  [WIFI\_INVALID\_PARAM](capi-oh-wifi-h.md#wifi_resultcode) 输入参数info是空指针。  [WIFI\_OPERATION\_FAILED](capi-oh-wifi-h.md#wifi_resultcode) 内部执行失败。  [WIFI\_STA\_DISABLED](capi-oh-wifi-h.md#wifi_resultcode) Wi-Fi STA模式未启用。 |
