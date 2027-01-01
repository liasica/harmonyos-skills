---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-windmana-troubleshooting-0008
title: 分屏、悬浮窗及自由多窗适配问题定位
breadcrumb: FAQ > 应用框架开发 > UI框架 > 窗口管理 > 故障排查 > 分屏、悬浮窗及自由多窗适配问题定位
category: harmonyos-faqs
scraped_at: 2027-01-01T09:23:41+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:e1dea88d5991cf4acfd6f97c9886c508788703e65b0d0720a74cb08dc8e0b5bd
---

## 应用未支持分屏模式

### 问题现象

应用上滑，左上角未出现分屏图标，确认应用不支持分屏。

### 定位过程

对于应用不支持分屏模式。 查看module.json5中abilities标签中supportWindowMode配置项，确定是否未缺省且未配置split。

### 分析结论

不支持分屏模式：由于在module.json5中abilities标签中supportWindowMode配置项中未缺省且未配置split。

### 修改建议

在module.json5中abilities标签中supportWindowMode配置项中配置split，或将supportWindowMode缺省默认支持分屏模式。

## 分屏布局未适配

### 问题现象

应用未适配分屏模式，出现图片截断、文字挤压、组件遮挡等。

### 定位过程

布局未适配分屏模式。确定是否未监听windowSizeChange事件，判断布局是否适配分屏模式。

### 分析结论

