---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0023
title: 标签页预加载及后台重开弹窗故障排查
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 标签页预加载及后台重开弹窗故障排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5c93539a511908aa06331e0738c58d15cf9743ea38e2abcda698d561620cc642
---

## TabContent预加载问题

### 问题现象

在aboutToAppear回调中使用preloadItems方法来实现TabContent组件的预加载，结果未生效，为什么？如何解决？

### 定位过程

在Tabs组件中，将预加载方法preloadItems在aboutToAppear方法中直接调用，由于aboutToAppear会在Tabs组件完成渲染前就被调用，Tabs组件的索引也就获取不到，因此导致preloadItems方法预加载了不存在的索引，从而预加载失败并且产生报错。

### 分析结论

预加载方法preloadItems在aboutToAppear回调中被直接调用，导致预加载了不存在的索引，从而致使预加载失败。

### 修改建议

aboutToAppear被调用的时候Tabs组件尚未完成渲染，导致Tabs的预加载方法加载不存在的索引，从而预加载失败，使用执行时间相对靠后的**生命周期**执行预加载方法即可避免此问题，方案如下：

* 场景一：使用Router页面生命周期函数[onPageShow](../harmonyos-references/ts-custom-component-lifecycle.md#onpageshow)。
  + onPageShow回调在Router页面每次显示时都会触发一次，可以在该生命周期中调用预加载方法preloadItems，通过打印日志的方法来判断TabContent预加载是否成功，调用onPageShow的示例代码如下：

    若使用Navigation导航，可使用NavDestination的onShown生命周期回调替代onPageShow执行预加载。

    ```ts
    import { BusinessError } from '@kit.BasicServicesKit';

    @Entry
    @Component
    struct RouterPageShowSolution {
      tabsController: TabsController = new TabsController();
      tabsData: number[] = [1, 2, 3, 4, 5];

      onPageShow(): void {
        this.tabsController.preloadItems([0, 1, 2, 3]).then(() => {
          console.info('onPageShow preloadItems success.');
        })
          .catch((error: BusinessError) => {
            console.error(`Failed to publish notification, error：${error}`);
          });
      }

      build() {
        Column() {
          Tabs({ controller: this.tabsController }) {
            ForEach(this.tabsData, (item: number) => {
              TabContent() {
                Text(item.toString());
              };
            });
          };
        }.height('100%').width('100%');
      }
    }
    ```

    ```ts
    import { BusinessError } from '@kit.BasicServicesKit';

    @Entry
    @Component
    struct NavAppearSolution {
      pathStack: NavPathStack = new NavPathStack();
      tabsController: TabsController = new TabsController();
      tabsData: number[] = [1, 2, 3, 4, 5];

      build() {
        Navigation(this.pathStack) {
          Tabs({ controller: this.tabsController }) {
            ForEach(this.tabsData, (item: number) => {
              TabContent() {
                Text(item.toString());
              };
            });
          };
        }.height('100%').width('100%')
        .onAppear(() => {
          this.tabsController.preloadItems([0, 1, 2, 3])
            .then(() => {
              console.info('onAppear preloadItems success.');
            })
            .catch((error: BusinessError) => {
              console.error(`Failed to publish notification, error：${error}`);
            });
        });
      }
    }
    ```
* 场景二：使用组件挂载事件[onAppear](../harmonyos-references/ts-universal-events-show-hide.md#onappear)。
  + onAppear回调在组件挂载显示后触发，可以在该生命周期中调用预加载方法preloadItems，通过打印日志的方法来判断TabContent预加载是否成功，调用onAppear的示例代码如下：

    ```ts
    import { BusinessError } from '@kit.BasicServicesKit';

    @Entry
    @Component
    struct NavAppearSolution {
      pathStack: NavPathStack = new NavPathStack();
      tabsController: TabsController = new TabsController();
      tabsData: number[] = [1, 2, 3, 4, 5];

      build() {
        Navigation(this.pathStack) {
          Tabs({ controller: this.tabsController }) {
            ForEach(this.tabsData, (item: number) => {
              TabContent() {
                Text(item.toString());
              };
            });
          };
        }.height('100%').width('100%')
        .onAppear(() => {
          this.tabsController.preloadItems([0, 1, 2, 3])
            .then(() => {
              console.info('onAppear preloadItems success.');
            })
            .catch((error: BusinessError) => {
              console.error(`Failed to publish notification, error：${error}`);
            });
        });
      }
    }
    ```

## 应用退到后台后重新打开，会弹出相同的弹窗

### 问题现象

弹出弹窗后，应用每次退到后台后重新打开，都会再次生成弹窗，并堆叠在之前的弹窗上，导致需要多次点击相同弹窗。

### 定位过程

1. 首先排查弹出弹窗的逻辑是否写在页面的onPageShow()生命周期中，如：

   ```ts
   onPageShow(){
     dialogController.open();
   }
   ```
2. 若未在onPageShow()中实现弹出弹窗逻辑，且页面定义在TabContent组件中，可进一步排查开启弹窗的逻辑是否写在TabContent组件的onWillShow()方法中，如：

   ```ts
   Tabs(){
     TabContent(){
       // 页面内容
     }
     .onWillShow(() => {
       dialogController.open();
     })
   }
   ```

### 分析结论

1. 弹出弹窗逻辑实现在页面的onPageShow()生命周期中，导致每次打开应用都会重新生成弹窗。
2. 弹出弹窗逻辑实现在页面所在TabContent的onWillShow()方法中，导致每次打开应用都会重新生成弹窗。

### 修改建议

以上两个结论均可以通过将弹出弹窗逻辑实现在页面的aboutToAppear()生命周期中得到解决。

示例代码如下：

```ts
@CustomDialog
struct CustomDialogExample {
  controller?: CustomDialogController;
  cancel: () => void = () => {
  };
  confirm: () => void = () => {
  };

  build() {
    Column() {
      Text('这是弹窗')
        .fontSize(20)
        .height(100)
      Button('点我关闭弹窗')
        .onClick(() => {
          if (this.controller != undefined) {
            this.controller.close();
          }
        })
        .margin(20)
    }
  }
}

@Entry
@Component
struct S2CFK20250709111725583112 {
  @State message: string = '弹窗';
  dialogController: CustomDialogController | null = new CustomDialogController({
    builder: CustomDialogExample({
      cancel: () => {
        this.onCancel();
      },
      confirm: () => {
        this.onAccept();
      }
    }),
    cancel: this.existApp,
    autoCancel: true,
    alignment: DialogAlignment.Center,
    width: 300,
    height: 200,
    backgroundColor: Color.White,
    shadow: ({
      radius: 20,
      color: Color.Grey,
      offsetX: 50,
      offsetY: 0
    }),
  });

  aboutToAppear(): void {
    if (this.dialogController != null) {
      this.dialogController.open();
    }
  }

  onCancel() {
    console.info('Callback when the first button is clicked');
  }

  onAccept() {
    console.info('Callback when the second button is clicked');
  }

  existApp() {
    console.info('Click the callback in the blank area');
  }

  build() {
    Column() {
      Text(this.message)
        .id('S2CFK20250709111725583112HelloWorld')
        .fontSize($r('app.float.page_text_font_size'))
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(() => {
          this.message = 'Welcome';
        })
    }
    .height('100%')
    .width('100%')
  }
}
```
