---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-ide-previewer
title: UI预览
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发调试调优 > UI预览
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:25+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:df9a20cb0d5a95cd9cbe994b71b28543e23d5113b07f8bff87f114a143d41e78
---

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/Ib20BerWQnaqkgNNGnbHjA/zh-cn_image_0000002798151700.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E476E36CE8494406E65ADE2C1BE19D0A935FD48A91413404A992A33ABB62A5)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/4Kbebm0gSpuGVxYfKvLQOA/zh-cn_image_0000002797991772.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0DBF78108C42BDB23C7A07EAE1AD1A93ABC97CFD103874FACD027DE300BD7F)表示组件预览。

**说明** 

操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/YdNcP3gOQxq1dk55kaBWhQ/zh-cn_image_0000002826631641.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C045EA89DCEA9A9313F2474CB1675FEC348DF3EDB8904BF6EC1362A5F108B4)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](arkts-create-custom-components.md#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。
* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。
* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/DUmTfV6BTuiRdwr-EwXl2g/zh-cn_image_0000002826511703.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=C19AEA65D6EF8C2B631D26A3BC9B2AFE0C3325BFB287781779BF08B3F21F4ED8)即可。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/SxaAELIwTy-xgULBDqJWoQ/zh-cn_image_0000002798151702.gif?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E9357BF9353994CF4B3BB89A818AFDD084A0144E9F0FC895CCCCF2F4A23A6D7)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/8M2bEahsSfm_kXw9dHJLaQ/zh-cn_image_0000002797991774.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=4039DBF8A33FD60D87E0DBB1C510199D478785BE4921F56AC4D686B9090E66EC)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。
3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。
4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/S76mpKuQS2eAWtwDEp9dNA/zh-cn_image_0000002826631643.gif?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AB023C0531A710EB0015AAA9732113C1920A735C60B8FE0AF4A0728280AAABD)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](../harmonyos-references/ts-universal-component-previewer.md#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/GRJGk1HXR6S4R-IcKtP8Hw/zh-cn_image_0000002797991772.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BA37D16265085E29218972900E3F65E26271CC2639676252B4FE178B9A6EF06)，切换到组件预览。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/e86G73K7RNKFUlZZk5-ewg/zh-cn_image_0000002826511705.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD4E92D03900C55AB3554E97A7BEBE441DAB1FC6E7F9E4CDD35159D8326F55D)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/RmdqMT_fSLunmmnUsPDktg/zh-cn_image_0000002798151704.png?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBA17DB0D2D6027D9BA813C8764B18C1AC8898ACCC726E84CD12B5BC298A8F77)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/FuqelCykQ0aYsHS5X7k3CA/zh-cn_image_0000002797991776.gif?HW-CC-KV=V1&HW-CC-Date=20261201T091924Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D587EFB51E09D019A1C12A86974F692B150BB32255F464B432DCAC241232D4E)
