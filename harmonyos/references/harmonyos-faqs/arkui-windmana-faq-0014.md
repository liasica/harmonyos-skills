---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-windmana-faq-0014
title: 如何实现子窗口复用及跨模块加载
breadcrumb: FAQ > 应用框架开发 > UI框架 > 窗口管理 > 常见问题 > 如何实现子窗口复用及跨模块加载
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:52+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a5c195af5f6271658063b1ce6b6576432123ab803f45af73fdd751b217b3f3f6
---

**Q：为了提高子窗口复用性，Index页面和PageA页面复用同一个子窗口。在Index页面中，子窗口位于TabBar边缘的上方；在PageA页面中，子窗口位于当前页面的底部。如何实现该效果？**

A：实现方式如下：

* 将子窗口封装到类里面，任何页面均可以引用此类来调用此子窗口，示例代码如下：

  ```ts
  //  Until.ets封装的子窗口类
  import { common } from '@kit.AbilityKit';
  import { window } from '@kit.ArkUI';
  import { hilog } from '@kit.PerformanceAnalysisKit';

  export class Loading {
    win: window.Window | undefined = undefined;

    OpenSubWindows(UIContext: UIContext) {
      (UIContext?.getHostContext() as common.UIAbilityContext).windowStage.createSubWindow('FloatPage',
        (err, windowClass) => {
          if (err.code > 0) {
            hilog.error(0x0000, 'testTag', '%{public}s', `failed to create subWindow Cause: ${err.message}`);
            return;
          }
          this.win = windowClass;
          try {
            // 设置子窗口加载页
            windowClass.setUIContent('pages/FloatPage', () => {
              windowClass.setWindowBackgroundColor('#00000000');
            });
            // 设置子窗口左上角坐标
            windowClass.moveWindowTo(0, 2285);
            // 设置子窗口大小
            windowClass.resize(1260, 200);
            // 展示子窗口
            windowClass.showWindow();
          } catch (err) {
            hilog.error(0x0000, 'testTag', '%{public}s', `failed to create subWindow Cause:${err}`);
          }
        });
    }

    CloseSubWindows() {
      this.win?.destroyWindow();
    }
  }

  export default new Loading();
  ```
* 主页面跳转到子页面时，使用window.findWindow方法获取到子窗口，再使用moveWindowTo方法在子页面刚加载时调整子窗口的位置，示例代码如下：

  ```ts
  // PageA.ets子页面
  import { window } from '@kit.ArkUI';
  import Loading from './Until';

  @Entry
  @Component
  struct PageA {
    floatWindow: window.Window = window.findWindow('FloatPage');

    aboutToAppear(): void {
      this.floatWindow.moveWindowTo(0, 2500);
    }

    build() {
      Column()
        .width('100%')
        .height('100%')
        .backgroundColor('#5291FF')
        .onClick(() => {
          this.getUIContext().getRouter().back();
          Loading.CloseSubWindows();
        });
    }
  }
  ```
* 切回到主页面时，需要删除子窗口，重新生成子窗口，同时子窗口的位置恢复到默认值，示例代码如下：

  ```ts
  // SharedModalAcrossPages.ets主页面
  import Loading from './Until';

  @Entry
  @Component
  struct SharedModalAcrossPages {
    @State currentIndex: number = 0;
    @State selectedIndex: number = 0;
    private controller: TabsController = new TabsController();

    aboutToAppear(): void {
      Loading.OpenSubWindows(this.getUIContext());
    }

    build() {
      Column() {
        Tabs({ barPosition: BarPosition.End, index: this.currentIndex, controller: this.controller }) {
          TabContent() {
            Column()
              .width('100%')
              .height('100%')
              .backgroundColor('#00CB87')
              .onClick(() => {
                Loading.OpenSubWindows(this.getUIContext());
              })
              .onVisibleAreaChange([0.0, 1.0], (isVisible: boolean, currentRatio: number) => {
                if (isVisible && currentRatio >= 1.0) {
                  Loading.OpenSubWindows(this.getUIContext());
                }
                if (!isVisible && currentRatio <= 0.0) {
                  console.info('新闻页隐藏了');
                }
              });
          }.tabBar('内容0');

          TabContent() {
            Column().width('100%').height('100%').backgroundColor('#007DFF');
          }.tabBar('内容1');

          TabContent() {
            Column().width('100%').height('100%').backgroundColor('#FFBF00');
          }.tabBar('内容2');

          TabContent() {
            Column().width('100%').height('100%').backgroundColor('#E67C92');
          }.tabBar('内容3');
        }
        .vertical(false)
        .barMode(BarMode.Fixed)
        .barHeight(56)
        .animationDuration(400)
        .onChange((index: number) => {
          // currentIndex控制TabContent显示页签
          this.currentIndex = index;
          this.selectedIndex = index;
        })
        .onAnimationStart((index: number, targetIndex: number) => {
          if (index === targetIndex) {
            return;
          }
          // selectedIndex控制自定义TabBar内Image和Text颜色切换
          this.selectedIndex = targetIndex;
        })
        .height('100%')
        .backgroundColor('#F1F3F5');
      }.width('100%');
    }
  }
  ```
