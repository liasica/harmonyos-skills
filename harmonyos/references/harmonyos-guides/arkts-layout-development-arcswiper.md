---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-arcswiper
title: 创建弧形轮播 (ArcSwiper)（圆形屏幕推荐使用）
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 媒体展示 > 创建弧形轮播 (ArcSwiper)（圆形屏幕推荐使用）
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:22+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:605ee7768b07600274be6cb218b6d2987e1072e84ea9dafb3ee275936987c7ac
---

ArcSwiper是弧形轮播组件，在圆形屏幕场景下使用，提供弧形轮播显示能力。具体用法请参考[ArcSwiper](../harmonyos-references/ts-container-arcswiper.md)。

在使用ArcSwiper组件之前，需要在代码中先导入ArcSwiper模块。

```typescript
import {
  ArcSwiper,
  ArcSwiperAttribute,
  ArcDotIndicator,
  ArcDirection,
  ArcSwiperController
} from '@kit.ArkUI';
```

## 设置导航点样式

ArcSwiper提供了默认的弧形导航点样式，导航点默认显示在ArcSwiper下方居中位置，开发者也可以通过[indicator](../harmonyos-references/ts-container-arcswiper.md#indicator)属性自定义弧形导航点的样式。

通过indicator属性，开发者可以设置弧形导航点的方向，同时也可以设置导航点和被选中导航点的颜色。

* 导航点使用默认样式

  ```typescript
  ArcSwiper() {
    Text('0')
      .width(233)
      .height(233)
      .backgroundColor(Color.Gray)
      .textAlign(TextAlign.Center)
      .fontSize(30)

    Text('1')
      .width(233)
      .height(233)
      .backgroundColor(Color.Green)
      .textAlign(TextAlign.Center)
      .fontSize(30)

    Text('2')
      .width(233)
      .height(233)
      .backgroundColor(Color.Pink)
      .textAlign(TextAlign.Center)
      .fontSize(30)
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Ft0nGcQSQ2KdcAX0w1oE_A/zh-cn_image_0000002812744720.png?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B7949C6155F31930B1335F89553E3623AE3BD81A397D3FB725C38465779B23E)
* 自定义导航点样式

  导航点位于ArcSwiper组件6点钟方向，导航点颜色设为红色，被选中导航点颜色为蓝色。

  ```typescript
  ArcSwiper() {
    // ···
  }
  .indicator(
    new ArcDotIndicator()
      .arcDirection(ArcDirection.SIX_CLOCK_DIRECTION) // 设置导航点位于6点钟方向
      .itemColor(Color.Red) // 设置导航点颜色为红色
      .selectedItemColor(Color.Blue) // 设置选中导航点颜色为蓝色
  )
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/8cA9JYovTr2EnNK2uP7fhw/zh-cn_image_0000002840744565.png?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CA59600D862D9A417B63D7A320038903426B8CEBD1DD6DAD7EC84685EB1F4A6)

## 控制页面切换方式

ArcSwiper支持滑动手指、点击导航点、旋转表冠和控制控制器四种方式切换页面。以下示例展示通过控制控制器和旋转表冠翻页的方法。

