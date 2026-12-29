---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-hadss-dialoghub
title: 基于DialogHub的通用弹窗
breadcrumb: 最佳实践 > 布局与弹窗 > 基于DialogHub的通用弹窗
category: best-practices
scraped_at: 2026-12-29T10:56:48+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:227f13aca025120d4b41ccdec256b768ec2a075cda1ea46fb75df616d7f01241
---

## 概述

在HarmonyOS开发中，弹窗是每个应用都会遇到的场景，其重要性不容忽视。一方面，弹窗可以作为一种即时反馈机制，向用户传递重要的信息或提示，如登录提示、网络请求状态、操作确认等。这些弹窗通常具有模态或半模态特性，能够暂时阻断用户的其他操作，确保用户能够注意到并处理这些信息。另一方面，弹窗还可以用于展示广告、推广内容或引导用户进行下一步操作。例如，在App首页或某些关键页面，通过弹窗展示全屏广告或引导用户参与某项活动，可以有效地提升用户参与度。为了方便开发者在HarmonyOS上高效使用不同的弹窗能力，DialogHub解决方案应运而生。

DialogHub作为ArkUI弹窗能力的解决方案，提供了以下功能特性：

1. **页面级弹窗能力**

   确保弹窗与页面生命周期紧密绑定，页面销毁时自动清理弹窗资源。

   在页面切换或导航时，自动检查并隐藏旧页面的弹窗。
2. **弹窗管理能力**

   提供弹窗状态管理，区分弹窗是否正在显示、是否已关闭。

   提供监听机制，允许开发者在弹窗状态变化时执行自定义逻辑，包括弹出、即将弹出、关闭、即将关闭4种状态。
3. **简化创建弹窗流程**

   精简链式调用的API设计，确保常用弹窗可以通过简洁的语法创建。

   提供默认配置，减少不必要的参数设置，提高调用效率。
4. **自定义弹窗模板提升易用性**

   允许开发者自定义模板并保存到模板库中，便于后续复用。
5. **层级管理、手势透传等多种自定义配置属性**

   提供更灵活的层级管理机制，允许开发者动态调整弹窗的Z轴顺序。

   提供层级冲突的解决策略，如新旧置顶弹窗的解决策略。

   允许开发者自定义手势透传的行为，如是否允许手势穿透弹窗作用到底层页面。

   提供更多自定义属性，如弹窗的动画效果、背景颜色、圆角半径等。
6. **弹窗刷新机制**

   提供属性值的动态更新机制，允许开发者在弹窗显示过程中修改属性。

本文主要以实际开发中的各项场景为例，介绍DialogHub的使用。

## 实现原理