* 根据需求自定义子窗口页面内容，示例代码如下：

  ```ts
  //  FloatPage.ets子窗口页面
  import { common } from '@kit.AbilityKit';
  import Loading from './Until';

  @Entry
  @Component
  struct FloatPage {
    private message: string = '浮窗页面';
    private context = this.getUIContext().getHostContext() as common.UIAbilityContext;

    onBackPress() {
      Loading.CloseSubWindows();
      return true;
    }

    build() {
      Row() {
        Text(this.message)
          .fontSize(15)
          .fontWeight(FontWeight.Bold)
          .margin({ left: '16vp' });
        Button('跳转新页面')
          .onClick(() => {
            const mainR = this.context.windowStage.getMainWindowSync()
              .getUIContext()
              .getRouter();
            mainR.pushUrl({
              url: 'pages/PageA'
            });
          });

        Blank();
        Button('关闭子窗口')
          .onClick(() => {
            Loading.CloseSubWindows();
          })
          .margin({ right: '16vp' });
      }
      .width('100%')
      .height(50)
      .backgroundColor('#FFFFFF');
    }
  }
  ```

**Q：在子窗口使用router.pushUrl跳转到其他主窗口时，页面为什么显示在子窗口内？**

**A**：此时焦点在子窗口，需要先获取主窗口router的方法再跳转页面。

**Q：子窗口层级高于模态转场，如何避免模态转场被子窗口遮挡？**

**A**：全模态或半模态转场弹出时，关闭子窗口即可。

**Q：多个子窗口该如何区别是哪个子窗口？**

**A**：可以根据windowClass.getWindowProperties().name获取子窗口名称去判断。

**Q：如何在HAR模块A中写创建子窗口的方法，在HAP模块B中调用模块A创建子窗口，同时在B中传递参数给A中方法用于给子窗口中的页面展示信息？**

**A**：实现步骤如下：

1. 首先在HAP模块的EntryAbility中存储windowStage至AppStorage，用于子窗口的创建：

   ```ts
   onWindowStageCreate(windowStage: window.WindowStage): void {
     AppStorage.setOrCreate('windowStage', windowStage);
     // Main window is created, set main page for this ability
     hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

     windowStage.loadContent('pages/Index', (err) => {
       if (err.code) {
         hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
         return;
       }
       hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
     });
   }
   ```
