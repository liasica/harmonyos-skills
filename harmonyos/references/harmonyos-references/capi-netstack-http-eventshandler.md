---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-eventshandler
title: Http_EventsHandler
breadcrumb: API参考 > 系统 > 网络 > Network Kit（网络服务） > C API > 结构体 > Http_EventsHandler
category: harmonyos-references
scraped_at: 2026-12-27T07:31:47+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:00078a3eaa56e0f0b52a465f2b408ce8b64844b10d8421db3a8244e7074013db
---

```c
typedef struct Http_EventsHandler {...} Http_EventsHandler
```

## 概述

监听不同HTTP事件的回调函数。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net\_http\_type.h](capi-net-http-type-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [Http\_OnDataReceiveCallback](capi-net-http-type-h.md#http_ondatareceivecallback) onDataReceive | 收到响应体时的回调函数，参考[Http\_OnDataReceiveCallback](capi-net-http-type-h.md#http_ondatareceivecallback)。 |
| [Http\_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback) onUploadProgress | 上传时调用的回调函数，参考[Http\_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback)。 |
| [Http\_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback) onDownloadProgress | 下载时调用的回调函数，参考[Http\_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback)。 |
| [Http\_OnHeaderReceiveCallback](capi-net-http-type-h.md#http_onheaderreceivecallback) onHeadersReceive | 收到header时的回调函数，参考[Http\_OnHeaderReceiveCallback](capi-net-http-type-h.md#http_onheaderreceivecallback)。 |
| [Http\_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback) onDataEnd | 请求传输结束时的回调函数，是请求正常完成时最后触发的回调，参考[Http\_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback)。 |
| [Http\_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback) onCanceled | 请求被取消时的回调函数，参考[Http\_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback)。请求发起后，传输还未结束时调用[OH\_Http\_Destroy](capi-net-http-h.md#oh_http_destroy)，会触发该回调，这种场景下不会触发onDataEnd回调。 |