* **弹窗能力：** 基于ArkUI框架中的OverlayManager和bindSheet能力实现。OverlayManager（参考[Class (OverlayManager)](../harmonyos-references/arkts-apis-uicontext-overlaymanager.md)）为弹窗提供一个可以覆盖在其他UI元素之上的显示层，而[bindSheet](../harmonyos-references/ts-universal-attributes-sheet-transition.md#bindsheet)则支持将弹窗与特定的页面或组件绑定，实现更精细的控制。
* **页面级弹窗控制：** 通过UIObserver（参考[Class (UIObserver)](../harmonyos-references/arkts-apis-uicontext-uiobserver.md)）实时监听应用内的路由变化，当路由发生变化时，触发相应的回调，从而允许DialogHub根据当前页面的状态来决定是否显示或隐藏弹窗。

## 开发流程

**前提**

开发者参考[DialogHub简介](https://gitcode.com/openharmony-sig/dialoghub)进行安装配置。

开发者调用init()接口并传入UIContext以初始化DialogHub。

```typescript
DialogHub.init(this.getUIContext());
```

### 弹窗能力开发流程

通过DialogHub直接创建弹窗然后进行显示或者销毁。

1. **获取弹窗构造器：**

   调用DialogHub的getToast()等接口，获取不同类型的弹窗构造器DialogBuilder。

   ```typescript
   DialogHub.getToast();
   ```
2. **配置弹窗内容：**

   调用DialogBuilder的setContent()、setAnimation()等接口，配置弹窗的具体内容、动画效果、样式等。

   ```typescript
   DialogHub.getToast()
     .setContent(wrapBuilder(TextToastBuilder), new TextToastParams(CommonConstant.TOAST_TITLE))
     .setAnimation({ dialogAnimation: AnimationType.UP_DOWN })
     .setConfig({ dialogBehavior: { isModal: true } })
     .setStyle({ backgroundColor: $r('sys.color.background_primary') });
   ```
3. **创建弹窗实例：**

   调用DialogBuilder的build()接口，创建弹窗实例InfDialog对象。

   ```typescript
   let dialog: InfToast = DialogHub.getToast()
   // ...
     .build();
   ```
4. **显示与销毁弹窗：**

   调用InfDialog对象的show()方法显示弹窗。

   ```typescript
   dialog.show();
   ```

   调用InfDialog对象的dismiss()方法销毁弹窗。

   ```typescript
   dialog.dismiss();
   ```

### 模板复用能力开发流程

开发者自定义模板并注册到模板库中，便于后续复用。

1. **创建弹窗模板构造器：**

   调用DialogHub的createToastTemplate()等接口，创建不同类型弹窗的模板构造器DialogTemplate。

   ```typescript
   DialogHub.createToastTemplate('SimpleToast');
   ```
2. **配置模板内容：**

   调用DialogTemplate的setContent()、setAnimation()等接口，配置模板的具体内容、动画效果、样式等。

   ```typescript
   DialogHub.createToastTemplate('SimpleToast')
     .setContent(wrapBuilder(TextToastBuilder), new TextToastParams(CommonConstant.TOAST_TITLE))
     .setAnimation({ dialogAnimation: AnimationType.UP_DOWN })
     .setConfig({ dialogBehavior: { isModal: true } })
     .setStyle({ backgroundColor: $r('sys.color.background_primary') });
   ```
3. **注册模板：**

   调用DialogTemplate的register()接口，将配置好的模板注册并存储。

   ```typescript
   DialogHub.createToastTemplate('SimpleToast')
   // ...
     .register();
   ```
4. **获取并使用弹窗模板：**

   调用DialogHub的getToastTemplate()等接口，根据模板名称获取对应的DialogBuilder。

   然后按照弹窗能力开发流程中的步骤2~4，使用DialogBuilder配置并显示弹窗。

   ```typescript
   DialogHub.getToastTemplate('SimpleToast')
   ?.setAnimation({ dialogAnimation: AnimationType.FADE_IN_AND_OUT })
     .build()
     .show();
   ```

   **说明** 

   获取模板后配置的属性（如动画、位置等）只针对当前弹窗对象生效，不会修改模板内容。
5. **（可选）更新模板：**

   调用DialogHub的updateToastTemplate()、updatePopupTemplate()等接口，更新对应模板名称的配置，并重新注册。

   ```typescript
   DialogHub.updateToastTemplate('SimpleToast')
   ?.setStyle({ backgroundColor: Color.Blue })
     .register();
   ```
6. **（可选）删除模板：**

   调用DialogHub的removeTemplate()接口，删除对应模板名称的弹窗模板。

   ```typescript
   DialogHub.removeTemplate('SimpleToast');
   ```
7. **（可选）判断模板是否存在：**

   调用DialogHub的isTemplateExist()接口，判断指定模板名称的弹窗模板是否已被注册。

   ```typescript
   DialogHub.isTemplateExist('SimpleToast');
   ```

## 常见业务弹窗

### 纯文本有持续时间的提示窗

一个简单的文本Toast弹窗，到达指定时间后消失。setDuration()设置Toast持续时间。

```typescript
DialogHub.getToast()
  .setContent(wrapBuilder(TextToastBuilder))
  // ...
  .setConfig(CommonConstant.CUSTOM_SAMPLE_CONFIG)
  .setDuration(CommonConstant.DURATION_3000)
 .build()
 .show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/fDoX8beuSJWiymycZTwWiA/en-us_image_0000003600199925.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A739B3BCD14DD6A3E201B5F0B3EE5A391233DD04EFEDCFF7E9A7ED55D97D7E7)

### 指定位置弹窗的非模态弹窗

在屏幕底部弹出SnackBar，该弹窗可以响应用户点击跳转页面或者关闭弹窗。

```typescript
this.specifiedLocationDialog = this.specifiedLocationDialog ?? DialogHub.getCustomDialog()
  .setOperableContent(wrapBuilder(SnackbarBuilder), (action: DialogAction) => {
    let param = new SnackbarParams(() => {
      action.dismiss();
    }, this.pageInfos);
    return param;
  })
  ?.setStyle({
    radius: '50%',
    backgroundColor: $r('sys.color.comp_background_gray')
  })
  .setConfig({
    dialogBehavior: { isModal: false, passThroughGesture: true },
    dialogPosition: {
      alignment: DialogAlignment.Bottom,
      offset: { dx: 0, dy: $r('app.float.specified_location_offset') }
    }
  })
  .build();
this.specifiedLocationDialog.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/JGOLXifDSoqaNhDKOxGkZQ/en-us_image_0000003600081437.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=78C94FE207FD3E34233B3EF1D46B81338D8B76AB496B76135AFEA0ADFEB9237D)

### 会定时消失且带弹出动效的弹窗

实现一个定时弹窗，6s自动关闭。

1. 通过setAnimation()设置弹窗弹出动效。
2. 通过dialog实例的updateContent()，定时动态刷新弹窗内容。

```typescript
if (!this.intervalsDisappearsDialog) {
  this.intervalsDisappearsDialog = DialogHub.getCustomDialog()
    .setContent(wrapBuilder(TimeToastBuilder), params)
    ?.setStyle({
      radius: '50%',
      backgroundColor: $r('sys.color.comp_background_gray')
    })
    .setAnimation({ dialogAnimation: AnimationType.UP_DOWN })
    .setConfig({
      dialogBehavior: { isModal: false, passThroughGesture: true },
      dialogPosition: {
        alignment: DialogAlignment.Top,
        offset: { dy: $r('app.float.popup_disappears_intervals_offset'), dx: 0 }
      }
    })
    .build();

  this.intervalsDisappearsDialog?.show();
  if (this.intervalID === -1) {
    this.intervalID = setInterval(() => {
      time -= 1;
      params.content = `${time} ${this.getParamString($r('app.string.SecondsClose').id)}`;
      this.intervalsDisappearsDialog?.updateContent(params);
      if (time <= 0 && this.intervalID) {
        clearInterval(this.intervalID);
        this.intervalsDisappearsDialog?.dismiss();
        this.intervalsDisappearsDialog = null;
        this.intervalID = -1;
      }
    }, CommonConstant.DURATION_1000);
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/7ekGxZ_8SAOVrAcDf1-KkQ/en-us_image_0000003600141384.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=263558B93A5E142F2A802979220B3E3D69C35B0A14EA6552F94E8E725475292C)

### 会避让键盘的弹窗

通过setConfig()的keyboardAvoidMode可以配置避让模式，CustomKeyboardAvoidMode.CONTENT\_AVOID为弹窗内容避让。

requestFocusWhenShow配置为true，弹窗显示时，弹窗自动获焦。

```typescript
if (forceFresh || this.avoidKeyboardDialog === null || this.avoidKeyboardDialog === undefined) {
  this.avoidKeyboardDialog = DialogHub.getCustomDialog()
    .setContent(wrapBuilder(InputBuilder), param)
    // ...
    .setConfig({
      dialogBehavior: {
        isModal: false,
        passThroughGesture: true,
        requestFocusWhenShow: true,
        keyboardAvoidMode: CustomKeyboardAvoidMode.CONTENT_AVOID,
        keyboardAvoidSpace: -12
      },
      dialogPosition: {
        alignment: DialogAlignment.Bottom,
        offset: { dx: 0, dy: -28 }
      }
    })
    .build();
}
this.avoidKeyboardDialog.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/_3ZDNYvGTmeQ8WvTtFZ5VA/en-us_image_0000003600199926.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE0578AD9E22203B7EF7E33214FB8BA210FC26E72D945E9C487F7BF2587673B6 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/fDBQ3VfCTGWeFYYR94m_5g/en-us_image_0000003600081438.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=54D308F1BF6E9F7BB5B1B9F7D3E6AECF4BBF35417CA0BFE462E3271737129F40 "Click to enlarge")