* 控制控制器翻页。

  ```typescript
  // 导入ArcButton和ArcSwiper模块
  import {
    ArcButton,
    ArcButtonOptions,
    ArcButtonStatus,
    ArcButtonStyleMode,
    ArcButtonPosition,
    ArcSwiper,
    ArcSwiperAttribute, // ArcSwiper的属性依赖ArcSwiperAttribute对象导入，不建议删除该对象的引入。
    ArcSwiperController,
    // ...
  } from '@kit.ArkUI';
  // ...

  // 如需作为页面入口，请取消@Entry的注释并删除export关键字
  // @Entry
  @Component
  export struct ArcSwiperToggle {
    private wearableSwiperController: ArcSwiperController = new ArcSwiperController();

    build() {
      // ...
        Column({ space: 12 }) {
          // ...
            Stack() {
              ArcSwiper(
                this.wearableSwiperController
              ) {
                // ...
              }
              .vertical(true)
              .indicator(false)

              // ...

              Column() {
                ArcButton({
                  options: new ArcButtonOptions({
                    label: 'previous',
                    position: ArcButtonPosition.TOP_EDGE,
                    styleMode: ArcButtonStyleMode.EMPHASIZED_LIGHT,
                    onClick: () => {
                      this.wearableSwiperController.showPrevious(); // 通过controller切换到前一页
                    }
                  })
                })

                Blank()

                ArcButton({
                  options: new ArcButtonOptions({
                    label: 'next',
                    position: ArcButtonPosition.BOTTOM_EDGE,
                    styleMode: ArcButtonStyleMode.EMPHASIZED_LIGHT,
                    onClick: () => {
                      this.wearableSwiperController.showNext(); // 通过controller切换到后一页
                    }
                  })
                })
              }.width('100%').height('100%')
            }
            // ...
        }
        // ...
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/OwDrwEj2TmqJu9wIyGnwnw/zh-cn_image_0000002840624571.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=C36A565CB1C1F6B431FF20DA86CE9634A2B7DE39B08C6CD2D049E49F461B63B8)
* 旋转表冠翻页。

  ArcSwiper在获得焦点时能够响应旋转表冠的操作，用户可以通过旋转表冠来滑动ArcSwiper，从而浏览数据。

  ```typescript
  ArcSwiper(
  // ···
  ) {
  // ···
  }
  // ···

  .focusable(true)
  .focusOnTouch(true)
  .defaultFocus(true)
  ```

  还可以通过设置[digitalCrownSensitivity](../harmonyos-references/ts-container-arcswiper.md#digitalcrownsensitivity)属性来调整表冠对事件响应的灵敏度，以适应不同规模的数据处理。在处理大量数据时，可以提高响应事件的灵敏度；而在处理少量数据时，则可以降低灵敏度设置。

  ```typescript
  ArcSwiper(
  // ···
  ) {
  // ···
  }
  // ···

  .digitalCrownSensitivity(CrownSensitivity.MEDIUM)
  ```

## 设置轮播方向

ArcSwiper支持水平和垂直方向上进行轮播，主要通过[vertical](../harmonyos-references/ts-container-arcswiper.md#vertical)属性控制。

当vertical为true时，表示在垂直方向上进行轮播；为false时，表示在水平方向上进行轮播。vertical默认值为false。

* 设置水平方向上轮播。

  ```typescript
  ArcSwiper() {
    // ···
  }
  .indicator(true)
  .vertical(false)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/oY02S_GHRGOPydDVNX6V-w/zh-cn_image_0000002812744720.png?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DB4DB690DB5525865D8F9C0FC7ADECA8C16A417F78AAB0C9E24AA7D91342AFD)
* 设置垂直方向轮播，导航点设为3点钟方向。

  ```typescript
  ArcSwiper() {
    // ···
  }
  .indicator(new ArcDotIndicator()
    .arcDirection(ArcDirection.THREE_CLOCK_DIRECTION))
  .vertical(true)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/jTB3c8E2QIOzWPfaUtf5nQ/zh-cn_image_0000002812584720.png?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=5249B622A2D9DF7436A1A77DA09BF0C214A978173A590419777DA7B19DB13374)

## 自定义切换动画

ArcSwiper支持通过[customContentTransition](../harmonyos-references/ts-container-arcswiper.md#customcontenttransition)设置自定义切换动画，可以在回调中对视窗内所有页面逐帧设置透明度、缩放比例、位移、渲染层级等属性，从而实现自定义切换动画效果。

```typescript
import { Decimal } from '@kit.ArkTS';
import {
  ArcSwiper,
  ArcSwiperAttribute, // ArcSwiper的属性依赖ArcSwiperAttribute对象导入，不建议删除该对象的引入。
} from '@kit.ArkUI';
// ...

// 如需作为页面入口，请取消@Entry的注释并删除export关键字
// @Entry
@Component
export struct ArcSwiperAction {
  private MIN_SCALE: number = 0.1;
  @State backgroundColors: Color[] = [Color.Green, Color.Blue, Color.Yellow, Color.Pink, Color.Gray, Color.Orange];
  @State opacityList: number[] = [];
  @State scaleList: number[] = [];

  aboutToAppear(): void {
    for (let i = 0; i < this.backgroundColors.length; i++) {
      this.opacityList.push(1.0);
      this.scaleList.push(1.0);
    }
  }

