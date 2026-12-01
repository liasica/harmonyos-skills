---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/changelogs-ux-7001
title: UX样式或效果的变更
breadcrumb: 版本说明 > 更多版本 > 26.0.0 > OS平台能力 > OS平台行为变更说明 > 26.0.0 Beta1引入的行为变更 > UX样式或效果的变更
category: harmonyos-releases
scraped_at: 2026-12-01T17:17:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:fe085c4a8e77cf75729961413dde83147724d0c91d7d49b649fbc1153f42a070
---

## notofonts三方件小语种字体升级变更

**变更原因**

当前版本存在错别字的问题，变更后可修复错别字和优化数学字符的显示。

**变更影响**

此变更涉及应用适配。

变更前：蒙古语（NotoSansMongolian-Regular.ttf）、天城体（NotoSansDevanagari[wdth,wght].ttf）、缅甸语（NotoSansMyanmar[wdth,wght].ttf）部分显示不正确。

变更后：蒙古语（NotoSansMongolian-Regular.ttf）、天城体（NotoSansDevanagari[wdth,wght].ttf）、缅甸语（NotoSansMyanmar[wdth,wght].ttf）显示正确，部分数学符号字体（NotoSansMath-Regular.ttf）显示变大。

**起始 API Level**

11

**变更的接口/组件**

不涉及

**适配指导**

数学符号变大后，显示更清晰，效果会更好。由于数学符号变大，可能出现界面排版变动，需要应用根据实际情况调整界面排版。

## 表单类组件触摸热区最小高度变更

**变更原因**

按钮尺寸设置为ControlSize.SMALL的[Button](../harmonyos-references/ts-basic-components-button.md)组件、[样式为Button的Toggle](../harmonyos-references/ts-basic-components-toggle.md)、[Select](../harmonyos-references/ts-basic-components-select.md)、[Chip](../harmonyos-references/ohos-arkui-advanced-chip.md)、[ChipGroup](../harmonyos-references/ohos-arkui-advanced-chipgroup.md)组件触摸热区当前最小高度28vp，点击范围小，不易操作。

**变更影响**

此变更涉及应用适配。

**说明** 

此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于26.0.0时生效。

* 变更前：组件默认触摸热区高度最小为28vp。
* 变更后：组件默认触摸热区高度最小为32vp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/UF9oDbMuR4SesNDP8BcMGA/zh-cn_image_0000002607653205.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=924C5CDDEB852E409309C572974AA52DB8AA3977AC7A7FEFCFB0F7AC1C35306A)

**起始 API Level**

Button：7

Toggle：8

Select：8

Chip：11

ChipGroup：12

**变更的接口/组件**

按钮尺寸设置为ControlSize.SMALL的Button组件、Button模式的Toggle、Chip、ChipGroup和Select组件。

**适配指导**

默认行为变更，应注意变更后的行为是否对整体应用逻辑产生影响，如开发者期望恢复默认触摸热区，可使用如下方法重置组件的触摸热区，恢复为与组件实际大小一致。如果开发者自定义了组件高度或热区，触摸热区随自定义大小生效。

```ts
@Entry
struct ButtonExample {
  build() {
    Button('xxxxx')
      .controlSize(ControlSize.SMALL)
      .responseRegion(undefined)
  }
}
```

## 内置文本的组件文本样式优化

**变更原因**

部分ArkUI组件内置了文本功能，文本存在孤字换行、小语种（藏语、缅甸语）行高异常截断、文本按单词换行导致单词截断的问题。为提升组件内文本的可阅读性，针对上述三种场景进行默认优化。

**变更影响**

此变更涉及应用适配。

**说明** 

此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于26.0.0时生效。

**场景一：孤字换行优化**

变更前：系统语言为中文时，组件内文本显示换行后存在单独文字，孤字会独立在一行显示。

变更后：系统语言为中文时，组件内文本显示换行后存在单独文字，前一行尾部的文字会跟随显示到第二行，不会出现孤字显示一行的情况。

孤字换行变更前后效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/nYunTr68QCOXWpeo7OQWrw/zh-cn_image_0000002577173246.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=F02E3F6DF7CDBFF7E15D167CCD60D2FAC1F0CEA5A471FDB82E208F8CFC65908D)

**场景二：小语种行高优化**

变更前：系统语言为小语种（藏语、缅甸语）时，文本显示存在重叠，截断的问题。

变更后：系统语言为小语种（藏语、缅甸语）时，文本显示时行高会自动调整，不会出现文本重叠和截断的现象。

小语种行高优化变更前后效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/Fj2AG0S5RUiXhfG8Kfs5Hg/zh-cn_image_0000002577333224.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9B8F13753725D913824900200226C4B388442C48C53DB40A03F0B27D58386F4)

**场景三：单词换行改为音节换行**

