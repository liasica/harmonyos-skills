---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-tab-practice
title: 常见导航样式案例
breadcrumb: 最佳实践 > 手势与导航 > 常见导航样式案例
category: best-practices
scraped_at: 2026-12-08T14:48:40+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:566bec405eadcee19e7c4583359817584ef1baa38e52e9aaf4fd9bf507ccd8f1
---

## 概述

不同的页签导航在基本功能上，会因产品形态的不同衍生出不同样式的UI效果。本文为满足开发者对于不同导航样式的需求，介绍了多种导航的实现。

本文基于常见应用的页签导航效果，给出对应的实现方案。不同页签导航效果如下图所示。

**图1** 底部导航效果示意图  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/O-P2cFsoTAihixKjZl_pJA/zh-cn_image_0000002800685838.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=A61AE1351B26AD5AC9B59128520DE4AF6C59A532125DDC5414F42FB8490F4C41 "单击放大")

**图2** 顶部导航效果示意图  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/KwZrubErRQmIfp3R6oT5OQ/zh-cn_image_0000002829085757.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=36CCBA06794820F8DCA019662295C5796B021A19490FFF9A108D772C6501055A "单击放大")

**图3** 侧边导航效果示意图  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/30-vQ_ptS86Dqs6gFOCtRg/zh-cn_image_0000002800525900.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=A42AADE3956A2E4B4122E739076C79F54FC89F1EAC9A67E44CD956A9F5E175F9 "单击放大")

## 底部导航

### 基础底部导航

基础底部导航属于常规导航，一般以图标加文字的形式展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/JuI2nXNuRTmGjproW-LDWg/zh-cn_image_0000002800685846.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EED9E88703C66F2D9BF7DDF3CD2697C0D666001A5DA1B040592EA42BF23AFDE "单击放大")

1. 使用Tabs组件，设置barPosition为BarPosition.End控制导航条底部展示。Tabs组件嵌套tabContentBuilder自定义组件。

   ```typescript
   build() {
     Tabs({
       barPosition: BarPosition.End,
       controller: this.tabsController
     }) {
       this.tabContentBuilder($r('app.string.message'),
         Constants.TAB_INDEX_ZERO, $r('app.media.activeMessage'), $r('app.media.message'))
       this.tabContentBuilder($r('app.string.people'),
         Constants.TAB_INDEX_ONE, $r('app.media.activePeople'), $r('app.media.people'))
       this.tabContentBuilder($r('app.string.activity'),
         Constants.TAB_INDEX_TWO, $r('app.media.activeStar'), $r('app.media.star'))
     }
     .width('100%')
     .backgroundColor('#F3F4F5')
     .barHeight(52)
     .barMode(BarMode.Fixed)
     .onAnimationStart((index: number, targetIndex: number) => {
       hilog.info(0x0000, 'index', index.toString());
       this.currentIndex = targetIndex;
     })
   }
   ```
2. tabContentBuilder自定义组件嵌套TabContent组件实现内容区，并设置tabBar属性实现导航条。

   ```typescript
   @Builder
   tabContentBuilder(text: Resource, index: number, selectedImg: Resource, normalImg: Resource) {
     TabContent() {
       Row() {
         Text(text)
           .height(300)
           .fontSize(30)
       }
       .width('100%')
       .justifyContent(FlexAlign.Center)
     }
     .padding({ left: 12, right: 12 })
     .backgroundColor(Color.White)
     .tabBar(this.tabBuilder(text, index, selectedImg, normalImg))
   }
   ```
