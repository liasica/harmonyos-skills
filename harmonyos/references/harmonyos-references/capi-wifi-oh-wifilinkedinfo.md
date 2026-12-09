---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-wifi-oh-wifilinkedinfo
title: OH_WifiLinkedInfo
breadcrumb: API参考 > 系统 > 网络 > Connectivity Kit（短距通信服务） > C API > 结构体 > OH_WifiLinkedInfo
category: harmonyos-references
scraped_at: 2026-12-09T12:41:59+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:dc82a57a8470f18be00dcb77a6d9a7e9fe29e1116a4eb686f9cd42ae31146523
---

```c
typedef struct {...} OH_WifiLinkedInfo
```

## 概述

表示Wi-Fi连接信息。此结构体描述当前STA连接的热点信息。

可通过调用[OH\_Wifi\_GetLinkedInfo](capi-oh-wifi-h.md#oh_wifi_getlinkedinfo)获取这些信息。

**起始版本：** 24

**相关模块：** [Wifi](capi-wifi.md)

**所在头文件：** [oh\_wifi.h](capi-oh-wifi-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| char ssid[WIFI\_MAX\_SSID\_LEN] | 服务集标识符（ssid）用于获取当前设备已连接的Wi-Fi热点的公开名称（即无线网络的名称），编码格式为UTF-8。  长度 WIFI\_MAX\_SSID\_LEN = 33。 |
| char bssid[WIFI\_MAC\_LEN] | BSSID（Basic Service Set Identifier，基本服务集标识符），即Wi-Fi接入点（路由器/AP）的MAC地址。如果应用已申请ohos.permission.GET\_WIFI\_PEERS\_MAC权限，返回结果中的bssid为真实BSSID地址；否则为随机设备地址。  长度 WIFI\_MAC\_LEN = 18。 |
| int32\_t rssi | 热点的信号强度(dBm)。RSSI（Received Signal Strength Indicator，接收信号强度指示）。 |
| int32\_t band | 热点的Wi-Fi频段信息。1表示2.4GHz；2表示5GHz。 |
| int32\_t linkSpeed | Wi-Fi接入点的上行速度单位Mbps。 |
| int32\_t rxLinkSpeed | Wi-Fi接入点的下行速度单位Mbps。 |
| int32\_t maxSupportedTxLinkSpeed | 当前支持的最大上行速率单位Mbps。 |
| int32\_t maxSupportedRxLinkSpeed | 当前支持的最大下行速率单位Mbps。 |
| int32\_t frequency | 热点的频率，单位：MHz。 |
| bool isHidden | Wi-Fi接入点是否是隐藏网络，true表示是隐藏网络，false表示不是隐藏网络。 |
| bool isRestricted | Wi-Fi接入点是否限制数据量，true表示限制，false表示不限制。 |
| int32\_t macType | MAC地址类型。0 - 随机MAC地址，1 - 设备MAC地址。 |
| char macAddress[WIFI\_MAC\_LEN] | 设备的MAC地址。当macType为1时需要申请ohos.permission.GET\_WIFI\_LOCAL\_MAC权限。  格式："AA:BB:CC:DD:EE:FF"  长度 WIFI\_MAC\_LEN = 18。 |
| uint32\_t ipAddress | 已连接网络的IP地址。 |
| [OH\_WifiConnState](capi-oh-wifi-h.md#oh_wificonnstate) connState | Wi-Fi连接状态。详情参见 [OH\_WifiConnState](capi-oh-wifi-h.md#oh_wificonnstate)。 |
| [OH\_WifiChannelWidth](capi-oh-wifi-h.md#oh_wifichannelwidth) channelWidth | 当前热点的信道带宽。详情参见 [OH\_WifiChannelWidth](capi-oh-wifi-h.md#oh_wifichannelwidth)。 |
| [OH\_WifiStandard](capi-oh-wifi-h.md#oh_wifistandard) wifiStandard | 当前连接热点的Wi-Fi标准。详情参见 [OH\_WifiStandard](capi-oh-wifi-h.md#oh_wifistandard)。 |
| [OH\_WifiCategory](capi-oh-wifi-h.md#oh_wificategory) supportedWifiCategory | 热点支持的最高Wi-Fi级别。详情参见 [OH\_WifiCategory](capi-oh-wifi-h.md#oh_wificategory)。 |
| bool isHiLinkNetwork | 热点是否支持hilink，true表示支持，false表示不支持。 |
| [OH\_WifiLinkType](capi-oh-wifi-h.md#oh_wifilinktype) wifiLinkType | Wi-Fi链路类型。详情参见 [OH\_WifiLinkType](capi-oh-wifi-h.md#oh_wifilinktype)。 |
