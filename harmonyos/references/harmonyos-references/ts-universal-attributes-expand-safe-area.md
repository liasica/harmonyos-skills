---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-expand-safe-area
title: 安全区域
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > ArkTS组件 > 通用属性 > 布局与边框 > 安全区域
category: harmonyos-references
scraped_at: 2026-12-25T08:02:11+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:06e5548eb198e2b27d51167504823b30b3e46b58100128116457ae2b8dc60f51
---

安全区域是指页面的显示区域，默认情况下开发者开发的界面都布局在安全区域内，不与系统设置的避让区（如状态栏、导航栏）重叠。提供属性方法允许开发者设置组件绘制内容突破安全区域限制：

* 通过[expandSafeArea](ts-universal-attributes-expand-safe-area.md#expandsafearea)属性支持组件在不改变布局情况下扩展其绘制区域至安全区外。
* 通过设置[setKeyboardAvoidMode](ts-universal-attributes-expand-safe-area.md#setkeyboardavoidmode11)来配置虚拟键盘弹出时页面的避让模式。
* 通过[ignoreLayoutSafeArea](ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)属性扩展组件布局时的安全区域，组件布局位置及大小可能改变。

页面中有标题栏等文字不希望和避让区重叠时，建议对组件设置expandSafeArea属性实现沉浸式效果，也可直接通过窗口接口[setWindowLayoutFullScreen](arkts-apis-window-window.md#setwindowlayoutfullscreen9)实现全屏沉浸式效果。

从API version 12开始，可在module.json5中添加以下配置项，摄像头挖孔区域会视为避让区，实现页面默认避让挖孔：

```json5
{
  "module": {
    // 其他配置项省略
    "metadata": [
      {
        "name": "avoid_cutout",
        "value": "true"
      }
    ]
  }
}
```

**说明** 

* 从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
* 本模块接口仅可在Stage模型下使用。
* 摄像头挖孔区域不属于避让区，页面默认不避让挖孔。

## expandSafeArea

expandSafeArea(types?: Array<SafeAreaType>, edges?: Array<SafeAreaEdge>): T

控制组件扩展其安全区域，实现沉浸式效果。

**说明** 

* 设置expandSafeArea属性进行组件绘制扩展时，建议组件尺寸不要设置固定宽高（百分比除外）。若设置固定宽高或'auto'，则扩展安全区域的方向只支持向上（SafeAreaEdge.TOP）和向起始方向（SafeAreaEdge.START，LTR模式下表示左侧，RTL模式下表示右侧）扩展，且扩展后的组件尺寸保持不变。
* 安全区域不会限制内部组件的布局和大小，不会裁剪内部组件。
* 当父容器为滚动容器时，组件设置expandSafeArea属性后，自身不会延伸，但仍可触发其子节点中设置了expandSafeArea的延伸范围更新。
* 设置expandSafeArea()时，不传参，走默认值处理；设置expandSafeArea([],[])时，相当于入参是空数组，此时expandSafeArea属性设置无效。
* 组件设置expandSafeArea生效的条件为：

  1. type为SafeAreaType.KEYBOARD时默认生效，表现为组件不避让键盘。
  2. 设置其他type时，仅当组件边界与安全区域重合，组件才能延伸到安全区域下。例如：设备顶部状态栏高度为100，组件在屏幕中的绝对位置需要为0 <= y <= 100。
* 组件延伸到避让区时，在避让区的事件如点击事件等可能会被系统拦截，优先给状态栏等系统组件响应。
* 滚动类容器内的组件不建议设置expandSafeArea属性。如果设置，需要按照组件嵌套关系，将当前节点到滚动类祖先容器间的所有直接节点设置expandSafeArea属性，否则expandSafeArea属性在滚动后可能会失效。写法参考[示例7](ts-universal-attributes-expand-safe-area.md#示例7滚动类容器扩展安全区)。
* expandSafeArea属性仅作用于当前组件，不会向父组件或子组件传递，因此开发者需为所有相关组件单独配置该属性。
* 同时设置expandSafeArea和position属性时，position属性会优先生效，expandSafeArea属性会后生效。对于未设置position、offset等绘制属性的组件，如果其边界未与避让区重叠，设置expandSafeArea属性将不生效，如弹窗和半模态组件。
* 对于expandSafeArea属性无法生效的场景，若要将组件部署在避让区，需要手动调整组件的坐标。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| types | Array <[SafeAreaType](ts-universal-attributes-expand-safe-area.md#safeareatype)> | 否 | 配置扩展安全区域的类型。默认值包含SafeAreaType.CUTOUT，但未添加[Metadata](js-apis-bundlemanager-metadata.md)配置项时，页面不避让挖孔，CUTOUT类型不生效。  默认值：[SafeAreaType.SYSTEM, SafeAreaType.CUTOUT, SafeAreaType.KEYBOARD]  非法值：按默认值处理。 |
| edges | Array<[SafeAreaEdge](ts-universal-attributes-expand-safe-area.md#safeareaedge)> | 否 | 配置扩展安全区域的边缘，默认扩展至所有避让区域。  默认值：[SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM, SafeAreaEdge.START, SafeAreaEdge.END]。  非法值：按默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## SafeAreaType

扩展安全区域的枚举类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SYSTEM | 0 | 系统默认非安全区域，包括状态栏、导航栏。 |
| CUTOUT | 1 | 设备的非安全区域，例如刘海屏或挖孔屏区域。未添加Metadata配置项时，CUTOUT类型不生效。 |
| KEYBOARD | 2 | 软键盘区域。 |

## SafeAreaEdge

扩展安全区域的边缘。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TOP | 0 | 上方区域。 |
| BOTTOM | 1 | 下方区域。 |
| START | 2 | 前部区域。 |
| END | 3 | 尾部区域。 |

## setKeyboardAvoidMode11+

setKeyboardAvoidMode(value: KeyboardAvoidMode): void

设置虚拟键盘抬起时页面的避让模式。支持OFFSET（上抬）、RESIZE（压缩）和NONE（不避让）三种模式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [KeyboardAvoidMode](arkts-apis-uicontext-e.md#keyboardavoidmode11) | 是 | 虚拟键盘抬起时页面的避让模式。可选值：OFFSET（上抬）、RESIZE（压缩）、NONE（不避让）。  默认值：KeyboardAvoidMode.OFFSET，键盘抬起时默认避让模式为上抬。  setKeyboardAvoidMode传入异常值时，该属性设置不生效。 |

**说明** 

KeyboardAvoidMode.RESIZE模式会压缩页面大小，页面中设置百分比宽高的组件会跟随页面压缩，而直接设置宽高的组件会按设置的固定大小布局。设置KeyboardAvoidMode的RESIZE模式时，expandSafeArea([SafeAreaType.KEYBOARD],[SafeAreaEdge.BOTTOM])不生效。

KeyboardAvoidMode.NONE模式配置页面不避让键盘，页面会被抬起的键盘遮盖。

setKeyboardAvoidMode针对页面生效，对于弹窗类组件不生效，比如Dialog、Popup、Menu、BindSheet、BindContentCover、Toast、OverlayManager。弹窗类组件的避让模式可以参考[CustomDialogControllerOptions对象说明](ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)。

在性能敏感/高负载场景下，键盘和应用界面的动效可能不完全同步，导致动效过程中出现键盘与应用界面间露出间隙的现象，此时可以通过配置[expandSafeArea](ts-universal-attributes-expand-safe-area.md#expandsafearea)的方式使应用背景铺满屏幕，避免不良视觉效果。

## getKeyboardAvoidMode11+

getKeyboardAvoidMode(): KeyboardAvoidMode

获取虚拟键盘抬起时页面的避让模式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [KeyboardAvoidMode](arkts-apis-uicontext-e.md#keyboardavoidmode11) | 虚拟键盘抬起时的页面避让模式。 |

## ignoreLayoutSafeArea20+

ignoreLayoutSafeArea(types?: Array<LayoutSafeAreaType>, edges?: Array<LayoutSafeAreaEdge>): T

扩展组件布局时的安全区域，组件布局位置及大小可能改变，与expandSafeArea（仅扩展绘制区域，布局不变）机制不同。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| types | Array<[LayoutSafeAreaType](ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12)> | 否 | 扩展布局安全区域的类型。  默认值：[LayoutSafeAreaType.SYSTEM]，扩展至系统安全区域，例如：状态栏、导航栏、挖孔区和组件级安全区（[safeAreaPadding](ts-universal-attributes-size.md#safeareapadding14)）。  非法值：按默认值处理。 |
| edges | Array<[LayoutSafeAreaEdge](ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)> | 否 | 扩展布局安全区域的边缘，并且支持镜像能力。  默认值：[LayoutSafeAreaEdge.ALL]，扩展组件所有边缘。  非法值：按默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

**说明** 

忽略布局安全区边缘的组件，如果其宽度或高度设置了[LayoutPolicy.matchParent](ts-universal-attributes-size.md#layoutpolicy15)，其大小和位置都会改变，否则仅改变其位置。

依据safeAreaPadding累积功能，组件可扩展其安全区边缘到所有能感知的连续安全区域。

滚动类组件的子元素忽略布局安全区边缘时在滚动方向不考虑滚动组件自身及其父组件的安全区域，包括：List、ArcListItem、Grid、WaterFlow、Swiper和Tabs。

忽略布局安全区属性.ignoreLayoutSafeArea和忽略渲染安全区属性.expandSafeArea都设置时，.ignoreLayoutSafeArea先生效，.expandSafeArea在前者基础上再生效。

## LayoutSafeAreaType12+

扩展布局安全区域的枚举类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SYSTEM | 0 | 设置后，组件的布局范围可扩展至组件级安全区（[safeAreaPadding](ts-universal-attributes-size.md#safeareapadding14)）和页面级安全区（状态栏、导航栏、挖孔区）。 |

## LayoutSafeAreaEdge12+

扩展布局安全区域的边缘。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TOP | 0 | 上方区域。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| BOTTOM | 1 | 下方区域。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| START20+ | 2 | 前部区域。LTR模式时表示左侧区域，RTL模式表示右侧区域。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| END20+ | 3 | 尾部区域。LTR模式时表示右侧区域，RTL模式表示左侧区域。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| VERTICAL20+ | 4 | 垂直区域。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| HORIZONTAL20+ | 5 | 水平区域。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| ALL20+ | 6 | 全部边缘。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## 示例

### 示例1（实现沉浸式效果）

该示例通过设置expandSafeArea属性向顶部和底部扩展安全区实现沉浸式效果。

```ts
// xxx.ets
@Entry
@Component
struct SafeAreaExample1 {
  build() {
    Row() {
      Column()
        .width('100%')
        .height('100%')
        // $r('app.media.bg')需要替换为开发者所需的图像资源文件
        .backgroundImage($r('app.media.bg'))
        .backgroundImageSize(ImageSize.Cover)
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
    }.height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/777OxNCNQ9-0_FzVdqiVAA/zh-cn_image_0000002812746724.png?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B7961A33358321B7330270B9336F63C069F5AFAAC5DD557973EBF7FAFE5A63A)

### 示例2（同时设置固定宽高和expandSafeArea属性）

该示例展示了同时设置固定宽高和expandSafeArea属性的效果。

```ts
// xxx.ets
@Entry
@Component
struct SafeAreaExample2 {
  @State text: string = ''
  controller: TextInputController = new TextInputController()

  build() {
    Column() {
      TextInput({ text: this.text, placeholder: 'input your word...', controller: this.controller })
        .placeholderFont({ size: 14, weight: 400 })
        .width(320).height(40).offset({y: 120})
        .fontSize(14).fontColor(Color.Black)
        .backgroundColor(Color.White)
    }
    .height('780')
    .width('100%')
    .backgroundColor('rgb(179,217,235)')
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
  }
}
```

如下图：Column组件扩展至了顶部状态栏[SafeAreaEdge.TOP]，未扩展至底部导航条[SafeAreaEdge.BOTTOM]，扩展后的组件高度维持设置值不变。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/aW2F0xAnSv6mmmksjyodiw/zh-cn_image_0000002840746565.png?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD7C0DFCA03DFF682606C34082CDE1C6D35C87BD3CD842520FB37014BE6F72F)

### 示例3（键盘避让时固定背景图位置）

该示例通过为背景图组件设置expandSafeArea属性，来实现拉起键盘进行避让时，背景图保持不动的效果。

```ts
// xxx.ets
@Entry
@Component
struct SafeAreaExample3 {
  @State text: string = ''
  controller: TextInputController = new TextInputController()

  build() {
    Row() {
      Stack() {
        Column()
          .width('100%')
          .height('100%')
          // $r('app.media.bg')需要替换为开发者所需的图像资源文件
          .backgroundImage($r('app.media.bg'))
          .backgroundImageSize(ImageSize.Cover)
          .expandSafeArea([SafeAreaType.KEYBOARD, SafeAreaType.SYSTEM])
        Column() {
          Button('Set caretPosition 1')
            .onClick(() => {
              this.controller.caretPosition(1)
            })
          TextInput({ text: this.text, placeholder: 'input your word...', controller: this.controller })
            .placeholderFont({ size: 14, weight: 400 })
            .width(320)
            .height(40)
            .offset({ y: 120 })
            .fontSize(14)
            .fontColor(Color.Black)
            .backgroundColor(Color.White)
        }.width('100%').alignItems(HorizontalAlign.Center)
      }
    }.height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/aetoOl5bT1OlQ-qAgqY0jQ/zh-cn_image_0000002840626577.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E7A639C7676456EF63FC5354CC41C4122A33BB5E337058ABA37B0821F3E525E)

### 示例4（设置键盘避让模式为压缩）

该示例通过调用setKeyboardAvoidMode设置键盘避让模式为RESIZE模式，实现键盘抬起时page的压缩效果。

```ts
// EntryAbility.ets
import { window, KeyboardAvoidMode } from '@kit.ArkUI';
export default class EntryAbility extends UIAbility{
  onWindowStageCreate(windowStage: window.WindowStage) {
    windowStage.loadContent('pages/Index', (err, data) => {
      // 设置虚拟键盘抬起时压缩页面大小为减去键盘的高度
      windowStage.getMainWindowSync().getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.RESIZE);
      if (err.code) {
        hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
        return;
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
    });
  }
}
```

```ts
// xxx.ets
@Entry
@Component
struct KeyboardAvoidExample1 {
  build() {
    Column() {
      Row()
        .width('100%')
        .height('30%')
        .backgroundColor(Color.Gray)
      TextArea()
        .width('100%')
        .borderWidth(1)
      Text('I can see the bottom of the page')
        .width('100%')
        .textAlign(TextAlign.Center)
        .backgroundColor('rgb(179,217,235)')
        .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/BW8Fz-SBQs60qTVNRZtaQQ/zh-cn_image_0000002812586720.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEF5491CD710BE4799FB8721ABA760065FE31427EBFCB3F07AB8E86001B388A0)

### 示例5（设置键盘避让模式为上抬）

该示例通过调用setKeyboardAvoidMode设置键盘避让模式为OFFSET模式，实现键盘抬起时page的上抬效果。但当输入光标距离屏幕底部的高度大于键盘高度时，page不会抬起，如本例中所示。

```ts
// EntryAbility.ets
import { window, KeyboardAvoidMode } from '@kit.ArkUI';
export default class EntryAbility extends UIAbility{
  onWindowStageCreate(windowStage: window.WindowStage) {
    windowStage.loadContent('pages/Index', (err, data) => {
      // 设置虚拟键盘抬起时把页面上抬直到露出光标
      windowStage.getMainWindowSync().getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.OFFSET);
      if (err.code) {
        hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
        return;
      }
      hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
    });
  }
}
```

```ts
// xxx.ets
@Entry
@Component
struct KeyboardAvoidExample2 {
  build() {
    Column() {
      Row()
        .width('100%')
        .height('30%')
        .backgroundColor(Color.Gray)
      TextArea()
        .width('100%')
        .borderWidth(1)
      Text('I can see the bottom of the page')
        .width('100%')
        .textAlign(TextAlign.Center)
        .backgroundColor('rgb(179,217,235)')
        .layoutWeight(1)
    }
    .width('100%')
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/fIUdBZM0RCWDvny9K-wkiA/zh-cn_image_0000002812746726.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=31959100D0617B5E84E6DA47F49F99FF6B8E1338CDA6198EE4C5F20C077D2B33)

### 示例6（切换避让模式）

该示例通过调用setKeyboardAvoidMode来实现OFFSET、RESIZE和NONE模式之间的切换，实现三种不同的键盘避让效果。

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { KeyboardAvoidMode } from '@kit.ArkUI';

@Entry
@Component
struct KeyboardAvoidExample3 {
  build() {
    Column() {
      Row({space:15}) {
        Button('OFFSET')
          .onClick(() => {
            this.getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.OFFSET);
            hilog.info(0x0000, 'testTag', 'keyboardAvoidMode: %{public}s', JSON.stringify(this.getUIContext().getKeyboardAvoidMode()));
          })
          .layoutWeight(1)
        Button('RESIZE')
          .onClick(() => {
            this.getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.RESIZE);
            hilog.info(0x0000, 'testTag', 'keyboardAvoidMode: %{public}s', JSON.stringify(this.getUIContext().getKeyboardAvoidMode()));
          })
          .layoutWeight(1)
        Button('NONE')
          .onClick(() => {
            this.getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.NONE);
            hilog.info(0x0000, 'testTag', 'keyboardAvoidMode: %{public}s', JSON.stringify(this.getUIContext().getKeyboardAvoidMode()));
          })
          .layoutWeight(1)
      }
      .height('30%')
      .width('100%')
      .backgroundColor(Color.Gray)

      TextArea()
        .width('100%')
        .borderWidth(1)
      
      Text('I can see the bottom of the page')
        .width('100%')
        .textAlign(TextAlign.Center)
        .backgroundColor('rgb(179,217,235)')
        .layoutWeight(1)
      
      TextArea()
        .width('100%')
        .borderWidth(1)
    }
    .width('100%')
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/dF2rJeibRcSkDw_4W_h7mA/zh-cn_image_0000002840746567.gif?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AA5EB436756FCBEFD3A24C66D36BF555837FBAAC5E7CB8E1CA6A7B0BFB7835F)

### 示例7（滚动类容器扩展安全区）

该示例通过在滚动类容器内调用expandSafeArea属性实现沉浸式效果，Scroll内的Swiper可以延伸到状态栏上。

```ts
class SwiperDataSource implements IDataSource {
  private list: Array<Color> = []
  constructor(list: Array<Color>) {
    this.list = list
  }
  totalCount(): number {
    return this.list.length
  }
  getData(index: number): Color {
    return this.list[index]
  }
  registerDataChangeListener(listener: DataChangeListener): void {
  }
  unregisterDataChangeListener(listener: DataChangeListener): void {
  }
}
@Entry
@Component
struct ExpandSafeAreaTest {
  private swiperController: SwiperController = new SwiperController()
  private swiperData: SwiperDataSource = new SwiperDataSource([])
  private list: Array<Color> = [
    Color.Pink,
    Color.Blue,
    Color.Green
  ]
  aboutToAppear(): void {
    this.swiperData = new SwiperDataSource(this.list)
  }
  build() {
    Scroll() {
      Column() {
        Swiper(this.swiperController) {
          LazyForEach(this.swiperData, (item: Color, index: number) => {
            Column() {
              Text('banner' + index).fontSize(50).fontColor(Color.White)
            }
            .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
            .width('100%')
            .height(400)
            .backgroundColor(item)
          })
        }
        .loop(true)
        .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
        .clip(false)
        Column(){
          Text('Tab页Content').fontSize(50)
        }.width('100%').height(1000)
        .backgroundColor(Color.Grey)
      }.expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
    }
    .clip(false)
    .edgeEffect(EdgeEffect.None)
    .width('100%').height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/RWNPpuMHS9i6soWlnVS6hA/zh-cn_image_0000002840626579.png?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0624FB2E1C04FC81D5BF1138B3D39C72D790BB1F84F819403DB20923C061259)

### 示例8（ignoreLayoutSafeArea延伸组件布局范围）

该示例利用[ignoreLayoutSafeArea](ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)改变组件位置。相比未使用该属性，配置ignoreLayoutSafeArea后，Row组件基于Stack内容区、Stack组件级安全区、系统状态栏共同组成的范围，取其左上部分，作左上对齐。

```ts
import { LengthMetrics } from '@kit.ArkUI'

@Entry
@Component
struct IgnoreLayoutSafeAreaTest1 {
  build() {
    Column() {
      Stack() {
        Row()
          .backgroundColor('rgb(39, 135, 217)')
          .width(75)  // 固定宽度
          .height(75) // 固定高度
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.START, LayoutSafeAreaEdge.TOP])  // 设置布局区域延伸取左和上方向，至系统避让区SYSTEM
        
        Row()
          .backgroundColor('rgb(0, 74, 175)')
          .width(75)
          .height(75)

      }
      .width(200)
      .height(200)
      .backgroundColor(Color.Gray)
      .align(Alignment.TopStart)  // 子组件相对于Stack容器左上对齐
      .padding({
        left: 10  // 设置左侧10vp普通内边距
      })
      .safeAreaPadding(LengthMetrics.vp(10))  // 设置10vp安全区内边距（即组件级安全区）
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/c0idVFA1TfeeQQf1YQNwbA/zh-cn_image_0000002812586722.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EEFF68B017D2828DF47B8DEED9E0F21ACA2AB966E6E8ADE3FC91B937CECA370)

### 示例9（ignoreLayoutSafeArea配合LayoutPolicy.matchParent延伸组件布局范围）

该示例利用[ignoreLayoutSafeArea](ts-universal-attributes-expand-safe-area.md#ignorelayoutsafearea20)和[LayoutPolicy.matchParent](ts-universal-attributes-size.md#layoutpolicy15)同时改变组件大小和位置。相比未使用该属性，配置ignoreLayoutSafeArea后，Row组件基于Stack内容区、Stack组件级安全区，取其右下部分并撑满可用空间。

```ts
import { LengthMetrics } from '@kit.ArkUI'

@Entry
@Component
struct IgnoreLayoutSafeAreaTest2 {
  build() {
    Column() {
      Stack() {
        Row()
          .backgroundColor('rgb(39, 135, 217)')
          .width(LayoutPolicy.matchParent)  // 自适应宽度
          .height(LayoutPolicy.matchParent) // 自适应高度
          .ignoreLayoutSafeArea([LayoutSafeAreaType.SYSTEM], [LayoutSafeAreaEdge.END, LayoutSafeAreaEdge.BOTTOM])  // 设置布局区域延伸取右和下方向，至系统避让区SYSTEM

        Row()
          .backgroundColor('rgb(0, 74, 175)')
          .width(LayoutPolicy.matchParent)
          .height(LayoutPolicy.matchParent)

      }
      .width(200)
      .height(200)
      .backgroundColor(Color.Gray)
      .align(Alignment.TopStart)  // 子组件相对于Stack容器左上对齐
      .padding(10) // 设置10vp普通内边距
      .safeAreaPadding(LengthMetrics.vp(10))  // 设置10vp安全区内边距（即组件级安全区）
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/yw3CONI9TGu6dUO0y_kN9w/zh-cn_image_0000002812746728.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EAE80004300D1CC3C5AC02B24AE8FDB59D7B695817372CC229C02411A327639)

### 示例10（expandSafeArea与ignoreLayoutSafeArea的区别）

该示例展示了容器分别设置了expandSafeArea和ignoreLayoutSafeArea的布局效果和各自对子组件布局效果的影响。两种设置下，容器都可见地进行了延伸，但前者的子组件不受延伸影响，后者的子组件因父容器的延伸改变了位置。

```ts
@Entry
@Component
struct IgnoreLayoutSafeAreaTest3 {
  build() {
    Row(){
      Column(){
        Stack(){
          Stack(){

          }
          .width(30)
          .height(30)
          .backgroundColor('rgb(0, 74, 175)')
        }
        .width(100)
        .height(100)
        .backgroundColor('rgb(39, 135, 217)')
        .align(Alignment.TopStart)

        Text('基准效果').fontColor(Color.White)
      }

      Column(){
        Stack(){
          Stack(){

          }
          .width(30)
          .height(30)
          .backgroundColor('rgb(0, 74, 175)')
        }
        .width(100)
        .height(100)
        .backgroundColor('rgb(39, 135, 217)')
        .align(Alignment.TopStart)
        .expandSafeArea()  // 设置绘制区域延伸，自身绘制区域上抬，子组件相对屏幕位置不变

        Text('expandSafeArea').fontColor(Color.White)
      }

      Column(){
        Stack(){
          Stack(){

          }
          .width(30)
          .height(30)
          .backgroundColor('rgb(0, 74, 175)')
        }
        .width(100)
        .height(100)
        .backgroundColor('rgb(39, 135, 217)')
        .align(Alignment.TopStart)
        .ignoreLayoutSafeArea()  // 设置布局区域延伸，自身布局区域上抬，子组件相对容器位置不变

        Text('ignoreLayoutSafeArea').fontColor(Color.White)
      }
    }
    .width('100%')
    .backgroundColor(Color.Gray)
    .justifyContent(FlexAlign.SpaceEvenly)
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/C4wg6jW_RjCz5WFjCYcHGQ/zh-cn_image_0000002840746569.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000210Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D3FAB1FBDF078B9F74F6F1519999E3CFAC185F0D6658249C3739AA1D0015CDF)
