---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-window-i
title: Interfaces (其他)
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > ArkTS API > 窗口管理 > @ohos.window (窗口) > Interfaces (其他)
category: harmonyos-references
scraped_at: 2026-12-27T07:30:25+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:ebc17553fd254fb3bf19c072aa2a2306aa3bcfabf2dc6c6f81189b4bf437bbee
---

**说明** 

* 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
* 针对系统能力SystemCapability.Window.SessionManager，请先使用[canIUse()](js-apis-syscap.md#caniuse)接口判断当前设备是否支持此syscap及对应接口。

## Configuration9+

创建子窗口或系统窗口时的参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| name | string | 否 | 否 | 窗口名称。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| windowType | [WindowType](arkts-apis-window-e.md#windowtype7) | 否 | 否 | 窗口类型。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| ctx | [BaseContext](js-apis-inner-application-basecontext.md) | 否 | 是 | 当前应用上下文信息。不设置，则默认为空。  FA模型下不需要使用该参数，即可创建子窗口，使用该参数时会报错。  Stage模型必须使用该参数，用于创建全局悬浮窗、模态窗或系统窗口。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| displayId | number | 否 | 是 | 当前屏幕ID。不设置，则默认为父窗口屏幕ID。  该参数应为非负整数，且对应屏幕ID存在。  扩展屏、异源虚拟屏场景下，全局悬浮窗可通过设置屏幕ID显示在指定屏幕上。  模态窗、系统窗设置屏幕ID无效，默认为父窗口屏幕ID。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| parentId | number | 否 | 是 | 父窗口ID。不设置，则默认为-1，默认父窗为当前应用上下文对应主窗。  FA模型下，该参数应为非负整数，且对应父窗口ID存在。  Stage模型下，该参数设置无效。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| decorEnabled12+ | boolean | 否 | 是 | 是否显示窗口标题栏，仅在windowType为TYPE\_DIALOG时生效。true表示显示，false表示不显示。此参数默认值为false。  **系统能力：** SystemCapability.Window.SessionManager |
| title12+ | string | 否 | 是 | decorEnabled属性设置为true时，窗口的标题内容。标题显示区域最右端不超过系统三键区域最左端，超过部分以省略号表示。不设置，则默认为空字符串。  **系统能力：** SystemCapability.Window.SessionManager |

## SystemBarProperties

状态栏属性。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| statusBarColor | string | 否 | 是 | 状态栏背景颜色。作为入参时格式为十六进制RGB或ARGB颜色，不区分大小写，例如'#00FF00'或'#FF00FF00'；作为返回值时格式固定为ARGB颜色，如'#FF00FF00'，默认值为'#66000000'。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isStatusBarLightIcon7+ | boolean | 否 | 是 | 状态栏图标是否为高亮状态。true表示高亮；false表示不高亮。默认值：false。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| statusBarContentColor8+ | string | 否 | 是 | 状态栏文字颜色。当设置此属性后，isStatusBarLightIcon属性设置无效。默认值：'#E5FFFFFF'。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| navigationBarColor | string | 否 | 是 | 三键导航栏背景颜色。作为入参时格式为十六进制RGB或ARGB颜色，不区分大小写，例如'#00FF00'或'#FF00FF00'；作为返回值时格式固定为ARGB颜色，如'#FF00FF00'，默认值为'#66000000'。  HarmonyOS各设备不支持此能力。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isNavigationBarLightIcon7+ | boolean | 否 | 是 | 三键导航栏图标是否为高亮状态。true表示高亮；false表示不高亮。默认值：false。  HarmonyOS各设备不支持此能力。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| navigationBarContentColor8+ | string | 否 | 是 | 三键导航栏文字颜色。当设置此属性后，isNavigationBarLightIcon属性设置无效。默认值：'#E5FFFFFF'。  HarmonyOS各设备不支持此能力。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| enableStatusBarAnimation12+ | boolean | 否 | 是 | 是否启用状态栏属性变化时的动画效果。true表示启用；false表示不启用。默认值：false。  **系统能力：** SystemCapability.Window.SessionManager |
| enableNavigationBarAnimation12+ | boolean | 否 | 是 | 是否启用三键导航栏属性变化时的动画效果。true表示启用；false表示不启用。默认值：false。  HarmonyOS各设备不支持此能力。  **系统能力：** SystemCapability.Window.SessionManager |

## StatusBarProperty18+

状态栏的属性。在获取状态栏属性信息时返回。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| contentColor | string | 否 | 否 | 状态栏文字颜色，固定为ARGB格式，如：#E5FFFFFF。 |

## SystemBarStyle12+

状态栏的属性。在设置页面级状态栏属性时使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.WindowManager.WindowManager.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| statusBarContentColor | string | 否 | 是 | 状态栏文字颜色。默认值：'#E5FFFFFF'。 |

## FrameMetrics22+

帧率指标。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| firstDrawFrame | boolean | 否 | 否 | 是否是首帧。true表示首帧，false表示非首帧。 |
| inputHandlingDuration | number | 否 | 否 | 一帧中的手势处理耗时（单位：纳秒）。 |
| layoutMeasureDuration | number | 否 | 否 | 一帧中的布局测量耗时（单位：纳秒）。 |
| vsyncTimestamp | number | 否 | 否 | 当前帧的开始时间戳（单位：纳秒）。 |

## Rect7+

窗口矩形区域。

**说明** 

与[RectInVP](arkts-apis-window-i.md#rectinvp23)相比，Rect使用像素（px）作为单位，适用于需要精确控制像素的场景；RectInVP使用虚拟像素作为单位，能够自动适配不同屏幕密度，更推荐在大多数UI场景中使用。

**系统能力：** SystemCapability.WindowManager.WindowManager.Core

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 矩形区域的左边界，单位为px，该参数应为整数。 |
| top | number | 否 | 否 | 矩形区域的上边界，单位为px，该参数应为整数。 |
| width | number | 否 | 否 | 矩形区域的宽度，单位为px，该参数应为整数。 |
| height | number | 否 | 否 | 矩形区域的高度，单位为px，该参数应为整数。 |

## RectInVP23+

窗口矩形区域，单位为vp。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 矩形区域的左边界值，单位为vp，该参数为浮点数。 |
| top | number | 否 | 否 | 矩形区域的上边界值，单位为vp，该参数为浮点数。 |
| width | number | 否 | 否 | 矩形区域的宽度，单位为vp，该参数为浮点数。 |
| height | number | 否 | 否 | 矩形区域的高度，单位为vp，该参数为浮点数。 |

## AvoidArea7+

窗口内容的避让区域。

窗口内容做[沉浸式布局](../harmonyos-guides/immersive-window-feature.md#沉浸式布局)适配时，需要按照[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)对应的AvoidArea做窗口内容避让。

在避让区域内，应用窗口内容被遮挡且无法响应用户点击事件。

**系统能力：** SystemCapability.WindowManager.WindowManager.Core

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| visible9+ | boolean | 否 | 否 | 无实际意义，暂不支持使用。 |
| leftRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 中心位于窗口的两条对角线的左侧的矩形区。 |
| topRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 中心位于窗口的两条对角线的顶部的矩形区。 |
| rightRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 中心位于窗口的两条对角线的右侧的矩形区。 |
| bottomRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 中心位于窗口的两条对角线的底部的矩形区。 |

**说明** 

示意图展示了leftRect、topRect、rightRect、bottomRect的含义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/pX1aHz-5QIq-NArn_R8egg/zh-cn_image_0000002843859401.png?HW-CC-KV=V1&HW-CC-Date=20261226T233024Z&HW-CC-Expire=31536000000&HW-CC-Sign=906BD6A776195F8C5D012392BF8966C5435150D3C904A2BBC02AE0659265C314)

## UIEnvAvoidAreaVP23+

以vp为单位表示的窗口避让区域信息，在进行[沉浸式布局](../harmonyos-guides/immersive-window-feature.md#沉浸式布局)适配时需关注。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| visible | boolean | 否 | 否 | 无实际意义，暂不支持使用。 |
| leftRect | [RectInVP](arkts-apis-window-i.md#rectinvp23) | 否 | 否 | 中心位于窗口的两条对角线的左侧的矩形区，单位为vp。 |
| topRect | [RectInVP](arkts-apis-window-i.md#rectinvp23) | 否 | 否 | 中心位于窗口的两条对角线的顶部的矩形区，单位为vp。 |
| rightRect | [RectInVP](arkts-apis-window-i.md#rectinvp23) | 否 | 否 | 中心位于窗口的两条对角线的右侧的矩形区，单位为vp。 |
| bottomRect | [RectInVP](arkts-apis-window-i.md#rectinvp23) | 否 | 否 | 中心位于窗口的两条对角线的底部的矩形区，单位为vp。 |

## UIEnvWindowAvoidAreaInfoPX23+

窗口不同类型避让区域信息组成的[环境变量](../harmonyos-guides/arkts-env-system-property.md)数据类型，每种类型避让区域单位为px。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| statusBar | [AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_SYSTEM类型的避让区域，单位为px。 |
| cutout | [AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_CUTOUT类型的避让区域，单位为px。 |
| keyboard | [AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_KEYBOARD类型的避让区域，单位为px。 |
| navigationIndicator | [AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_NAVIGATION\_INDICATOR类型的避让区域，单位为px。 |

## UIEnvWindowAvoidAreaInfoVP23+

窗口不同类型避让区域信息组成的[环境变量](../harmonyos-guides/arkts-env-system-property.md)数据类型，每种类型避让区域单位为vp。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| statusBar | [UIEnvAvoidAreaVP](arkts-apis-window-i.md#uienvavoidareavp23) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_SYSTEM类型的避让区域，单位为vp。 |
| cutout | [UIEnvAvoidAreaVP](arkts-apis-window-i.md#uienvavoidareavp23) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_CUTOUT类型的避让区域，单位为vp。 |
| keyboard | [UIEnvAvoidAreaVP](arkts-apis-window-i.md#uienvavoidareavp23) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_KEYBOARD类型的避让区域，单位为vp。 |
| navigationIndicator | [UIEnvAvoidAreaVP](arkts-apis-window-i.md#uienvavoidareavp23) | 否 | 否 | 表示[AvoidAreaType](arkts-apis-window-e.md#avoidareatype7)为TYPE\_NAVIGATION\_INDICATOR类型的避让区域，单位为vp。 |

## Size7+

窗口大小，单位为px。

**系统能力：** SystemCapability.WindowManager.WindowManager.Core

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | 否 | 否 | 窗口宽度，单位为px，该参数应为整数。 |
| height | number | 否 | 否 | 窗口高度，单位为px，该参数应为整数。 |

## SizeInVP23+

窗口大小，单位为vp。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | 否 | 否 | 窗口宽度，单位为vp，该参数为浮点数。 |
| height | number | 否 | 否 | 窗口高度，单位为vp，该参数为浮点数。 |

## Position20+

窗口或组件的位置。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | x坐标，单位为px，该参数应为整数。 |
| y | number | 否 | 否 | y坐标，单位为px，该参数应为整数。 |

## RectChangeOptions12+

窗口矩形（窗口位置及窗口大小）变化返回的值及变化原因。

**系统能力：** SystemCapability.Window.SessionManager

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| rect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口矩形变化后的值。 |
| reason | [RectChangeReason](arkts-apis-window-e.md#rectchangereason12) | 否 | 否 | 窗口矩形变化的原因。 |

## AvoidAreaOptions12+

系统避让区变化后返回当前避让区域以及避让区域类型。

**系统能力：** SystemCapability.WindowManager.WindowManager.Core

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AvoidAreaType](arkts-apis-window-e.md#avoidareatype7) | 否 | 否 | 系统避让区变化后返回的避让区域类型。 |
| area | [AvoidArea](arkts-apis-window-i.md#avoidarea7) | 否 | 否 | 系统避让区变化后返回的避让区域。 |

## WindowProperties

窗口属性。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| windowRect7+ | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口尺寸，其中左边界上边界是相对于窗口所在屏幕左上顶点计算，可在页面生命周期[onPageShow](ts-custom-component-lifecycle.md#onpageshow)或应用生命周期[onForeground](js-apis-app-ability-uiability.md#onforeground)阶段获取。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| drawableRect11+ | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口内的可绘制区域尺寸，其中左边界上边界是相对于窗口左上顶点计算。在Stage模型下，需要在调用[loadContent()](arkts-apis-window-window.md#loadcontent9)或[setUIContent()](arkts-apis-window-window.md#setuicontent9)加载页面内容后获取该属性。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| type(deprecated) | [WindowType](arkts-apis-window-e.md#windowtype7) | 否 | 否 | 窗口类型。  当前存在主窗使用[getWindowProperties()](arkts-apis-window-window.md#getwindowproperties9)接口返回type不准确的问题，从API版本26.0.0开始废弃，可使用[windowType](arkts-apis-window-i.md#windowproperties)字段代替。  **起始版本：** 7  **废弃版本：** 26.0.0  **替代接口：** [windowType](arkts-apis-window-i.md#windowproperties)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| windowType | [WindowType](arkts-apis-window-e.md#windowtype7) | 否 | 是 | 窗口类型，默认值是[TYPE\_MAIN](arkts-apis-window-e.md#windowtype7)。  **起始版本：** 26.0.0  **元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。  **模型约束：** 此接口仅可在Stage模型下使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isFullScreen | boolean | 否 | 否 | 窗口是否处于[沉浸式布局](../harmonyos-guides/immersive-window-feature.md#沉浸式布局)并设置了状态栏隐藏。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core  **设备行为差异：**  - 在PC/2in1设备或其他设备的电脑模式下：  在HarmonyOS 6.1.1之前，如果主窗口或子窗口处于沉浸式布局（即isLayoutFullScreen为true）并且已进入全屏会返回true；其他情况下返回值均为false。  从HarmonyOS 6.1.1开始，如果主窗口调用接口（如[setSpecificSystemBarEnabled](arkts-apis-window-window.md#setspecificsystembarenabled11)或者[setWindowSystemBarEnable](arkts-apis-window-window.md#setwindowsystembarenable9)）设置状态栏隐藏且处于沉浸式布局（即isLayoutFullScreen为true）的条件下，返回值为true；其他情况下返回值均为false。  - 在其他设备或其他模式下：  如果主窗口调用接口（如[setSpecificSystemBarEnabled](arkts-apis-window-window.md#setspecificsystembarenabled11)或者[setWindowSystemBarEnable](arkts-apis-window-window.md#setwindowsystembarenable9)）设置状态栏隐藏且处于沉浸式布局（即isLayoutFullScreen为true）的条件下，返回值为true；其他情况下返回值均为false。 |
| isLayoutFullScreen7+ | boolean | 否 | 否 | 窗口是否处于[沉浸式布局](../harmonyos-guides/immersive-window-feature.md#沉浸式布局)。对于子窗，如果设置了沉浸式布局，返回值为true。  对于主窗，如果设置了沉浸式布局且处于全屏模式，返回值为true。  其他情况下均返回false  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| focusable7+ | boolean | 否 | 否 | 窗口是否可获焦。true表示可获焦；false表示不可获焦。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| touchable7+ | boolean | 否 | 否 | 窗口是否可触摸。true表示可触摸；false表示不可触摸。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| brightness | number | 否 | 否 | 窗口亮度。通过[setWindowBrightness()](arkts-apis-window-window.md#setwindowbrightness9)设置窗口的亮度值。该参数为浮点数，可设置的亮度范围为[0.0, 1.0]或-1.0，其取值1.0时表示最大亮度，取值-1.0时，表示亮度跟随系统。如果窗口没有设置亮度值，表示亮度跟随系统，此时获取到的亮度值为-1.0。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| dimBehindValue(deprecated) | number | 否 | 否 | 下层窗口的暗度值。该参数为浮点数，取值范围为[0.0, 1.0]，其取1.0表示最暗。  **说明：** 从API version 7开始支持，从API version 9开始废弃，当前无可替代接口。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isKeepScreenOn | boolean | 否 | 否 | 屏幕是否常亮。true表示常亮；false表示不常亮。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isPrivacyMode7+ | boolean | 否 | 否 | 窗口是否为隐私模式。true表示窗口为隐私模式；false表示窗口为非隐私模式。可通过[setWindowPrivacyMode()](arkts-apis-window-window.md#setwindowprivacymode9)设置窗口的隐私模式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isRoundCorner(deprecated) | boolean | 否 | 否 | 窗口是否为圆角。true表示窗口为圆角；false表示窗口为非圆角。  **说明：** 从API version 7开始支持，从API version 9开始废弃，当前无可替代接口。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| isTransparent7+ | boolean | 否 | 否 | 窗口背景是否透明。true表示透明；false表示不透明。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| id9+ | number | 否 | 否 | 窗口ID，该参数为整数。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| displayId12+ | number | 否 | 是 | 窗口所在屏幕ID，默认返回主屏幕ID，该参数为整数。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| name18+ | string | 否 | 是 | 窗口名称，默认为空字符串。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。  **系统能力：** SystemCapability.WindowManager.WindowManager.Core |
| globalDisplayRect20+ | [Rect](arkts-apis-window-i.md#rect7) | 否 | 是 | 全局坐标系下的窗口尺寸。扩展屏场景下以主屏左上角为坐标原点，虚拟屏场景下以虚拟屏左上角为坐标原点。默认值：[0, 0, 0, 0]。  **系统能力：** SystemCapability.Window.SessionManager |

## DecorButtonStyle14+

系统标题栏按钮样式。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| colorMode | [ConfigurationConstant.ColorMode](js-apis-app-ability-configurationconstant.md#colormode) | 否 | 是 | 颜色模式。深色模式下按钮颜色适配为浅色，浅色模式下按钮颜色适配为深色。未设置则默认跟随系统颜色模式。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| buttonBackgroundSize | number | 否 | 是 | 按钮高亮显示时的大小，单位为vp，取值范围为[20, 40]，默认值为28。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| spacingBetweenButtons | number | 否 | 是 | 按钮间距，单位为vp，取值范围为[8, 24]，默认值为12。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| closeButtonRightMargin | number | 否 | 是 | 关闭按钮右侧距窗口边距，单位为vp，取值范围为[6, 22]，默认值为20。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| buttonIconSize20+ | number | 否 | 是 | 按钮icon的大小，单位为vp，取值范围为[16, 24]，默认值为20。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| buttonBackgroundCornerRadius20+ | number | 否 | 是 | 按钮背板圆角半径，单位为vp，取值范围为[4, 8]，默认值为4。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## WindowLimits11+

窗口尺寸限制参数，应用可以通过[getWindowLimits](arkts-apis-window-window.md#getwindowlimits11)获得当前窗口的尺寸限制（单位为px）；从API version 22开始，还可以通过[getWindowLimitsVP](arkts-apis-window-window.md#getwindowlimitsvp22)获取窗口尺寸限制（单位为vp）。

窗口尺寸限制的最终生效结果由默认系统限制、应用配置和运行时设置的数据取交集得到，优先级从高到低依次为：

1. 应用通过[setWindowLimits](arkts-apis-window-window.md#setwindowlimits11)设置窗口尺寸限制。
2. 应用在[startAbility](js-apis-inner-application-uiabilitycontext.md#startability-2)拉起窗口时通过[StartOptions](js-apis-app-ability-startoptions.md#startoptions)指定窗口尺寸限制（API version 17开始支持）。
3. 应用在[module.json5配置文件中的abilities标签](../harmonyos-guides/module-configuration-file.md#abilities标签)中配置WindowLimits。
4. 默认系统限制（基于不同产品和窗口类型，其WindowLimits系统默认限制存在差异）。

**系统能力：** SystemCapability.Window.SessionManager

**说明** 

针对maxWidth、maxHeight、minWidth、minHeight属性：

* 默认单位为px，从API version 22开始支持通过pixelUnit设置单位为px或vp。
* 参数为整数，浮点数会向下取整。
* 默认值为0，表示属性不发生变化。
* 可生效范围下限值：系统限定的最小高度/宽度。
* 可生效范围上限值：系统限定的最大高度/宽度。
* 当窗口大于系统最大值或小于最小值时会自动变为系统规定的最大值和最小值。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| maxWidth | number | 否 | 是 | 窗口的最大宽度。默认单位为px。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  在HarmonyOS 6.0.2之前，此参数必填。  从HarmonyOS 6.0.2开始，此参数可选，默认值为0。 |
| maxHeight | number | 否 | 是 | 窗口的最大高度。默认单位为px。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  在HarmonyOS 6.0.2之前，此参数必填。  从HarmonyOS 6.0.2开始，此参数可选，默认值为0。 |
| minWidth | number | 否 | 是 | 窗口的最小宽度。默认单位为px。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  在HarmonyOS 6.0.2之前，此参数必填。  从HarmonyOS 6.0.2开始，此参数可选，默认值为0。 |
| minHeight | number | 否 | 是 | 窗口的最小高度。默认单位为px。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  在HarmonyOS 6.0.2之前，此参数必填。  从HarmonyOS 6.0.2开始，此参数可选，默认值为0。 |
| pixelUnit22+ | [PixelUnit](arkts-apis-window-e.md#pixelunit22) | 否 | 是 | 窗口尺寸限制的单位，默认为px。可设置为px或vp。 |

## TitleButtonRect11+

标题栏上的最小化、最大化、关闭按钮矩形区域，该区域位置坐标相对窗口右上角。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| right | number | 否 | 否 | 矩形区域的右边界，单位为vp，该参数为整数。 |
| top | number | 否 | 否 | 矩形区域的上边界，单位为vp，该参数为整数。 |
| width | number | 否 | 否 | 矩形区域的宽度，单位为vp，该参数为整数。 |
| height | number | 否 | 否 | 矩形区域的高度，单位为vp，该参数为整数。 |

## MoveConfiguration15+

窗口移动选项。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| displayId | number | 否 | 是 | 目标屏幕ID，该参数应为整数，输入非整数时将向下取整。默认值为undefined。填入该参数时，将移动到相对于目标屏幕左上角的指定位置。仅支持主屏和扩展屏。此参数不传、传undefined或传入目标屏幕ID不存在时，将移动到相对于当前屏幕左上角的指定位置。 |

## WindowDensityInfo15+

窗口所在显示设备和窗口自定义的显示密度信息，是与像素单位无关的缩放系数，即显示大小缩放系数。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| systemDensity | number | 否 | 否 | 窗口所在屏幕的系统显示大小缩放系数，跟随用户设置变化，该参数变化范围为0.5-4.0。 |
| defaultDensity | number | 否 | 否 | 窗口所在屏幕的系统默认显示大小缩放系数，跟随窗口所在屏幕变化，该参数变化范围为0.5-4.0。 |
| customDensity | number | 否 | 否 | 窗口自定义设置的显示大小缩放系数，该参数取值范围为0.5-4.0。未设置该参数时，将跟随系统显示大小缩放系数变化。该参数仅主窗口生效，在子窗、模态窗、全局悬浮窗或系统窗口上等于系统显示大小缩放系数(systemDensity)。 |

## WindowFocusState

窗口焦点状态的变化信息。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| isFocused | boolean | 否 | 否 | 窗口是否获焦，true表示获焦，false表示未获焦。 |
| focusChangeReason | [FocusChangeReason](arkts-apis-window-e.md#focuschangereason) | 否 | 否 | 焦点状态变化的原因。 |
| nextFocusedWindowId | number | 否 | 是 | 下一个获焦窗口的ID。仅当本窗口未获焦，且下一个获焦窗口与本窗口位于同一进程时，该字段才有效。默认值为undefined。 |
| prevFocusedWindowId | number | 否 | 是 | 上一个获焦窗口的ID。仅当本窗口已获焦，且上一个获焦窗口与本窗口位于同一进程时，该字段才有效。默认值为undefined。 |

## WindowInfoOptions

窗口布局信息过滤选项。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| excludeSystemWindows | boolean | 否 | 是 | 是否排除系统窗口。true表示需要排除，false表示不排除，默认为false。 |
| foregroundAboveWindow | number | 否 | 是 | 需要过滤掉的不高于此窗口层级的窗口的ID。表示只返回层级高于这个窗口的窗口信息。默认值是0，表示忽略本选项；如果值小于0，返回1300016错误码；如果指定的窗口不存在，则与设置为0等价。 |
| foregroundBelowWindow | number | 否 | 是 | 需要过滤掉的不低于此窗口层级的窗口的ID。表示只返回层级低于这个窗口的窗口信息。默认值是0，表示忽略本选项；如果值小于0，返回1300016错误码；如果指定的窗口不存在，则与设置为0等价。若同时指定foregroundBelowWindow和foregroundAboveWindow，且两者都是有效的窗口ID，但foregroundBelowWindow指定的窗口的层级未高于foregroundAboveWindow指定的窗口，则返回空数组。 |

## WindowLayoutInfo15+

窗口布局信息。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| windowRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口尺寸，窗口在屏幕上的实际位置和大小。  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| windowAlpha | number | 否 | 是 | 窗口透明度。有效值范围为[0.0, 1.0]，0.0表示完全透明，1.0表示完全不透明。默认值是-1.0，表示未查询到窗口透明度或者查询失败。  说明：本透明度非窗口背景色透明度（可通过[setWindowBackgroundColor](arkts-apis-window-window.md#setwindowbackgroundcolor9)接口设置）。  **起始版本：** 26.0.0  **元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。  **模型约束：** 此接口仅可在Stage模型下使用。 |

## WindowPositionParams

调整主窗口Z序时使用的位置参数。

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| windowId | number | 否 | 否 | 待调整Z序的主窗口ID。该窗口必须是当前应用进程中的主窗口。  该参数应为大于0的整数。推荐使用[getWindowProperties()](arkts-apis-window-window.md#getwindowproperties9)方法获取窗口ID属性。 |
| insertAfter | number | 否 | 否 | 调整到的位置。取值大于0时，表示另一主窗口的ID，待调整Z序的主窗口将被放置到该主窗口之下；其他取值对应的Z序调整操作请见[WindowPosition](arkts-apis-window-e.md#windowposition)。 |

## KeyboardInfo18+

软键盘窗口信息。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| beginRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 动画开始前软键盘的位置和大小。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| endRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 动画结束后软键盘的位置和大小。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| animated20+ | boolean | 否 | 是 | 当前是否有显示/隐藏动画，true表示有动画，false表示没有。默认值：false。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| config20+ | [WindowAnimationConfig](arkts-apis-window-i.md#windowanimationconfig20) | 否 | 是 | 动画配置信息。不设置，则默认为空。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## ShowWindowOptions20+

显示子窗口或系统窗口时的参数。

**系统能力：** SystemCapability.Window.SessionManager

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| focusOnShow | boolean | 否 | 是 | 窗口调用[showWindow()](arkts-apis-window-window.md#showwindow20)显示时是否自动获焦，默认为true。该参数对主窗口、模态窗、dialog窗口不生效。 |

## WindowAnimationConfig20+

窗口动画参数配置。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| curve | [WindowAnimationCurve](arkts-apis-window-e.md#windowanimationcurve20) | 否 | 否 | 动画曲线类型。 |
| duration | number | 否 | 是 | 动画播放的时长，单位毫秒（ms）。  取值范围为[0, 3000]，超出取值范围时会返回错误码1300016。默认值为0，表示不播放动画。  根据动画曲线类型决定是否必填。 |
| param | [WindowAnimationCurveParam](arkts-apis-window-t.md#windowanimationcurveparam20) | 否 | 是 | 动画曲线参数，根据动画曲线类型决定是否必填。不设置，则默认为空。 |

## WindowSnapshotAnimationConfig

窗口截图动画配置，仅支持在调用[maximizeWithOptions()](arkts-apis-window-window.md#maximizewithoptions)或[recover()](arkts-apis-window-window.md#recover)接口时配置。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| duration | number | 否 | 是 | 截图淡出动画执行时长，单位为ms，取值为非负整数，输入浮点数会向下取整。不指定时使用系统默认值：全屏模式和自由悬浮窗口模式互相切换场景下截图淡出动画执行时长默认值为400，其他场景默认值为250。取值范围为[0, 400]，超出取值范围会报错。 |
| delay | number | 否 | 是 | 截图淡出动画延迟时长，单位为ms，取值为非负整数，输入浮点数会向下取整。不指定时使用系统默认值：全屏模式和自由悬浮窗口模式互相切换场景下截图淡出动画延迟时长默认值为350，其他场景默认值为50。取值范围为[0, 350]，超出取值范围会报错。 |

## MaximizeOptions

最大化配置选项。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| maximizePresentation | [MaximizePresentation](arkts-apis-window-e.md#maximizepresentation12) | 否 | 是 | 最大化时的布局方式，默认值为[MaximizePresentation](arkts-apis-window-e.md#maximizepresentation12).ENTER\_IMMERSIVE。 |
| acrossDisplayPresentation | [AcrossDisplayPresentation](arkts-apis-window-e.md#acrossdisplaypresentation) | 否 | 是 | 折叠屏跨屏策略，默认值为[AcrossDisplayPresentation](arkts-apis-window-e.md#acrossdisplaypresentation).FOLLOW\_ACROSS\_DISPLAY\_SETTING。仅主窗口可设置，非主窗口调用时返回错误码1300004。**设备行为差异：** 仅在具备折叠功能的2in1设备可正常调用；在其他设备上调用不生效。 |
| snapshotAnimationConfig | [WindowSnapshotAnimationConfig](arkts-apis-window-i.md#windowsnapshotanimationconfig) | 否 | 是 | 截图动画配置。在窗口最大化和窗口恢复[自由窗口](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)过程中，系统会通过截图动画遮盖应用布局变化的跳变，可通过此属性指定截图淡出动画延迟和淡出动画执行时长。仅主窗口可设置，主窗口不指定时使用系统默认动画；子窗口默认无截图动画，即截图动画参数duration和delay均为0，传入其他动画参数返回1300004错误码。当duration为0时，表示取消截图动画。 |

## WindowInfo18+

当前窗口的详细信息。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| rect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口尺寸。 |
| bundleName | string | 否 | 否 | 应用Bundle的名称。 |
| abilityName | string | 否 | 否 | Ability的名称。 |
| windowId | number | 否 | 否 | 窗口ID。 |
| windowStatusType | [WindowStatusType](arkts-apis-window-e.md#windowstatustype11) | 否 | 否 | 窗口模式枚举。 |
| isFocused | boolean | 否 | 是 | 窗口是否获焦。true表示窗口获焦；false表示窗口未获焦。默认值：false。返回值与[isFocused()](arkts-apis-window-window.md#isfocused12)接口一致。 |
| globalDisplayRect20+ | [Rect](arkts-apis-window-i.md#rect7) | 否 | 是 | 全局坐标系下的窗口尺寸，其中的宽高是未经缩放计算过的原始值。扩展屏场景下以主屏左上角为坐标原点，虚拟屏场景下以虚拟屏左上角为坐标原点。默认值：[0, 0, 0, 0]。 |
| displayId | number | 否 | 是 | 窗口所在屏幕的ID。默认返回主屏幕ID，该参数为整数。  **起始版本：** 26.0.0  **模型约束：** 此接口仅可在Stage模型下使用。 |
| globalRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 是 | 窗口所在物理屏幕上的真实显示区域，以所在屏幕的左上角为坐标原点。若窗口显示时经过了缩放，获取到的是缩放后窗口在屏幕上的真实位置和大小。默认值：[0, 0, 0, 0]。  **起始版本：** 26.0.0  **模型约束：** 此接口仅可在Stage模型下使用。 |

## TransitionAnimation20+

窗口转场动画配置。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| config | [WindowAnimationConfig](arkts-apis-window-i.md#windowanimationconfig20) | 否 | 否 | 本次转场动画配置。 |
| opacity | number | 否 | 是 | 不透明度，转场动画作用的窗口属性，值为0时窗口完全透明，默认值为1.0。当动画类型为WindowTransitionType.DESTROY时，代表动画终点的不透明度。取值范围为[0, 1.0]，超出取值范围时会返回错误码1300016。在动画结束时恢复为1.0。  该参数以float32精度存储，通过[getWindowTransitionAnimation()](arkts-apis-window-window.md#getwindowtransitionanimation20)获取的值可能因系统内的double与float转换导致精度截断而与传入值存在细微差异。 |

## StartAnimationParams20+

启动动画配置。

仅对同应用的不同ability间跳转生效。

仅对全屏应用生效。

**设备行为差异：** 该接口在Phone设备的非[自由多窗模式](../harmonyos-guides/window-terminology.md#free-windows自由多窗模式)、Tablet设备的非[自由多窗模式](../harmonyos-guides/window-terminology.md#free-windows自由多窗模式)且非电脑模式下可正常调用，在其他设备、[自由多窗模式](../harmonyos-guides/window-terminology.md#free-windows自由多窗模式)或电脑模式下调用不生效也不报错。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AnimationType](arkts-apis-window-e.md#animationtype20) | 否 | 否 | 窗口动画类型，用于指定窗口启动时使用的动画效果，如淡入淡出等。 |

## WindowCreateParams20+

应用启动时的窗口参数配置。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| animationParams | [StartAnimationParams](arkts-apis-window-i.md#startanimationparams20) | 否 | 是 | 启动动画参数配置。默认值为undefined，若不配置将保持系统默认动效。 |
| needAnimation23+ | boolean | 否 | 是 | 是否启用窗口创建动效。  传入true时，跟随系统默认动效。传入false时，表示关闭窗口创建动效，仅在[自由窗口状态](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)的情况下生效。  此参数不填时，默认为undefined，跟随系统默认动效。  **模型约束：** 此接口仅可在Stage模型下使用。 |
| minimizeOnStart | boolean | 否 | 是 | 窗口是否以最小化状态启动。  true表示当前窗口以最小化状态启动，false表示窗口启动到前台。默认值为false。  仅在同应用间传递参数生效；如果拉起的主窗口已经在前台，传true和false都不生效不报错；如果拉起的主窗口已经在后台，传true不生效不报错，传false生效；如果主窗首次启动，传true和false都生效。  **设备行为差异：** 该参数在PC/2in1设备、其他设备的电脑模式中可正常调用，在其他设备和其他模式中作为入参使用时，不生效不报错。  **起始版本：** 26.0.1  **模型约束：** 此接口仅可在Stage模型下使用。 |
| excludeFromDock | boolean | 否 | 是 | 是否屏蔽Dock栏图标及预览窗。  true表示当前窗口屏蔽Dock栏图标及预览窗，false表示窗口正常显示Dock栏图标及预览窗。默认值为undefined，不改变Dock栏图标及预览窗的显示。  仅在同应用间传递参数生效；需要被拉起方添加应用图标到状态栏；被拉起的主窗在前台时设置无效。  **设备行为差异：** 该参数在PC/2in1设备、其他设备的电脑模式中可正常调用，在其他设备和其他模式中作为入参使用时，不生效不报错。  **起始版本：** 26.0.1  **模型约束：** 此接口仅可在Stage模型下使用。 |
| excludeFromRecent | boolean | 否 | 是 | 是否屏蔽多任务视图预览窗。  true表示当前窗口屏蔽多任务视图预览窗，false表示窗口正常显示多任务视图预览窗。默认值为undefined，不改变多任务视图预览窗的显示。  仅在同应用间传递参数生效；需要被拉起方添加应用图标到状态栏；被拉起的主窗在前台时设置无效。  **设备行为差异：** 该参数在PC/2in1设备、其他设备的电脑模式中可正常调用，在其他设备和其他模式中作为入参使用时，不生效不报错。  **起始版本：** 26.0.1  **模型约束：** 此接口仅可在Stage模型下使用。 |

## Callback15+

Callback<T, V = void> {

(data: T): V;

}

通用回调函数。

开发者在使用时，可自定义data的参数类型，回调函数返回对应类型的信息。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | T | 是 | 回调函数调用时需要传入T类型的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| V | 回调函数需要返回V类型的返回值。 |

## RotationChangeInfo19+

窗口旋转变化时的窗口信息。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [RotationChangeType](arkts-apis-window-e.md#rotationchangetype19) | 否 | 否 | 窗口旋转事件类型，如窗口即将旋转、窗口旋转结束等。 |
| orientation | number | 否 | 否 | 窗口显示方向。  - 0表示竖屏。  - 1表示反向横屏。  - 2表示反向竖屏。  - 3表示横屏。  开发者在使用时，需要注意该方向与display对象的属性orientation含义不一致。 |
| displayId | number | 否 | 否 | 窗口所在屏幕ID，该参数为整数。 |
| displayRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 窗口所在屏幕旋转后的矩形区域大小。 |

## RotationChangeResult19+

应用在窗口旋转变化时返回的信息，系统会根据此信息改变当前窗口矩形区域大小。当返回主窗口旋转变化的信息时，系统不改变主窗口的大小。

应用窗口与系统窗口大小存在限制，具体限制与相关规则可见[resize](arkts-apis-window-window.md#resize9)。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| rectType | [RectType](arkts-apis-window-e.md#recttype19) | 否 | 否 | 窗口矩形区域坐标系类型，用于指定窗口矩形区域使用的坐标系，如屏幕坐标系、父窗口坐标系等。 |
| windowRect | [Rect](arkts-apis-window-i.md#rect7) | 否 | 否 | 相对于屏幕或父窗坐标系的窗口矩形区域信息。 |

## OrientationResult

设置窗口显示方向的执行结果。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| executionResult | [OrientationExecutionResult](arkts-apis-window-e.md#orientationexecutionresult) | 否 | 否 | 窗口显示方向的执行结果枚举，表示设置窗口显示方向的操作结果，例如生效、不生效、挂起等。 |

## SubWindowOptions11+

子窗口创建参数。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| title11+ | string | 否 | 否 | 子窗口标题。标题显示区域最右端不超过系统三键区域最左端，超过部分以省略号表示。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| decorEnabled11+ | boolean | 否 | 否 | 子窗口是否显示标题栏。true表示子窗口显示标题栏，false表示子窗口不显示标题栏。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| isModal12+ | boolean | 否 | 是 | 子窗口是否启用模态属性，仅当子窗口未启用独立子窗属性，即未设置zLevelAboveParentLoosened时生效。true表示子窗口启用模态属性，false表示子窗口禁用模态属性。不设置，则默认为false。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| modalityType14+ | [ModalityType](arkts-apis-window-e.md#modalitytype14) | 否 | 是 | 子窗口模态类型，仅当子窗口启用模态属性（即[isModal](arkts-apis-window-i.md#subwindowoptions11)为true）时可设置并生效，否则设置该参数会抛异常（抛出错误码[401](errorcode-universal.md#section401-参数检查失败)）。不设置，则默认为WINDOW\_MODALITY。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| windowRect18+ | [Rect](arkts-apis-window-i.md#rect7) | 否 | 是 | 子窗口矩形区域，其中子窗口存在大小限制，具体参考[resize()](arkts-apis-window-window.md#resize9)方法。不设置且未调用[showWindow()](arkts-apis-window-window.md#showwindow9)显示前，则默认为{left: 0, top: 0, width: 0, height: 0}。具体参考[子窗口开发指导](../harmonyos-guides/subwindow-guide.md)。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| zLevel18+ | number | 否 | 是 | 子窗口层级级别，仅当子窗口未启用模态属性，即未设置isModal时生效。该参数应为整数，取值范围为[-10000, 10000]，浮点数输入将向下取整。不设置，则默认为0。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| maximizeSupported19+ | boolean | 否 | 是 | 子窗口是否支持最大化特性。true表示子窗口支持最大化，false表示子窗口不支持最大化。不设置，则默认为false。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。  **设备行为差异：** 该参数在支持并处于[自由窗口](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)状态的设备上可正常调用；在不支持[自由窗口](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)状态的设备上，作为入参使用时，对应接口不生效不报错；在支持但不处于[自由窗口](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)状态的设备上，作为入参使用时，对应接口不生效不报错，切换到[自由窗口](../harmonyos-guides/window-terminology.md#freeform-window自由窗口)状态后生效。 |
| outlineEnabled20+ | boolean | 否 | 是 | 子窗口是否显示描边。true表示子窗口显示描边，false表示子窗口不显示描边。不设置，则默认为false。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。  **设备行为差异：** 该参数在PC/2in1设备、其他设备的电脑模式中可正常调用，在其他设备和其他模式中作为入参使用时，对应接口不生效不报错。 |
| zLevelAboveParentLoosened | boolean | 否 | 是 | 子窗口是否是[独立子窗](../harmonyos-guides/window-type-overview.md#辅助窗口)。true表示子窗口是独立子窗，false表示子窗口不是独立子窗。不设置，则默认为false。  **起始版本：** 26.0.0  **元服务API：** 从API版本26.0.0开始，该接口支持在元服务中使用。  **模型约束：** 此接口仅可在Stage模型下使用。 |

## KeyFramePolicy20+

关键帧的策略配置。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| enable | boolean | 否 | 否 | 是否开启关键帧。true表示开启关键帧策略，在拖拽窗口时会按照关键帧布局进行切换；false表示关闭关键帧策略，窗口拖拽时平滑过渡。 |
| interval | number | 否 | 是 | 设置关键帧布局切换的拖拽时间间隔，单位为毫秒，默认值为1000。表示拖拽持续该时间后将触发布局切换，值越大需要拖拽越久才会切换。取值为正整数，浮点数向下取整。与distance判断为或的关系：满足其一即开始布局切换。 |
| distance | number | 否 | 是 | 设置关键帧布局切换的拖拽距离间隔，单位为px，默认值为1000。表示拖拽距离达到该值后将触发布局切换，值越大需要拖拽越远才会切换。取值为0或正整数，浮点数向下取整。设置为0时，忽略拖拽距离因素，仅通过interval判断是否切换。与interval判断为或的关系：满足其一即开始布局切换。 |
| animationDuration | number | 否 | 是 | 设置关键帧布局的动效切换时间，单位为毫秒，默认值为100。取值为0或正整数，浮点数向下取整。 |
| animationDelay | number | 否 | 是 | 设置关键帧布局切换动效延迟时间，单位为毫秒，默认值为100。取值为0或正整数，浮点数向下取整。 |

## MainWindowInfo21+

主窗口信息。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| displayId | number | 否 | 否 | 主窗口所在的屏幕ID，该参数应为正整数。 |
| windowId | number | 否 | 否 | 主窗口ID，该参数应为正整数。 |
| showing | boolean | 否 | 否 | 主窗口的前后台状态。true表示主窗口在前台，false表示主窗口不在前台。 |
| label | string | 否 | 否 | 主窗口的任务名称。 |

## WindowSnapshotConfiguration21+

主窗口截图的配置项。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| useCache | boolean | 否 | 是 | 是否使用主窗口的已有截图。默认值为true。 true表示使用主窗口的已有截图，若主窗口无保存的截图，则使用主窗口的最新截图。false表示使用主窗口的最新截图。 |
