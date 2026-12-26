---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/content-embed-client-guidelines
title: 客户端应用开发
breadcrumb: 指南 > 应用框架 > Content Embed Kit（内容嵌入服务） > 客户端应用开发
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:58+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:1d1d8224226c48ee5505850a140784841a5c376b31db05c0534e8101320ac17f
---

## 场景介绍

从API版本24开始，Content Embed Kit提供对象编辑框架与技术，支持应用间文档嵌入与协同编辑。

OE客户端应用指嵌入其他文档的应用，通过调用OE框架层[content\_embed\_proxy.h](../harmonyos-references/capi-content-embed-proxy-h.md)提供的接口实现嵌入外部文档、展示文档快照，以及按需启动OE服务端应用编辑文档的功能。

典型应用场景包括：

* 在CAD文档中嵌入Excel表格，通过点击嵌入对象启动Excel应用进行编辑。
* 在文档编辑器中嵌入图片、表格等多种格式的文档。
* 在笔记应用中嵌入其他应用的文档，实现跨应用协作。

## 约束限制

在使用接口前，需先确认设备具备SystemCapability.ContentEmbed.ObjectEditor系统能力，判断方式请参阅[canIUse()](../harmonyos-references/syscap-ndk-8h.md#caniuse)接口查询指定的系统能力是否被支持。并申请ohos.permission.CONNECT\_OBJECTEDITOR\_EXTENSION权限，配置方式请参阅[声明权限](declare-permissions.md)。

## 接口说明

常用接口如下表所示。更多API说明请参考[OH\_ContentEmbed](../harmonyos-references/capi-contentembed.md)。

**表1** 客户端主要接口

| 接口名称 | 功能描述 |
| --- | --- |
| [OH\_ContentEmbed\_CreateDocumentByFile()](../harmonyos-references/capi-content-embed-document-h.md#oh_contentembed_createdocumentbyfile) | 通过被嵌入文档路径创建[OE文档](content-embed-kit-terminology.md#oe-documentoe文档)。 |
| [OH\_ContentEmbed\_CreateDocumentByOEid()](../harmonyos-references/capi-content-embed-document-h.md#oh_contentembed_createdocumentbyoeid) | 通过[OEID](content-embed-kit-terminology.md#oeidoe文档标识符)创建OE文档。 |
| [OH\_ContentEmbed\_LoadDocumentFromFile()](../harmonyos-references/capi-content-embed-document-h.md#oh_contentembed_loaddocumentfromfile) | 通过已存在的[OE格式文件](content-embed-kit-terminology.md#oe-format-fileoe格式文件)加载OE文档。 |
| [OH\_ContentEmbed\_CreateExtensionProxy()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_createextensionproxy) | 创建[客户端OE对象](content-embed-kit-terminology.md#client-oe-object客户端oe对象)。 |
| [OH\_ContentEmbed\_DestroyExtensionProxy()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_destroyextensionproxy) | 销毁客户端OE对象，释放相关资源。 |
| [OH\_ContentEmbed\_Proxy\_RegisterOnUpdateFunc()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_registeronupdatefunc) | 向客户端OE对象注册OE文档更新时的回调函数。 |
| [OH\_ContentEmbed\_Proxy\_RegisterOnErrorFunc()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_registeronerrorfunc) | 向客户端OE对象注册OE文档触发错误时的回调函数。 |
| [OH\_ContentEmbed\_Proxy\_RegisterOnEditingFinishedFunc()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_registeroneditingfinishedfunc) | 向客户端OE对象注册OE文档编辑完成时的回调函数。 |
| [OH\_ContentEmbed\_Proxy\_RegisterOnExtensionStoppedFunc()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_registeronextensionstoppedfunc) | 向客户端OE对象注册[OE Extension](content-embed-kit-terminology.md#oe-extensionoe扩展)停止时的回调函数。 |
| [OH\_ContentEmbed\_Proxy\_StartWork()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_startwork) | 客户端通过客户端OE对象与Object Editor服务跨进程通信，启动OE Extension组件，并创建服务端OE对象。 |
| [OH\_ContentEmbed\_Proxy\_StopWork()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_stopwork) | 客户端通过客户端OE对象与Object Editor服务跨进程通信，销毁服务端OE对象，释放资源。 |
| [OH\_ContentEmbed\_Proxy\_GetSnapshot()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_getsnapshot) | 从客户端OE对象获取当前OE文档的快照图像，用于预览或缩略图显示。 |
| [OH\_ContentEmbed\_Proxy\_DoEdit()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_doedit) | 客户端通过客户端OE对象与OE Extension组件跨进程通信，通知服务端启动UIAbility编辑OE文档。 |
| [OH\_ContentEmbed\_Proxy\_GetDocument()](../harmonyos-references/capi-content-embed-proxy-h.md#oh_contentembed_proxy_getdocument) | 从客户端OE对象获取其关联的OE文档对象。 |
| [OH\_ContentEmbed\_Document\_Read()](../harmonyos-references/capi-content-embed-document-h.md#oh_contentembed_document_read) | 从OE文档中读取OE格式文件数据，存入buffer。 |
| [OH\_ContentEmbed\_DestroyDocument()](../harmonyos-references/capi-content-embed-document-h.md#oh_contentembed_destroydocument) | 销毁OE文档对象，释放资源。 |

## 开发步骤

以下演示使用Native API开发OE客户端应用的完整流程。

### 添加动态链接库

在Native工程的src/main/cpp/CMakeLists.txt，添加如下链接库：

```text
target_link_libraries(entry PUBLIC
    libcontent_embed_ndk.so
    libhilog_ndk.z.so
    libace_napi.z.so
    libpixelmap.so
    libohfileshare.so
)
```

### 引用头文件

```
#include <string>
#include <ContentEmbedKit/content_embed/content_embed_common.h>
#include <ContentEmbedKit/content_embed/content_embed_document.h>
#include <ContentEmbedKit/content_embed/content_embed_proxy.h>
#include <hilog/log.h>
#include <multimedia/image_framework/image/pixelmap_native.h>
```

### 查询当前设备支持的可嵌入文档信息

查询当前设备在指定语言下支持的所有可嵌入文档的信息。

```
ContentEmbed_Info* CreateContentEmbedInfoWithCount(
    const std::string &locale, uint32_t& outCount, ContentEmbed_ErrorCode& outErr)
{
    outCount = 0;
    ContentEmbed_Info* info = nullptr;
    // 创建ContentEmbedInfo
    ContentEmbed_ErrorCode err = OH_ContentEmbed_CreateContentEmbedInfo(&info);
    if (err != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_CreateContentEmbedInfo failed, errCode: %{public}d.", err);
        outErr = err;
        return nullptr;
    }
    // 获取locale语言的ContentEmbedInfo信息
    err = OH_ContentEmbed_GetContentEmbedInfo(locale.c_str(), info);
    if (err != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetContentEmbedInfo failed, errCode: %{public}d.", err);
        // 查询失败销毁ContentEmbedInfo对象
        OH_ContentEmbed_DestroyContentEmbedInfo(info);
        outErr = err;
        return nullptr;
    }
    // 获取ContentEmbedInfo对象Format对象数量
    err = OH_ContentEmbed_GetFormatCountFromInfo(info, &outCount);
    if (err != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetFormatCountFromInfo failed, errCode: %{public}d.", err);
        // 查询失败销毁ContentEmbedInfo对象
        OH_ContentEmbed_DestroyContentEmbedInfo(info);
        outErr = err;
        return nullptr;
    }
    outErr = CE_ERR_OK;
    return info;
}

ContentEmbed_ErrorCode QueryAllFormat(const std::string &locale)
{
    uint32_t count = 0;
    ContentEmbed_ErrorCode errCode = CE_ERR_OK;
    ContentEmbed_Info* contentEmbedInfo = CreateContentEmbedInfoWithCount(locale, count, errCode);
    if (contentEmbedInfo == nullptr) {
        return errCode;
    }
    for (uint32_t i = 0; i < count; i++) {
        ContentEmbed_Format* ceFormat = nullptr;
        // 从ContentEmbedInfo对象获取索引为i的ContentEmbed_Format信息
        errCode = OH_ContentEmbed_GetFormatFromInfo(contentEmbedInfo, i, &ceFormat);
        if (errCode != CE_ERR_OK) {
            OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetFormatFromInfo failed, errCode: %{public}d.", errCode);
            continue;
        }
        char oeid[MAX_OEID_LENGTH];
        // 获取OEID
        errCode = OH_ContentEmbed_GetOEidFromFormat(ceFormat, oeid);
        if (errCode != CE_ERR_OK) {
            OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetOEidFromFormat failed, errCode: %{public}d.", errCode);
            continue;
        }
        char name[MAX_NAME_LENGTH];
        char description[MAX_DESCRIPTION_LENGTH];
        // 获取名称和描述
        errCode = OH_ContentEmbed_GetNameAndDescriptionFromFormat(ceFormat, name, description);
        if (errCode != CE_ERR_OK) {
            OH_LOG_ERROR(LOG_APP,
                "OH_ContentEmbed_GetNameAndDescriptionFromFormat failed, errCode: %{public}d.", errCode);
            continue;
        }
        OH_PixelmapNative* pixelMap = nullptr;
        // 获取图标
        errCode = OH_ContentEmbed_GetIconFromFormat(ceFormat, &pixelMap);
        if (errCode != CE_ERR_OK) {
            OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetIconFromFormat failed, errCode: %{public}d.", errCode);
            continue;
        }
        // pixelMap不使用时需要释放掉
        if (pixelMap != nullptr) {
            OH_PixelmapNative_Destroy(&pixelMap);
        }
        unsigned int extensionCount = 0;
        // 获取文件后缀
        char **fileNameExtensions = OH_ContentEmbed_GetFileNameExtensionsFromFormat(ceFormat, &extensionCount);
        if (fileNameExtensions == nullptr) {
            OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetFileNameExtensionsFromFormat failed");
            continue;
        }
        // ...
    }
    // 销毁ContentEmbedInfo对象
    OH_ContentEmbed_DestroyContentEmbedInfo(contentEmbedInfo);
    return errCode;
}
```

### 查询OEID对应的格式信息

```
ContentEmbed_Format* QueryFormatByOEid(const std::string &oeid, const std::string &locale,
    ContentEmbed_ErrorCode& outErr)
{
    ContentEmbed_Format* ceFormat = nullptr;
    // 创建ContentEmbed_Format
    ContentEmbed_ErrorCode errCode = OH_ContentEmbed_CreateContentEmbedFormat(&ceFormat);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_CreateContentEmbedFormat failed, errCode: %{public}d.", errCode);
        outErr = errCode;
        return nullptr;
    }
    errCode = OH_ContentEmbed_GetContentEmbedFormatByOEidAndLocale(oeid.c_str(), locale.c_str(), ceFormat);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP,
            "OH_ContentEmbed_GetContentEmbedFormatByOEidAndLocale failed, errCode: %{public}d.", errCode);
        // 查询失败销毁ContentEmbed_Format对象
        OH_ContentEmbed_DestroyContentEmbedFormat(ceFormat);
        outErr = errCode;
        return nullptr;
    }
    char name[MAX_NAME_LENGTH];
    char description[MAX_DESCRIPTION_LENGTH];
    // 获取名称和描述
    errCode = OH_ContentEmbed_GetNameAndDescriptionFromFormat(ceFormat, name, description);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetNameAndDescriptionFromFormat failed, errCode: %{public}d.", errCode);
        OH_ContentEmbed_DestroyContentEmbedFormat(ceFormat);
        outErr = errCode;
        return nullptr;
    }
    OH_PixelmapNative* pixelMap = nullptr;
    // 获取图标
    errCode = OH_ContentEmbed_GetIconFromFormat(ceFormat, &pixelMap);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetIconFromFormat failed, errCode: %{public}d.", errCode);
        OH_ContentEmbed_DestroyContentEmbedFormat(ceFormat);
        outErr = errCode;
        return nullptr;
    }
    if (pixelMap != nullptr) {
        OH_PixelmapNative_Destroy(&pixelMap);
    }
    unsigned int count = 0;
    // 获取文件后缀
    char **fileNameExtensions = OH_ContentEmbed_GetFileNameExtensionsFromFormat(ceFormat, &count);
    if (fileNameExtensions == nullptr) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_GetFileNameExtensionsFromFormat failed");
        OH_ContentEmbed_DestroyContentEmbedFormat(ceFormat);
        outErr = CE_ERR_NULL_POINTER;
        return nullptr;
    }
    outErr = CE_ERR_OK;
    return ceFormat;
}
```

### 创建OE文档

1. 基于OEID创建OE文档。

   ```
   ContentEmbed_Document* CreateDocumentByOEid(const std::string &oeid, ContentEmbed_ErrorCode& errCode)
   {
       ContentEmbed_Document* ceDocument = nullptr;
       // 基于OEID创建OE文档
       errCode = OH_ContentEmbed_CreateDocumentByOEid(oeid.c_str(), &ceDocument);
       if (errCode != CE_ERR_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_CreateDocumentByOEid failed, errCode: %{public}d.", errCode);
           return nullptr;
       }
       return ceDocument;
   }
   ```
2. 基于文件创建OE文档。

   ```
   // 是否以链接形式创建OE文档，当isLinking为true时，表示以链接方式创建OE文档；当isLinking为false时，表示以嵌入方式创建OE文档。
   ContentEmbed_Document* CreateDocumentByFile(const std::string &filePath, bool isLinking,
       ContentEmbed_ErrorCode& errCode)
   {
       ContentEmbed_Document* ceDocument = nullptr;
       // 基于文件创建OE文档
       errCode = OH_ContentEmbed_CreateDocumentByFile(filePath.c_str(), filePath.size(), isLinking, &ceDocument);
       if (errCode != CE_ERR_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_CreateDocumentByFile failed, errCode: %{public}d.", errCode);
           return nullptr;
       }
       return ceDocument;
   }
   ```
3. 基于[OE格式文件](content-embed-kit-terminology.md#oe-format-fileoe格式文件)加载OE文档，当OE格式文件为数据流存储时需先落盘至本地再使用此接口。

   ```
   static ContentEmbed_Document* LoadDocumentFromFile(const std::string &oeFormatFilePath, ContentEmbed_ErrorCode& errCode)
   {
       ContentEmbed_Document* ceDocument = nullptr;
       // 基于OE格式文件加载OE文档
       errCode = OH_ContentEmbed_LoadDocumentFromFile(oeFormatFilePath.c_str(),
           oeFormatFilePath.size(), &ceDocument);
       if (errCode != CE_ERR_OK) {
           OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_LoadDocumentFromFile failed, errCode: %{public}d.", errCode);
           return nullptr;
       }
       return ceDocument;
   }
   ```

### 创建客户端OE对象

基于OE文档和当前上下文实例创建客户端OE对象，实现OE文档与客户端OE对象的关联，并用于与服务端通信。

```
constexpr size_t CHUNK_SIZE = 4 * 1024 * 1024;
void ClientCallBack_OnUpdateFunc(ContentEmbed_ExtensionProxy *proxy)
{
    OH_LOG_INFO(LOG_APP, "Enter ClientCallBack_OnUpdateFunc");
    // 将OE文档数据写入客户端应用文档
    ContentEmbed_Document *document = nullptr;
    ContentEmbed_ErrorCode errCode = OH_ContentEmbed_Proxy_GetDocument(proxy, &document);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_GetDocument failed, errCode: %{public}d.", errCode);
        return;
    }
    bool isLinking = false;
    ContentEmbed_ErrorCode ret = OH_ContentEmbed_Document_IsLinking(document, &isLinking);
    OH_LOG_INFO(LOG_APP, "ret: %{public}d, isLinking: %{public}d", ret, isLinking);
    if (ret == CE_ERR_OK && isLinking) {
        OH_LOG_INFO(LOG_APP, "linking document, No need to save to the sandbox");
        return;
    }
    uint8_t *buffer = new (std::nothrow) uint8_t[CHUNK_SIZE + 1];
    if (!buffer) {
        return;
    }
    size_t offset = 0;
    size_t actualRead = 0;

    do {
        // 读取OE文档内容
        ret = OH_ContentEmbed_Document_Read(buffer, CHUNK_SIZE, document, offset, &actualRead);
        if (ret != CE_ERR_OK || actualRead == 0) {
            break;
        }
        // 自行处理buffer数据流
        // ...
        offset += actualRead;
    } while (ret == CE_ERR_OK && actualRead != 0);
    delete[] buffer;
}

void ClientCallBack_OnErrorFunc(ContentEmbed_ExtensionProxy *proxy, ContentEmbed_ErrorCode error)
{
    OH_LOG_ERROR(LOG_APP, "Enter ClientCallBack_OnErrorFunc, error: %{public}d", error);
}

void ClientCallBack_OnEditingFinishedFunc(ContentEmbed_ExtensionProxy *proxy, bool dataModified)
{
    OH_LOG_INFO(LOG_APP, "Enter ClientCallBack_OnEditingFinishedFunc, dataModified: %{public}d", dataModified);
    // 编辑完成后，不需要使用时，可销毁客户端OE对象
    OH_ContentEmbed_DestroyExtensionProxy(proxy);
}

void ClientCallBack_OnExtensionStoppedFunc(ContentEmbed_ExtensionProxy *proxy)
{
    OH_LOG_INFO(LOG_APP, "Enter ClientCallBack_OnExtensionStoppedFunc");
}

// contextPtr: 当前上下文实例
// oeDocument: OE文档
void CreateProxy(void* contextPtr, ContentEmbed_Document *oeDocument)
{
    ContentEmbed_ExtensionProxy* proxy = nullptr;
    // 创建客户端OE对象
    ContentEmbed_ErrorCode errCode = OH_ContentEmbed_CreateExtensionProxy(oeDocument, &proxy, contextPtr);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_CreateExtensionProxy failed, errCode: %{public}d.", errCode);
        return;
    }
    // 注册回调：注册文档更新、错误、编辑结束等回调函数，回调函数注册顺序无要求，但不能遗漏
    // 注册OE文档更新回调
    errCode = OH_ContentEmbed_Proxy_RegisterOnUpdateFunc(proxy, ClientCallBack_OnUpdateFunc);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_RegisterOnUpdateFunc failed, errCode: %{public}d.", errCode);
        return;
    }
    // 注册OE文档发生错误回调
    errCode = OH_ContentEmbed_Proxy_RegisterOnErrorFunc(proxy, ClientCallBack_OnErrorFunc);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_RegisterOnErrorFunc failed, errCode: %{public}d.", errCode);
        return;
    }
    // 注册OE文档编辑结束回调
    errCode = OH_ContentEmbed_Proxy_RegisterOnEditingFinishedFunc(proxy, ClientCallBack_OnEditingFinishedFunc);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP,
            "OH_ContentEmbed_Proxy_RegisterOnEditingFinishedFunc failed, errCode: %{public}d.", errCode);
        return;
    }
    // 注册Extension实例关闭回调
    errCode = OH_ContentEmbed_Proxy_RegisterOnExtensionStoppedFunc(proxy, ClientCallBack_OnExtensionStoppedFunc);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP,
            "OH_ContentEmbed_Proxy_RegisterOnExtensionStoppedFunc failed, errCode: %{public}d.", errCode);
        return;
    }
}
```

获取当前上下文实例。

```typescript
let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
testNapi.receiveContext(context);
```

```
napi_value ReceiveContext(napi_env env, napi_callback_info info)
{
    size_t argc = 1;
    napi_value argv[2] = {nullptr};
    napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);

    // 获取ArkTS传递的UIAbilityContext对象
    napi_value contextObj = argv[0];
    void* contextPtr = nullptr;
    napi_ref tmp = nullptr;
    // 创建强引用，引用计数+1，防止ArkTS垃圾回收把这个Context回收掉
    napi_create_reference(env, contextObj, 1, &tmp);
    // 把ArkTS对象解包为C++指针
    napi_status status = napi_unwrap(env, contextObj, &contextPtr);
    if (status != napi_ok || contextPtr == nullptr) {
        // 错误处理
        napi_throw_error(env, nullptr, "Failed to unwrap context");
        return nullptr;
    }
    // 记录contextPtr，后续使用
    // ...
    return nullptr;
}

EXTERN_C_START
static napi_value Init(napi_env env, napi_value exports)
{
    napi_property_descriptor desc[] = {
        // ...
        {"receiveContext", nullptr, ReceiveContext, nullptr, nullptr, nullptr, napi_default, nullptr},
    };
    napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
    return exports;
}
EXTERN_C_END
```

### 实现客户端OE对象和OE Extension交互

1. 启动OE Extension：启动OE Extension组件。
2. 查询OE Extension组件能力。
3. 编辑文档：通知OE服务端启动UIAbility编辑文档。
4. 查询OE文档编辑状态。
5. 获取OE文档快照。

```
static void HandleProxy(ContentEmbed_ExtensionProxy* proxy)
{
    ContentEmbed_ErrorCode errCode = CE_ERR_OK;
    // 启动OE Extension组件
    errCode = OH_ContentEmbed_Proxy_StartWork(proxy);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_StartWork failed, errCode: %{public}d.", errCode);
        return;
    }
    uint32_t bitmask = 0;
    // 查询OE Extension组件能力
    errCode = OH_ContentEmbed_Proxy_GetCapability(proxy, &bitmask);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_GetCapability failed, errCode: %{public}d.", errCode);
        return;
    }
    if ((bitmask & CE_CAPABILITY_SUPPORT_DO_EDIT) != 0) {
        // 服务端支持编辑能力时，通知OE服务端编辑OE文档
        errCode = OH_ContentEmbed_Proxy_DoEdit(proxy);
        if (errCode != CE_ERR_OK) {
            OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_DoEdit failed, errCode: %{public}d.", errCode);
            return;
        }
    }
    // 主动查询OE文档的编辑状态
    bool isEditing = false;
    bool isModified = false;
    // 查询被嵌入文档编辑状态
    errCode = OH_ContentEmbed_Proxy_GetEditStatus(proxy, &isEditing, &isModified);
    if (errCode != CE_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "OH_ContentEmbed_Proxy_GetEditStatus failed, errCode: %{public}d.", errCode);
    }
    if ((bitmask & CE_CAPABILITY_SUPPORT_SNAPSHOT) != 0) {
        // 服务端支持获取OE快照能力时，从OE服务端获取OE文档快照
        OH_PixelmapNative* pixelMap = nullptr;
        // 获取OE文档快照
        errCode = OH_ContentEmbed_Proxy_GetSnapshot(proxy, &pixelMap);
        if (errCode == CE_ERR_OK && pixelMap != nullptr) {
            OH_PixelmapNative_Release(pixelMap);
        }
    }
    // 当proxy不需要和服务端交互时
    OH_ContentEmbed_Proxy_StopWork(proxy);
}
```