3. 导航布局代码如下所示：

   ```typescript
   @Builder
   tabBuilder(title: Resource, index: number, selectedImg: Resource, normalImg: Resource) {
     Column() {
       if (index === 0) {
         Badge({
           count: this.msgNum,
           style: { badgeSize: 14 },
           maxCount: 999,
           position: BadgePosition.RightTop
         }) {
           Image(this.currentIndex === index ? selectedImg : normalImg)
             .width(24)
             .height(24)
             .objectFit(ImageFit.Contain)
         }
         .width(30)
       } else if (index === 1) {
         Image(this.currentIndex === index ? selectedImg : normalImg)
           .width(24)
           .height(24)
           .objectFit(ImageFit.Contain)
       } else {
         Badge({
           value: '',
           style: { badgeSize: 6 },
           position: BadgePosition.RightTop
         }) {
           Image(this.currentIndex === index ? selectedImg : normalImg)
             .width(24)
             .height(24)
             .objectFit(ImageFit.Contain)
         }
         .width(30)
       }

       Text(title)
         .margin({ top: 4 })
         .fontSize(10)
         .fontColor(this.currentIndex === index ? '#3388ff' : '#E6000000')
     }
     .justifyContent(FlexAlign.Center)
     .height(52)
     .width('100%')
     .onClick(() => {
       this.currentIndex = index;
       this.tabsController.changeIndex(this.currentIndex);
     })
   }
   ```

### 舵式底部导航

舵式导航是基础底部导航的一种扩展，中间按钮一般为核心功能，并且在设计效果上中心图标可以超出导航条的高度，两侧为普通操作按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/rSpcoZt3RMiL8PcZHSaixQ/zh-cn_image_0000002829085753.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDFD4CCBBDF53FF6A58010D1DC780E6984E1E43462D1F45E070F158F2B4BDA8 "单击放大")

1. 使用Tabs组件，设置barPosition为BarPosition.End控制导航条底部展示。Tabs组件嵌套TabContent组件实现内容区。

   ```typescript
   Tabs({ barPosition: BarPosition.End, controller: this.controller }) {
     ForEach(this.tabArray, (item: BottomTabModel, index: number) => {
       if (index === Constants.TAB_INDEX_TWO) {
         TabContent()
         .backgroundColor(Color.White)
       } else {
         TabContent() {
           Row() {
             Text(item.title)
               .fontSize(30)
           }
           .height(300)
           .width('100%')
           .justifyContent(FlexAlign.Center)
         }
         .backgroundColor(Color.White)
       }
     }, (item: BottomTabModel, index: number) => JSON.stringify(item) + index)
   }
   ```
2. 导航条通过自定义布局实现，替代tabBar属性设置。

   ```typescript
   Flex() {
     ForEach(this.tabArray, (item: BottomTabModel, index: number) => {
       this.Tab(item.selectImage, item.defaultImage, item.title, item.middleMode, index)
     }, (item: BottomTabModel, index: number) => JSON.stringify(item) + index)
   }
   ```
3. 实现导航条布局，通过offset控制中心图标与两侧图标的位置。

   ```typescript
   @Builder
   Tab(selectImage: Resource, defaultImage: Resource, title: string | Resource, middleMode: boolean, index: number) {
     Column() {
       if (index === Constants.TAB_INDEX_TWO) {
         Image(defaultImage)
           .size({ width: 56, height: 56 })
           .offset({ y: -15 })
       } else {
         Image(this.currentIndex === index ? selectImage : defaultImage)
           .size({ width: 22, height: 22 })
           .offset({
             y: (this.currentIndex === index && this.currentIndex !== Constants.TAB_INDEX_TWO)
               ? this.iconOffset : this.initNumber
           })
           .objectFit(ImageFit.Contain)
           .animation({
             duration: Constants.ANIMATION_DURATION,
             curve: Curve.Ease,
             playMode: PlayMode.Normal
           })
       }

       if (!middleMode) {
         Text(title)
           .fontSize(10)
           .margin({ top: 6 })
           .fontColor(this.currentIndex === index ? '#3388ff' : '#E6000000')
       }
     }
     .padding({ top: 11 })
     .width('100%')
     .backgroundColor('#F3F4F5')
     .height(90)
     .translate({ y: 40 })
     .onClick(() => {
       if (index !== Constants.TAB_INDEX_TWO) {
         this.currentIndex = index;
         this.controller.changeIndex(index);
         this.iconOffset = Constants.ICON_Offset;
       }
     })
   }
   ```

