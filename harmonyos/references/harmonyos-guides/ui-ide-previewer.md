---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-ide-previewer
title: UI预览
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发调试调优 > UI预览
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:23+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:7c93b699e1f981a1dc8d0863158ab1b50dacf76779eb9827e665277d72cab663
---

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1BmYSAm8Qb2paX95nFpbXg/zh-cn_image_0000002838523827.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B4B775683C2F3256F72476329D66DDFD75A895919A23885AF8ABA968E5AA47F)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/-v2Dsk7lTjSG5-b39MDXOQ/zh-cn_image_0000002810523926.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=45F4151F997A28FA6E6611F265555CC86ABAF9A4F6CF5E86FCCC7D8114377AD9)表示组件预览。

**说明** 

操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Y0Rh-8tyTZOWYVpkE5WYDQ/zh-cn_image_0000002838483859.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A04858CA5E3317315DB939A83DCA89EB873725ECA7B8B00BA8A043643294FE)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](arkts-create-custom-components.md#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。
* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。
* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/2KgKHeLxSj6mHFzHcB5DWw/zh-cn_image_0000002810363932.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=570826CFA7E025CD8F005B61DDA59C8591CF4FFF2364E459280CA8CFB0C8A92D)即可。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/1eIFiU-8QlyKN-aw822PhQ/zh-cn_image_0000002838523829.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=958F53AA4828B8D59E688AD8F47E1F998D57CAE2506C052A2A55A22CF1F96B21)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ImzAcJ7nRGaVEnw5g8-IGw/zh-cn_image_0000002810523928.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=8964A801FE44226FB3D751F144258925988E5D5C46AAF1073E1F5A64A097D2D1)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。
3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。
4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/2rrbZLIdRe6Auvo9PaeMog/zh-cn_image_0000002838483861.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=84B9BAAD4C9D2D93BBDAED9BFBAF0234440D1A9902B701FF6ADA3593C04BD415)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](../harmonyos-references/ts-universal-component-previewer.md#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/RQM4tr9nT6uYzRK2G_w4cw/zh-cn_image_0000002810523926.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C77AA64845A2D4D6575A58E70D3B24C012AEEA00D54FB6945E90220490ED09)，切换到组件预览。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/TT7mNSbOSqGURKGY9bbjCw/zh-cn_image_0000002810363934.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=C380AFF97B12C709FC8CC263DA68CE8AD23330C7F8790A16D39376A373A34494)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/bhI--H4cQFOz01Se0tEBjA/zh-cn_image_0000002838523831.png?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=06DEF1A7BE5360A571848025E38B7235AD0EA3AE9373DA4A3A959FADF819F587)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ZG5PZZcqQoez3STeMN92WQ/zh-cn_image_0000002810523930.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232722Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4F86D02D47FD28EFC3084257494EACB192760764BCA573ADCAA6FC88C1C7249)
