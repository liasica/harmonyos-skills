---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/pdf-kit-troubleshooting-0001
title: HarmonyOS PDF预览空白与组件报错问题排查与解决
breadcrumb: FAQ > 应用服务开发 > PDF文档解析服务（PDF Kit） > 故障排查 > HarmonyOS PDF预览空白与组件报错问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:55+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e82f98b9ce74f64ef38d722ed07f6f113d87a3f15a79c086205441375e854d0c
---

## PdfView预览PDF空白

### 问题现象

使用PdfView组件预览PDF文件时，出现预览失败，显示空白的现象。

### 定位过程

[PdfView预览组件](../harmonyos-guides/pdf-pdfview-implements.md)提供预览PDF文档能力：搜索[loadDocument()](../harmonyos-references/pdf-arkts-pdfviewmanage.md#loaddocument)，检查传入的文件是否属于本地文件，不支持在线预览。

### 分析结论

[PdfView预览组件](../harmonyos-guides/pdf-pdfview-implements.md)提供预览PDF文档能力，由于不支持在线预览，导致预览失败。

### 修改建议

应用需要预览在线PDF文档时，可以先将PDF文件下载到本地，然后再通过PdfView组件进行预览，具体可参见[预览PDF文档](../harmonyos-guides/pdf-pdfview-component.md)。

## Web组件预览PDF空白

### 问题现象

使用Web组件预览PDF文件时，出现预览失败，显示空白的现象。

### 定位过程

使用Web组件的PDF文档预览能力：

* 搜索[domStorageAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#domstorageaccess)，检查是否开启文档对象模型存储接口。
* 搜索Web组件的[src](../harmonyos-references/arkts-basic-components-web-i.md#weboptions)参数和[loadUrl()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#loadurl)接口，检查传入的URL是否正确。

  **说明** 

  对于加载应用沙箱内PDF文档，检查是否开启应用中文件系统的访问[fileAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#fileaccess)权限。

  Web组件的第一个参数变量src不能通过状态变量（例如：@State）动态更改地址，如需更改，请通过loadUrl()重新加载。

### 分析结论

使用Web组件的PDF文档预览能力：

1. 由于未开启Web组件的文档对象模型存储（[domStorageAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#domstorageaccess)）接口，导致预览失败。
2. 传入Web组件中[src](../harmonyos-references/arkts-basic-components-web-i.md#weboptions)参数和[loadUrl()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#loadurl)接口的URL不正确，导致预览失败。

### 修改建议

1. 将[domStorageAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#domstorageaccess)的值设置为true，开启文档对象模型存储。
2. 正确使用Web组件的[src](../harmonyos-references/arkts-basic-components-web-i.md#weboptions)参数和[loadUrl()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#loadurl)接口加载PDF文件。大致分为预览加载网络PDF文档、预览加载应用沙箱内PDF文档（需要开启应用中文件系统的访问[fileAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#fileaccess)权限）和预览加载本地PDF文档。详情请参考[使用Web组件的PDF文档预览能力](../harmonyos-guides/web-pdf-preview.md)。

## PdfView报错1011301006

### 问题现象

使用PdfView组件预览PDF文件时，报错1011301006，提示PDF文档未加载。

### 定位过程

使用PdfView组件预览PDF文件时报错1011301006：检查是否在组件初始化完成后调用了[loadDocument()](../harmonyos-references/pdf-arkts-pdfviewmanage.md#loaddocument)加载PDF文档，以及加载过程是否中断。

### 分析结论

使用PdfView组件预览PDF文件时，文档尚未通过初始化流程加载或加载过程中断，导致报错1011301006，提示PDF文档未加载。详见[1011301006 PDF文档未加载](../harmonyos-references/errorcode-pdf.md#section1011301006-pdf文档未加载)。

### 修改建议

调用[loadDocument()](../harmonyos-references/pdf-arkts-pdfviewmanage.md#loaddocument)重新触发PDF文档加载过程。