### 指向选定组件的带箭头弹窗

通过getPopup()构造Popup弹窗实例，setStyle()中enableArrow、arrowOffset、arrowWidth、arrowHeight可配置箭头属性；

setConfig()中preferPlacement可配置箭头偏向。

**说明** 

绑定组件需要调用setComponentTargetId(targetCompId)，targetCompId组件id标识确保唯一，否则会报错且弹窗位置异常。

```typescript
this.arrowPointingPopup = DialogHub.getPopup()
// ...
  .setComponentTargetId('PopupDialog1')
  .setStyle({
    edgePadding: this.edgePadding
  })
  .setConfig({
    dialogPosition: {
      preferPlacement: Placement.Bottom
    }
  })
  .build();
this.arrowPointingPopup.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Mjwp33heS1GT4-DyR1YWsQ/en-us_image_0000003600141385.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5E3F710DB959297C0D08C648DBFFD7D7C025AB0D42AAD29914AAA4C954B5E19)

### 点击蒙层自动关闭的弹窗

弹出此类型弹窗需要打开isModal蒙层开关，并将autoDismiss设置为true。

```typescript
this.maskCloseDialog = this.maskCloseDialog ?? DialogHub.getCustomDialog()
// ...
  .setConfig({ dialogBehavior: { isModal: true, autoDismiss: true, passThroughGesture: false } })
  .build();