## 顶部导航

### 居左对齐样式

居左对齐导航属于常规导航，由于Tabs组件导航只能居中展示，无法通过tabBar属性设置导航条。为实现居左对齐样式，可使用自定义布局替代tabBar控制按钮对齐方向。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/USM-uSeaSa-jDadKemM9MA/zh-cn_image_0000002800685852.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=19BCDCA08C4311FCED0FAF0E89C85C24022C353953C81FF477159FB86BD6F3E7 "单击放大")

1. Stack组件中嵌套Row组件和Column组件，实现导航条文字和下划线两部分。

   ```typescript
   Stack({ alignContent: Alignment.TopStart }) {
     // The text of tab.
     Row() {
       ForEach(this.tabArray, (item: number, index: number) => {
         this.tab(this.tabStr + item, item, index);
       }, (item: number, _index: number) => item.toString())
       Blank()
       Text('+')
         .width(24)
         .height(24)
         .fontSize(24)
         .textAlign(TextAlign.Center)
         .margin({ right: 24 })
     }
     .justifyContent(FlexAlign.Start)
     .width('100%')

     // The underline of tab.
     Column()
       .width(this.indicatorWidth)
       .height(1.5)
       .backgroundColor('#0A59F7')
       .borderRadius(1)
       .margin({ left: this.indicatorLeftMargin, top: 35 })

   }
   .height(56)
   .margin({ left: this.tabLeftOffset })
   ```
2. 在onAreaChange()中计算当前激活Tab距离屏幕左侧的偏移量，赋值给indicatorLeftMargin变量，控制下划线的位置。

   ```typescript
   @Builder
   tab(tabName: string, _tabItem: number, tabIndex: number) {
     Row() {
       Text(tabName)
         .fontSize(16)
         .lineHeight(22)
         .fontColor(tabIndex === this.currentIndex ? '#0A59F7' : '#E6000000')
         .id(tabIndex.toString())
         .onAreaChange((_, newValue: Area) => {
           if (this.currentIndex === tabIndex && (this.indicatorLeftMargin === 0 || this.indicatorWidth === 0)) {
             let positionX: number;
             let width: number = Number.parseFloat(newValue.width.toString());
             if (newValue.position.x !== undefined) {
               positionX = Number.parseFloat(newValue.position.x?.toString())
               this.indicatorLeftMargin = Number.isNaN(positionX) ? 0 : positionX;
             }
             this.indicatorWidth = width;
           }
         })
     }
     .justifyContent(FlexAlign.Center)
     .constraintSize({ minWidth: 35 })
     .width(64)
     .height(35)
     .onClick(() => {
       this.controller.changeIndex(tabIndex);
       this.currentIndex = tabIndex;
     })
   }
   ```
3. 在点击页签过程中，实时计算选中页签距离左侧的偏移量和页签的宽度，并更新下划线的位置和宽度。

   ```typescript
       .onAnimationStart((_index: number, targetIndex: number, _event: TabsAnimationEvent) => {
         this.currentIndex = targetIndex;
         let targetIndexInfo = this.getTextInfo(targetIndex);
         this.startAnimateTo(this.animationDuration, targetIndexInfo.left, targetIndexInfo.width);
       })
   private getTextInfo(index: number): Record<string, number> {
     let modePosition: componentUtils.ComponentInfo | null = null;
     try {
       modePosition = this.getUIContext().getComponentUtils().getRectangleById(index.toString());
     } catch (error) {
       hilog.error(0x0000, 'testTag',`getRectangleById failed, Code:${error.code}, message:${error.message}`);
     }
     return { 'left': this.getUIContext().px2vp(modePosition?.windowOffset.x), 'width': this.getUIContext().px2vp(modePosition?.size.width) };
   }

   private startAnimateTo(duration: number, leftMargin: number, width: number) {
     this.getUIContext().animateTo({
       duration: duration,
       curve: Curve.Linear,
       iterations: 1,
       playMode: PlayMode.Normal,
     }, () => {
       this.indicatorLeftMargin = leftMargin;
       this.indicatorWidth = width;
     })
   }
   ```
