---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appgallery-productview-removeshortcut
title: 删除应用内快捷方式
breadcrumb: 指南 > 应用服务 > AppGallery Kit（应用市场服务） > 应用市场推荐 > 应用内快捷方式 > 删除应用内快捷方式
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:24+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:0803a5174ff0a89404f7885026b4abb677d820e349f6992998de9ef152bee0ae
---

**说明** 

6.1.1(24)版本开始，新增删除桌面快捷方式接口，支持用户删除桌面快捷方式。

## 场景介绍

当应用的桌面快捷方式功能发生变化或者用户希望删除不再使用的桌面快捷方式时，用户可以通过调用[removePinShortcut](../harmonyos-references/store-productviewmanager.md#productviewmanagerremovepinshortcut)接口删除当前应用的桌面快捷方式。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/tsumevF6R86DDVh72i4a2g/zh-cn_image_0000002812585892.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=76A0D333CDCD3672BDF88A8C311B679A25AC2A13A0D1DFAB1D1069B9D5EFC11D)

1. 用户需要删除桌面快捷方式。
2. 应用调用[removePinShortcut](../harmonyos-references/store-productviewmanager.md#productviewmanagerremovepinshortcut)接口删除快捷方式。
3. AppGallery Kit向应用弹出快捷方式删除确认框。
4. 用户确认是否删除快捷方式。

## 约束与限制

* 应用市场推荐服务不支持模拟器，请使用真机调试。在模拟器中使用该服务将会提示：无法获取内容，请点击屏幕重试。
* 应用市场推荐服务支持Phone、Tablet、PC/2in1设备。从6.0.2(22)版本开始，新增支持TV设备；并且从API版本26.0.1开始，新增支持Car设备。

## 接口说明

详细接口说明可参考[接口文档](../harmonyos-references/store-productviewmanager.md)。

| 接口名 | 描述 |
| --- | --- |
| [removePinShortcut](../harmonyos-references/store-productviewmanager.md#productviewmanagerremovepinshortcut)(context: [common.UIAbilityContext](../harmonyos-references/js-apis-inner-application-uiabilitycontext.md), shortcutId: string): Promise<void> | 删除桌面快捷方式。 |

## 开发准备

### （可选）静默删除桌面快捷方式开放能力申请

当应用已有自己的删除确认弹框并在弹框中提示用户删除桌面快捷方式时，开发者可以申请静默删除权限，实现在不显示系统确认弹框的情况下完成删除操作。

1. 登录AppGallery Connect，选择“开发与服务”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/oHzF779zRuei__2PR-mDKQ/zh-cn_image_0000002840745735.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D5AE60D2E818374BC4D75D486D421BF76153D324EF84C89124D983277B7F8E3)
2. 在项目列表中找到您的项目，并点击选择需申请静默删除桌面快捷方式能力的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/v-Pp_1xYRDSu1-0XgL6uOQ/zh-cn_image_0000002812745896.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=50080B488C27723B8AA9DEA78E15350BDABE2062ABDE277E4C240848F0F19ED5)
3. 在“开放能力管理”页面，点击静默删除桌面快捷方式对应的“申请”按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/ZZb_ixoLSROJvdIIbur6Yw/zh-cn_image_0000002840745739.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=A86AC6291CCF9C82001C13090B61F56BC933A2CC03303E9C1D55A3F03481C053)
4. 在“新建业务申请”窗口填写申请信息，然后点击“提交”。申请原因：必填，包括应用介绍、使用场景，不超过256个字符。上传附件：必填，提供应用的使用场景录屏，录屏中需要体现应用自己的弹框以及在弹框中显示提示用户删除桌面快捷方式，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/NpHasNFyRyCMlEjbR2zw8w/zh-cn_image_0000002840625751.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB98C4DE5DFDD38032CF5AA93C9D340BF27AC23F6E180C9C05365D5010F66A4)
5. 返回“开放能力管理”页面，原“申请”按钮变为“申请中”，1-3个工作日反馈申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/LkSNYpfHRyKD3p9vXU4uBA/zh-cn_image_0000002812585894.png?HW-CC-KV=V1&HW-CC-Date=20261225T000024Z&HW-CC-Expire=31536000000&HW-CC-Sign=F632A2C8AE69398062EDD4477F6637C4F5A44CAE9480C6552D5FCE0D3F915B69)
6. 申请审批通过后，互动中心会发送通知给您，同时“申请中”按钮会变为置灰显示的“申请”。
7. 能力申请通过后，勾选删除桌面快捷方式的能力开关，点击右上角“保存”。至此，您的应用已成功接入开放能力。

## 开发步骤

1. 导入productViewManager模块及相关公共模块。

   ```typescript
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { productViewManager } from '@kit.AppGalleryKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```
2. 调用[removePinShortcut](../harmonyos-references/store-productviewmanager.md#productviewmanagerremovepinshortcut)方法删除桌面快捷方式。

   ```typescript
   const REMOVE_TAG: string = 'removePinShortcut';

   @Entry
   @Component
   @Preview
   struct Index {
       scroller: Scroller = new Scroller();
       tid: string = '';

       build() {
           Scroll(this.scroller) {
               Column() {
                   // ...
                   Button('removePinShortcut')
                       .width('100%')
                       .onClick(() => {
                           try {
                               const uiContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
                               const shortcutId = 'xxx'; // 通过checkPinShortcutPermitted接口获取
                               productViewManager.removePinShortcut(uiContext, shortcutId)
                                   .then(() => {
                                       hilog.info(0x0001, REMOVE_TAG, `removePinShortcut success.`);
                                   }).catch((error: BusinessError) => {
                                   hilog.error(0x0001, REMOVE_TAG,
                                       `removePinShortcut error. code is ${error.code}, message is ${error.message}`);
                                   // ...
                               })
                           } catch (err) {
                               hilog.error(0x0001, REMOVE_TAG,
                                   `removePinShortcut failed, code is ${err.code}, message is ${err.message}`);
                               // ...
                           }
                       }).margin({ top: 4 })
               }.padding({ left: 4, right: 4 })
           }
       }
   }
   ```
