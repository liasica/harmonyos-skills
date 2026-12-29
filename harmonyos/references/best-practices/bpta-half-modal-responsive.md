---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-half-modal-responsive
title: 弹窗的响应式变化
breadcrumb: 最佳实践 > 一次开发，多端部署 > 多设备界面开发 > 弹窗的响应式变化
category: best-practices
scraped_at: 2026-12-29T10:56:50+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:94f2dab2ffde32d392e072ec79d7c2d746a85780a023164487a50c399fe0005d
---

## 概述

弹窗是一种覆盖在当前页面上方、用于展示信息或接收用户操作的界面形式。ArkUI提供多种弹窗能力，开发者可根据业务场景灵活选择，详见[自定义弹窗选型与开发](../doccenter-capabilities/custom-dialog-select-develop.md)。弹窗的主要分类如下：

| 弹窗名称 | 应用场景 |
| --- | --- |
| 弹出框（Dialog） | 展示用户当前需要或必须关注的信息或操作，例如二次退出应用 |
| 菜单（Menu/openMenu） | 为用户提供可执行的操作，例如长按图标展示操作选项 |
| 气泡提示（Popup/openPopup） | 为用户提供提示信息，例如单击问号图标弹出帮助提示 |
| 绑定模态页面（bindContentCover/bindSheet） | 以新界面覆盖旧界面且旧界面不消失的转场方式，例如单击缩略图查看大图 |
| 即时反馈（Toast） | 在小窗口中提供当前操作的简单反馈，例如提示文件保存成功 |
| 设置浮层（OverlayManager） | 完全自定义内容、行为、样式的浮层展示，例如音乐、语音播放悬浮球或胶囊 |