4. 在左右滑动页面过程中，当滑动距离超出屏幕宽度一半时，更新下划线的位置和宽度。

   ```screen
       .onGestureSwipe((index: number, event: TabsAnimationEvent) => {
         let currentIndicator = this.getCurrentIndicatorInfo(index, event);
         this.currentIndex = currentIndicator.index;
         this.indicatorLeftMargin = currentIndicator.left;
         this.indicatorWidth = currentIndicator.width;
       })

   private getCurrentIndicatorInfo(index: number, event: TabsAnimationEvent): Record<string, number> {
     let nextIndex = index;
     if (index > 0 && event.currentOffset > 0) {
       // swipe to left.
       nextIndex--;
     } else if (index < this.tabArray.length - 1 && event.currentOffset < 0) {
       // swipe to right.
       nextIndex++;
     } else {
       // error condition.
       hilog.info(0x0000, 'leftTab', 'the index is out of boundary: %{public}s', index);
     }
     let indexInfo = this.getTextInfo(index);
     let nextIndexInfo = this.getTextInfo(nextIndex);

     let swipeRatio = Math.abs(event.currentOffset / this.tabsWidth);
     let currentIndex = swipeRatio > 0.5 ? nextIndex : index;
     let currentIndicatorLeft: number = indexInfo.left + (nextIndexInfo.left - indexInfo.left) * swipeRatio;
     let currentIndicatorWidth: number = indexInfo.width + (nextIndexInfo.width - indexInfo.width) * swipeRatio;
     return { 'index': currentIndex, 'left': currentIndicatorLeft, 'width': currentIndicatorWidth };
   }
   ```

### 可滑动居左对齐样式

可滑动导航样式在居左对齐基础上增加滑动功能，适合页签数较多场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/qFkTo__ZRKSsLp8p-pbkWA/zh-cn_image_0000002829085755.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=883493A5DEBE0D9CBBACD60F932A0FA8A16E6495601A489BC44C67F8F2C44EEB "单击放大")

实现方式与居左对齐样式相同，唯一区别在于导航布局中嵌套List组件实现可滑动效果。

```typescript
Row() {
  List({ initialIndex: 0, scroller: this.listScroller }) {
    ForEach(this.tabArray, (item: TabItem, index: number) => {
      this.Tab(item.name, index)
    }, (item: TabItem, index: number) => JSON.stringify(item) + index)
  }
  .listDirection(Axis.Horizontal)
  .height(30)
  .scrollBar(BarState.Off)
  .width('85%')
  .friction(0.6)
  .onWillScroll((xOffset: number) => {
    this.indicatorLeftMargin -= xOffset;
  })

  Image($r('app.media.more'))
    .width(20)
    .height(15)
    .margin({ left: 16 })
}
.height(52)
.width('100%')
```

### 下划线样式

下划线导航样式属于常规导航，以文字加下划线的形式展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/SCk8kK_UQXug_ieqf7slTw/zh-cn_image_0000002829085763.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=65D813C6157D3A410C659BD45EB7B45C319D3B7DBDF4DAA46BA34134B2615F1E "单击放大")

1. 使用Tabs组件，设置barPosition为BarPosition.Start控制导航条顶部展示。通过tabBar属性和Builder装饰器实现导航。

   ```typescript
   Tabs({ barPosition: BarPosition.Start }) {
     ForEach(this.tabArray.slice(0, 4), (item: TabItem) => {
       TabContent() {
         Row() {
           Text(item.name)
             .height(300)
             .fontSize(30)
         }
         .width('100%')
         .justifyContent(FlexAlign.Center)
         .height('100%')
       }.tabBar(this.tabBuilder(item.id, item.name))
     }, (item: TabItem, index: number) => JSON.stringify(item) + index)
   }
   ```
