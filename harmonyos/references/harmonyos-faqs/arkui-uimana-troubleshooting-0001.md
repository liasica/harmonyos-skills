---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0001
title: ArkUI一多适配布局问题定位
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > ArkUI一多适配布局问题定位
category: harmonyos-faqs
scraped_at: 2026-12-03T00:08:35+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:b63ede454e17d52842cc8da27a80c10c347f5420ed52ec2b547d3370f02446e7
---

## 平板竖屏场景，底部组件位置错乱

### 问题现象

平板竖屏场景，切换到异常页面时底部组件位置突变，且覆盖了其他组件。

### 定位过程

1. 若使用position给组件设置了绝对定位，在平板为竖屏时由于屏幕位置改变导致定位错误出现组件位置错乱的现象。检查异常页面是否使用了绝对定位。

   ```ts
   Row() {
     Text('2 position(30, 10)')
       .size({ width: '60%', height: '30' })
       .backgroundColor(0xbbb2cb)
       .border({ width: 1 })
       .fontSize(16)
       .align(Alignment.Start)
       .position({ x: 30, y: 10 })
     Text('4 position(50%, 70%)')
       .size({ width: '50%', height: '50%' })
       .backgroundColor(0xbbb2cb)
       .border({ width: 1 })
       .fontSize(16)
       .position({ x: '50%', y: '70%' })
   }
   .width('90%')
   .height(100)
   .border({ width: 1, style: BorderStyle.Dashed })
   ```
2. 若使用Stack布局会导致组件覆盖。Stack层叠布局会优先显示最上层的组件，检查异常页面是否是Stack布局。

   ```ts
   Stack({ alignContent: Alignment.TopStart }) {
     Scroll() {
       Column() {
         // ...
       }
     }
     .zIndex(0)

     Button('结算').onClick((event: ClickEvent) => {
       // ...
     })
     .zIndex(1)
   }
   .margin({ top: 25 })
   .border({ width: 1, style: BorderStyle.Dashed })
   ```

### 分析结论

Stack布局导致组件覆盖，position绝对定位导致组件位置错乱。

### 修改建议

不同屏幕尺寸下绝对定位的适配性差，建议优先使用[Flex](../harmonyos-references/ts-universal-attributes-flex-layout.md)等响应式布局替代。以购物页面为例，简单的购物页面一般为Scroll包含的商品列表和底部结算按钮，可以将这两个组件放在同一图层，并给Scroll设置一个百分比高度，这样按钮组件默认会在Scroll底部显示，避免使用绝对定位。

```ts
@Entry
@Component
struct ShoppingPage {
  numArr: number[] = [];

  aboutToAppear(): void {
    for (let i = 0; i < 100; i++) {
      this.numArr.push(i);
    }
  }

  build() {
    Column() {
      Scroll() {
        Column({ space: 5 }) {
          ForEach(this.numArr, (item: number) => {
            Text(item.toString())
              .fontColor(Color.Black)
              .fontSize(20)
              .width('95%')
              .height('20%')
              .textAlign(TextAlign.Center)
              .backgroundColor('#f1f3f5');
          });
        }
        .width('100%')
        .justifyContent(FlexAlign.Center);
      }
      .expandSafeArea([SafeAreaType.SYSTEM])
      .height('90%')
      .scrollBar(BarState.Off)
      .scrollable(ScrollDirection.Vertical);

      Row({ space: 10 }) {
        Row({ space: 10 }) {
          Column() {

          }
          .width('30%')
          .height('100%')
          .backgroundColor('#f1f3f5');

          Column({ space: 5 }) {
            Row() {

            }
            .width('60%')
            .height('40%')
            .backgroundColor('#f1f3f5');

            Row() {

            }
            .width('60%')
            .height('40%')
            .backgroundColor('#f1f3f5');
          }
          .justifyContent(FlexAlign.Center);
        }
        .layoutWeight(1);

        Text('结算')
          .backgroundColor('#0A59F7')
          .fontColor(Color.White)
          .textAlign(TextAlign.Center)
          .width(100)
          .height(50)
          .borderRadius(25)
          .margin(10)
          .onClick(() => {
            // ...
          });
      }
      .width('95%')
      .layoutWeight(1)
      .margin({ top: 5 })
      .alignItems(VerticalAlign.Center)
      .justifyContent(FlexAlign.SpaceBetween);
    };
  }
}
```

