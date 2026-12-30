---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkwebresponse-api-not-paired
title: ArkWebResponse API Not Paired
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码检查 > Code Scanner代码检查规则 > CPP代码检查规则 > ArkWebResponse API Not Paired
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:34+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:e50714d1a7f983011f578dda02f0be7d66330d333f1d8ec405ce4e8e0f339640
---

使用OH\_ArkWeb\_CreateResponse()创建的ArkWeb响应对象，使用完毕后，需及时调用OH\_ArkWeb\_DestroyResponse()进行销毁，避免响应对象无法回收，造成内存泄漏。

## 规则配置

```json
// rules.json

{
  "rules": {
     "cpp": {
       "ResourceLeak": [
         {
           "ruleId": "ArkWebResponse API Not Paired",
           "severity": "error",
           "skip": false
         }
       ]
     }
   }
}
```

## 正例

```c
// 正例代码

#include "web/arkweb_scheme_handler.h"
void CreateResponseWithDestroy()
{
    ArkWeb_Response *response;
    // 创建 ArkWeb 响应
    OH_ArkWeb_CreateResponse(&response);
    
    if (response == nullptr) {
        return;
    }
    
    // 设置响应内容...
    
    // 正确销毁响应对象
    OH_ArkWeb_DestroyResponse(response);
}
```

## 反例

```c
// 反例代码

#include "web/arkweb_scheme_handler.h"
void CreateResponseWithoutDestroy()
{
    ArkWeb_Response *response;
    // 创建 ArkWeb 响应
    OH_ArkWeb_CreateResponse(&response);
    
    if (response == nullptr) {
        return;
    }
    
    // 使用 response...
    
    // 未销毁 - 内存泄漏！
}
```

Code Scanner代码检查规则的配置指导请参考[1.6.3 代码检查工具（codescanner）](ide-command-line-codescanner.md)。
