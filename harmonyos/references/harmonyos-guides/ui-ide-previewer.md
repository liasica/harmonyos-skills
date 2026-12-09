---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-ide-previewer
title: UI预览
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发调试调优 > UI预览
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:39+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:57776eeef8c86dcf189568b7041c7ee2b99846a51d735ac815e3b454c3c019f0
---

DevEco Studio为开发者提供了UI预览功能，方便查看UI效果并随时调整页面布局。预览支持页面预览和组件预览。图1中左侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/B1SD0OH9Qp6JyQre-OuDMg/zh-cn_image_0000002801307120.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8EBA5FEE56BCDE5CCB67A732FEA7D2344C67FEFB988E07F6BA21AA45DB7A60A)表示页面预览，右侧图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/kpS9M8Q4Tnqk-XBszTDtfg/zh-cn_image_0000002801147174.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE406B699518A7A8CF432181B6A69AA0A9FFB4D212C41E2EB7540E22A470554)表示组件预览。

**说明** 

操作系统和真机设备的差异可能导致预览效果与真机效果不同。预览效果仅作参考，实际效果以真机为准。

**图1** 预览图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/vqhwrwE-QcS_aOaY8I4VZQ/zh-cn_image_0000002829707033.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=36A0718342836C3122CCEC49CB280F4D69877148C8990AE73B184B96FF23FE04)

## 页面预览

ArkTS应用/元服务均支持页面预览。页面预览通过在工程的ets文件中，给自定义组件添加[@Entry](arkts-create-custom-components.md#entry)装饰器，即可以查看当前UI页面效果。

* 启动方式：选中需要预览的ets页面，点击右侧侧边栏的Previewer按钮，启动页面预览。
* 热加载：在启动页面预览的前提下，添加、删除或修改UI组件后，通过Ctrl+S保存，预览器会同步刷新预览效果，无需重新启动预览。
* 路由能力：支持通过路由能力进行页面切换查看其他页面预览效果。

在页面预览的基础上，提供了极速预览和Inspector双向预览两种特性。下面将详细说明这两种特性。

### 极速预览

支持在修改组件的属性时，无需使用Ctrl+S进行保存，可以直接观察到修改后的预览效果。极速预览默认开启，若需关闭，点击预览器右上角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/w-KZVnrHTGGNp68WJDFMGw/zh-cn_image_0000002829746973.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=63DF4338E04783D20F22940BF5359A52BC41762A42863D58363B1631225FAAE6)即可。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/oyQ8jrThR7GaR_SpPc3dKg/zh-cn_image_0000002801307122.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A6A00E5766345ECA0A1A70A071B87FED17EC3C1B3471B5BD988A971FFD43737)

### Inspector双向预览

支持ets文件与预览器的双向预览。使用时，点击预览器界面图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/04V6udj0T4GEcGLhA_s-YQ/zh-cn_image_0000002801147176.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=4180A91A89E560DD297B07CE493D8398120108CBE651CFB7C2623A457B7A2E0A)开启双向预览功能。

开启双向预览功能后，支持代码编辑器、UI界面和组件树之间的联动：

1. 选中预览器界面中的组件，组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
2. 选中布局文件中的代码块，预览器界面将高亮显示，组件树上的组件节点将呈现被选中的状态。
3. 选中组件树中的组件，对应的代码块和预览器界面将高亮显示。
4. 在预览界面，通过组件的属性面板修改可修改的属性或样式。预览界面的修改会自动同步到代码编辑器中，并实时刷新预览器界面。代码编辑器中的源码修改也会实时刷新预览器界面，并更新组件树信息及组件属性。

效果如图3所示：

**图3** Inspector双向预览演示图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/0D56-ooFTfqdPknwQ6QddA/zh-cn_image_0000002829707035.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=E675F11311D21A85A4A9D93057FC10191591597231FC852F0CA220A70CDC97D3)

## 组件预览

ArkTS应用/元服务支持组件预览功能。组件预览通过在自定义组件前添加[@Preview装饰器](../harmonyos-references/ts-universal-component-previewer.md#preview装饰器)装饰器实现。在单个源文件中，最多可以使用10个@Preview装饰自定义组件。启动方式：

* 当组件被@Entry和@Preview装饰时，点击右侧侧边栏的Previewer按钮，启动页面预览，页面加载成功后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/y7CUGQuXRma2pRwEqnaEZg/zh-cn_image_0000002801147174.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A61E7FD543558AF98C11757A8899038641313645CF297686413CBD6FF009C74)，切换到组件预览。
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/h-bJ_iPSRFKa-vy3xkkY3Q/zh-cn_image_0000002829746975.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE930D965D30C356C004692BF13AF787039EB3D452444C10836EE28FC288EF7E)

## 动态修改分辨率

同一个应用/元服务可以运行在多个设备上，因不同设备的屏幕分辨率、形状、大小等不同，开发者需要在不同的设备上查看应用/元服务的UI布局和交互效果。预览支持动态修改分辨率，方便开发者随时查看不同设备上的页面显示效果。启动方式：启动页面预览后，点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Ls8sWbgmQDegcweNqVKDYA/zh-cn_image_0000002801307124.png?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A04A35DC3A8A4AD620146D441788E77DC1F50FC2C9222924EA8A3C35E4080AA)，即可拖动页面选中框动态修改当前设备的屏幕大小。

效果如图5所示：

**图5** 动态修改分辨率效果图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/eDr4jorAS9CUaGwmPbWnzg/zh-cn_image_0000002801147178.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043739Z&HW-CC-Expire=31536000000&HW-CC-Sign=27941647EEBA1A7B582899757BA419934C37CAE1C1E978455CF32792659B3325)
