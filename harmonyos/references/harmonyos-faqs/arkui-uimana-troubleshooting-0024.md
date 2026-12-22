---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0024
title: 平板上自定义键盘弹出，显示不全
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 平板上自定义键盘弹出，显示不全
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:defe53ed9a688805a7cdb4f2913d6b309660321238e9deb4df498f7acac4cea3
---

## 问题现象

应用在平板打开后，点击输入框弹出自定义键盘，自定义键盘显示不全。

## 定位过程

自定义键盘宽度可以自适应屏幕宽度，高度可以通过自定义组件根节点的height属性设置，因此建议检查代码中是否使用on('windowSizeChange')动态监听窗口尺寸变化，并且自定义键盘组件的高度设置值是否根据窗口尺寸动态调整高度，确保键盘可以在大屏下完全显示。

## 分析结论

应用未使用on('windowSizeChange')动态监听窗口尺寸变化，并动态设置自定义键盘的高度，导致在大屏状态下，自定义键盘高度不够，键盘显示不全。

## 修改建议

使用on('windowSizeChange')动态监听窗口尺寸变化，动态调整自定义键盘的高度，确保每个设备都可以完整显示。

```ts
import { common } from '@kit.AbilityKit';
import { display } from '@kit.ArkUI';

@Entry
@Component
struct KeyBoardDemo {
  controller: SearchController = new SearchController();
  private inputValue: string = '';
  @State windowHeight: number = 0;

  aboutToAppear() {
    this.windowHeight = display.getDefaultDisplaySync().height;
    try {
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let windowStage = context.windowStage;
      let windowClass = windowStage.getMainWindowSync();
      windowClass.on('windowSizeChange', (data) => {
        this.windowHeight = data.height;
      });
    } catch (exception) {
      console.error(`Failed to enable the listener for window size changes. Cause code: ${exception.code}, message: ${exception.message}`);
    }
  }

  // 自定义键盘组件
  @Builder
  CustomKeyboardBuilder() {
    Column() {
      Row() {
        Text('此区域为自定义键盘区域，实际开发需替换为实际的键盘布局');
        Text('关闭键盘').onClick(() => {
          // 关闭自定义键盘
          this.controller.stopEditing();
        });
      }
      .width('100%')
      .justifyContent(FlexAlign.SpaceAround);
    }.backgroundColor('#E5E5EA')
    .height(this.getUIContext().px2vp(this.windowHeight * 0.3));
  }

  build() {
    Column() {
      Search({ controller: this.controller, value: this.inputValue })// 绑定自定义键盘
        .customKeyboard(this.CustomKeyboardBuilder()).margin(10);
    };
  }
}
```