## 平板打开应用，部分组件不可见

### 问题现象

对比手机，平板打开相同应用，因应用未适配多端设备，导致部分组件不可见。

### 定位过程

1. 使用UIView查看平板上的页面布局，可见组件存在，只是挤压到了屏幕之外。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/W2uY7EUYRk2AT606mxG7Sw/zh-cn_image_0000002798744224.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=71442ACDF7974A57EB4306399E2442095B4956059B362CE9E1BF75ABB80E1DD2 "点击放大")
2. 检查页面的相关组件的尺寸属性是否设置成了固定值。

### 分析结论

平板上页面内的组件并没有消失，只是组件的尺寸设置成了固定值，未能适配平板的屏幕尺寸，显示在了屏幕之外。

### 修改建议

可采用自适应布局的方式设置组件尺寸和位置属性，例如此例中可通过自适应缩放中的占比能力保证组件能够正常的显示，例如下面代码。

```ts
@Entry
@Component
struct ViewHidingIssueDemo {
  build() {
    Column() {
      Row() {
        Text('不同意，退出')
          .textAlign(TextAlign.Center)
          .width('50%')
        Divider()
          .vertical(true)
        Text('同意')
          .width('50%')
          .textAlign(TextAlign.Center)
      }
      .width('100%')
      .height('20%')
      .backgroundColor(Color.Gray)
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height('100%')
  }
}
```

## 折叠屏，页面底部页签与导航栏间空白过大

### 问题现象

使用折叠屏打开应用，页面底部页签与导航栏之间空白过大。

### 定位过程

查阅页面代码中，根组件是否设置padding属性，以及该属性内bottom字段的值。

### 分析结论

页面代码中，根组件padding属性的bottom字段设置的下边距过大，导致页面底部页签距离导航栏过远。

### 修改建议

通过on('avoidAreaChange')接口监听系统规避区域的变化，使用getWindowAvoidArea接口实时获取系统规避区域的高度，将实时的导航栏高度赋值给根组件的padding属性，避免padding数值过大产生空白的问题，代码如下：

```ts
import { common } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct BottomRectDemo {
  @State bottomRect: number = 0;

  aboutToAppear(): void {
    const context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    let windowStage: window.WindowStage = context.windowStage;
    let windowClass: window.Window = windowStage.getMainWindowSync();
    // 初始化获得导航栏区域高度
    this.bottomRect = windowClass.getWindowAvoidArea(window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR).bottomRect.height;
    // 监听系统规避区域的变化，动态获取状态栏区域和导航栏区域
    windowClass.on('avoidAreaChange', () => {
      this.bottomRect =
        windowClass.getWindowAvoidArea(window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR).bottomRect.height;
    });
  }

  build() {
    Column() {
      Text(`测试页面具体底部导航条的距离: ${this.bottomRect}`);
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#D1D1D6')
    // 将导航栏的高度赋值给根组件的padding属性
    .padding({
      bottom: this.getUIContext().px2vp(this.bottomRect)
    });
  }
}
```

## 分屏模式下组件卡片内大面积空白

### 问题现象

在平板设置中的系统选项点击智慧多窗开启智慧多窗应用栏配置。打开应用，进入主界面，操作分屏展示，组件卡片内大面积空白。

### 定位过程

