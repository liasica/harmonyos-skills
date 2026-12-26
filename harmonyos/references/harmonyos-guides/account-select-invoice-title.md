---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/account-select-invoice-title
title: 获取发票抬头
breadcrumb: 指南 > 应用服务 > Account Kit（华为账号服务） > 获取华为账号用户信息 > 获取发票抬头
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:48+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:1688099b3c9bfc3c3d93f1cc0020726e82a2852a5d27eee7ef87acd048586e25
---

## 场景介绍

当应用需要获取用户发票抬头时，可使用Account Kit提供的发票助手能力，打开发票抬头选择页面，帮助用户快速选择或管理发票抬头。以下对Account Kit提供的发票助手能力进行介绍，获取发票抬头功能还可使用场景化控件[选择发票抬头Button](scenario-fusion-button-invoice-title.md)进行实现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/Nn5Ysa27SxO1-GlRArXiXg/zh-cn_image_0000002815738824.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE52B2B234615E0E250EE5CEE69BA6D07AAB21F044B9B8AA10A7F8DF6D29305B "单击放大")

## 约束与限制

Wearable、TV设备暂不支持使用获取发票抬头功能。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/M7vtHLuVRD6GZXIsZ9cF_A/zh-cn_image_0000002815578854.png?HW-CC-KV=V1&HW-CC-Date=20261226T232848Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B170C59369C0C725B22889F8AB41C7FBFCAFDCABD3C8232FC7D6124F6623A71)

流程说明：

1. 用户需要使用发票抬头时，应用程序调用选择发票抬头API，打开华为账号发票抬头选择页。
2. 用户可以在发票抬头选择页选择已有发票抬头或者跳转到发票抬头管理页进行增加，点击确认后可将选择的发票抬头返回给应用。

## 接口说明

获取发票抬头关键接口如下表所示，具体API说明详见[API参考](../harmonyos-references/account-api-invoiceassistant.md)。

| 接口名 | 描述 |
| --- | --- |
| [selectInvoiceTitle](../harmonyos-references/account-api-invoiceassistant.md#selectinvoicetitle)(context: [common.Context](../harmonyos-references/js-apis-app-ability-common.md#context)): Promise<[InvoiceTitle](../harmonyos-references/account-api-invoiceassistant.md#invoicetitle)> | 调用该方法打开发票抬头选择页面，使用Promise异步回调返回选择的发票抬头。 |

**注意** 

上述接口需在页面或自定义组件生命周期内调用。

## 开发前提

在进行代码开发前，请确保已按照“开发准备”章节中的指导完成[配置签名和指纹](account-sign-fingerprints.md)、[配置Client ID](account-client-id.md)。此场景无需申请账号权限。

## 开发步骤

1. 导入[invoiceAssistant](../harmonyos-references/account-api-invoiceassistant.md)模块及相关公共模块。

   ```typescript
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { invoiceAssistant } from '@kit.AccountKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 调用[selectInvoiceTitle](../harmonyos-references/account-api-invoiceassistant.md#selectinvoicetitle)方法选择发票抬头页面。

   ```typescript
   try {
     if (canIUse('SystemCapability.HuaweiID.InvoiceAssistant')) {
       invoiceAssistant.selectInvoiceTitle(context).then((data: invoiceAssistant.InvoiceTitle) => {
         // ...
       }).catch((error: BusinessError) => {
         hilog.error(domainId, logTag,
           `Failed to selectInvoiceTitle. BusinessError errCode: ${error.code}, errMessage: ${error.message}`);
       });
     } else {
       hilog.error(domainId, logTag, 'The API is not supported on this device.');
     }
   } catch (error) {
     hilog.error(domainId, logTag,
       `Failed to selectInvoiceTitle. errCode: ${error.code}, errMessage: ${error.message}`);
   }
   ```
