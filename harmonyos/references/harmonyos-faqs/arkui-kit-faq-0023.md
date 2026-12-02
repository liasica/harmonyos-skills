---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0023
title: bindSheet常见使用场景
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > bindSheet常见使用场景
category: harmonyos-faqs
scraped_at: 2026-12-03T00:08:05+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:9b37b097ec7ca181536fe63c5f9bf6860ddfdee2178dde0e70b3abded29cfa31
---

**Q：组件使用bindSheet属性绑定半模态页面，竖屏时，半模态页面从底部弹出，期望应用在横屏时，从右边弹出半模态页面，如何实现？**

**A：**实现方式如下：

1. 半模态在竖屏时可以满足要求，但在横屏时不能从右边弹出，需要和自定义弹窗互相搭配使用。
2. 使用媒体查询接口监听屏幕旋转。在竖屏时弹窗弹出的是半模态弹窗，横屏后弹出的是自定义弹窗。代码运行前需要将[module.json5的orientation字段](../best-practices/bpta-landscape-and-portrait-development.md#section1188593118171)配置成auto\_rotation，让屏幕随传感器旋转。完整示例参考如下：

   ```ts
   import { mediaquery } from '@kit.ArkUI';

   @Component
   struct MenuExample {
     @State list: string[] = ['共享屏幕', '聊天', '举手'];

     build() {
       Column() {
         Column() {
           ForEach(this.list, (item: string) => {
             Text(item).fontSize(16).margin({ bottom: 30 });
           });
         }
         .alignItems(HorizontalAlign.Center);
       }
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center)
       .alignItems(HorizontalAlign.Center);
     }
   }

   // 自定义弹窗
   @CustomDialog
   struct CustomDialogExample {
     controller?: CustomDialogController;

     build() {
       MenuExample();
     }
   }

   @Entry
   @Component
   struct SheetTransitionExample {
     @State isShow: boolean = false; // 控制半模态弹窗
     @State showType: number = 0; // 0没有弹窗，1竖屏弹窗打开，2横屏弹窗打开
     @State matches: boolean = false; // false竖屏
     // 监听横屏事件，mediaquery.matchMediaSync接口已废弃，建议使用this.getUIContext().getMediaQuery().matchMediaSync()来获取
     listener = this.getUIContext().getMediaQuery().matchMediaSync('(orientation: landscape)');
     dialogController: CustomDialogController | null = new CustomDialogController({
       builder: CustomDialogExample(),
       onWillDismiss: (dismissDialogAction: DismissDialogAction) => {
         if (dismissDialogAction.reason === DismissReason.TOUCH_OUTSIDE) {
           this.showType = 0;
         }
         dismissDialogAction.dismiss(); // 注册dismiss行为
       },
       autoCancel: true,
       alignment: DialogAlignment.CenterEnd,
       cornerRadius: 20,
       width: '30%',
       height: '100%',
     });

     ChangeWindow() {
       if (this.showType !== 0) {
         if (this.matches) {
           // 横屏时，关闭竖屏弹窗，打开横屏弹窗
           this.isShow = false;
           if (this.dialogController != null) {
             this.dialogController.open();
           }
         } else {
           // 竖屏时，关闭横屏弹窗，打开竖屏弹窗
           this.isShow = true;
           if (this.dialogController != null) {
             this.dialogController.close();
           }
         }
       }
     }

     onPortrait(mediaQueryResult: mediaquery.MediaQueryResult) {
       this.matches = mediaQueryResult.matches;
       this.ChangeWindow();
     }

     aboutToAppear(): void {
       // 注册回调
       let portraitFunc = (mediaQueryResult: mediaquery.MediaQueryResult): void =>
       this.onPortrait(mediaQueryResult);
       // 绑定回调函数
       this.listener.on('change', portraitFunc);
     }

     aboutToDisappear(): void {
       this.listener.off('change'); // 取消注册回调
       this.dialogController = null; // 将dialogController置空
     }

     @Builder
     myBuilder() {
       MenuExample();
     }

     build() {
       Column() {
         Button('显示弹窗')
           .onClick(() => {
             this.showType = this.matches ? 2 : 1;
             this.ChangeWindow();
           })
           .fontSize(20);
       }
       .justifyContent(FlexAlign.Center)
       .width('100%')
       .height('100%')
       .bindSheet($$this.isShow, this.myBuilder(), {
         height: 300,
         onWillDismiss: ((dismissSheetAction: DismissSheetAction) => {
           if (dismissSheetAction.reason === DismissReason.SLIDE_DOWN) {
             this.showType = 0;
           }
           dismissSheetAction.dismiss(); // 注册dismiss行为
         }),
       });
     }
   }
   ```

**Q：在使用bindSheet时，只能显示一个弹窗内容，如何在bindSheet中实现页面切换的效果？**

**A：**实现思路如下：

* 半模态页面实现：使用Stack容器层叠布局两个组件，通过@State变量动态控制组件显隐状态，从而实现组件切换。
* 动画效果优化：为组件绑定onClick点击事件，使用animateTo设置动画持续时间，再指定由于闭包代码导致的状态变化插入过渡动效。

  ```ts
  .onClick(() => {
                this.title = '子集标题';
                this.getUIContext()?.animateTo({
                  duration: 800, // 动画持续时间，单位为毫秒。
                  curve: Curve.EaseOut, // 动画曲线。
                  playMode: PlayMode.Normal, // 动画播放模式，默认播放完成后重头开始播放。  默认值：PlayMode.Normal
                  onFinish: () => {
                    console.info('play end');
                  }
                }, () => {
                  // 指定显示动效的闭包函数，在闭包函数中导致的状态变化系统会自动插入过渡动画。
                  this.flag = !this.flag;
                });
              });
  ```
* 页面切换实现：translate属性实现页面切换效果，平移距离通过onAreaChange回调动态获取弹窗宽度，避免不同设备动画的移动尺寸不同。

  ```ts
  SheetBuilder2({ title: this.title, flag: this.flag })
          .width('100%')
          .height('100%')
          .translate(this.flag ? { x: 0 } : { x: this.translateX })
          .onAreaChange((oldValue: Area, newValue: Area) => {
            console.info('testTag', `获取到oldValue、newValue:${oldValue.width}、${newValue.width}`);
            // 适配其他尺寸设备时，使用onAreaChange获取宽度，动画的移动尺寸直接取弹窗的宽度。
            this.translateX = newValue.width as number;
          });
  ```

完整代码如下：

```ts
@Entry
@Component
struct SheetDemo {
  @State isShowSheet: boolean = false;
  private items: number[] = [0, 1, 2, 3, 4];
  @State title: string = '标题';
  @State flag: boolean = false;
  @State translateX: number = 0;

  @Builder
  SheetBuilder() {
    Stack() {

      Column() {
        Row() {
          Text(this.title);
        }
        .padding({ left: 20, right: 20 })
        .height('50')
        .width('100%');

        List({ space: '10vp' }) {
          ForEach(this.items, (item: number) => {
            ListItem() {
              Text(String(item)).fontSize(16).fontWeight(FontWeight.Bold);
            }
            .width('90%')
            .height('80vp')
            .backgroundColor('#E5E5E5')
            .borderRadius(10)
            .onClick(() => {
              this.title = '子集标题';
              this.getUIContext()?.animateTo({
                duration: 800, // 动画持续时间，单位为毫秒。
                curve: Curve.EaseOut, // 动画曲线。
                playMode: PlayMode.Normal, // 动画播放模式，默认播放完成后重头开始播放。  默认值：PlayMode.Normal
                onFinish: () => {
                  console.info('play end');
                }
              }, () => {
                // 指定显示动效的闭包函数，在闭包函数中导致的状态变化系统会自动插入过渡动画。
                this.flag = !this.flag;
              });
            });

            });
        }
        .alignListItem(ListItemAlign.Center)
        .margin({ top: '10vp' })
        .width('100%')
        .height('100%');
      }.width('100%').height('100%')
      .translate(this.flag ? { x: -this.translateX } : { x: 0 });

      SheetBuilder2({ title: this.title, flag: this.flag })
        .width('100%')
        .height('100%')
        .translate(this.flag ? { x: 0 } : { x: this.translateX })
        .onAreaChange((oldValue: Area, newValue: Area) => {
          console.info('testTag', `获取到oldValue、newValue:${oldValue.width}、${newValue.width}`);
          // 适配其他尺寸设备时，使用onAreaChange获取宽度，动画的移动尺寸直接取弹窗的宽度。
          this.translateX = newValue.width as number;
        });
      };
  }

  build() {

    Column() {
      Button('Open Sheet').width('90%')
        .onClick(() => {
          this.isShowSheet = !this.isShowSheet;
        })
        .bindSheet($$this.isShowSheet, this.SheetBuilder(), {
          detents: [SheetSize.MEDIUM, SheetSize.LARGE, 600],
          preferType: SheetType.BOTTOM,
        });
    }.width('100%').height('100%')
    .justifyContent(FlexAlign.Center);
  }
}

@Component
struct SheetBuilder2 {
  @Link title: string;
  @Link flag: boolean;

  build() {
    Column() {
      Row() {
        Column() {
          Image($r('sys.media.ohos_ic_compnent_titlebar_back'))
            .height(24)
            .width(24)
            .fillColor('#313232');

        }
        .borderRadius(40)
        .width(40)
        .height(40)
        .justifyContent(FlexAlign.Center)
        .alignItems(HorizontalAlign.Center)
        .backgroundColor('#e6e8e9')
        .margin({ right: 8 })
        .onClick(() => {
          this.title = '标题';
          this.getUIContext()?.animateTo({
            duration: 500,
            curve: Curve.EaseOut,
            playMode: PlayMode.Normal,
            onFinish: () => {
              console.info('play end');
            }
          }, () => {
            this.flag = !this.flag;
          });
        });
        Text(this.title);
      }
      .height('50')
      .width('100%');
      Column() {
        Text('子集页面');
      }
      .justifyContent(FlexAlign.Center)
      .alignItems(HorizontalAlign.Center)
      .width('100%')
      .layoutWeight(1);
    }.width('100%').height('100%').padding({ right: 18, left: 18 });
  }
}
```

效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/_SfW1ajZRgKb_wc6u_ykwQ/zh-cn_image_0000002798605250.png?HW-CC-KV=V1&HW-CC-Date=20261202T160805Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E0C8568093DCEDF6D7B97C8D3FDFBB469D8882BFAAF19612D05163256339BE2 "点击放大")