this.maskCloseDialog.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/-llTfarUT8yYZO3PaCSYFQ/en-us_image_0000003600199927.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=56C6FF428581C1745663A063952176B30FAEAF36E4D96691E798B8E282526103)

### 可主动关闭的弹窗

能够通过点击弹窗按钮关闭弹窗，设置弹窗Content时，调用setOperableContent()，并将DialogHub的Dismiss事件作为参数传递给Builder。

```typescript
this.activelyCloseDialog = this.activelyCloseDialog ?? DialogHub.getCustomDialog()
  .setOperableContent(wrapBuilder(ActiveCloseBuilder), (action: DialogAction) => {
    let param =
      new ActiveCloseParams(
        this.getParamString($r('app.string.LogOut').id),
        this.getParamString($r('app.string.LogOutTips').id),
        this.getParamString($r('app.string.Cancel').id),
        this.getParamString($r('app.string.Exit').id),
        () => {
          action.dismiss();
        },
        () => {
          action.dismiss();
        }
      );
    return param;
  })
  .setConfig({ dialogBehavior: { isModal: true, autoDismiss: false, passThroughGesture: false } })
  .build();
this.activelyCloseDialog.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/H2WgSAIeTC-eZXVtDxcNLg/en-us_image_0000003600081439.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DBFBE7ECEDAF5E5B051C6C00CDD22EA4E880C3571FDC0C855C8898B41728B5E)

### 能够动态调整高度的底部弹窗

实现动态调整弹窗高度，不同高度展示不同弹窗内容。

1. 获取DialogHub的Sheet类型弹窗实例。

   ```typescript
   this.adjustSheetDialog = DialogHub.getSheet()
   .setContent(wrapBuilder(SheetBuilder), { type: 0 } as SheetParams)
   .setStyle({
     preferType: SheetType.BOTTOM,
     detents: [CommonConstant.SHEET_MIDDLE, CommonConstant.SHEET_LARGE],
   })
   .setConfig({ enableOutsideInteractive: false, scrollSizeMode: ScrollSizeMode.CONTINUOUS })
   .setComponentTargetId(CommonConstant.ADJUST_SHEET_DIALOG_ID)
   .build();
   ```
2. 弹窗实例增加Sheet高度监听onHeightDidChange()，当高度变化到一定程度，updateContent()刷新弹窗内容。

   ```typescript
   this.adjustSheetDialog.addLifeCycleListener({
   onHeightDidChange: (h: number) => {
     let vpValue = this.getUIContext().px2vp(h);
     let keyboardHeight = this.mainWindow?.getWindowAvoidArea(window.AvoidAreaType.TYPE_KEYBOARD).bottomRect.height;
     if (this.isKeyboardShow) {
       this.getUIContext().getFocusController().clearFocus();
     }
     if (vpValue <= CommonConstant.SHEET_MIDDLE) {
       this.adjustSheetDialog?.updateContent({ type: 0 } as SheetParams);
     } else if (vpValue > CommonConstant.SHEET_MIDDLE && keyboardHeight === 0) {
       this.adjustSheetDialog?.updateContent({ type: 1 } as SheetParams);
     }
   },
   // ...
   });
   ```

**说明** 

sheet类型弹窗须调用setComponentTargetId(targetCompId)以实现页面级弹窗，并且保证绑定的组件id存在。

当前示例主要面向直板机等窄屏场景使用。因此对于如电脑、三折叠展开态等屏幕宽度大于600vp的场景，会自动隐藏对应入口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/tSjvAgGRR22BBD8y21-i1w/en-us_image_0000003600141386.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=8304E8ED573032F995A6792BBC5315165D30F96AE1DB2BBFD3D277D813C8958A "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/WRe-Da5zTU-LZBa31-VZSw/en-us_image_0000003600199928.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BF186FF3330378D5E8C9E50D4801D208ED7FFF80833F30E0CB66CE38B05062C "Click to enlarge")

### 应用感知弹窗的打开、关闭

1. 对弹窗实例增加生命周期，拦截弹窗的展示与销毁。

   ```typescript
   this.sensorDialog?.addLifeCycleListener({
   onWillShow: () => {
     this.isSensorDialogShow = true;
     return true;
   },
   onWillDismiss: (reason: DialogDismissReason) => {
     this.isSensorDialogShow = false;
     return true;
   }
   });
   ```
2. 直接获取弹窗状态。

   ```typescript
   // SHOW: visible, HIDE: hidden, DEFAULT: default state
   this.sensorDialog?.getStatus();
   ```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/yaVKOjNBRguIKvtRyvSHoQ/en-us_image_0000003600081440.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=47AFD6C97A02C564BCE3F304A073077424E748859A750BAA2F562F66F26F800E "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/_uNjXa2VQ7aeKQY59qsZoQ/en-us_image_0000003600141387.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC8955A3E848010E38943E409B74A14EA989FABD0C47B5694880C0616ABCC02 "Click to enlarge")

## 弹窗与周边的交互

### 弹窗存在时如何定义返回手势是退出页面或关闭弹窗

配置状态变量backCloseDialog，设置true表示返回手势作用于弹窗，false表示作用于页面。

```typescript
@State backCloseDialog: boolean = false;
```

在onBackPressed()中拦截手势并选择是退出页面还是关闭最上层弹窗。

```typescript
.onBackPressed(() => {
  if (this.backCloseDialog) {
    let tmp: DialogBackPressResult = DialogHub.dispatchBackPressToDialog();
    if (tmp !== DialogBackPressResult.NO_DIALOG) {
      return true;
    }
  }
  this.pageInfos.pop();
  return true;
})
```

### 用户可以透过弹窗内容操作页面

弹出Toast类型的弹窗，或者主动调用setConfig()设置passThroughGesture为true，可实现弹窗内容透传手势。

```typescript
let passThroughGestureDialog = DialogHub.getCustomDialog()
  .setOperableContent(wrapBuilder(SimpleCustomBuilder), (action: DialogAction) => {
    return new SimpleCustomParams(
      this.getParamString($r('app.string.Dialog').id),
      this.getParamString($r('app.string.passThroughDialog').id),
      () => {
        action.dismiss();
      });
  })
  .setConfig({
    dialogBehavior: {
      passThroughGesture: true
    }
  })
  .build();
