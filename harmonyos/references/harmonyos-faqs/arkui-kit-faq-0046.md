---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0046
title: TextInput软键盘及输入法常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > TextInput软键盘及输入法常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5d853f5efd4eb6d0ef5ec4529ad32034f698cb01cc75a2aced8aac1012d35198
---

**Q：使用TextInput组件时，点击组件获取焦点后弹出软键盘，当点击TextInput组件外部区域时，如何实现收起软键盘？**

**A**：针对TextInput获取焦点时，实现点击组件外区域收起软键盘的效果。

* 当页面只有一个TextInput组件时，通过给外层组件添加点击事件，调用stopEditing方法收起键盘。

  ```ts
  .onClick(() => {
        // 调用stopEditing()方法关闭键盘
        this.controller.stopEditing();
      });
  ```
* 当页面只有多个TextInput组件时，如果使用方案一调用stopEditing方法关闭键盘时需要定义多个controller控制器比较繁琐，这种情况下使用@ohos.inputMethod(输入法框架)，通过输入法服务InputMethodController的[stopInputSession](../harmonyos-references/js-apis-inputmethod.md#stopinputsession9)接口控制点击组件外区域收起键盘。

  ```ts
  .onClick(() => {
        // 调用stopInputSession()方法关闭键盘
        inputMethod.getController().stopInputSession();
      });
  ```

完整示例代码如下：

```ts
import { inputMethod } from '@kit.IMEKit';
import { ItemRestriction, SegmentButton, SegmentButtonOptions, SegmentButtonTextItem } from '@kit.ArkUI';

@Component
struct SingleTextInput {
  controller: TextInputController = new TextInputController();
  @State message: string = '';

  build() {
    Column() {
      TextInput({ text: this.message, placeholder: '请输入内容', controller: this.controller })
        .height(40);
    }
    .width('100%')
    .height('100%')
    // Startsolution1
    .onClick(() => {
      // 调用stopEditing()方法关闭键盘
      this.controller.stopEditing();
    });

    // Endsolution1
  }
}

@Component
struct MultiTextInput {
  build() {
    Column({ space: 16 }) {
      TextInput({ placeholder: '请输入内容' }).height(40);
      TextInput({ placeholder: '请输入内容' }).height(40);
    }
    .height('100%')
    .width('100%')
    // Startsolution2
    .onClick(() => {
      // 调用stopInputSession()方法关闭键盘
      inputMethod.getController().stopInputSession();
    });

    // Endsolution2
  }
}

@Entry
@Component
struct TextStopInput {
  fontColor: string = '#182431';
  selectedFontColor: string = '#0A59F7';
  @State currentIndex: number = 0;
  @State selectedIndex: number = 0;
  @State tabSelectedIndexes: number[] = [0]; // SegmentButton默认选项
  @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
    buttons: [{ text: '单输入框场景' }, { text: '多输入框场景' },] as ItemRestriction<SegmentButtonTextItem>,
    backgroundColor: '#0d000000',
    selectedBackgroundColor: $r('sys.color.white'),
    fontWeight: 400,
    selectedFontWeight: 500,
    textPadding: 6
  });
  private controller: TabsController = new TabsController();

  @Builder
  tabBuilder(index: number, name: string) {
    Column() {
      Text(name)
        .fontColor(this.selectedIndex === index ? this.selectedFontColor : this.fontColor)
        .fontSize(16)
        .fontWeight(this.selectedIndex === index ? 500 : 400)
        .lineHeight(22)
        .margin({ top: 17, bottom: 7 });
      Divider()
        .strokeWidth(2)
        .color('#007DFF')
        .opacity(this.selectedIndex === index ? 1 : 0);
    }.width('100%');
  }

  build() {
    Column() {
      SegmentButton({
        options: this.tabOptions,
        selectedIndexes: $tabSelectedIndexes,
        onItemClicked: (index) => {
          this.getUIContext().animateTo({ duration: 400 }, () => {
            this.currentIndex = index;
            this.controller.changeIndex(index);
          });
        }
      })
        .borderRadius(20)
        .margin({
          bottom: 16
        })
        .width('100%')
        .height(40);

      Tabs({ barPosition: BarPosition.Start, index: this.currentIndex, controller: this.controller }) {
        TabContent() {
          SingleTextInput();
        }.tabBar(this.tabBuilder(0, '单输入框场景'));

        TabContent() {
          MultiTextInput();
        }.tabBar(this.tabBuilder(1, '多输入框场景'));

      }
      .vertical(false)
      .barMode(BarMode.Fixed)
      .barWidth(360)
      .barHeight(0)
      .onChange((index: number) => {
        // currentIndex控制TabContent显示页签
        this.currentIndex = index;
        this.selectedIndex = index;
      })
      .onAnimationStart((index: number, targetIndex: number, event: TabsAnimationEvent) => {
        if (index === targetIndex) {
          return;
        }
        console.info(`event currentOffset ${event.currentOffset}`);
        // selectedIndex控制自定义TabBar内Image和Text颜色切换
        this.selectedIndex = targetIndex;
      })
      .width('100%')
      .height('100%');
    }
    .width('100%')
    .padding({
      left: 16,
      right: 16,
      top: 12
    });
  }
}
```

**Q：方案二中通过输入法服务[InputMethodController](../harmonyos-references/js-apis-inputmethod.md#inputmethodcontroller)的[stopInputSession](../harmonyos-references/js-apis-inputmethod.md#stopinputsession9)接口实现点击组件外区域收起软键盘的效果，会影响其他组件交互吗？比如按钮等。**

**A**：此种方式下可以做到不影响其他组件交互。