**Q：通过windowStage.createSubWindow创建应用子窗口，在该子窗口中给组件绑定bindSheet，点击该组件主窗口没有显示半模态窗口。如何在子窗口为主窗口打开半模态弹窗？**

**A：**出现问题现象所示的效果，是由于bindSheet绑定在了子窗口的组件，因此半模态弹窗只会出现在子窗口中。为了解决该问题，有如下两种方案：

方案一：

要实现在子窗口为主窗口打开半模态弹窗，需要在子窗口中先使用windowStage.getMainWindowSync().getUIContext()方法获取主窗口UIContext实例，再通过此实例调用openBindSheet在主窗口弹出半模态弹窗。完整示例代码如下：

1. 通过[AppStorage.setOrCreate](../harmonyos-references/ts-state-management.md#setorcreate10)存储WindowStage后在使用处获取到WindowStage实例，然后创建子窗口：

   ```ts
   // Index.ets文件
   import { window } from '@kit.ArkUI';
   import { BusinessError } from '@kit.BasicServicesKit';

   let windowStage_: window.WindowStage | undefined = undefined;
   let sub_windowClass: window.Window | undefined = undefined;

   @Entry
   @Component
   struct Index {
     private CreateSubWindow() {
       // 获取windowStage
       windowStage_ = AppStorage.get('windowStage');
       // 创建应用子窗口。
       if (windowStage_ == null) {
         console.error('Failed to create the subwindow. Cause: windowStage_ is null');
       } else {
         windowStage_.createSubWindow('mySubWindow', (err: BusinessError, data) => {
           let errCode: number = err.code;
           if (errCode) {
             console.error(`Failed to create the subwindow. Cause: error code: ${errCode}`);
             return;
           }
           sub_windowClass = data;
           console.info(`Succeeded in creating the subwindow. Data: ${data}`);
           // 子窗口创建成功后，设置子窗口的位置、大小及相关属性等。
           sub_windowClass.moveWindowTo(30, 300, (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to move the window. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in moving the window.');
           });
           sub_windowClass.resize(1200, 680, (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to change the window size. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in changing the window size.');
           });
           // 为子窗口加载对应的目标页面。
           sub_windowClass.setUIContent('pages/Page', (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to load the content. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in loading the content.');
             // 显示子窗口。
             (sub_windowClass as window.Window).showWindow((err: BusinessError) => {
               let errCode: number = err.code;
               if (errCode) {
                 console.error(`Failed to show the window. Cause: error code: ${errCode}`);
                 return;
               }
               console.info('Succeeded in showing the window.');
             });
           });
         });
       }
     }

     private moveSubWindow() {
       (sub_windowClass as window.Window).moveWindowTo(20, 1800);
     }

     private destroySubWindow() {
       // 销毁子窗口。当不再需要子窗口时，可根据具体实现逻辑，使用destroy对其进行销毁。
       (sub_windowClass as window.Window).destroyWindow((err: BusinessError) => {
         let errCode: number = err.code;
         if (errCode) {
           console.error(`Failed to destroy the window. Cause: error code: ${errCode}`);
           return;
         }
         console.info('Succeeded in destroying the window.');
       });
     }

     build() {
       Row() {
         Column({ space: 10 }) {
           Button('CreateSubWindow')
             .width(220)
             .height(50)
             .onClick(() => {
               this.CreateSubWindow();
             });
           Button('moveSubWindow')
             .width(220)
             .height(50)
             .onClick(() => {
               this.moveSubWindow();
             });
           Button('destroySubWindow')
             .width(220)
             .height(50)
             .onClick(() => {
               this.destroySubWindow();
             });
         }
         .width('100%');
       }
       .height('100%');
     }
   }
   ```
2. 子窗口中通过windowStage.getMainWindowSync().getUIContext().openBindSheet弹出半模态弹窗：

   ```ts
   // Page.ets文件
   import { ComponentContent, window } from '@kit.ArkUI';
   import { BusinessError } from '@kit.BasicServicesKit';

   class Params {
     text: string = '';

     constructor(text: string) {
       this.text = text;
     }
   }

   let contentNode: ComponentContent<Params>;
   let gUIContext: UIContext;
   let windowStage: window.WindowStage = AppStorage.get('windowStage') as window.WindowStage;

   @Builder
   function buildText(params: Params) {
     Column() {
       Text(params.text);

       Button('Close BindSheet')
         .fontSize(15)
         .margin({top: 10})
         .onClick(() => {
           gUIContext.closeBindSheet(contentNode)
             .then(() => {
               console.info('closeBindSheet success');
             })
             .catch((err: BusinessError) => {
               console.error(`closeBindSheet error: error code ${err.code}, error message ${err.message}`);
             });
         });
     };
   }

   @Entry
   @Component
   struct subwindow {
     message: string = 'BindSheet';

     aboutToAppear() {
       windowStage = AppStorage.get('windowStage') as window.WindowStage;
       gUIContext = windowStage.getMainWindowSync().getUIContext();
       contentNode = new ComponentContent(this.getUIContext(), wrapBuilder(buildText), new Params(this.message));
     }

     build() {
       Column() {
         Text('open bindSheet')
           .borderRadius(8)
           .margin({ top: 15})
           .backgroundColor(0x317aff)
           .fontColor(Color.White)
           .padding(10)
           .onClick(() => {
             let uiContext = windowStage.getMainWindowSync().getUIContext();
             let uniqueId = this.getUniqueId();
             let frameNode: FrameNode | null = uiContext.getFrameNodeByUniqueId(uniqueId);
             let targetId = frameNode?.getFirstChild()?.getUniqueId();
             uiContext.openBindSheet(contentNode, {
               height: 300,
               title: { title: 'Title', subtitle: 'subtitle' }
             }, targetId)
               .then(() => {
                 console.info('openBindSheet success');
               })
               .catch((err: BusinessError) => {
                 console.error(`openBindSheet error: ${err.code} ${err.message}`);
               });
           });
       }
       .backgroundColor('#dddddd')
       .width('100%')
       .height(680);
     }
   }
   ```

方案二：

使用[emitter](../harmonyos-references/js-apis-emitter.md)的事件订阅机制。当在子窗口为主窗口打开半模态弹窗时，开始发送事件，而主窗口内则订阅该事件，响应弹出半模态弹窗，此时则不再需要获取[WindowStage](../harmonyos-references/arkts-apis-window-windowstage.md)。完整的示例代码如下：

1. 子窗口需要在主窗口打开半模态弹窗时发送事件。

   ```ts
   // subwindow2.ets文件
   import { emitter } from '@kit.BasicServicesKit';

   @Entry
   @Component
   struct subwindow {
     build() {
       Column() {
         Text('open bindSheet method two.')
           .borderRadius(8)
           .backgroundColor(0x317aff)
           .fontColor(Color.White)
           .padding(10)
           .margin({top: 15})
           .onClick(() => {
             // 发送事件，在主窗口打开半模态弹窗
             emitter.emit('OpenBindSheet');
           });
       }
       .width('100%')
       .height(680)
       .padding(10)
       .backgroundColor('#dddddd');
     }
   }
   ```
2. 主窗口响应事件，通过this.getUIContext().openBindSheet打开半模态弹窗。

   ```ts
   // mainwindow.ets文件
   import { ComponentContent, window } from '@kit.ArkUI';
   import { BusinessError, emitter } from '@kit.BasicServicesKit';

   let windowStage_: window.WindowStage | undefined = undefined;
   let sub_windowClass: window.Window | undefined = undefined;

   class Params {
     text: string = '';
     context: UIContext | undefined;

     constructor(text: string, context: UIContext) {
       this.text = text;
       this.context = context;
     }
   }

   let contentNode: ComponentContent<Params> | undefined;

   @Builder
   function buildText(params: Params) {
     Column() {
       Text(params.text);

       Button('Close BindSheet')
         .fontSize(15)
         .margin({top: 10})
         .onClick(() => {
           if (params.context) {
             params.context.closeBindSheet(contentNode)
               .then(() => {
                 console.info('closeBindSheet success');
               })
               .catch((err: BusinessError) => {
                 console.error(`closeBindSheet error: error code ${err.code}, error message ${err.message}`);
               });
           }
         });
     };
   }

   @Entry
   @Component
   struct Index {
     private CreateSubWindow() {
       // 获取windowStage
       windowStage_ = AppStorage.get('windowStage');
       // 1.创建应用子窗口
       if (windowStage_ == null) {
         console.error('Failed to create the subwindow. Cause: windowStage_ is null');
       } else {
         windowStage_.createSubWindow('mySubWindow', (err: BusinessError, data) => {
           let errCode: number = err.code;
           if (errCode) {
             console.error(`Failed to create the subwindow. Cause: error code: ${errCode}`);
             return;
           }
           sub_windowClass = data;
           console.info(`Succeeded in creating the subwindow. Data: ${data}`);
           // 2.子窗口创建成功后，设置子窗口的位置、大小及相关属性等
           sub_windowClass.moveWindowTo(55, 300, (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to move the window. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in moving the window.');
           });
           sub_windowClass.resize(1100, 680, (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to change the window size. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in changing the window size.');
           });
           // 3.为子窗口加载对应的目标页面
           sub_windowClass.setUIContent('pages/subwindow2', (err: BusinessError) => {
             let errCode: number = err.code;
             if (errCode) {
               console.error(`Failed to load the content. Cause: error code: ${errCode}`);
               return;
             }
             console.info('Succeeded in loading the content.');
             // 4.显示子窗口
             (sub_windowClass as window.Window).showWindow((err: BusinessError) => {
               let errCode: number = err.code;
               if (errCode) {
                 console.error(`Failed to show the window. Cause: error code: ${errCode}`);
                 return;
               }
               console.info('Succeeded in showing the window.');
             });
           });
         });
       }
     }

     private moveSubWindow() {
       (sub_windowClass as window.Window).moveWindowTo(20, 1800);
     }

     private destroySubWindow() {
       // 5.销毁子窗口，当不再需要子窗口时，可根据具体实现逻辑，使用destroy对其进行销毁
       (sub_windowClass as window.Window).destroyWindow((err: BusinessError) => {
         let errCode: number = err.code;
         if (errCode) {
           console.error(`Failed to destroy the window. Cause: error code: ${errCode}`);
           return;
         }
         console.info('Succeeded in destroying the window.');
       });
     }

     aboutToAppear(): void {
       emitter.on('OpenBindSheet', () => {
         let uniqueId = this.getUniqueId();
         let targetId = this.getUIContext().getFrameNodeByUniqueId(uniqueId)?.getFirstChild()?.getUniqueId();
         contentNode =
           new ComponentContent(this.getUIContext(), wrapBuilder(buildText), new Params('BindSheet', this.getUIContext()));
         this.getUIContext().openBindSheet(contentNode, {
           height: 300, title: {
             title: 'Title',
             subtitle: 'subtitle'
           }
         }, targetId);
       });
     }

     build() {
       Row() {
         Column({ space: 15 }) {
           Button('CreateSubWindow')
             .width(220)
             .height(45)
             .onClick(() => {
               this.CreateSubWindow();
             });
           Button('moveSubWindow')
             .width(220)
             .height(45)
             .onClick(() => {
               this.moveSubWindow();
             });
           Button('destroySubWindow')
             .width(220)
             .height(45)
             .onClick(() => {
               this.destroySubWindow();
             });
         }
         .width('100%');
       }
       .height('100%')
       .backgroundColor(Color.White);
     }
   }
   ```