变更前：系统语言为英语、意大利语等外语时，组件内文本的单词较长时会按照单词换行的方式进行换行，如果单词长度超过显示宽度，单词会被截断。

变更后：系统语言为英语、意大利语等外语时，组件内文本的单词较长时会按照音节换行的方式进行换行，同一个单词内部换行后会使用连词符连接，不会出现单词截断问题。

文本按单词换行改为按音节换行变更前后效果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/gdN0eIocTYu1KLnSHmJPwg/zh-cn_image_0000002607733199.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F986C02998AC5A70402386FA2C5CAD7199C36DA4F47DF695CE5C94929C17BF)

**起始 API Level**

12

**变更的接口/组件**

[bindPopup](../harmonyos-references/ts-universal-attributes-popup.md#bindpopup)，[bindTips](../harmonyos-references/ts-universal-attributes-tips.md#bindtips)，[showToast](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showtoast)，[openToast](../harmonyos-references/arkts-apis-uicontext-promptaction.md#opentoast18)，[Menu](../harmonyos-references/ts-basic-components-menu.md)，[MenuItem](../harmonyos-references/ts-basic-components-menuitem.md)，[Slider](../harmonyos-references/ts-basic-components-slider.md)，[Select](../harmonyos-references/ts-basic-components-select.md)，[showAlertDialog](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showalertdialog)，[showActionSheet](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showactionsheet)，[showActionMenu](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showactionmenu11)，[showDialog](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showdialog)，[ArcButton](../harmonyos-references/ohos-arkui-advanced-arcbutton.md)，[Search](../harmonyos-references/ts-basic-components-search.md)，[Hyperlink](../harmonyos-references/ts-container-hyperlink.md)，[Marquee](../harmonyos-references/ts-basic-components-marquee.md)，[TextClock](../harmonyos-references/ts-basic-components-textclock.md)，[Badge](../harmonyos-references/ts-container-badge.md)，[Chip](../harmonyos-references/ohos-arkui-advanced-chip.md)，[ChipGroup](../harmonyos-references/ohos-arkui-advanced-chipgroup.md)，[SegmentButton](../harmonyos-references/ohos-arkui-advanced-segmentbutton.md)，[SegmentButtonV2](../harmonyos-references/ohos-arkui-advanced-segmentbuttonv2.md)，[bindSheet](../harmonyos-references/ts-universal-attributes-sheet-transition.md#bindsheet)，[Dialog](../harmonyos-references/ohos-arkui-advanced-dialog.md)，[showDatePickerDialog](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showdatepickerdialog)，[showTimePickerDialog](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showtimepickerdialog)，[showTextPickerDialog](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showtextpickerdialog)，[CalendarPickerDialog](../harmonyos-references/ts-methods-calendarpicker-dialog.md)

**适配指导**

1. 默认效果变更，组件内置文本的换行策略、行高变化后，组件的布局大小存在变化，应用需根据实际显示效果进行调整适配。
2. 变更针对的是系统设置的语言，而非应用实际使用的语言。比如当前应用并未适配藏语和缅甸语，当用户将系统语言切换为藏语或缅甸语后，应用显示的文本依然为中文，但仍会受到本次文本样式变更的影响，行高会自动撑开，相关组件布局大小会发生改变。

## Dialog、Toast、AlphabetIndexer和文本选择菜单默认开启沉浸式系统材质

**变更原因**

ArkUI组件支持对接沉浸式系统材质功能，为减少应用适配成本，部分高频组件默认开启沉浸式系统材质功能。组件范围为所有的弹出框Dialog、Toast、AlphabetIndexer和文本选择菜单。

**变更影响**

此变更涉及应用适配。

**说明** 

此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于26.0.0时生效。

* 变更前：所有组件默认均不开启沉浸式系统材质。
* 变更后：Dialog、Toast、AlphabetIndexer和文本选择菜单默认开启沉浸式系统材质。

**起始 API Level**

12

**变更的接口/组件**

涉及接口：

* [showAlertDialog](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showalertdialog)
* [showActionSheet](../harmonyos-references/arkts-apis-uicontext-uicontext.md#showactionsheet)
* [showActionMenu](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showactionmenu11)
* [showDialog](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showdialog)
* [openCustomDialog](../harmonyos-references/arkts-apis-uicontext-promptaction.md#opencustomdialog12)
* [自定义弹窗 (CustomDialog)](../harmonyos-references/ts-methods-custom-dialog-box.md)
* [日历选择器弹窗 (CalendarPickerDialog)](../harmonyos-references/ts-methods-calendarpicker-dialog.md)
* [日期滑动选择器弹窗 (DatePickerDialog)](../harmonyos-references/ts-methods-datepicker-dialog.md)
* [时间滑动选择器弹窗 (TimePickerDialog)](../harmonyos-references/ts-methods-timepicker-dialog.md)
* [文本滑动选择器弹窗 (TextPickerDialog)](../harmonyos-references/ts-methods-textpicker-dialog.md)
* [showToast](../harmonyos-references/arkts-apis-uicontext-promptaction.md#showtoast)
* [openToast](../harmonyos-references/arkts-apis-uicontext-promptaction.md#opentoast18)
* [AlphabetIndexer](../harmonyos-references/ts-container-alphabet-indexer.md)
* [文本选择菜单](../harmonyos-references/ts-basic-components-text.md#copyoption9)

沉浸式系统材质效果和设备算力相关，详见[系统材质](../harmonyos-references/arkts-apis-uimaterial.md)。变更前后的效果图如下。

Dialog变更前后的效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/VJa_CbdES6apIxZ712iP2w/zh-cn_image_0000002607653207.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=51631F45D65271E64B4F35EAE20C3ABEF4F78B6DE01539708FE7DB376DBFA503)

Toast变更前后的效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/FL5MWX1eTTGsDEMtEkvjLQ/zh-cn_image_0000002577173248.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8DB82AF051DD8F8C5FD59A43E9B49FBA525C994DDF8EA3B8537873F8DA542C0)

AlphabetIndexer变更前后的效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/k6SWkUdwQBy0ua3khsjJaQ/zh-cn_image_0000002577333226.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9CF3A552D7F74C5080C537CFE3D00A91C1248B307084FD9EC78C09E3F00C7D)

文本选择菜单变更前后的效果图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/NucBQWbTST-FErG04vAKlw/zh-cn_image_0000002607733201.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=524086A102C32589B38BDE2629422220A8A24779CB6A2AFD6461FFC78F80EC43)

**适配指导**

1. 当开发者主动为上述组件配置了背景色、背景模糊、阴影和边框样式时，沉浸式系统材质不会默认生效，如开发者期望沉浸式系统材质生效，建议删除自定义的背景色、背景模糊、阴影和边框样式设置。
2. 如果开发者不期望开启沉浸式系统材质功能，可通过应用级开关能力，强制禁止应用内所有组件使用沉浸式系统材质。

   在[module.json5](../harmonyos-guides/module-configuration-file.md)文件中配置metadata（仅在entry类型的module中配置生效），将value设置为"disable"即可禁用所有组件的沉浸式系统材质。

   ```ts
   {
     "module": {
       // ...
       "type": "entry",
       // ...
       "metadata": [{
         "name": "ohos.arkui.UIMaterial.state",
         "value": "disable"
       }]
       // ...
     }
   }
   ```

   更多配置说明参见[MaterialState](../harmonyos-references/arkts-apis-uimaterial.md#materialstate)。
3. 如果开发者仅想关闭部分组件的沉浸式系统材质，可通过组件提供的组件级接口关闭指定组件的沉浸式系统材质功能。

   为需要关闭材质的组件设置[systemMaterial](../harmonyos-references/ts-universal-attributes-image-effect.md#systemmaterial)为uiMaterial.Material.[empty](../harmonyos-references/arkts-apis-uimaterial.md#empty)。

   ```ts
   import { uiMaterial } from '@kit.ArkUI';

   this.getUIContext().getPromptAction().showToast({
     message: 'Toast Content',
     // 关闭指定组件的沉浸式系统材质
     systemMaterial: uiMaterial.Material.empty
   });
   ```

## 半模态居中弹窗最大高度变更

**变更原因**

UX规格变更，当前半模态最大高度限制为窗口短边长度的90%，可能导致半模态与信号栏重叠。

**变更影响**

此变更不涉及应用适配。

**说明** 

此变更已做版本隔离，变更仅在应用的targetSdkVersion设置为大于等于26.0.0时生效。

变更前：

半模态居中弹窗最大高度：取“短边长度\*90%”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/8_Yeid5GRoGvcTSURoNcLA/zh-cn_image_0000002607653209.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFF7D489B8B99805F89902AB1492A09F595C1702776337C2A7EB13BA654F431B)

变更后：

半模态居中弹窗最大高度：取“短边长度\*90%”、“窗口高度-信号栏高度\*2”两者中的最小值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/GeLvDpTKSWypUPgQ5W_I9g/zh-cn_image_0000002577173250.png?HW-CC-KV=V1&HW-CC-Date=20261201T091743Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB68D8095CA30F6672AE689C8F54E95FDC3F6DCF1B6A945D6725FD541CCE8645)

**起始 API Level**

12

**变更发生版本**

从OpenHarmony SDK 7.0.0.19开始。

**变更的接口/组件**

[CENTER](../harmonyos-references/ts-universal-attributes-sheet-transition.md#sheettype11枚举说明)

**适配指导**

1. UX规格变更，无需适配。
2. 若半模态达到最大高度后，内容布局存在截断，可通过[height](../harmonyos-references/ts-universal-attributes-sheet-transition.md#sheetoptions)属性调整半模态高度。