  build() {
    // ...
      Column({ space: 12 }) {
        // ...
          ArcSwiper() {
            ForEach(this.backgroundColors, (backgroundColor: Color, index: number) => {
              Text(index.toString())
                .width(233)
                .height(233)
                .fontSize(50)
                .textAlign(TextAlign.Center)
                .backgroundColor(backgroundColor)
                .opacity(this.opacityList[index])
                .scale({ x: this.scaleList[index], y: this.scaleList[index] })
            })
          }
          .customContentTransition({
            timeout: 1000,
            transition: (proxy: SwiperContentTransitionProxy) => {
              if (proxy.position <= -1 || proxy.position >= 1) {
                // 页面完全滑出视窗外时，重置属性值
                this.opacityList[proxy.index] = 1.0;
                this.scaleList[proxy.index] = 1.0;
              } else {
                let position: number = Decimal.abs(proxy.position).toNumber();
                this.opacityList[proxy.index] = 1 - position;
                this.scaleList[proxy.index] =
                  this.MIN_SCALE + (1 - this.MIN_SCALE) * (1 - position);
              }
            }
          })
          // ...
      }
      .width('100%')
      // ...
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/7bnFuc7ASta3kUiPs2y2Qg/zh-cn_image_0000002812744722.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=660ADBB3FD94FFB686E1F42D00A43EB750723E7D76ED8DED8C7E4B54CF890988)

## 实现侧滑返回

ArcSwiper的滑动事件会与侧滑返回冲突，可以通过[onGestureRecognizerJudgeBegin](../harmonyos-references/ts-gesture-blocking-enhancement.md#ongesturerecognizerjudgebegin)去判断ArcSwiper是否滑动到开头去拦截ArcSwiper的滑动手势，实现再次左滑返回上一页的功能。

```typescript
import {
  ArcSwiper,
  ArcSwiperAttribute, // ArcSwiper的属性依赖ArcSwiperAttribute对象导入，不建议删除该对象的引入。
} from '@kit.ArkUI';
// ...

// 如需作为页面入口，请取消@Entry的注释并删除export关键字
// @Entry
@Component
export struct ArcSwiperSideSlip {
  @State backgroundColors: Color[] = [Color.Green, Color.Blue, Color.Yellow, Color.Pink, Color.Gray, Color.Orange];
  innerSelectedIndex: number = 0;

  build() {
    // ...
      Column({ space: 12 }) {
        // ...
          ArcSwiper() {
            ForEach(this.backgroundColors, (backgroundColor: Color, index: number) => {
              Text(index.toString())
                .width(233)
                .height(233)
                .fontSize(50)
                .textAlign(TextAlign.Center)
                .backgroundColor(backgroundColor)
            })
          }
          .onAnimationStart((index: number, targetIndex: number) => {
            this.innerSelectedIndex = targetIndex;
          })
          .onGestureRecognizerJudgeBegin((event: BaseGestureEvent, current: GestureRecognizer,
            others: Array<GestureRecognizer>): GestureJudgeResult => { // 在识别器即将要成功时，根据当前组件状态，设置识别器使能状态
            if (current) {
              let target = current.getEventTargetInfo();
              if (target && current.isBuiltIn() && current.getType() == GestureControl.GestureType.PAN_GESTURE) {
                let swiperTarget = target as ScrollableTargetInfo;
                if (swiperTarget instanceof ScrollableTargetInfo &&
                  (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) { // 此处判断swiperTarget.isBegin()或innerSelectedIndex === 0，表明ArcSwiper滑动到开头
                  let panEvent = event as PanGestureEvent;
                  if (panEvent && panEvent.offsetX > 0 && (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) {
                    return GestureJudgeResult.REJECT;
                  }
                }
              }
            }
            return GestureJudgeResult.CONTINUE;
          })
          // ...
      }
      .width('100%')
      // ...
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/iYGqktyzQo6C5bjunJhG0g/zh-cn_image_0000002840744567.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235921Z&HW-CC-Expire=31536000000&HW-CC-Sign=41B818E106072F23FABEE5DB9F96F093A674C19B4E7C77875871994F54FC0890)
