---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-ide-previewer
title: UI预览
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发调试调优 > UI预览
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:09+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:269757bc735aa34203a2cb606a028def0d6093e78c92a19b18cf20e09465bd3d
---

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/PYXLVB5SQg2tr6KcJXwctQ/zh-cn_image_0000002805985450.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC4E31030BA12869462E5F73B3AF7F31EE1DC52D2E6418CD8B6FA5B34D04AC74)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/xbxUhaDSQCC7V07YUTpbMA/zh-cn_image_0000002834465137.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D3E2BFCF409F001A3ADB71637B6B38DE3D2AAED7528A520306693057AE489D)表示组件预览。

**说明** 

操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/A-p_B5rTSFiNQ2I6tzC1Kw/zh-cn_image_0000002806145388.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7CCEE807E8D2C1A0E2474F5F550863C77A0E32DB9912797E37CA2B76DDDB0D6)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](arkts-create-custom-components.md#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。
* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。
* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/a3yYZ7ZfTiGXdLPRVVH9aA/zh-cn_image_0000002834385145.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=264850BEE8FC2C0D4CB36573E77D331C4C5A585A4C8C5F037F29C833680CFF81)即可。

**注意** 

部分应用场景不支持极速预览：

* 不显示的组件。
* 新增或删除组件。
* 包含private变量或无类型的controller的组件。
* 使用了[@Builder](arkts-builder.md)、[@Style](arkts-style.md)、[@Extend](arkts-extend.md)等装饰器的组件。
* 修改使用import导入外部组件/模块的组件。
* 修改状态变量。

效果如图2所示：

**图2** 极速预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xVAO6WM6TLSur2gwphz6Ng/zh-cn_image_0000002805985452.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AB2C4B1C84FFD705E5683DF9495B36750B796495F35D9CB58DD624FF522AD2E)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/139d6VVzRdGyXNtdTYOW3g/zh-cn_image_0000002834465139.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=E337898A60C4B0A9DA49C909B75A84F4C9450FEA3F8933E0C77AFBD3F4E03D12)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。
3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。
4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/VXudjBprTKiMwVbGRKnvpQ/zh-cn_image_0000002806145390.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=C45B21D8952B92E771BE7F0C601CC0E9E34DF3992E80EB4BAED46C95223746F3)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](../harmonyos-references/ts-universal-component-previewer.md#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/6RSn2RL8Q8WL55Xja3DVDg/zh-cn_image_0000002834465137.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF04DF3F7340AAB70B656E60522ECCEED7DD9C338C7377EC6AFF758CD22AD56)，切换到组件预览。
* 当组件仅被@Preview装饰时，点击右侧侧边栏的Previewer按钮，则默认为组件预览。

组件预览时，使用@Preview装饰器的默认属性（请参考[PreviewParams](../harmonyos-references/ts-universal-component-previewer.md#previewparams9)）进行效果显示。可以通过设置@Preview的参数，指定预览设备的相关属性，包括设备类型、屏幕形状等。

@Preview的使用参考如下示例：

```ts
@Entry
@Preview
@Component
struct ComponentPreviewOne {
  build() {
    Column() {
      Text('this is component previewer One')
        .height(80)
        .fontSize(30)
      // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件
      Image($r('app.media.startIcon'))
        .height(300)
        .width(300)
    }
  }
}

@Preview
@Component
struct ComponentPreviewTwo {
  build() {
    Column() {
      Text('this is component previewer Two')
        .height(80)
        .fontSize(30)
        .fontColor(Color.Pink)
      // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件
      Image($r('app.media.startIcon'))
        .height(300)
        .width(300)
    }
  }
}
```

效果如图4所示：

**图4** 组件预览效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/GPG22kyTT0S47eLqEcuctQ/zh-cn_image_0000002834385147.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=60FE193FF9337DAE67822B9829EA7B8572E6FB7CEA5502E1D6E7862F15A7CB28)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/C31C-As8SbWnTXstavtwtg/zh-cn_image_0000002805985454.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9CCDDAA7A511485D4619BE9CA33ABD90423623CE46CD9FB34E7BFAA002B870D)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/6-Lk7xktQnipPpAD3jBkUQ/zh-cn_image_0000002834465141.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB308697BDCED054344C54C0634AAC9DC01563271A3BCB3F0F38F5364F49D326)