```

```typescript
DialogHub.createCustomTemplate(CommonConstant.CUSTOM_TEMPLATE_SIMPLE)
  .setContent(wrapBuilder(TextToastBuilder))
  .setConfig({ dialogBehavior: { passThroughGesture: true, isModal: false } })
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/27PyqmTtQ7Kdfb91efRgvw/en-us_image_0000003600199929.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4C93F20A816CC6AECE7C6ADCC28828E454FB8991531D670B016A59EA6A3B185)

### 需要向页面返回数据的弹窗

给Builder参数传递修改页面数据的回调函数，在Builder里面进行调用。

```typescript
this.returnDataDialog = DialogHub.getCustomDialog()
  .setOperableContent(wrapBuilder(InputCallbackBuilder), (action: DialogAction) => {
    let parms = new InputCallbackParams(CommonConstant.UPDATE_TAG, () => {
      action.dismiss();
    }, (value) => {
      this.tagName = value;
    });
    return parms;
  })
  .setConfig({
    dialogBehavior: {
      isModal: true,
      autoDismiss: false,
      keyboardAvoidMode: CustomKeyboardAvoidMode.CONTENT_AVOID,
      keyboardAvoidSpace: 16
    }
  })
  .build();
this.returnDataDialog.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/S2NaVDBBTzOgSQ6PVTiy2g/en-us_image_0000003600081441.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=99527404146FB0DE8AD4E40AFAA809735EE3EAD066E6DF99C16724C43E2DA331 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/fhlocvmMQMijjdtAiLeoMA/en-us_image_0000003600141388.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C47C1920960FFC2D6E225D038EB8A180B756F7590CC410FA8B8B0DBE03DCAA3 "Click to enlarge")

### 父页面刷新正在展示的弹窗内容

修改Builder参数内容，再调用updateContent()进行修改。

```typescript
let params = new ProgressParams(this.getParamString($r('app.string.Uploading').id),
  CommonConstant.progressNameStart,
  CommonConstant.progressNameTotal);

