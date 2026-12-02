---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0011
title: 沉浸式状态栏显示与避让异常问题定位
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 沉浸式状态栏显示与避让异常问题定位
category: harmonyos-faqs
scraped_at: 2026-12-03T00:08:36+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:7d6c13c57dd8c0abe138ebe8a6de694250be5d534b5fb49150f979c7864bd98f
---

## 自由多窗模式关闭后状态栏与页面内容重叠

### 问题现象

平板从自由多窗模式退出后，应用页面内容与状态栏有重叠。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/KnSwrHyuR7yfQpWG18isOg/zh-cn_image_0000002798798440.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B7FEDE4E3E64319A74D9A50E5BD13B8CDC01533C7F37E4ABAAEEADF4531CD53 "点击放大")

### 定位过程

1. 排查EntryAbility文件中是否调用窗口强制全屏布局接口setWindowLayoutFullScreen()，例如下面的代码。

   ```js
   let windowClass: window.Window = windowStage.getMainWindowSync(); // 获取应用主窗口
   // 设置窗口全屏
   let isLayoutFullScreen = true;
   windowClass.setWindowLayoutFullScreen(isLayoutFullScreen).then(() => {
     console.info('Succeeded in setting the window layout to full-screen mode.');
   }).catch((err: BusinessError) => {
     console.error(JSON.stringify(err));
   });
   ```
2. 排查应用根组件中是否设置padding属性用于动态设置状态栏和底部导航栏避让区域，例如下面的代码。

   ```js
   build() {
     Column(){
     }
     .padding({
           top: this.getUIContext().px2vp(this.topRectHeight),
           bottom: this.getUIContext().px2vp(this.bottomRectHeight)
         })
   }
   ```

### 分析结论

1. 如果已开启了沉浸式布局，未给根组件设置padding属性，那是由于根组件padding属性缺失导致的页面内容与状态栏重叠。
2. 如果开启了沉浸式布局，根组件也设置了padding属性，且padding属性是状态变量，怀疑是一多适配时将padding的top值改小了未恢复，导致自由多窗模式退出后，页面内容与状态栏重叠。

### 修改建议

全局窗口布局：

在EntryAbility中的按步骤进行如下设置：

* 步骤一：onWindowStageCreate调用setWindowLayoutFullScreen()接口设置窗口全屏。
* 步骤二：使用getWindowAvoidArea()接口获取当前布局遮挡区域（此处以状态栏、导航区域为例）。
* 步骤三：注册监听函数，动态获取避让区域的实时数据。

EntryAbility中相关代码如下：

```ts
onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        return;
      }

      let windowClass: window.Window = windowStage.getMainWindowSync(); // 获取应用主窗口
      // 1.设置窗口全屏
      let isLayoutFullScreen = true;
      windowClass.setWindowLayoutFullScreen(isLayoutFullScreen).then(() => {
        console.info('Succeeded in setting the window layout to full-screen mode.');
      }).catch((err: BusinessError) => {
        console.error('Failed to set the window layout to full-screen mode. Cause:' + JSON.stringify(err));
      });

      // 2.获取布局避让遮挡的区域（可以开始就设置，也可以通过代码手动开启）
      let type = window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR; // 此处以导航条避让为例
      let avoidArea = windowClass.getWindowAvoidArea(type);
      let bottomRectHeight = avoidArea.bottomRect.height; // 获取到导航区域的高度
      AppStorage.setOrCreate('bottomRectHeight', bottomRectHeight);

      type = window.AvoidAreaType.TYPE_SYSTEM; // 以状态栏避让为例
      avoidArea = windowClass.getWindowAvoidArea(type);
      let topRectHeight = avoidArea.topRect.height; // 获取状态栏区域高度
      AppStorage.setOrCreate('topRectHeight', topRectHeight);

      // 3.注册监听函数，动态获取避让区域数据（可以开始就设置，也可以通过代码手动开启）
      windowClass.on('avoidAreaChange', (data) => {
        if (data.type === window.AvoidAreaType.TYPE_SYSTEM) {
          let topRectHeight = data.area.topRect.height;
          AppStorage.setOrCreate('topRectHeight', topRectHeight);
        } else if (data.type == window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR) {
          let bottomRectHeight = data.area.bottomRect.height;
          AppStorage.setOrCreate('bottomRectHeight', bottomRectHeight);
        }
      });
    });
  }
```