未适配分屏模式：未监听windowStatusChange事件且未监听windowSizeChange事件，并且动态调整布局和设置[小窗口布局](../doccenter-multi-device/bpta-multi-device-responsive-layout.md#纵向断点的使用案例)。

### 修改建议

参考[应用布局适配智慧多窗的方案](../doccenter-capabilities/multi-window-layout-adapt.md#应用布局适配智慧多窗的方案)、[小窗口布局](../doccenter-multi-device/bpta-multi-device-responsive-layout.md#纵向断点的使用案例)实现页面分屏适配。

## 分屏内容显示不全

### 问题现象

分屏下导致全屏完整显示的内容在上下分屏时显示不全。

### 定位过程

分屏下导致全屏完整显示的内容在上下分屏时显示不全，无法通过上下滑动展示未显示的内容：全局搜索Scroll未发现使用该组件。

### 分析结论

当应用在分屏模式下运行时，由于其仅适配全屏尺寸，窗口缩小后页面内容无法完整显示，超出窗口范围的部分将被截断。

### 修改建议

参考[应用分屏后内容显示不全，无法通过上下滑动展示未显示的内容](../doccenter-multi-device/bpta-multi-device-window-mode.md#界面被截断无法上下滑动应用分屏后内容显示不全无法通过上下滑动展示未显示的内容)增加Scroll组件。

## 应用未支持悬浮窗模式

### 问题现象

应用上滑，右上角未出现悬浮窗图标，确认应用不支持悬浮窗。

### 定位过程

应用不支持悬浮窗模式。

检查应用是否支持悬浮窗模式。查看module.json5文件中abilities标签中supportWindowMode配置项，未缺省且未设置floating。

### 分析结论

应用不支持悬浮窗模式：未在module.json5文件中abilities标签里supportWindowMode配置项中未缺省且未配置floating值。

### 修改建议

应用不支持悬浮窗模式：在module.json5文件中abilities标签里supportWindowMode配置项直接缺省（缺省时，缺省值为["fullscreen", "split", "floating"]），或配置时加上floating值。

## 悬浮窗布局未适配

### 问题现象

应用未适配悬浮窗，出现页面截断、图片挤压、组件堆叠等现象。

### 定位过程

* 应用未适配悬浮窗模式。
  1. 检查是否开启窗口模式变化的监听，通过[on('windowStatusChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowstatuschange11)方法，根据窗口模式发生变化时返回值对应为[WindowStatusType](../harmonyos-references/arkts-apis-window-e.md#windowstatustype11)来判断当前界面状态，[WindowStatusType](../harmonyos-references/arkts-apis-window-e.md#windowstatustype11)=4为悬浮窗模式。
  2. 通过getWindowProperties方法返回值中的windowRect获取窗口尺寸，存入AppStorage。使用[on('windowSizeChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowsizechange7)方法来监听窗口尺寸的变化。

     ```ts
     onWindowStageCreate(windowStage: window.WindowStage): void {
         console.info('Ability onWindowStageCreate.');
         windowStage.getMainWindow().then((windowClass) => {
           // 获取窗口尺寸，存入AppStorage
           AppStorage.setOrCreate('winWidth', windowClass.getWindowProperties().windowRect.width);
           AppStorage.setOrCreate('winHeight', windowClass.getWindowProperties().windowRect.height);
           // 监听窗口尺寸变化
           windowClass.on('windowSizeChange', (windowSize) => {
             AppStorage.setOrCreate('winWidth', windowSize.width);
             AppStorage.setOrCreate('winHeight', windowSize.height);
           });
         });
     }
     ```
  3. UI侧通过@StorageLink绑定窗口尺寸后，AppStorage中属性key值对应的数据一旦改变，UI侧会同步修改。通过@StorageLink装饰的数据在窗口尺寸发生变化时会引起组件的重新渲染，可以根据最新的窗口尺寸动态调整应用布局。

     ```ts
     // Index.ets
     @Entry
     @Component
     struct Index {
       // 初始化参数，这里会初始化为AppStorage中存储的值
       @StorageLink('winWidth') winWidth: number | undefined = AppStorage.get('winWidth');
       @StorageLink('winHeight') winHeight: number | undefined = AppStorage.get('winHeight');

       build() {
         Row() {
           // 根据winWidth、winHeight动态调整应用布局
         }
         .size({
           width: this.getUIContext().px2vp(this.winWidth),
           height: this.getUIContext().px2vp(this.winHeight)
         })
       }
     }
     ```

### 分析结论

未适配悬浮窗模式：未监听'windowStatusChange'事件或未监听'windowSizeChange'事件，并且动态调整布局。

### 修改建议

未适配悬浮窗模式，监听windowStatusChange、windowSizeChange事件，需要动态调整布局。应用要保证页面布局能够完整显示，避免出现截断、挤压、堆叠等现象。

## 未支持横向悬浮窗

### 问题现象

应用是横屏应用，打开了默认的竖向悬浮窗。

### 定位过程

应用未支持横向悬浮窗模式。搜索关键词module.json5文件中abilities标签中preferMultiWindowOrientation配置项，是否配置landscape值。

### 分析结论

不支持横向悬浮窗模式：未在module.json5文件中abilities标签里preferMultiWindowOrientation配置项配置landscape支持横向悬浮窗。

### 修改建议

在module.json5文件中abilities标签里preferMultiWindowOrientation配置项配置支持横向悬浮窗的设置。（默认为竖向悬浮窗）可参考[官方示例](../doccenter-multi-device/bpta-multi-device-window-mode.md#视频或游戏类应用在横屏模式下开启悬浮窗若应用未适配横屏悬浮窗可能会导致内容显示不全影响用户体验)。

## 应用未适配自由多窗

### 问题现象

在平板或PC等大屏设备上，在开启自由多窗的情况下。打开应用后，出现页面截断、图片挤压、组件堆叠等现象。

### 定位过程

可以通过检查代码是否监听windowStatusChange事件或是否监听windowSizeChange事件，并且动态调整布局，来判断应用是否适配自由多窗模式。

### 分析结论

未适配自由多窗模式：未监听windowStatusChange事件或未监听windowSizeChange事件，并且动态调整布局。

### 修改建议

监听屏幕尺寸变化，并同步动态修改页面组件的布局及尺寸。

1. 开启窗口模式变化的监听，通过on('windowStatusChange')方法，根据窗口windowStatus发生变化时返回值对应为[WindowStatusType](../harmonyos-references/arkts-apis-window-e.md#windowstatustype11)来判断当前界面状态，WindowStatusType=4为悬浮窗模式。
2. 通过getWindowProperties方法返回值中的windowRect获取窗口尺寸，存入AppStorage。使用on('windowSizeChange')方法来监听窗口尺寸的变化。
3. UI侧通过@StorageLink绑定窗口尺寸后，AppStorage中属性key值对应的数据一旦改变，UI侧会同步修改。通过@StorageLink装饰的数据在窗口尺寸发生变化时会引起组件的重新渲染，可以根据最新的窗口尺寸动态调整应用布局。

具体详细示例可参考[应用布局适配智慧多窗的方案](../harmonyos-guides/multi-window-layout-adapt.md#应用布局适配智慧多窗的方案)。
