---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0010
title: Popup弹窗常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > Popup弹窗常见问题
category: harmonyos-faqs
scraped_at: 2026-12-03T00:08:05+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:c1542dfd6d6e5b4986a005165a1321c7883a1c58c9901d28b8999bc818090c55
---

**Q：bindPopup弹窗如何自定义圆角位置？如只设置底部或者顶部圆角？**

**A**：设置气泡的背景popupColor为透明色，再通过设置气泡内的最外层组件的圆角样式，以在视觉上实现气泡自定义圆角位置的效果。

**须知** 

设置popupColor为透明色时一定要设置backgroundBlurStyle字段为BlurStyle.NONE。

示例如下：只设置气泡弹窗的左上和右下圆角。

```screen
@Entry
@Component
struct BindPopupDemo {
  @State customPopup: boolean = false; // 定义变量控制弹窗显示

  // popup构造器定义弹框内容
  @Builder
  popupBuilder() {
    Column({ space: 2 }) {
      Text('Popup').margin({ top: 16, bottom: 16 });
    }
    .justifyContent(FlexAlign.SpaceAround)
    .borderRadius({ topLeft: 16, bottomRight: 16 }) // 设置Column左上和右下圆角
    .width(100)
    .borderWidth(1);
  }

  build() {
    Column() {
      Button('click')
        .onClick(() => {
          this.customPopup = !this.customPopup;
        })
        .bindPopup(this.customPopup, {
          builder: this.popupBuilder,
          mask: false,
          popupColor: Color.Transparent, // 气泡的背景色设为透明
          backgroundBlurStyle: BlurStyle.NONE, // 关闭气泡模糊背景
          radius: 0, // 设置气泡的圆角
          shadow: { radius: 0 },
          onStateChange: (e) => {
            this.customPopup = e.isVisible;
          }
        });
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height('100%');
  }
}
```

限制：由于是在气泡自定义内容函数中根组件设置圆角样式，所以不能在bindPopup入参中再设置箭头、阴影、背景颜色等样式，否则会和弹窗根组件设置的样式产生干扰。

**Q：Popup弹窗内部有提示内容和按钮，如何实现以下效果：点击按钮：执行逻辑后，Popup消失；点击弹窗内部非按钮区域：Popup不消失，无反应即可；点击弹窗外部：Popup消失？**

**A**：实现方式如下：

1. bindPopup创建的弹窗本身具有点击弹窗内部区域后弹窗不会消失的特性。
2. 将autoCancel参数设置为true，可以实现点击弹窗外部使Popup消失。该参数不进行设置时，默认为true。
3. 给弹窗内部的按钮添加点击逻辑，改变用于控制Popup显隐的show的值。

```ts
@Entry
@Component
struct ClosePopupExample {
  @State customPopup: boolean = false;

  // popup构造器定义弹框内容
  @Builder
  popupBuilder() {
    Column({ space: 16 }) {
      Text(`Custom Popup`);
      Text('Close')
        .fontColor('#0a59f7')
        .onClick(() => {
          this.customPopup = !this.customPopup;
        });
    }
    .width(300)
    .borderRadius(1)
    .padding({ top: 16, bottom: 16 });
  }

  build() {
    Column() {
      Row() {
      }.width('100%').height(0)
      .bindPopup(this.customPopup, {
        builder: this.popupBuilder,
        placement: Placement.Top,
        radius: 32,
        shadow: { radius: 0 },
        mask: { color: '#33000000' },
        showInSubWindow: false,
        enableArrow: false,
        autoCancel: true,
        onStateChange: (e) => {
          if (!e.isVisible) {
            this.customPopup = false;
          }
        }
      });

      Button('CustomPopupOptions')
        .onClick(() => {
          this.customPopup = !this.customPopup;
        });
    }
    .justifyContent(FlexAlign.Center)
    .width('100%').height('100%');
  }
}
```