Index代码如下：

```ts
@Entry
@Component
struct TabsExample {
  private controller: TabsController = new TabsController();
  @StorageProp('bottomRectHeight')
  bottomRectHeight: number | undefined = AppStorage.get('bottomRectHeight');
  @StorageProp('topRectHeight')
  topRectHeight: number | undefined = AppStorage.get('topRectHeight');

  build() {
    Column() {
      Tabs({ barPosition: BarPosition.End, controller: this.controller }) {
        TabContent() {
          Column() {
            // 设置全屏渲染
            Flex({ justifyContent: FlexAlign.SpaceBetween }) {
              Row() {
                Text('设置全屏渲染效果');
              };
            };

            // 设置顶部padding
            Flex({ justifyContent: FlexAlign.SpaceBetween }) {
              Row() {
                Text('顶部添加padding效果');
              };
            };

            // 设置底部padding
            Flex({ justifyContent: FlexAlign.SpaceBetween }) {
              Row() {
                Text('底部添加padding效果');
              };
            };
          }
          .width('100%')
          .height('100%')
          .backgroundColor('#00CB87')
          .alignItems(HorizontalAlign.Center)
          .padding({ left: 20, right: 20 })
          .justifyContent(FlexAlign.Center);
        }.tabBar(BottomTabBarStyle.of($r('app.media.startIcon'), 'green'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#007DFF');
        }.tabBar(BottomTabBarStyle.of($r('app.media.startIcon'), 'blue'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#FFBF00');
        }.tabBar(BottomTabBarStyle.of($r('app.media.startIcon'), 'yellow'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#E67C92');
        }.tabBar(BottomTabBarStyle.of($r('app.media.startIcon'), 'pink'));
      }
      .width('100%')
      .height('100%')
      .barBackgroundColor('#F1F3F5')
      //top数值与状态栏区域高度保持一致；bottom数值与导航区域高度保持一致
      .padding({
        top: this.getUIContext().px2vp(this.topRectHeight),
        bottom: this.getUIContext().px2vp(this.bottomRectHeight)
      });
    }
    .width('100%');
  }
}
```

## 沉浸式状态栏深色模式下显示不清晰

### 问题现象

应用使用白色主题背景图，在深色模式下，状态栏看不清。

如下图所示（左边是正常模式，右边是深色模式）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/HEqtnJ0aTcybbg7_Cq8n8g/zh-cn_image_0000002827358421.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=701F828A7C105DC4E0EB60E066ED9FEBDA8E0012C11A73AA974F33B4C690C0C2 "点击放大") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ysCug4QeQoeRjx7DIftvZg/zh-cn_image_0000002798638514.png?HW-CC-KV=V1&HW-CC-Date=20261202T160835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BAE870DF0B4F3835899DCD55CBE7C117B258207F39F056D941F9375B2B4B637 "点击放大")

沉浸式布局下，若通过setWindowSystemBarProperties接口将状态栏图标颜色（statusBarContentColor）统一设为白色，切换到深色模式时顶部背景变为浅色，白色图标将看不清。

### 定位过程

1. 在应用启动以及切换到该页面的日志里检索关键字“SetLayoutFullScreen”：

   ```txt
      34359-34359   C04209/com.xx...xx/WMSImms  com.xx...xx  I     [] SetLayoutFullScreen(2088): winId:1044 xx0 status:1
   ```

   或者在代码中排查“setWindowLayoutFullScreen”接口：

   ```ts
      windowClass?.setWindowLayoutFullScreen(true).then(() => {
        hilog.info(0x0000, 'testTag', 'Succeeded in setting full-screen mode.');
      }).catch((err: BusinessError) => {
        hilog.error(0x0000, 'testTag', `Failed to set full-screen mode. Code: ${err.code}, message: ${err.message}`);
      });
   ```

   表明应用开启了全屏沉浸式，需要屏蔽应用内深色模式，或者对深色模式进行适配。