其中，弹出框（Dialog）、菜单（Menu）、气泡提示（Popup）等弹窗在不同设备上的默认样式保持一致。半模态弹窗通过[bindSheet](../doccenter-references/api/ts-universal-attributes-sheet-transition.md#bindsheet)实现，具有preferType参数，能够跟随窗口宽度自动切换弹窗样式。因此，针对需适配跨设备样式差异的弹窗场景，更推荐采用半模态弹窗进行响应式变化。

本文将介绍半模态弹窗如何随横向断点进行响应式变化，覆盖以下两个典型场景：

* [购物场景](bpta-half-modal-responsive.md#购物场景)
* [日历场景](bpta-half-modal-responsive.md#日历场景)

## 实现原理

半模态弹窗通过preferType参数配置弹窗样式，取值与弹窗样式对应关系如下：

| 取值 | 弹窗样式 |
| --- | --- |
| SheetType.BOTTOM | 底部弹窗 |
| SheetType.CENTER | 居中弹窗 |
| SheetType.POPUP | 跟手弹窗,弹窗面板不支持跟手滑动，下滑面板不关闭 |
| SheetType.SIDE | 侧边弹窗 |
| SheetType.CONTENT\_COVER | 全屏弹窗 |

表格中的SheetType.POPUP是半模态弹窗的跟手弹窗，与概述中的"气泡提示（Popup/openPopup）"组件仅名称相似，二者概念不同。

未设置preferType时，半模态弹窗在不同断点下的默认样式如下：

| 横向断点 | 默认弹窗样式 |
| --- | --- |
| sm（320vp-600vp） | 底部弹窗 |
| md（600vp-840vp） | 居中弹窗 |
| lg（840vp-1440vp） | 跟手弹窗 |
| xl（1440vp及以上） | 跟手弹窗 |

开发者可以根据业务需要，将preferType与横向断点关联，为不同断点设置不同的弹窗样式，实现弹窗的响应式变化。

对于md及以上的横向断点，当需要用户聚焦弹窗内容、专注完成当前操作时，推荐使用居中弹窗。例如，[购物场景](bpta-half-modal-responsive.md#购物场景)中单击【加入购物车】按钮进行加购，在md及以上横向断点采用居中弹窗。

当单击按钮拉起弹窗，需让用户感知弹窗与该按钮的对应关系时，可选用跟手弹窗。例如，[日历场景](bpta-half-modal-responsive.md#日历场景)中单击【+】按钮新建日程，在md及以上横向断点采用跟手弹窗。

## 购物场景

### 场景描述

购物场景中，用户浏览商品详情后，单击底部的【加入购物车】按钮拉起加购半模态弹窗。在横向断点为sm的窗口上，加购弹窗以**底部弹窗**样式呈现，自下而上滑出。在横向断点为md及以上的窗口上，同样的加购弹窗以**居中弹窗**样式呈现，如下表所示：

<table>

<tr>横向断点smmdlgxl

<tr>弹窗样式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/LXyx8RPQTkGaXTszHRbOYA/en-us_image_0000003600081628.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=B371E41E178820B61385DBB9C85B07141B79834ACAABBB68D296DF417DF937FA "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/Dt6qTf5FTGKQFLdeOHp0Ig/en-us_image_0000003600141575.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF24B0C246F7F4F590A5E8235E721C631154D42F051B82E7CBF82EFBB9A66A64 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/SYn6cahjTsGqp-SeVb34cw/en-us_image_0000003600201117.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD607FD4DCBCE38B691611A73055EA7DD21167596A27D8F45D134109A6EFC47 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/WdEB0ajpRPixxN3nEFHD5Q/en-us_image_0000003600081629.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=818A31CAC7DBE331E65D3705E416AE60D889617BD08D17D5DE46228B31A0F3AE "Click to enlarge")

### 开发步骤

加购弹窗通过bindSheet()绑定，弹窗样式由横向断点决定。options中的preferType使用三元表达式按断点自动切换。

* 横向断点为sm时，preferType取SheetType.BOTTOM，弹窗以**底部弹窗**样式自下而上滑出。
* 横向断点为md及以上时，preferType取SheetType.CENTER，弹窗以**居中弹窗**样式呈现。

代码如下所示：

```typescript
.bindSheet($$this.isShowSheet, this.sheetBuilder(), {
  // ...
  preferType: this.breakpoint.widthBreakpoint <= WidthBreakpoint.WIDTH_SM ?
    SheetType.BOTTOM : SheetType.CENTER,
  // ...
})
```

## 日历场景

### 场景描述

日历场景中，用户单击右上角的【+】按钮，打开新建日程半模态弹窗。在横向断点为sm的窗口上，新建日程弹窗以**底部弹窗**样式呈现。在横向断点为md及以上的窗口上，弹窗以**跟手弹窗**样式呈现，锚定在【+】按钮下方。如下表所示：

<table>

<tr>横向断点smmdlgxl

<tr>弹窗样式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/KMqESH68Q1yj2LuDjQhwMw/en-us_image_0000003600141576.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=25BB5E9413F41BD6F562306F3492957D3ABD9EBF3D7BB57A9F77623A8C4A58B5 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/RHwILoBMSRa4sbrQzs5ExA/en-us_image_0000003600201118.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7D05241721B8FA8759B7758D6D9BFE30D7B28588EAAA7B8B3265CAB159F07E5 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/CVWVcTlQTTSXIKOAZCf3Rg/en-us_image_0000003600081630.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB1B030544945FB2D4E9A501644FF5FE32084FAE859BB04709FC15814BC4A1C5 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/kcXUzwK9QWma2xhF9CPhOw/en-us_image_0000003600141577.png?HW-CC-KV=V1&HW-CC-Date=20261229T025650Z&HW-CC-Expire=31536000000&HW-CC-Sign=B700D4B6ABF513132F978613152B8EF7AC866E9FD46EEAF95B0DBE8B15725A1E "Click to enlarge")

### 开发步骤

新建日程弹窗通过半模态弹窗bindSheet()实现，弹窗样式由横向断点决定。options中的preferType使用三元表达式按断点自动切换。

* 横向断点为sm时，preferType取SheetType.BOTTOM，弹窗以**底部弹窗**样式自下而上滑出。
* 横向断点为md及以上时，preferType取SheetType.POPUP，弹窗以**跟手弹窗**样式呈现。使用跟手弹窗时，默认允许与其下层页面进行交互。若要阻断弹窗外部的单击交互，使用户专注于弹窗内容，需显式设置enableOutsideInteractive字段为false。

代码如下所示：

```typescript
.bindSheet($$this.isShowSheet, this.sheetBuilder(), {
  // ...
  preferType: this.breakpoint.widthBreakpoint <= WidthBreakpoint.WIDTH_SM ?
    SheetType.BOTTOM : SheetType.POPUP,
  // ...
  enableOutsideInteractive: false,
  // ...
})
```

## 示例代码

[实现半模态弹窗的响应式变化](https://gitcode.com/HarmonyOS_Samples/ResponsiveModal)