this.updateByParentDialog = DialogHub.getCustomDialog()
  .setContent(wrapBuilder(ProgressBuilder), params)
  .setConfig({ dialogBehavior: { isModal: true, autoDismiss: false } })
  .build();
this.updateByParentDialog.show();
if (this.intervalID >= 0) {
  clearInterval(this.intervalID);
  this.intervalID = -1;
}
this.intervalID = setInterval(() => {
  params.value += 1;
  if (params.value >= CommonConstant.progressNameTotal && this.intervalID >= 0) {
    this.updateByParentDialog?.dismiss();
    clearInterval(this.intervalID);
  }
  this.updateByParentDialog?.updateContent(params);
}, CommonConstant.Interval_20);
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/B-n7uCcBTu2VWFWigHl2WQ/en-us_image_0000003600199930.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB2C3D7B2744A285D5A92C6621432F34A0F6B4611971CCE5720EE275B497525)

### 页面需要感知当前页面是否存在弹窗

DialogHub注册页面弹窗数监听，当前页面弹窗数量发生变化会触发。

```typescript
DialogHub.addEventListener(this.dialogNumberListener);
```

### 存在跳转链接的弹窗

点击弹窗上特定内容，跳转到其他页面。

router：在弹窗Builder里通过router模板跳转。

Navigation：将pageInfos传入弹窗Builder，然后在弹窗里进行push页面。

```typescript
let parms = new SkipParams(() => {
  this.skipDialog?.dismiss();
}, 1, this.pageInfos);
this.skipDialog?.updateContent(parms);
this.skipDialog?.updateConfig({
  dialogPosition: { offset: { dx: 0, dy: 0 } }
});
this.skipDialog?.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/pNB0IXKTTT6AlBQnIyuEEQ/en-us_image_0000003600081442.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=794BBE4D48C5906A11488623733E1A378306A69D8C4EF530BDA9388C9FB15D4A)

### 折叠屏展开态不同位置的弹窗

弹窗默认在屏幕中间；通过设置弹窗偏移量可以在不同位置进行弹窗。

弹窗在左半屏：

```typescript
let parms = new SkipParams(() => {
  this.skipDialog?.dismiss();
}, 1, this.pageInfos);
this.skipDialog?.updateContent(parms);
this.skipDialog?.updateConfig({
  dialogPosition: { offset: CommonConstant.LEFT_DIALOG_OFFSET }
});
this.skipDialog?.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/MSZU98L_SemUw3a1w7GcDQ/en-us_image_0000003600141389.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=120C23175A0591B680ADF43ADF158EF837F62155F93C66A8C13596A872882AE2)

弹窗在右半屏：