2. 开启深色模式时，检索日志“UpdateDefaultStatusBarColor”：

   ```txt
      50731-50731   C04209/com.xx...xx/WMSImms  com.xx...xx  I     [] UpdateDefaultStatusBarColor(711): winId: 1045, type: 1, colorMode: dark
   ```

   表明状态栏进入了深色模式，图标和字体颜色会由默认的黑色变成白色，在应用白色背景下，显示不清晰。

### 分析结论

由于应用启用了全屏沉浸式并且页面使用了白色背景，在没有对深色模式适配的情况下，状态栏图标和字体在深色模式会变成白色，导致该问题。

沉浸式布局下statusBarContentColor为一次性静态设置，不会随系统深浅色模式自动联动。若手动将状态栏图标颜色设为白色，在深色模式下背景变浅时，白色图标将无法看清。

### 修改建议

应用需要屏蔽深色模式，或者适配深色模式。

* 屏蔽深色模式：在应用启动时或者在页面内，固定应用窗口为浅色模式。以启动时为例，在onCreate生命周期回调适配：参考[应用主动设置深浅色模式](../harmonyos-guides/ui-dark-light-color-adaptation.md#应用主动设置深浅色模式)。
* 适配深色模式，在深色模式下，替换背景图为深色背景，或者设置状态栏为其他对比明显的颜色。参考[状态栏适配](../best-practices/bpta-dark-mode-adaptation.md#section1618831013284)。
* 动态联动状态栏图标颜色：通过颜色资源定义深浅色背景，监听系统深浅色模式切换，在模式切换时手动调用[setWindowSystemBarProperties](../harmonyos-references/arkts-apis-window-window.md#setwindowsystembarproperties9)接口修改statusBarContentColor，使状态栏图标颜色随深浅色模式联动。参考[在深色模式切换下如何适配状态栏颜色](faqs-arkui-359.md)的方案思路，将其中修改statusBarColor调整为修改statusBarContentColor。

## 平板设备上打开应用时，不显示状态栏

### 问题现象

当用户在平板设备上打开应用时，状态栏会不显示。

### 定位过程

1. 检查代码中，是否通过setWindowLayoutFullScreen设置了沉浸式布局。
2. 检查代码中，是否通过setWindowSystemBarEnable或者setSpecificSystemBarEnabled设置了状态栏不可见。

### 分析结论

应用开启沉浸式布局后，设置了状态栏的可见性模式为隐藏模式，导致在平板上应用状态栏不可见。

### 修改建议

目前系统提供了两种API，都可以控制状态栏的显示与隐藏。其中setWindowSystemBarEnable批量设置窗口所有系统栏的可见性，无法单独控制某个栏。setSpecificSystemBarEnabled支持精准控制单个系统栏的显隐状态（如只隐藏状态栏或导航条）。需要注意的是两种方式都需要在窗口为全屏模式才会生效，以下是setWindowSystemBarEnable的使用示例：

```ts
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct StatusExampleDemo {
  @State message: string = '测试状态栏的显示与隐藏';

  onPageShow(): void {
    try {
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let windowStage = context.windowStage;
      let windowClass = windowStage.getMainWindowSync();
      let names: Array<'status' | 'navigation'> = ['status', 'navigation'];
      try {
        let promise = windowClass.setWindowSystemBarEnable(names);
        promise.then(() => {
          console.info('Succeeded in setting the system bar to be invisible.');
        }).catch((err: BusinessError) => {
          console.error(`Failed to set the system bar to be invisible. Cause code: ${err.code}, message: ${err.message}`);
        });
      } catch (exception) {
        console.error(`Failed to set the system bar to be invisible. Cause code: ${exception.code}, message: ${exception.message}`);
      }
    } catch (error) {
      // 异常处理逻辑
      console.error(`Get main window failed: ${error}`);
    }
  }

  build() {
    RelativeContainer() {
      Text(this.message)
        .fontSize($r('app.float.page_text_font_size'))
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(() => {
          this.message = 'Welcome';
        });
    }
    .height('100%')
    .width('100%');
  }
}
```

以下是setSpecificSystemBarEnabled的使用示例，可以单独控制状态栏或导航栏的显示与隐藏：

```ts
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct SpecificSystemBarDemo {
  message: string = '测试状态栏和导航栏的单独控制';

  onPageShow(): void {
    try {
      let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      let windowStage = context.windowStage;
      let windowClass = windowStage.getMainWindowSync();
      try {
        // 隐藏状态栏
        windowClass.setSpecificSystemBarEnabled('status', false);
        // 显示状态栏
        windowClass.setSpecificSystemBarEnabled('status', true);
        // 隐藏导航栏
        windowClass.setSpecificSystemBarEnabled('navigationIndicator', false);
        // 显示导航栏
        windowClass.setSpecificSystemBarEnabled('navigationIndicator', true);
      } catch (exception) {
        console.error(`Failed to set the specific system bar. Cause code: ${exception.code},` +
          ` message: ${exception.message}`);
      }
    } catch (error) {
      // 异常处理逻辑
      console.error(`Get main window failed: ${error}`);
    }
  }

  build() {
    RelativeContainer() {
      Text(this.message)
        .fontSize($r('app.float.page_text_font_size'))
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
    }
    .height('100%')
    .width('100%');
  }
}
```

## 跳转页面后未避让状态栏

### 问题现象

多次跳转页面后，页面未避让状态栏，部分内容被状态栏遮挡，影响使用体验。

### 定位过程

* 排查应用代码中statusBarHeight关键字，在进入新页面后是否重新获取并更新statusBarHeight值。
* 排查应用代码中setWindowLayoutFullScreen关键字，检查是否只使用setWindowLayoutFullScreen(true)设置了沉浸式布局，没有动态重置避让区域。
* 排查expandSafeArea关键字，查看页面是否使用了expandSafeArea属性，如果使用了，按以下步骤排查。
  1. 排查页面是否开启剪切模式，部分容器组件（如Tabs、Swiper）默认开启剪切模式（clip(true)）。clip(true)会强制裁剪超出父容器的子组件内容，导致expandSafeArea无法扩展至安全区域。
  2. 排查Navigation页是否设置了margin/padding，如果设置了margin/padding属性,导致边界和安全区域无法重合，则expandSafeArea失效。
  3. 排查设置expandSafeArea的组件是否设置了固定宽高尺寸，如height(100)，这会覆盖安全区扩展逻辑，造成expandSafeArea失效。

### 分析结论

* 未在onPageShow生命周期中注册getWindowAvoidArea更新规避区域，导致页面切换时状态栏高度未重新获取。
* 使用setWindowLayoutFullScreen(true)全局开启沉浸式布局后，但没有在跳转后的二级、三级页面动态重置避让区域，会导致页面内容未避让状态栏。
* 页面设置的expandSafeArea失效，造成多次跳转页面后未避让状态栏。

### 修改建议

参考[开发应用沉浸式效果](../harmonyos-guides/arkts-develop-apply-immersive-effects.md)及[沉浸式页面实现](../best-practices/bpta-multi-device-window-immersive.md)，主要注意以下几点：

* 使用[Window.getWindowAvoidArea()](../harmonyos-references/arkts-apis-window-window.md#getwindowavoidarea9)方法获取避让区域的高度，据此设置应用页面内容的上下padding实现避让状态栏和导航栏。
* 使用[getWindowAvoidArea()](../harmonyos-references/arkts-apis-window-window.md#getwindowavoidarea9)接口获取当前布局遮挡区域。
* 在Ability中注册[on('avoidAreaChange')](../harmonyos-references/arkts-apis-window-window.md#onavoidareachange9)全局系统区域变化监听，动态获取避让区域的实时数据。
* 确保设置的expandSafeArea属性生效，扩展安全区域。
  1. 设置了expandSafeArea属性的组件需关闭[clip](../harmonyos-references/ts-universal-attributes-sharp-clipping.md#clip12)剪切模式。
  2. 设置expandSafeArea属性的组件需与安全区域边界重合，动态调整margin/padding，使组件与安全区域边界重合。
  3. 设置expandSafeArea属性的组件不建议固定宽高尺寸，建议使用百分比或padding改变组件宽高。

## 自由多窗切换状态栏避让异常

### 问题现象

* 场景一：非自由多窗模式下打开应用窗口后切换到自由多窗模式，界面底部导航栏和页面状态栏会出现留白。
* 场景二：自由多窗下打开应用窗口，关闭自由多窗，此时界面底部导航栏和顶部状态栏有重叠。

### 定位过程

* 排查应用中是否调用了settings.registerKeyObserver()接口和settings.getValue()接口来获取并监听当前是否切换至自由多窗模式。
* 排查应用是否实现了沉浸式布局以及根组件中是否设置padding属性用于动态设置状态栏和底部导航栏避让区域。
* 排查应用是否在监听自由多窗切换模式中动态设置状态栏和底部导航栏避让区域。

### 分析结论

* 应用未调用settings.registerKeyObserver()和settings.getValue()接口来监听自由多窗模式切换状态。
* 应用虽然使用了沉浸式窗口布局，但未在根组件设置padding属性来处理状态栏和导航栏的避让。
* 应用中使用了沉浸式效果窗口全屏布局方案，根组件也设置padding属性用于动态设置状态栏和底部导航栏避让区域。但是没有在settings.registerKeyObserver()接口和settings.getValue()接口的回调中判断当前是否开启自由多窗模式来动态设置状态栏和底部导航栏避让区域。

### 修改建议

使用"window\_pcmode\_switch\_status"字段结合settings.registerKeyObserver()接口和settings.getValue()接口来获取并监听当前是否切换至自由多窗模式。当应用开启自由多窗模式时，将根组件设置的padding属性值清空，防止因为开启沉浸式模式界面底部导航栏和页面状态栏有留白。当应用关闭自由多窗模式时，开启沉浸式模式并且根组件动态设置padding属性值用于动态设置状态栏和底部导航栏避让区域，完整代码如下：

```ts
import { settings } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';

@Entry
@Component
struct TabsExample {
  private controller: TabsController = new TabsController();
  @StorageProp('bottomRectHeight')
  bottomRectHeight: number = 0;
  @StorageProp('topRectHeight')
  topRectHeight: number = 0;
  private context = this.getUIContext().getHostContext();

  aboutToAppear(): void {
    //初次获取当前的状态
    this.getMode();
    // 监听当前是否切换至自由多窗模式
    settings.registerKeyObserver(this.context, 'window_pcmode_switch_status', settings.domainName.USER_PROPERTY,
      () => {
        this.getMode();
      });
  }

  getMode() {
    settings.getValue(this.context, 'window_pcmode_switch_status', settings.domainName.USER_PROPERTY)
      .then((data) => {
        if (data) {
          this.setFullScreen(false);
          this.topRectHeight = 0;
          this.bottomRectHeight = 0;
        } else {
          this.setFullScreen(true);
          this.setSafeTop();
          this.setSafeBottom();
        }
      });
  }

  // 动态设置窗口全屏
  setFullScreen(value: boolean) {
    window.getLastWindow(this.context).then(currentWindow => {
      currentWindow.setWindowLayoutFullScreen(value);
    });
  };

  // 设置顶部状态栏避让
  setSafeTop() {
    window.getLastWindow(this.context).then(windowClass => {
      let topType = window.AvoidAreaType.TYPE_SYSTEM;
      let statusBarArea = windowClass.getWindowAvoidArea(topType);
      this.topRectHeight = statusBarArea.topRect.height;
    });
  }

  // 设置底部导航栏避让
  setSafeBottom() {
    window.getLastWindow(this.context).then(windowClass => {
      let bottomType = window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR;
      let bottomArea = windowClass.getWindowAvoidArea(bottomType);
      this.bottomRectHeight = bottomArea.bottomRect.height;
    });
  }

  build() {
    Column() {
      Tabs({ barPosition: BarPosition.End, controller: this.controller }) {
        TabContent7Content() {
          Column() {
          }.width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_search'), 'Tab1'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
E       }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_phone'), 'Tab2'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(Bottom9ottomTabBarStyle.of($r('sys.media.AI_play'), 'Tab3'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_playing'), 'Tab4'));
      }
      .width('100%')
      .height('100%')
      .backgroundColor('#F1F3F5')
      // top数值与状态栏区域高度保持一致；bottom数值与导航区域高度保持一致
      .padding({
        top: this.getUIContext().px2vp(this.topRectHeight),
        bottom: this.getUIContext().px2vp(this.bottomRectHeight)
      });
    }
    .height('100%')
    .width('100%');
  }
}
```

通过isInFreeWindowMode和on('freeWindowModeChange')来获取并监听当前是否切换至自由多窗模式，当应用开启自由多窗模式时，将根组件设置的padding属性值清空，防止因为开启沉浸式模式界面底部导航栏和页面状态栏有留白。当应用关闭自由多窗模式时，开启沉浸式模式并且根组件动态设置padding属性值用于动态设置状态栏和底部导航栏避让区域，完整代码如下：

```ts
import { window } from '@kit.ArkUI';

@Entry
@Component
struct Page {
  private controller: TabsController = new TabsController();
  @StorageProp('bottomRectHeight')
  bottomRectHeight: number = 0;
  @StorageProp('topRectHeight')
  topRectHeight: number = 0;
  private context = this.getUIContext().getHostContext();

  aboutToAppear(): void {
    // 监听当前是否切换至自由多窗模式
    window.getLastWindow(this.context, (err: BusinessError, data) => {
      const errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the top window. Cause code: ${err.code}, message: ${err.message}`);
        return;
      }
      let isInFreeWindowMode: boolean = data.isInFreeWindowMode();
      this.configUIWithFreeWindowMode(isInFreeWindowMode);
      data.on('freeWindowModeChange', callback);

    });
    const callback = (isInFreeWindowMode: boolean) => {
      this.configUIWithFreeWindowMode(isInFreeWindowMode);
    };
  }

  configUIWithFreeWindowMode(isFreeWindowMode: boolean) {
    if (isFreeWindowMode) {
      this.setFullScreen(false);
      this.topRectHeight = 0;
      this.bottomRectHeight = 0;
    } else {
      this.setFullScreen(true);
      this.setSafeTop();
      this.setSafeBottom();
    }
  }

  // 动态设置窗口全屏
  setFullScreen(value: boolean) {
    window.getLastWindow(this.context).then(currentWindow => {
      currentWindow.setWindowLayoutFullScreen(value);
    });
  };

  // 设置顶部状态栏避让
  setSafeTop() {
    window.getLastWindow(this.context).then(windowClass => {
      let topType = window.AvoidAreaType.TYPE_SYSTEM;
      let statusBarArea = windowClass.getWindowAvoidArea(topType);
      this.topRectHeight = statusBarArea.topRect.height;
    });
  }

  // 设置底部导航栏避让
  setSafeBottom() {
    window.getLastWindow(this.context).then(windowClass => {
      let bottomType = window.AvoidAreaType.TYPE_NAVIGATION_INDICATOR;
      let bottomArea = windowClass.getWindowAvoidArea(bottomType);
      this.bottomRectHeight = bottomArea.bottomRect.height;
    });
  }

  build() {
    Column() {
      Tabs({ barPosition: BarPosition.End, controller: this.controller }) {
        TabContent() {
          Column() {
          }.width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_search'), 'Tab1'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_phone'), 'Tab2'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_play'), 'Tab3'));

        TabContent() {
          Column().width('100%').height('100%').backgroundColor('#F1F3F5');
        }.tabBar(BottomTabBarStyle.of($r('sys.media.AI_playing'), 'Tab4'));
      }
      .width('100%')
      .height('100%')
      .backgroundColor('#F1F3F5')
      // top数值与状态栏区域高度保持一致；bottom数值与导航区域高度保持一致
      .padding({
        top: this.getUIContext().px2vp(this.topRectHeight),
        bottom: this.getUIContext().px2vp(this.bottomRectHeight)
      });
    }
    .height('100%')
    .width('100%');
  }
}
```