2. HAR中定义创建子窗口函数：本示例中，HAR模块名为hara，定义了一个用于创建子窗口的函数func。该函数接收两个参数，将参数值赋给LocalStorage类型的变量storage，用于向加载到窗口的页面内容传递状态属性。子窗口通过loadContentByName加载HAR模块的页面page1和接收storage传递的属性。（本示例中，该文件目录为：*项目名\hara\src\main\ets\func.ets*）

   ```ts
   import { display, UIContext, window } from '@kit.ArkUI';

   export function func(value: string, value2: string) {
     let uiContext: UIContext = new UIContext;
     let screenWidth: number = 0;
     let screenHeight: number = 0;
     let storage: LocalStorage = new LocalStorage();
     let newValue: string = value;
     let newValue2: string = value2;
     storage.setOrCreate('storageSimpleProp', newValue);
     storage.setOrCreate('storageSimpleProp2', newValue2);

     let windowStage = AppStorage.get('windowStage') as window.WindowStage;
     windowStage.createSubWindow('SubWindow', (err, windowClass) => {
       // 获取屏幕宽高以设置子窗口坐标
       let displayClass = display.getPrimaryDisplaySync();
       screenWidth = displayClass.width;
       screenHeight = displayClass.height;
       if (err.code > 0) {
         console.error(`failed to create subWindow Cause: ${err.message}`);
         return;
       }
       try {
         // 设置子窗口加载页
         windowClass.loadContentByName('page1', storage);
         // 设置子窗口左上角坐标
         windowClass.moveWindowTo((screenWidth - uiContext.vp2px(300)) / 2, (screenHeight - uiContext.vp2px(300)) / 2);
         // 设置子窗口大小
         windowClass.resize(uiContext.vp2px(300), uiContext.vp2px(300));
         // 设置子窗口圆角
         windowClass.setWindowCornerRadius(16);
         // 展示子窗口
         windowClass.showWindow();

       } catch (err) {
         console.error(`failed to create subWindow Cause:${err}`);
       }
     });
     return 'har func';
   }
   ```
3. 在HAR模块中，page1页面通过routeName定义了命名路由页面，并定义了两个LocalStorage共享变量，用于接收页面加载时传递的参数。（本示例中，该文件目录为：*项目名\hara\src\main\ets\components\MainPage.ets*）

   ```ts
   import { window } from '@kit.ArkUI';

   @Entry({ routeName: 'page1', useSharedStorage: true })
   @Component
   export struct Page1 {
     @LocalStorageLink('storageSimpleProp') storageSimpleProp: string = '';
     @LocalStorageLink('storageSimpleProp2') storageSimpleProp2: string = '';

     build() {
       Column() {
         Text('HAR页面')
           .width('100%')
           .padding({ top: 8, bottom: 8, left: 16 });
         Column({ space: 16 }) {
           Text(this.storageSimpleProp);
           Button('关闭子窗口')
             .onClick(() => {
               let windowClass: window.Window | undefined = undefined;
               try {
                 windowClass = window.findWindow('SubWindow');
                 windowClass.destroyWindow((err) => {
                   const errCode: number = err.code;
                   if (errCode) {
                     console.error(`Failed to destroy the window. Cause code: ${err.code}, message: ${err.message}`);
                     return;
                   }
                   console.info('Succeeded in destroying the window.');
                 });
               } catch (exception) {
                 console.error(`Failed to find the Window. Cause code: ${exception.code}, message: ${exception.message}`);
               }
             });
           Image($r(this.storageSimpleProp2))
             .width(100)
             .height(100);

         }
         .justifyContent(FlexAlign.Center)
         .borderRadius(16)
         .backgroundColor('#E5E5EA')
         .height('100%')
         .width('100%');
       }
       .backgroundColor('#F1F3F5')
       .height('100%')
       .width('100%');
     }
   }
   ```
4. 导出HAR模块的页面和方法。（本示例中，该文件目录为：*项目名\hara\Index.ets*）

   ```ts
   export { Page1 } from './src/main/ets/components/MainPage';
   export { func } from './src/main/ets/func';
   ```
5. 在HAP模块的oh-package.json5文件中通过dependencies字段来导入对HAR模块的依赖。

   ```json
   {
     "name": "entry",
     "version": "1.0.0",
     "description": "Please describe the basic information.",
     "main": "",
     "author": "",
     "license": "",
     "dependencies": {
       "hara": "file:../hara"
     }
   }
   ```
6. 在HAP模块的主窗口页面index中调用HAR模块中的func创建子窗口并传递参数用于子窗口页面的信息展示。

   ```ts
   import { func } from 'hara';
   import 'hara/src/main/ets/components/MainPage';

   @Entry
   @Component
   struct Index {
     build() {
       Column() {
         Text('Index页面')
           .fontSize(18);
         Blank()
           .height(16);
         Button('打开子窗口')
           .onClick(() => {
             // 调用HAR模块方法
             func('来自Index', 'app.media.startIcon');
           });
       }
       .justifyContent(FlexAlign.Center)
       .width('100%')
       .height('100%');
     }
   }
   ```

**说明** 

本文中使用的HAP模块指的是创建项目时的entry模块。