```typescript
let parms = new SkipParams(() => {
  this.skipDialog?.dismiss();
}, 1, this.pageInfos);
this.skipDialog?.updateContent(parms);
this.skipDialog?.updateConfig({
  dialogPosition: { offset: CommonConstant.RIGHT_DIALOG_OFFSET }
});
this.skipDialog?.show();
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/_pHJUppHTMGfY2vLg34J-g/en-us_image_0000003600199931.png?HW-CC-KV=V1&HW-CC-Date=20261229T025647Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CF48C387168440E4221A3D82E17CBDF8EBBD93ED1FF4F4C73BFF761EBDCCD61)

## 弹窗内容复用场景

### 通过自定义弹窗模版进行弹窗

1. 创建弹窗模板。

   ```typescript
   DialogHub.createToastTemplate(CommonConstant.MY_TEMPLATE_NAME)
   .setTextContent(CommonConstant.TOAST_DISPLAYED_CONTENT)
   // ...
   .setDuration(CommonConstant.TOAST_DISPLAY_DURATION)
   .register();
   ```
2. 直接弹出模板。

   ```typescript
   DialogHub.getToastTemplate(CommonConstant.MY_TEMPLATE_NAME)?.build()?.show();
   ```
3. 删除弹窗模板。

   ```typescript
   DialogHub.removeTemplate(CommonConstant.MY_TEMPLATE_NAME);
   ```
4. 随机修改弹窗模板背景色。

   ```typescript
   let r = (Math.ceil(Math.random() * 239 + 16) % 255).toString(16).padStart(2, '0');
   let g = (Math.ceil(Math.random() * 239 + 16) % 255).toString(16).padStart(2, '0');
   let b = (Math.ceil(Math.random() * 239 + 16) % 255).toString(16).padStart(2, '0');
   let color = '#ff' + r + g + b;
   DialogHub.updateToastTemplate(CommonConstant.MY_TEMPLATE_NAME)?.setStyle({
   backgroundColor: color
   }).register();
   ```
5. （可选）通过弹窗模板，定义本次弹出动画后弹出。

   ```typescript
   DialogHub.getToastTemplate(CommonConstant.MY_TEMPLATE_NAME)?.setAnimation({
   dialogAnimation: AnimationType.UP_DOWN
   }).build()?.show();
   ```

### 定义一个可复用的弹窗

将弹窗实例对象记录，下次弹窗复用。

```typescript
originalTemplateDialog?: InfToast;
```

```typescript
this.originalTemplateDialog =
  DialogHub.getToastTemplate(CommonConstant.MY_TEMPLATE_NAME)?.build();