2. 使用Divider组件实现下划线。

   ```typescript
   @Builder
   tabBuilder(index: number, name: string | Resource) {
     Column() {
       Text(name)
         .fontColor(this.currentIndex === index ? '#0A59F7' : '#E6000000')
         .fontSize(16)
         .fontWeight(this.currentIndex === index ? FontWeight.Normal : FontWeight.Medium)
         .lineHeight(22)
         .margin({ top: 17, bottom: 7 })
       Divider()
         .width(48)
         .strokeWidth(Constants.STROKE_WIDTH)
         .color('#0A59F7')
         .opacity(this.currentIndex === index ? 1 : 0)
     }
   }
   ```

### 背景高亮式

背景高亮导航样式属于常规导航，通过背景色突出选中页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Edt5mgcyQnKPJL7BjoEzYg/zh-cn_image_0000002800525902.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A06971CA02D5BF289726C4F5BC345FFD6F30399F4C48F7E155D09814C3F813 "单击放大")

1. 使用Tabs组件，设置barPosition为BarPosition.Start控制导航条顶部展示。通过自定义布局实现导航背景高亮样式。

   ```screen
   Tabs({ barPosition: BarPosition.Start, controller: this.controller }) {
     ForEach(this.tabArray.slice(0, 6),
       (item: TabItem) => {
         TabContent() {
           Row() {
             Text(item.name)
               .height(300)
               .fontSize(30)
           }
           .width('100%')
           .justifyContent(FlexAlign.Center)
         }
         .backgroundColor(Color.White)
       }, (item: TabItem, index: number) => JSON.stringify(item) + index)
   }
   .width('100%')
   ```
2. 使用List组件实现可滑动效果。

   ```screen
   List({ scroller: this.listScroller }) {
     ForEach(this.tabArray.slice(0, 6),
       (item: TabItem, index: number) => {
         this.tabBuilder(item.name, index);
       }, (item: TabItem, index: number) => JSON.stringify(item) + index)
   }
   ```
3. 其中在tabBuilder组件中判断tab的索引值与激活tab索引是否相同，控制背景色的变化。

   ```screen
   @Builder
   tabBuilder(tabName: string | Resource, tabIndex: number) {
     Row() {
       Text(tabName)
         .fontSize(14)
         .fontColor(tabIndex === this.focusIndex ? Color.White : '#E6000000')
         .id(tabIndex.toString())
     }
     .justifyContent(FlexAlign.Center)
     .width(96)
     .backgroundColor(tabIndex === this.focusIndex ? '#0A59F7' : '#0D000000')
     .borderRadius(21)
     .height(40)
     .margin({ left: 8, right: 8 })
     .onClick(() => {
       this.controller.changeIndex(tabIndex);
       this.listScroller.scrollToIndex(tabIndex, true, ScrollAlign.CENTER);
     })
   }
   ```

### 文字缩放式

文字缩放式导航样式属于常规导航，通过字体加粗放大突出选中页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/n2JfZ2PbSV2v_GRenl97tw/zh-cn_image_0000002829085759.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB4D6961CC2702BFF050801E8FBB15BF6D0E3EACD7AA9E31100E5B80788FA47 "单击放大")

1. 使用Tabs组件，设置barPosition为BarPosition.Start。通过tabBar属性和Builder装饰器实现导航。

   ```typescript
   Tabs({ barPosition: BarPosition.Start }) {
     ForEach(this.tabArray.slice(0, 4), (item: TabItem) => {
       TabContent() {
         Row() {
           Text(item.name)
             .height(300)
             .fontSize(30)
         }
         .width('100%')
         .justifyContent(FlexAlign.Center)
         .height('100%')
       }.tabBar(this.tabBuilder(item.id, item.name))
     }, (item: TabItem, index: number) => JSON.stringify(item) + index)
   }
   ```
