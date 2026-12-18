---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-scheme-handler
title: 拦截Web组件发起的网络请求
breadcrumb: 指南 > 应用框架 > ArkWeb（方舟Web） > 管理网页加载与浏览记录 > 拦截Web组件发起的网络请求
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:26+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:76ef2ba295aee5723bf07cfd120258b6a5e910ce3c0b7192776ae5f4075f7294
---

应用可以通过[onInterceptRequest](../harmonyos-references/arkts-basic-components-web-events.md#oninterceptrequest9)拦截Web组件发起的网络请求，也可以通过SchemeHandler来拦截Web组件发起的网络请求。SchemeHandler提供了ArkTS与NDK两套接口。

**注意** 

* onInterceptRequest接口中无法获取Post Data，如果想要获取Post Data需使用SchemeHandler机制来进行拦截。

## 网络请求拦截处理 (onInterceptRequest接口)

通过onInterceptRequest接口拦截Web组件发起的网络请求可参考[自定义页面请求响应](web-resource-interception-request-mgmt.md)。

## 网络请求拦截处理 (SchemeHandler机制)

通过SchemeHandler机制来拦截Web组件发起的网络请求。

### 为Web组件设置SchemeHandler

ArkWeb支持通过SchemeHandler拦截Web组件或者ServiceWorker发出的HTTP(s)及自定义协议的请求。

当Web内核发出相应scheme请求时，会触发为该scheme设置的SchemeHandler的回调。SchemeHandler包含请求开始与请求结束两个回调，应用需要在请求开始的回调中告知Web内核是否进行拦截，在请求结束后清理相关的资源，避免内存泄漏。

请求开始的回调：

NDK：[ArkWeb\_OnRequestStart](../harmonyos-references/capi-arkweb-scheme-handler-h.md#arkweb_onrequeststart)

ArkTS：[onRequestStart](../harmonyos-references/arkts-apis-webview-webschemehandler.md#onrequeststart12)

请求结束的回调：

NDK：[ArkWeb\_OnRequestStop](../harmonyos-references/capi-arkweb-scheme-handler-h.md#arkweb_onrequeststop)

ArkTS：[onRequestStop](../harmonyos-references/arkts-apis-webview-webschemehandler.md#onrequeststop12)

**注意** 

* 需要在Web组件初始化之后设置SchemeHandler，否则会设置失败。
* 若想要拦截Web组件发出的第一个请求，可以通过[initializeWebEngine()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#initializewebengine)方法提前进行Web组件初始化，再设置SchemeHandler实现拦截。详细代码请参考[完整示例](web-scheme-handler.md#完整示例)。

在C++中，通过NDK接口为Web组件设置SchemeHandler：

```
  // 创建一个ArkWeb_SchemeHandler对象。
  ArkWeb_SchemeHandler *schemeHandler;
  OH_ArkWeb_CreateSchemeHandler(&schemeHandler);

  // 为ArkWeb_SchemeHandler设置ArkWeb_OnRequestStart与ArkWeb_OnRequestStop回调。
  OH_ArkWebSchemeHandler_SetOnRequestStart(schemeHandler, OnURLRequestStart);
  OH_ArkWebSchemeHandler_SetOnRequestStop(schemeHandler, OnURLRequestStop);

  // 拦截webTag为“scheme-handler”的Web组件发出的scheme为“https”的请求。
  OH_ArkWeb_SetSchemeHandler("https", "scheme-handler", schemeHandler);
  OH_ArkWebServiceWorker_SetSchemeHandler("https", schemeHandler);

  // 拦截webTag为“scheme-handler”的Web组件发出的scheme为“custom”的请求。
  OH_ArkWeb_SetSchemeHandler("custom", "scheme-handler", schemeHandler);
  OH_ArkWebServiceWorker_SetSchemeHandler("custom", schemeHandler);
```

在ArkTS中，为Web组件设置SchemeHandler：

```ts
  // 初始化WebView控制器和Scheme处理器。
  controller: webview.WebviewController = new webview.WebviewController();
  schemeHandler: webview.WebSchemeHandler = new webview.WebSchemeHandler();
  // 为当前Web组件设置SchemeHandler。
  this.controller.setWebSchemeHandler('https', this.schemeHandler);
```

### 设置自定义scheme需要遵循的规则

如果要拦截自定义scheme的请求，需要在Web组件初始化之前将自定义scheme注册到Web内核，初始化后再注册会失败。

Web组件的创建会触发Web内核的初始化。另外ArkWeb还提供了initializeWebEngine()接口，用于单独进行Web初始化。

在NDK中可以在ets侧先调用testNapi.registerCustomSchemes注册自定义协议，然后调用[initializeWebEngine()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#initializewebengine)初始化Web内核，示例如下：

```typescript
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';
import testNapi from 'libentry.so';
import { webview } from '@kit.ArkWeb';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // 注册三方协议的配置。
    testNapi.registerCustomSchemes();
    // 初始化Web组件内核，该操作会初始化Browser进程以及创建BrowserContext。
    webview.WebviewController.initializeWebEngine();
    // 设置SchemeHandler。
    testNapi.setSchemeHandler();
  }

// ...
};
```

testNapi.registerCustomSchemes的C++实现：

```
// 注册“custom“ scheme到Web组件，并指定该scheme需要遵循标准的scheme规则，允许该scheme发出跨域请求。
OH_ArkWeb_RegisterCustomSchemes("custom", ARKWEB_SCHEME_OPTION_STANDARD | ARKWEB_SCHEME_OPTION_CORS_ENABLED);
// 注册“custom-local” scheme到Web组件，并指定该scheme需要遵循与“file” scheme一样的规则。
OH_ArkWeb_RegisterCustomSchemes("custom-local", ARKWEB_SCHEME_OPTION_LOCAL);
// 注册“custom-csp-bypassing”到Web组件，并指定该scheme需要遵循标准的scheme规则，允许忽略CSP检查。
OH_ArkWeb_RegisterCustomSchemes("custom-csp-bypassing", ARKWEB_SCHEME_OPTION_CSP_BYPASSING | ARKWEB_SCHEME_OPTION_STANDARD);
// 注册“custom-isolated”到Web组件，并指定该scheme的请求必须从相同scheme加载的网页中发起。
OH_ArkWeb_RegisterCustomSchemes("custom-isolated", ARKWEB_SCHEME_OPTION_DISPLAY_ISOLATED);
```

在ArkTS中可以通过customizeSchemes注册自定义协议，示例如下：

```typescript
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct WebComponent {
controller: webview.WebviewController = new webview.WebviewController();
responseWeb: WebResourceResponse = new WebResourceResponse();
scheme1: webview.WebCustomScheme = { schemeName: 'name1', isSupportCORS: true, isSupportFetch: true };
scheme2: webview.WebCustomScheme = { schemeName: 'name2', isSupportCORS: true, isSupportFetch: true };
scheme3: webview.WebCustomScheme = { schemeName: 'name3', isSupportCORS: true, isSupportFetch: true };

aboutToAppear(): void {
    try {
    webview.WebviewController.customizeSchemes([this.scheme1, this.scheme2, this.scheme3]);
    } catch (error) {
    console.error(`ErrorCode: ${(error as BusinessError).code}, Message: ${(error as BusinessError).message}`);
    }
}

build() {
    Column() {
    Web({ src: 'www.example.com', controller: this.controller })
        .onInterceptRequest((event) => {
        if (event) {
            console.info('url:' + event.request.getRequestUrl());
        }
        return this.responseWeb;
        })
    }
    }
}
```

### 获取被拦截请求的信息

在请求开始的回调中，应用可以获取请求的基本信息包括url、method、referrer、request headers、resource type、post data等。支持获取PUT/POST类请求的上传数据，数据类型支持BYTES、FILE、BLOB和CHUNKED。

在NDK中，获取被拦截请求的信息：

```
  char* url;
  OH_ArkWebResourceRequest_GetUrl(resourceRequest_, &url);
  OH_ArkWeb_ReleaseString(url);

  char* method;
  OH_ArkWebResourceRequest_GetMethod(resourceRequest_, &method);
  OH_ArkWeb_ReleaseString(method);

  int32_t resourceType = OH_ArkWebResourceRequest_GetResourceType(resourceRequest_);

  char* frameUrl;
  OH_ArkWebResourceRequest_GetFrameUrl(resourceRequest_, &frameUrl);
  OH_ArkWeb_ReleaseString(frameUrl);

  // 获取被拦截请求的上传数据。
  OH_ArkWebResourceRequest_GetHttpBodyStream(resourceRequest(), &stream_);
  // 设置读取上传数据的读回调。
  OH_ArkWebHttpBodyStream_SetReadCallback(stream_, ReadCallback);
  // 初始化ArkWeb_HttpBodyStream，其它OH_ArkWebHttpBodyStream*函数需要在初始化之后进行调用。
  OH_ArkWebHttpBodyStream_Init(stream_, InitCallback);
```

在ArkTS中，获取被拦截请求的信息：

```typescript
this.schemeHandler.onRequestStart
((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  console.info('[schemeHandler] onRequestStart');
  try {
    console.info('[schemeHandler] onRequestStart url:' + request.getRequestUrl());
    console.info('[schemeHandler] onRequestStart method:' + request.getRequestMethod());
    console.info('[schemeHandler] onRequestStart referrer:' + request.getReferrer());
    console.info('[schemeHandler] onRequestStart isMainFrame:' + request.isMainFrame());
    console.info('[schemeHandler] onRequestStart hasGesture:' + request.hasGesture());
    console.info('[schemeHandler] onRequestStart header size:' + request.getHeader().length);
    console.info('[schemeHandler] onRequestStart resource type:' + request.getRequestResourceType());
    console.info('[schemeHandler] onRequestStart frame url:' + request.getFrameUrl());
    let header = request.getHeader();
    for (let i = 0; i < header.length; i++) {
      console.info('[schemeHandler] onRequestStart header:' + header[i].headerKey + ' ' + header[i].headerValue);
    }
    let stream = request.getHttpBodyStream();
    if (stream) {
      console.info('[schemeHandler] onRequestStart has http body stream');
    } else {
      console.info('[schemeHandler] onRequestStart has no http body stream');
    }
  } catch (error) {
    console.error(`ErrorCode: ${(error as BusinessError).code}, Message: ${(error as BusinessError).message}`);
  }

  // ...
  return true;
})
```

### 拦截Web内核的请求，并为被拦截的请求提供自定义的响应信息

网络拦截支持在worker线程以流方式为被拦截的请求提供自定义的响应信息。也可用特定的网络错误码结束当前被拦截的请求。

错误码定义：

NDK：[arkweb\_net\_error\_list.h](../harmonyos-references/capi-arkweb-net-error-list-h.md)。

ArkTS：[@ohos.web.netErrorList (ArkWeb网络协议栈错误列表)](../harmonyos-references/arkts-apis-neterrorlist.md)。

**注意** 

* ArkWeb不支持使用自定义错误码结束请求，结束请求请使用ArkWeb提供的网络错误码。如需为被拦截的请求携带自定义错误码，供应用侧识别业务错误，请参考[为被拦截的请求设置自定义错误码](web-scheme-handler.md#为被拦截的请求设置自定义错误码)。

在NDK中，为被拦截的请求提供自定义的响应信息：

```
  // 为被拦截的请求创建一个响应头。
  ArkWeb_Response *response;
  OH_ArkWeb_CreateResponse(&response);

  // 设置HTTP状态码为200。
  OH_ArkWebResponse_SetStatus(response, 200);
  // 设置响应头中的字符集，指明内容使用UTF-8编码。
  OH_ArkWebResponse_SetCharset(response, "UTF-8");
  // 设置响应头中的"content-length"，指明响应体的大小。
  OH_ArkWebResponse_SetHeaderByName(response, "content-length", "1024", false);
  // 将为被拦截的请求创建的响应头传递给Web组件。
  OH_ArkWebResourceHandler_DidReceiveResponse(resourceHandler, response);

  // 该函数可以调用多次，数据可以分多份来传递给Web组件。
  OH_ArkWebResourceHandler_DidReceiveData(resourceHandler, buffer, bufLen);

  // 读取响应体结束，当然如果希望该请求失败的话也可以通过调用OH_ArkWebResourceHandler_DidFailWithError(resourceHandler_, errorCode);
  // 传递给Web组件一个错误码并结束该请求。
  OH_ArkWebResourceHandler_DidFinish(resourceHandler);
```

在ArkTS中，为被拦截的请求提供自定义的响应信息：

```ts
this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  let response = new webview.WebSchemeHandlerResponse();
  try {
    // 设置网络错误代码为OK，表示请求成功。
    response.setNetErrorCode(WebNetErrorList.NET_OK);

    // 设置HTTP状态码为200，表示请求处理成功。
    response.setStatus(200);

    // 设置状态文本为"OK"，用于描述状态码。
    response.setStatusText("OK");

    // 设置MIME类型为"text/html"，指明返回数据的类型为HTML文档。
    response.setMimeType("text/html");

    // 设置编码方式为"utf-8"，指明内容使用UTF-8编码。
    response.setEncoding("utf-8");

    // 设置自定义响应头"header1"的值为"value1"，false表示不覆盖已经存在的同名头部。
    response.setHeaderByName("header1", "value1", false);

    // 调用didReceiveResponse将构造的响应头传递给被拦截的请求。
    resourceHandler.didReceiveResponse(response);

    // 调用didReceiveResponseBody将构造的响应体传递给被拦截的请求。
    resourceHandler.didReceiveResponseBody(buf.buffer);

    // 调用didFinish通知Web组件被拦截的请求已经完成。
    resourceHandler.didFinish();
  } catch (error) {
    console.error(`[schemeHandler] ErrorCode: ${(error as BusinessError).code}, Message: ${(error as BusinessError).message}`);
  }
  return true;
})
```

网络拦截支持流式请求，可以通过多次调用[didReceiveResponseBody](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didreceiveresponsebody12)或者[OH\_ArkWebResourceHandler\_DidReceiveData](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didreceivedata)，分块构造返回响应体。最后一次返回响应体时，再调用[didFinish](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didfinish12)或者[OH\_ArkWebResourceHandler\_DidFinish](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didfinish)通知Web组件被拦截的请求已经完成。

当希望通过[OH\_ArkWebResourceHandler\_DidFailWithError](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didfailwitherror)或者[didFail(code: WebNetErrorList)](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didfail12)结束当前请求时，需要在调用该接口之前通过[OH\_ArkWebResourceHandler\_DidReceiveResponse](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didreceiveresponse)或者[didReceiveResponse](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didreceiveresponse12)返回给Web内核一个响应头，否则无法结束请求。

从API版本20开始，可以直接通过[OH\_ArkWebResourceHandler\_DidFailWithErrorV2](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didfailwitherrorv2)或者[didFail(code: WebNetErrorList, completeIfNoResponse: boolean)](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didfail20)结束网络请求，不再依赖必须通过[OH\_ArkWebResourceHandler\_DidReceiveResponse](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didreceiveresponse)或者[didReceiveResponse](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didreceiveresponse12)返回给Web内核一个响应头。

NDK示例：

```
void OnRequestStart(){
  // 直接返回网络错误码ARKWEB_ERR_CONNECTION_FAILED结束该请求。
  OH_ArkWebResourceHandler_DidFailWithErrorV2(resourceHandler_, ARKWEB_ERR_CONNECTION_FAILED, true);
}
```

ArkTS示例：

```ts
this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  // 直接调用didFail(WebNetErrorList.ERR_CONNECTION_FAILED, true)，自动构造一个网络请求错误ERR_CONNECTION_FAILED。
  resourceHandler.didFail(WebNetErrorList.ERR_CONNECTION_FAILED, true);
  return true;
})
```

### 为被拦截的请求设置自定义错误码

从API版本26.0.1开始，应用可以为被拦截的请求设置自定义错误码，用于向应用侧传递业务层的错误信息（例如服务器侧定义的业务错误码）。Web内核不会解析自定义错误码，当请求以网络错误码结束时，Web内核会通过[onErrorReceive](../harmonyos-references/arkts-basic-components-web-events.md#onerrorreceive)事件将自定义错误码直接透传给应用，应用可在该回调中通过[WebResourceError.getCustomErrorCode](../harmonyos-references/arkts-basic-components-web-webresourceerror.md#getcustomerrorcode)获取。

**注意** 

* 自定义错误码本身不会结束请求，也不会触发onErrorReceive事件，结束请求仍需使用ArkWeb提供的网络错误码。

在ArkTS中，通过[setCustomErrorCode](../harmonyos-references/arkts-apis-webview-webschemehandlerresponse.md#setcustomerrorcode)为Response设置自定义错误码，通过[getCustomErrorCode](../harmonyos-references/arkts-apis-webview-webschemehandlerresponse.md#getcustomerrorcode)获取当前Response的自定义错误码。将携带自定义错误码的Response通过[didReceiveResponse](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didreceiveresponse12)传递给Web内核后，再调用[didFail](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didfail12)以网络错误码结束请求：

```ts
this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  let response = new webview.WebSchemeHandlerResponse();
  try {
    // 为Response设置自定义错误码，Web内核不解析该错误码，仅通过onErrorReceive事件透传给应用。
    response.setCustomErrorCode(1001);
    // 获取当前Response的自定义错误码。
    console.info("[schemeHandler] getCustomErrorCode:" + response.getCustomErrorCode());

    // 将携带自定义错误码的Response传递给Web内核。
    resourceHandler.didReceiveResponse(response);

    // 使用网络错误码结束当前请求，Web内核触发onErrorReceive事件时将自定义错误码透传给应用。
    resourceHandler.didFail(WebNetErrorList.ERR_FAILED);
  } catch (error) {
    console.error(`[schemeHandler] ErrorCode: ${(error as BusinessError).code}, Message: ${(error as BusinessError).message}`);
  }
  return true;
})
```

从API版本26.0.1开始，也可以直接调用[didFail(code: WebNetErrorList, completeIfNoResponse: boolean, customErrorCode: number)](../harmonyos-references/arkts-apis-webview-webresourcehandler.md#didfail)结束请求并携带自定义错误码，completeIfNoResponse为true时无需先调用didReceiveResponse：

```ts
this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  // 直接调用didFail结束请求，并携带自定义错误码1001。
  resourceHandler.didFail(WebNetErrorList.ERR_FAILED, true, 1001);
  return true;
})
```

在接收侧，通过onErrorReceive事件获取被透传的自定义错误码：

```ts
Web({ src: 'https://www.example.com', controller: this.controller })
  .onErrorReceive((event) => {
    if (event) {
      // 获取通过setCustomErrorCode设置、由Web内核透传的自定义错误码。
      console.error('getCustomErrorCode:' + event.error.getCustomErrorCode());
      // 获取网络错误码。
      console.error('getErrorCode:' + event.error.getErrorCode());
    }
  })
```

在NDK中，通过[OH\_ArkWeb\_CreateErrorInfo](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkweb_createerrorinfo)创建ArkWeb\_ErrorInfo，调用[OH\_ArkWebErrorInfo\_SetCustomErrorCode](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkweberrorinfo_setcustomerrorcode)设置自定义错误码，再通过[OH\_ArkWebResourceHandler\_DidFailWithErrorInfo](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didfailwitherrorinfo)结束请求并携带错误信息：

```
  // 创建一个ArkWeb_ErrorInfo对象。
  ArkWeb_ErrorInfo *errorInfo;
  OH_ArkWeb_CreateErrorInfo(&errorInfo);

  // 设置网络错误码，用于结束当前请求并触发onErrorReceive。
  OH_ArkWebErrorInfo_SetErrorCode(errorInfo, ARKWEB_ERR_FAILED);
  // 设置自定义错误码，Web内核不解析该错误码，仅通过onErrorReceive事件透传给应用。
  OH_ArkWebErrorInfo_SetCustomErrorCode(errorInfo, 1001);
  // 设置为true时，无需先调用OH_ArkWebResourceHandler_DidReceiveResponse。
  OH_ArkWebErrorInfo_SetCompleteIfNoResponse(errorInfo, true);

  // 结束当前请求并携带错误信息，Web内核触发onErrorReceive事件时将自定义错误码透传给应用。
  OH_ArkWebResourceHandler_DidFailWithErrorInfo(resourceHandler, errorInfo);

  // ArkWeb_ErrorInfo不再使用时需要销毁，避免内存泄漏。
  OH_ArkWeb_DestroyErrorInfo(errorInfo);
```

在NDK中，也可以通过[OH\_ArkWebResponse\_SetErrorInfo](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresponse_seterrorinfo)将携带自定义错误码的错误信息设置到Response，再通过[OH\_ArkWebResourceHandler\_DidReceiveResponse](../harmonyos-references/capi-arkweb-scheme-handler-h.md#oh_arkwebresourcehandler_didreceiveresponse)传递给Web内核，最后使用网络错误码结束请求。注意所有权不会转移，需要确保errorInfo在[ArkWeb\_OnRequestStop](../harmonyos-references/capi-arkweb-scheme-handler-h.md#arkweb_onrequeststop)触发之前保持有效：

```
  // 创建一个ArkWeb_Response对象。
  ArkWeb_Response *response;
  OH_ArkWeb_CreateResponse(&response);

  // 将携带网络错误码与自定义错误码的错误信息设置到Response。
  OH_ArkWebResponse_SetErrorInfo(response, errorInfo);

  // 将Response传递给Web内核。
  OH_ArkWebResourceHandler_DidReceiveResponse(resourceHandler, response);

  // 使用网络错误码结束当前请求。
  OH_ArkWebResourceHandler_DidFailWithError(resourceHandler, ARKWEB_ERR_FAILED);

  // ArkWeb_Response不再使用时需要销毁，避免内存泄漏。
  OH_ArkWeb_DestroyResponse(response);
```

## 完整示例

[拦截Web组件发起的网络请求](https://gitcode.com/harmonyos_samples/guide-snippets/tree/master/ArkWeb/ArkWebSchemeHandler)