```

```typescript
this.originalTemplateDialog?.show();
```

## 多个弹窗并存场景

### 新弹窗被已有弹窗抑制

* **弹窗A弹出时抑制弹窗B的弹出**

  可以通过弹窗A对象的getStatus()方法获取弹窗A的状态，以判断是否允许弹窗B弹出。

  ```typescript
  if (this.dialogA?.getStatus() !== DialogStatus.SHOW) {
    this.dialogB?.show();
  } else {
    this.tipsToast?.updateContent(new TextToastParams(`${this.getParamString($r('app.string.Dialog')
      .id)} B ${this.getParamString($r('app.string.PopupFailed').id)}`));
    this.tipsToast?.show();
  }
  ```
* **当前页面存在弹窗时抑制弹窗C的弹出**

  通过调用DialogHub的getCurrentPageDialogs()方法获取当前页面的弹窗数量，判断数量是否为0，并据此控制弹窗C的弹出。

  ```typescript
  if (DialogHub.getCurrentPageDialogs().length === 0) {
    this.dialogC?.show();
  } else {
    this.tipsToast?.updateContent(new TextToastParams(`${this.getParamString($r('app.string.Dialog')
      .id)} C ${this.getParamString($r('app.string.PopupFailed').id)}`));
    this.tipsToast?.show();
  }
  ```

### 开发者可以控制弹窗层级实现弹窗的相互覆盖

1. 设置弹窗层级setLayerIndex()。

   ```typescript
   this.dialogF = this.dialogF ??
   this.createMessageBuilder(`${this.getParamString($r('app.string.Dialog').id)} F`,
     CommonConstant.DIALOG_F_CONTENT)
     .setLayerIndex(CommonConstant.DIALOG_F_LAYER_INDEX)
     .build();
   ```
2. 设置置顶弹窗OLD\_FIRST（老置顶弹窗优先，新的置顶弹窗无法弹出）。

   ```typescript
   this.dialogG = this.dialogG ??
   this.createMessageBuilder(`${this.getParamString($r('app.string.Dialog').id)} G`,
     CommonConstant.DIALOG_G_CONTENT).setConfig({
     dialogBehavior: {
       layerPolicy: { alwaysTop: true, topDialogPriority: TopDialogPriority.OLD_FIRST }
     }
   }).build();
   ```
3. 设置置顶弹窗NEW\_FIRST（新弹窗优先，新的置顶弹窗弹出，老置顶弹窗被覆盖）。

   ```typescript
   this.dialogH = this.dialogH ??
   this.createMessageBuilder(`${this.getParamString($r('app.string.Dialog').id)} H`,
     CommonConstant.DIALOG_H_CONTENT).setConfig({
     dialogBehavior: {
       layerPolicy: { alwaysTop: true, topDialogPriority: TopDialogPriority.NEW_FIRST }
     }
   }).build();
   ```

## 常见问题

### 如何处理弹窗的获焦问题

* 对于Sheet类别的弹窗，弹窗弹出后的焦点行为与系统bindSheet保持一致。
* DialogHub提供的其他类别弹窗，如CustomDialog，在弹窗弹出时父页面的焦点默认不会转移到弹窗上。

  开发者可以配置弹窗的requestFocusWhenShow属性实现：弹窗弹出时，将页面的焦点转移到弹窗中。进而实现[会避让键盘的弹窗](bpta-hadss-dialoghub.md#会避让键盘的弹窗)的效果。

### Popup绑定组件，id报错

组件标识[id](../harmonyos-references/ts-universal-attributes-component-id.md#id)需要开发者保证唯一性。setComponentTargetId()设置绑定的组件id后，如果id有问题，会导致在show的时候报错且弹窗位置异常。

* id不存在：不存在此id的节点，排查绑定组件是否设置该id属性。错误码70000001。

### 调用build()接口与show()接口后，无法继续添加属性

调用build()接口后返回的是Dialog实例，只提供更新配置的接口。

### 调用removeTemplate()接口后，使用模板创建的弹窗实例可以继续显示

删除模板不影响之前通过模板已经创建的弹窗的显示和相关调用。

### 调用isTemplateExist()接口判断模板存在，getxxxTemplate模板报错50000003

模板创建和获取时，需要保证弹窗类型一致，否则无法获取模板并报错，错误码50000003。

可在获取模板前调用queryTemplate()查询模板的弹窗类型。

### Toast弹窗置顶策略

Toast弹窗默认为置顶弹窗，且置顶冲突策略为TopDialogPriority.NEW\_FIRST。

### 键盘避让模式变化

在使用DialogHub进行弹窗后，会将页面键盘避让模式修改为RESIZE，当页面无弹窗或者页面跳转时，避让模式还原。

### 弹窗如何处理用户的返回手势

开发者可以通过DialogHub.init(xxx, xx)设置不同的弹窗模式（参考[DialogMode枚举说明](https://gitcode.com/openharmony-sig/dialoghub/blob/master/docs/Reference_zh.md#dialogmode枚举说明)），不同的模式下处理措施不同。

* DialogMode.OverlayManager（默认）模式下，返回手势会优先作用于页面，由页面消费该事件。

  处理方法如下：

  1. 在页面的onBackPress()中调用dispatchBackPressToDialog()方法将事件传递给弹窗。
  2. 在弹窗的onWillDismiss()方法中，针对【DialogDismissReason.PRESS\_BACK】原因，对返回手势进行处理。
* DialogMode.CustomDialog模式下，返回手势会作用于弹窗，由弹窗消费该事件。

  处理方法如下：

  1. 直接在弹窗的onWillDismiss()方法中，针对【DialogDismissReason.PRESS\_BACK】原因，对返回手势进行处理
  2. 在弹窗的onWillDismiss()方法中继续处理页面操作，如通过页面栈进行处理。

## 示例代码

* [基于DialogHub实现通用弹窗库案例](https://gitcode.com/harmonyos_samples/DialogHub)