* 排查应用module.json5文件的[abilities标签](../harmonyos-guides/module-configuration-file.md#abilities标签)中supportWindowMode属性是否缺省或者未设置为['split']。
* 排查应用是否监听[on('windowStatusChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowstatuschange11)和[on('windowSizeChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowsizechange7)事件，并且动态设置窗口布局。
* 排查页面是否采用[自适应布局](../best-practices/bpta-multi-device-adaptive-layout.md)或[响应式布局](../best-practices/bpta-multi-device-responsive-layout.md)来根据外部容器大小的变化更新调整自身应用布局以实现适配。

### 分析结论

* 应用module.json5文件的[abilities标签](../harmonyos-guides/module-configuration-file.md#abilities标签)中supportWindowMode属性没有缺省也没有设置为split。
* 应用的EntryAbility文件的onWindowStageCreate生命周期回调中，没有通过窗口对象获取启动时的应用窗口宽度并监听窗口尺寸变化。
* 应用没有采用自适应布局或响应式布局，从而导致窗口大小变化页面位置错乱、空白等问题。

### 修改建议

* 将module.json5中的abilities标签中supportWindowMode属性设置为split支持分屏模式或者缺省。
* 在EntryAbility文件中的onWindowStageCreate生命周期回调中通过[on('windowStatusChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowstatuschange11)和[on('windowSizeChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowsizechange7)事件来监听窗口布局的变化，并将窗口尺寸的长度单位由px换算为vp后，保存当前窗口的大小。示例代码如下：

  ```ts
  import { ConfigurationConstant, UIAbility } from '@kit.AbilityKit';
  import { hilog } from '@kit.PerformanceAnalysisKit';
  import { display, window } from '@kit.ArkUI';

  const DOMAIN = 0x0000;

  export default class EntryAbility extends UIAbility {
    private curBp: string = '';

    onCreate(): void {
      try {
        this.context.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_NOT_SET);
      } catch (err) {
        hilog.error(DOMAIN, 'testTag', 'Failed to set colorMode. Cause: %{public}s', JSON.stringify(err));
      }
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onCreate');
    }

    // 根据当前窗口尺寸更新断点
    private updateBreakpoint(windowWidth: number): void {
      // 将长度的单位由px换算为vp
      let windowWidthVp = windowWidth / display.getDefaultDisplaySync().densityPixels;
      let newBp: string = '';
      if (windowWidthVp < 320) {
        newBp = 'xs';
      } else if (windowWidthVp < 600) {
        newBp = 'sm';
      } else if (windowWidthVp < 840) {
        newBp = 'md';
      } else {
        newBp = 'lg';
      }
      if (this.curBp !== newBp) {
        this.curBp = newBp;
        // 使用状态变量记录当前断点值
        AppStorage.setOrCreate('currentBreakpoint', this.curBp);
      }
    }

    onDestroy(): void {
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onDestroy');
    }

    onWindowStageCreate(windowStage: window.WindowStage): void {
      // Main window is created, set main page for this ability
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

      windowStage.getMainWindow().then((windowObj) => {
        // 获取应用启动时的窗口尺寸
        this.updateBreakpoint(windowObj.getWindowProperties().windowRect.width);
        // 注册回调函数，监听窗口尺寸变化
        windowObj.on('windowSizeChange', (windowSize) => {
          this.updateBreakpoint(windowSize.width);
        });
      });

      windowStage.loadContent('pages/Index', (err) => {
        if (err.code) {
          hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
          return;
        }
        hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
      });
    }

    onWindowStageDestroy(): void {
      // Main window is destroyed, release UI related resources
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
    }

    onForeground(): void {
      // Ability has brought to foreground
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onForeground');
    }

    onBackground(): void {
      // Ability has back to background
      hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onBackground');
    }
  };
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/GkhrTB7yT4-bMwWktrdjzA/zh-cn_image_0000002798746682.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE6171E9181323F30FAF1B21501CF30F8FCE34E107C1A0FBDD0640B4D1086631 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/u3OC_ZdMTEK_4FbuNAugbg/zh-cn_image_0000002798746692.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A23F5B1D3D55C00140DCDFA64D3E827BD9D00BE4F45A3447BC674AB7573B12 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/kV8r-cDKS6WhmTxfci9b3A/zh-cn_image_0000002827026657.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC8D2AACD398EEECAA9F69905F61FB0452F5352C6BC675F794EF06B21B9B0CD8 "点击放大")
* 在页面获取当前窗口的尺寸BreakPoint，并根据BreakPoint结合栅格布局来对页面中的组件进行适配。

  ```ts
  interface ElementType {
    index: number
    text: string
    color: ResourceColor
  }

  @Entry
  @Component
  struct GridRowSample3 {
    @StorageProp('currentBreakpoint') currentBreakpoint: string = 'sm';
    private controller: TextInputController = new TextInputController();
      private elements: ElementType[] = [
      {index: 1, text: '在售', color: $r('sys.color.ohos_id_color_palette_aux1')},
      {index: 2, text: '住宅', color: $r('sys.color.ohos_id_color_palette_aux2')},
      {index: 3, text: '江景', color: $r('sys.color.ohos_id_color_palette_aux3')},
      {index: 4, text: '品质楼盘', color: $r('sys.color.ohos_id_color_palette_aux4')},
      {index: 5, text: '地铁沿线', color: $r('sys.color.ohos_id_color_palette_aux5')},
    ];

    build() {
      Column() {
        TextInput({ text: '', placeholder: 'input your word...', controller: this.controller })
          .placeholderColor(Color.Grey)
          .placeholderFont({ size: 14, weight: 400 })
          .caretColor(Color.Blue)
          .width('95%')
          .height(40)
          .margin(20)
          .fontSize(14)
          .fontColor(Color.Black)
          .inputFilter('[a-z]', (e) => {
            console.info(JSON.stringify(e));
          })
        // 配置不同断点下columns和gutter的取值
        GridRow({columns: {sm: 4, md: 8, lg: 12},
          gutter: {x: {sm: 8, md: 16, lg: 24}, y: {sm: 8, md: 16, lg: 24}}}) {
          ForEach([1,2], ()=>{
            GridCol({span: {sm: 2, md: 4, lg: 6}}) {
              Column() {
                Image($r('app.media.startIcon'))
                  .width('100%')
                  .height(this.currentBreakpoint =='sm' ? '10%': this.currentBreakpoint == 'md' ? "15%": '20%')
                  .layoutWeight(1)
                Text('金顶学府').margin({top: 16, bottom: 8}).padding({left: 8, right: 8})
                Text('地点： 武汉/武昌').fontSize(12).margin({bottom: 8}).fontColor('#333').padding({left: 8})
                Flex({justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center}) {
                  ForEach(this.elements, (item: ElementType) => {
                    Text(item.text).backgroundColor(item.color)
                      .padding(2)
                      .margin({right: 12})
                      .fontSize(12)
                  })
                }.padding({left: 8})
                Text('24599/元m²起').fontSize(24).margin({top: 12}).fontColor(Color.Red).padding({left: 8})
              }
              .alignItems(HorizontalAlign.Start)
              .justifyContent(FlexAlign.Start)
              .border({radius: this.currentBreakpoint == 'sm' ? '4%' : '8%'})
              .height(this.currentBreakpoint == 'sm' ? '30%' : '50%')
              .width('100%')
              .backgroundColor(Color.White)
            }
          })
        }
        .height('100%')
        .width('100%')
      }.padding({left: 12, right: 12})
        .backgroundColor('#eee')
        .height('100%')
        .width('100%')
    }
  }
  ```

完整代码如下：

```ts
interface ElementType {
  index: number
  text: string
  color: ResourceColor
}

@Entry
@Component
struct GridRowSample3 {
  @StorageProp('currentBreakpoint') currentBreakpoint: string = 'sm';
  private controller: TextInputController = new TextInputController();
    private elements: ElementType[] = [
    {index: 1, text: '在售', color: $r('sys.color.ohos_id_color_palette_aux1')},
    {index: 2, text: '住宅', color: $r('sys.color.ohos_id_color_palette_aux2')},
    {index: 3, text: '江景', color: $r('sys.color.ohos_id_color_palette_aux3')},
    {index: 4, text: '品质楼盘', color: $r('sys.color.ohos_id_color_palette_aux4')},
    {index: 5, text: '地铁沿线', color: $r('sys.color.ohos_id_color_palette_aux5')},
  ];

  build() {
    Column() {
      TextInput({ text: '', placeholder: 'input your word...', controller: this.controller })
        .placeholderColor(Color.Grey)
        .placeholderFont({ size: 14, weight: 400 })
        .caretColor(Color.Blue)
        .width('95%')
        .height(40)
        .margin(20)
        .fontSize(14)
        .fontColor(Color.Black)
        .inputFilter('[a-z]', (e) => {
          console.info(JSON.stringify(e));
        })
      // 配置不同断点下columns和gutter的取值
      GridRow({columns: {sm: 4, md: 8, lg: 12},
        gutter: {x: {sm: 8, md: 16, lg: 24}, y: {sm: 8, md: 16, lg: 24}}}) {
        ForEach([1,2], ()=>{
          GridCol({span: {sm: 2, md: 4, lg: 6}}) {
            Column() {
              Image($r('app.media.startIcon'))
                .width('100%')
                .height(this.currentBreakpoint =='sm' ? '10%': this.currentBreakpoint == 'md' ? "15%": '20%')
                .layoutWeight(1)
              Text('金顶学府').margin({top: 16, bottom: 8}).padding({left: 8, right: 8})
              Text('地点： 武汉/武昌').fontSize(12).margin({bottom: 8}).fontColor('#333').padding({left: 8})
              Flex({justifyContent: FlexAlign.Start, alignItems: ItemAlign.Center}) {
                ForEach(this.elements, (item: ElementType) => {
                  Text(item.text).backgroundColor(item.color)
                    .padding(2)
                    .margin({right: 12})
                    .fontSize(12)
                })
              }.padding({left: 8})
              Text('24599/元m²起').fontSize(24).margin({top: 12}).fontColor(Color.Red).padding({left: 8})
            }
            .alignItems(HorizontalAlign.Start)
            .justifyContent(FlexAlign.Start)
            .border({radius: this.currentBreakpoint == 'sm' ? '4%' : '8%'})
            .height(this.currentBreakpoint == 'sm' ? '30%' : '50%')
            .width('100%')
            .backgroundColor(Color.White)
          }
        })
      }
      .height('100%')
      .width('100%')
    }.padding({left: 12, right: 12})
      .backgroundColor('#eee')
      .height('100%')
      .width('100%')
  }
}
```

## 折叠屏展开后折叠页面显示不全

### 问题现象

折叠屏，展开态打开应用后折叠，页面内部分区域内容显示不全。

### 定位过程

使用UIViewer查看展开态打开应用的页面布局与折叠后的页面布局，发现显示异常的组件，在折叠前后width和height没有发生变化。

### 分析结论

由于折叠后窗口宽度变小，而组件的宽度在折叠前后未发生变化，未自适应页面宽度布局，所以部分内容就无法显示出来。

### 修改建议

以下是简单的采用自适应布局中的占比能力均分子组件宽度或者采用父组件的横向对齐格式为FlexAlign.SpaceAround实现子组件自适应均分父组件宽度的方案。其余最佳适配实践方案可参考[官方示例](../best-practices/bpta-foldable-guide.md)。

* 占比能力均分子组件宽度：

  ```ts
  @Entry
  @Component
  struct Divide1 {
    build() {
      Row() {
        Text('1')
          .backgroundColor('#F1F3F5')
          .layoutWeight(1)
          .textAlign(TextAlign.Center)
          .height(50);
        Text('2')
          .backgroundColor('#E5E5EA')
          .layoutWeight(1)
          .textAlign(TextAlign.Center)
          .height(50);
        Text('3')
          .backgroundColor('#D1D1D6')
          .layoutWeight(1)
          .textAlign(TextAlign.Center)
          .height(50);
      }
      .width('100%');
    }
  }
  ```
* 采用父组件的横向对齐格式为FlexAlign.SpaceAround：

  ```ts
  @Entry
  @Component
  struct Divide2 {
    build() {
      Row() {
        Text('1')
          .height(50)
          .width(100)
          .backgroundColor('#F1F3F5');
        Text('2')
          .height(50)
          .width(100)
          .backgroundColor('#E5E5EA');
        Text('3')
          .height(50)
          .width(100)
          .backgroundColor('#D1D1D6');
      }
      .justifyContent(FlexAlign.SpaceAround)
      .width('100%');
    }
  }
  ```

## 应用在平板或PC上的布局异常

### 问题现象

当应用在直板手机查看时，布局显示正常；从平板或PC设备启动应用时，布局呈现异常状态。

### 定位过程

HarmonyOS页面：

1. 需要确认页面布局异常是留白较多，内容稀疏的问题，还是布局错乱的问题。如果是页面留白较多的问题，建议检查页面自适应组件是否设置了[自适应布局](../best-practices/bpta-multi-device-adaptive-layout.md)，有相关组件属性设置则说明开发者仅采用了自适应布局组件进行了部分的布局适配。单纯使用自适应布局会导致页面尺寸过大时，留白较多等问题；此时可以将尺寸改为百分比属性来解决留白的问题。
2. 如果页面布局错乱，建议排查是否采用响应式布局。
   * 建议检查代码在UIAbility的onWindowStageCreate生命周期回调中，是否通过窗口对象获取启动时的应用窗口宽度并注册回调函数监听窗口尺寸变化。可参考官网响应式布局[断点](../best-practices/bpta-multi-device-responsive-layout.md#section1532120147301)案例。
   * 由于监听窗口尺寸变化有多种方式，需进一步确认代码中是否已实现[媒体查询](../best-practices/bpta-multi-device-responsive-layout.md#section1950102518311)来进行监听应用窗口尺寸变化。
   * 建议再进一步确认代码中是否已实现[栅格](../best-practices/bpta-multi-device-responsive-layout.md#section1061332817545)布局来进行布局适配。

Web页面：

* Web页面在平板布局错乱，建议检查Web页面有没有采用相对单位、媒体查询、监听窗口变化事件等多设备适配能力进行页面开发。可以通过[使用DevTools工具调试前端页面](../harmonyos-guides/web-debugging-with-devtools.md)来进行相关设置的定位。
  + [相对单位](../best-practices/bpta-web-adaptation.md#section13791174412139)：依赖其他值或元素属性来确定元素尺寸。当依赖的元素值变化时，相对单位定义的值也会随之变化。由于其动态特性，相对单位常用于前端页面的响应式开发。
  + [媒体查询](../best-practices/bpta-web-adaptation.md#section767285571317)：媒体查询允许开发者根据设备特性（如屏幕尺寸、分辨率、方向等）应用不同的样式规则。这确保了网页在不同设备和屏幕尺寸下都能有良好的显示效果，从而提升用户体验。在Web页面适配HarmonyOS侧一多时，横纵向断点对应的尺寸范围与HarmonyOS侧推荐的断点划分范围保持一致。

### 分析结论

* HarmonyOS页面：
  1. 仅采用自适应布局组件进行开发，会导致页面在平板下呈现内容稀疏，留白过多的问题。
  2. 未采用响应式布局，会导致页面位置错乱，组件拉伸，变形等问题。
* Web页面：
  + Web页面没有采用相对单位、媒体查询来进行页面的响应式开发，导致Web页面在平板上展示时出现错乱的问题。

### 修改建议

* HarmonyOS页面：

  推荐采用自适应布局搭配响应式布局，采用具有自适应能力的组件搭配windowSizeChange方法监听窗口尺寸变化，或者采用响应式布局中的媒体查询和栅格布局并结合断点功能一起使用，来实现不同的布局效果。不同断点下页面组件采用不同的尺寸和布局方式。具体示例可参考：[响应式布局](../best-practices/bpta-multi-device-responsive-layout.md)。
* Web页面：

  Web页面推荐采用相对单位（%、em、rem、vw/vh），媒体查询（同HarmonyOS侧一样，断点查询）。具体示例可参考：[基于Web响应式能力实现一多布局](../best-practices/bpta-web-adaptation.md#section16635204594211)。

## PC打开应用布局异常

### 问题现象

当应用在直板手机查看时，布局显示正常；从PC设备打开应用，布局会出现截断、错位、遮挡等异常现象。

### 定位过程

1. 需要确认页面布局异常是留白较多，内容稀疏的问题，还是布局错乱的问题。如果是页面留白较多的问题，建议检查页面自适应组件是否设置了[自适应布局能力](../best-practices/bpta-multi-device-adaptive-layout.md)，若有相关组件属性设置则说明仅采用了自适应布局组件进行了部分布局适配。
2. 仅使用自适应布局会导致页面尺寸过大时，留白较多等问题；此时需要搭配响应式布局来解决留白过多的问题。
3. 如果页面布局错乱，可能是未采用响应式布局。

* 建议检查代码在UIAbility的onWindowStageCreate生命周期回调中，是否通过窗口对象获取启动时的应用窗口宽度并注册回调函数监听窗口尺寸变化。[可参考官网响应式布局断点案例](../best-practices/bpta-multi-device-responsive-layout.md#section1532120147301)。
* 由于监听窗口尺寸变化有多种方式，我们还需要确认代码中是否有采用[媒体查询](../best-practices/bpta-multi-device-responsive-layout.md#section1950102518311)来进行监听应用窗口尺寸变化。
* 还需确定的是，代码是否采用了[栅格布局](../best-practices/bpta-multi-device-responsive-layout.md#section1061332817545)来进行布局适配。

### 分析结论

1. 仅采用自适应布局组件进行开发，会导致页面在PC窗口下显示内容稀疏，留白过多的问题。
2. 未采用响应式布局，会导致页面位置错乱，组件拉伸，变形等问题。

### 修改建议

推荐采用自适应布局结合响应式布局，采用具有自适应能力的组件结合windowSizeChange方法监听窗口尺寸变化，或者采用响应式布局中的媒体查询和栅格布局并结合断点功能一起使用，来实现不同的布局效果。不同断点下页面组件采用不同的尺寸和布局方式。具体示例可参考：[响应式布局](../best-practices/bpta-multi-device-responsive-layout.md)。

## 分栏场景，使用HeightBreakpoint和WidthBreakpoint布局错乱

### 问题现象

在分栏布局场景下，使用[HeightBreakpoint](../harmonyos-references/ts-appendix-enums.md)和[WidthBreakpoint](../harmonyos-references/ts-appendix-enums.md)决定组件布局。预期分栏后布局与手机布局一致，实际分栏后布局错乱，部分布局是手机布局，部分是平板布局，WidthBreakpoint获取的还是平板宽度而非分栏后的真实宽度。

### 定位过程

1. 分析HeightBreakpoint与WidthBreakpoint的参考系，以及分栏场景下的断点判断逻辑。
2. 查阅系统断点规格，分析分栏/折叠态等场景下断点的判断行为，确认断点计算的参考系是窗口还是组件自身。

### 分析结论

系统断点的参考系是“窗口”而不是“组件自身”，断点基于窗口尺寸而非组件区域计算。HeightBreakpoint与WidthBreakpoint是两套独立判断的参考系，当页面内组件分别用宽度断点和高度断点决定布局时，在分栏/折叠态等场景下两者的判断结果会出现不一致，导致布局错乱。WidthBreakpoint（宽度）和HeightBreakpoint（高度）获取的是“当前窗口”的断点，而不是“整个屏幕”的断点，因此分栏后获取到的仍是平板宽度对应的断点，而非分栏后组件真实宽度对应的断点。

### 修改建议

通过监听组件真实区域，按真实宽度自行计算断点。例如在[Navigation](../harmonyos-guides/arkts-navigation-introduction.md)内容区（或[NavDestination](../harmonyos-guides/arkts-navigation-architecture.md)内）用[onAreaChange](../harmonyos-references/ts-universal-component-area-change-event.md)监听组件真实区域，并在onAreaChange回调中调用[getUIContext().getWindowWidthBreakpoint()](../harmonyos-references/arkts-apis-uicontext-uicontext.md)获取当前窗口宽度断点枚举值，这是推荐的方式之一，这样分栏后布局自动回落为手机布局。