2. 其中在tabBuilder组件判断tab的索引值与选中tab索引是否相同，控制字体大小的变化。

   ```typescript
   @Builder
   tabBuilder(index: number, name: string | Resource) {
     Text(name)
       .fontColor(Color.Black)
       .fontSize(this.currentIndex === index ? 20 : 16)
       .fontWeight(this.currentIndex === index ? 600 : FontWeight.Normal)
       .lineHeight(22)
       .id(index.toString())
   }
   ```

### 双层嵌套式

双层嵌套样式拥有两层导航，外层嵌套内层，与单层导航相比可以容纳更多页签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/yqFh_jETQweaf96Jv6fPAg/zh-cn_image_0000002829085749.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=57391A4EA7E69DF173ECAA79FD333BEB3111E9E946A8CC868E449744000C5C39 "单击放大")

外层导航通过在TabContent组件设置tabBar属性，其中TabContent中嵌套List和子级Tabs。List组件嵌套subTabBuilder自定义组件实现内层导航。子级Tabs组件嵌套TabContent组件实现内容区。

```typescript
@Builder
subTabBuilder(tabName: string | Resource, tabIndex: number) {
  Row() {
    Text(tabName)
      .fontSize(16)
      .fontColor(tabIndex === this.focusIndex ? '#0A59F7' : '#E6000000')
      .id(tabIndex.toString())
  }
  .justifyContent(FlexAlign.Center)
  .padding({ left: 12, right: 12 })
  .height(30)
  .onClick(() => {
    this.subController.changeIndex(tabIndex);
    this.focusIndex = tabIndex;
  })
}
      TabContent() {
        Column() {
          Column() {
            Row() {
              List({ initialIndex: Constants.TAB_INDEX_ZERO, scroller: this.listScroller }) {
                ForEach(this.tabArray, (item: TabItem, index: number) => {
                  this.subTabBuilder(item.name, index)
                }, (item: TabItem, index: number) => JSON.stringify(item) + index)
              }
              .listDirection(Axis.Horizontal)
              .height(30)
              .scrollBar(BarState.Off)
              .width('85%')
              .friction(0.6)

              Image($r('app.media.more'))
                .width(20)
                .height(15)
                .margin({ left: 16 })
            }
            .height(25)
            .width('100%')
          }
          .alignItems(HorizontalAlign.Center)
          .width('100%')
          .padding({ left: 4 })
          Tabs({ barPosition: BarPosition.Start, controller: this.subController }) {
            // ...
          }
          .barHeight(0)
          .animationDuration(Constants.ANIMATION_DURATION)
          .onAnimationStart((index: number, targetIndex: number) => {
            hilog.info(0x0000, 'index', index.toString());
            this.focusIndex = targetIndex;
            this.listScroller.scrollToIndex(targetIndex, true, ScrollAlign.CENTER);
          })
        }
      }
      .tabBar(this.tabBuilder(Constants.TAB_INDEX_ZERO, this.topTabData[Constants.TAB_INDEX_ZERO]))
```

## 侧边导航

### 基础侧边导航

属于侧边导航类，通过List去实现左侧导航条区域。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/BKZr1wduQTah14Gk6gZ6bg/zh-cn_image_0000002800525888.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA74AD17ED8E014F5EFAB412C8CC40E60AD9BBEC36D16D207F3256C4B7DD7E9 "单击放大")

基础侧边导航使用左右布局：左侧通过List组件与ListItem组件实现导航布局，右侧实现导航内容区。

```typescript
List({ scroller: this.classifyScroller }) {
  ForEach(this.ClassifyArray, (item: ClassifyModel, index?: number) => {
    ListItem() {
      ClassifyItem({
        classifyName: item.classifyName,
        isSelected: this.currentClassify === index,
        onClickAction: () => {
          if (index !== undefined) {
            this.classifyChangeAction(index, true);
          }
        }
      })
    }
  }, (item: ClassifyModel, index: number) => JSON.stringify(item) + index)
}
.height('110%')
.width('27.8%')
.backgroundColor($r('app.color.side_background_color'))
.scrollBar(BarState.Off)
.margin({ top: 74 })

Column() {
  ForEach(this.ClassifyArray, (item: ClassifyModel, index: number) => {
    Text(this.currentClassify === index ? item.classifyName : '')
      .fontSize(30)
  },(item: ClassifyModel, index: number) => JSON.stringify(item) + index)
}
.width('72.2%')
```

### 抽屉式侧边导航

抽屉式导航属于侧边导航类，核心思路是“隐藏”，点击入口或侧滑可以像“抽屉”一样拉出菜单。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/ShVeGDYQTXmfFlAXM9UzGQ/zh-cn_image_0000002800685842.png?HW-CC-KV=V1&HW-CC-Date=20261208T064840Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C6FB28CB50EC594047B86B10DC77296AE3C9A389B73D69FDA3FB40984E1795F "单击放大")

1. 使用[SideBarContainer组件](../harmonyos-references/ts-container-sidebarcontainer.md#示例)实现侧边导航，并且通过设置该组件的showSideBar控制显示隐藏。在SideBarContainer实现左侧导航样式和右侧内容区。controlButton属性控制侧边导航按钮位置。

   ```typescript
   SideBarContainer(SideBarContainerType.Overlay) {
     Column() {
       // ...
     }
     .height('100%')
     .padding({ top: 104 })
     .backgroundColor('#E9EAEC')
     .width(272)
     .height(344)
     .backgroundColor(Color.White)
     .borderRadius(20)
     Column() {
       // ...
     }
     .onClick(() => {
       this.getUIContext().animateTo({
         duration: Constants.ANIMATION_DURATION,
         curve: Curve.EaseOut,
         playMode: PlayMode.Normal,
       }, () => {
         this.show = false;
       })
     })
     .width('100%')
     .height('110%')
     .backgroundColor(this.show ? '#c1c2c4' : '')
   }
   .showSideBar(this.show)
   .controlButton({
     left: 16,
     top: 48,
     height: 40,
     width: 40,
     icons: {
       shown: $r('app.media.changeBack'),
       hidden: $r('app.media.change'),
       switching: $r('app.media.change')
     }
   })
   .onChange((value: boolean) => {
     this.show = value;
   })
   ```
2. 左侧导航使用Image和Text实现图标加文字的效果。

   ```typescript
   Column() {
     ForEach(this.navList, (item: number, index: number) => {
       Column() {
         Row() {
           Image(this.active === item ? $r('app.media.activeList') : $r('app.media.list'))
             .width(24)
             .height(24)
           Text($r('app.string.list_name'))
             .fontSize(16)
             .fontColor(Color.Black)
             .fontWeight(FontWeight.Medium)
             .margin({ left: 17 })
         }
         .height(48)
         .width('100%')

         if (this.navList.length - 1 !== index) {
           Row()
             .height(0.5)
             .backgroundColor('#0D000000')
             .width('90%')
         }
       }
       .onClick(() => {
         this.active = item;
       })
       .margin({
         top: 4,
         left: 4,
         right: 4,
         bottom: 4
       })
       .justifyContent(FlexAlign.Center)
       .width(264)
       .height(48)
       .padding({ left: 13 })
       .borderRadius(16)
       .backgroundColor(this.active === item ? '#1A0A59F7' : '')
     }, (item: number, index: number) => JSON.stringify(item) + index)

     Row() {
       Image($r('app.media.add'))
         .width(40)
         .height(40)
       Text($r('app.string.add_list')).margin({ left: 8 })
     }
     .width('100%')
     .margin({ top: 284 })
   }
   .height('100%')
   .padding({ top: 104 })
   .backgroundColor('#E9EAEC')
   .width(272)
   .height(344)
   .backgroundColor(Color.White)
   .borderRadius(20)
   ```

## 示例代码

* [基于Tabs组件实现常见导航样式](https://gitcode.com/harmonyos_samples/multi-tab-navigation)
