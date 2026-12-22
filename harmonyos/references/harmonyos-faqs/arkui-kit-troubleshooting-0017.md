---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-troubleshooting-0017
title: 侧滑返回关闭退出异常问题定位
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 故障排查 > 侧滑返回关闭退出异常问题定位
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:28+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:7b60f00e73e206f7bce3f9c60571a263d620b0cc24b07040cbd4dd85db2ea2f2
---

## 侧滑未返回上一级

### 问题现象

进入应用后，首页（进入应用的第一个页面）侧滑无法退出应用。

### 定位过程

* 场景一：侧滑无法返回且onBackPress返回为true。在日志中全局搜索关键字router user onBackPress return true、onBackPress called，如果出现onBackPress返回为true的类似日志，则说明用户重写了onBackPress的方法，相关日志内容如下：

  ```txt
  [] HandleBackEvent(3205)	called
  [(-1:100000:singleton)] [com.example.app][entry][100000] OnBackPressed called
  [(100000:100000:scope)	router user onBackPress return true
  [(100000:100000:scope)	router	consumed backpressed event
  ```
* 场景二：报错出现"禁止手势返回"或其他拦截提示信息。如果故障位置应用日志报错出现了其他如"禁止手势返回"等拦截提示信息，则为设置了侧滑返回拦截。这是代码逻辑问题，误对侧滑返回操作进行拦截。

  ```txt
  I[] HandleBackEvent(3943): cautea 
  I[(-1:100000:singleton)] [com.example.app][entry][100000]: OnBackPressed called
  I[(-2:100000:singleton)] Fail to find subwindow in subwindowMap_, instanceId is 100000.
  I[(100000:100000:scope)]	router user onBackPress return true
  I[(100000:100000:scope)]	router consumed backpressed event
  I[CONSOLE:1021]"禁止手势返回", source: https://链接地址 (1021)
  ```

### 分析结论

* 场景一：侧滑无法返回且onBackPress返回为true。应用侧开发者重写了onBackPress方法且将返回值设置为true，但侧滑退出应用的代码逻辑错误，导致在首页使用侧滑手势退出时执行异常。
* 场景二：报错出现"禁止手势返回"或其他拦截提示信息。开发者设置了侧滑手势的返回拦截。

### 修改建议

* 场景一：侧滑无法返回且onBackPress返回为true。删除onBackPress方法处修改的代码逻辑，或return false即可。
* 场景二：报错出现"禁止手势返回"或其他拦截提示信息。排查对应代码逻辑，解除首页退出限制。以下是两种设置侧滑手势的返回拦截方式。
  + 使用了UIContext.getPromptAction().onWillDismiss拦截返回操作。通过PromptAction提供的onWillDismiss回调，在弹窗即将关闭时进行拦截，当关闭原因是侧滑手势时，不执行关闭弹窗。
  + 使用了Navigation自定义弹窗+onBackPressed拦截返回。通过NavDestination的onBackPressed回调，实现返回和关闭命令前的逻辑判断，拦截了侧滑手势返回操作，即当侧滑手势发生时不执行返回和退出命令。

    ```ts
    import { PromptAction } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';

    @Entry
    @Component
    struct Index {
      // 获取当前UI上下文
      private uiContext: UIContext = this.getUIContext();
      // 弹窗实例
      private promptAction: PromptAction = this.uiContext.getPromptAction();
      // 保存弹窗ID
      private dialogId: number = 0;

      // 弹窗构建器
      @Builder
      buildDialogContent() {
        Column() {
          Row() {
            Text('提示')
              .fontSize(20)
              .fontWeight(FontWeight.Bold)
          }
          .width('100%')
          .height(56)
          .justifyContent(FlexAlign.Center)

          Text('您确定要关闭吗？')
            .fontSize(14)

          Button('确认')
            .fontSize(16)
            .fontColor('#0A59F7')
            .backgroundColor(Color.White)
            .onClick(() => {
              this.promptAction.closeCustomDialog(this.dialogId);
            })
            .width('100%')
            .margin({ top: 8, bottom: 16 })
        }
      }

      build() {
        NavDestination() {
          Column() {
            Row() {
              Button('打开弹窗')
                .fontSize(16)
                .width('100%')
                .borderRadius(20)
                .margin({ bottom: 16 })
                .backgroundColor('#0A59F7')
                .onClick(() => {
                  this.promptAction.openCustomDialog({
                    builder: () => this.buildDialogContent(),
                    alignment: DialogAlignment.Center,
                    maskColor: 'rgba(0, 0, 0, 0.2)',
                    // 根据关闭原因决定是否关闭弹窗
                    onWillDismiss: (reason: DismissDialogAction) => {
                      hilog.info(0xFF00, 'DialogCloseReason', `关闭原因: ${reason.reason}`);
                      if (reason.reason === DismissReason.PRESS_BACK || reason.reason === DismissReason.SLIDE) {
                        // 阻止关闭
                        return false;
                      }
                      return true;
                    }
                  }).then((id: number) => {
                    this.dialogId = id;
                  });
                })
            }
            .width('100%')
            .alignItems(VerticalAlign.Center)
          }
          .width('100%')
          .height('100%')
          .padding({ left: 16, right: 16 })
          .justifyContent(FlexAlign.End)
        }
      }
    }

    @Component
    export struct Index1 {
      // 页面栈
      pageInfos: NavPathStack = new NavPathStack();

      build() {
        NavDestination() {
          Column() {
            Stack({ alignContent: Alignment.Center }) {
              Column() {
                Row() {
                  Text('提示')
                    .fontSize(20)
                    .fontWeight(FontWeight.Bold)
                }
                .width('100%')
                .height(56)
                .justifyContent(FlexAlign.Center)

                Text('您确定要关闭吗？')
                  .fontSize(14)

                Button('确认')
                  .fontSize(16)
                  .fontColor('#0A59F7')
                  .backgroundColor(Color.White)
                  .onClick(() => {
                    this.pageInfos.pop();
                  })
                  .width('100%')
                  .margin({ top: 8, bottom: 16 })
              }
              .padding({ left: 24, right: 24 })
              .justifyContent(FlexAlign.Center)
              .alignItems(HorizontalAlign.Center)
              .backgroundColor(Color.White)
              .borderRadius(32)
              .margin({ left: 16, right: 16 })
            }
            .height('100%')
            .width('100%')

            // 设置弹窗样式
            .backgroundColor('rgba(0, 0, 0, 0.2)')
          }
        }
        .hideTitleBar(true)
        .mode(NavDestinationMode.DIALOG)
        .onBackPressed(() => {
          // 重写返回逻辑，自定义返回规则
          // todo
          // 返回为true后触发重写的返回逻辑
          return true;
        })
      }
    }
    ```

## 侧滑无法关闭弹窗

### 问题现象

侧滑无响应，没有关闭弹窗。

### 定位过程

1. 日志过滤backPress，看到侧滑事件是被Overlay消费的，即叠加层，一般是一些弹窗组件。

   ```txt
   [(-1:100000:singleton)] [com.example][entry][100000]: OnBackPressed called
   [(100000:100000:scope)] Overlay consumed backpressed event
   ```
2. 排查弹窗组件是否注册onWillDismiss回调函数，检查拦截逻辑，看到应用只对下拉操作进行了处理。

   ```ts
   onWillDismiss:(dismissDialogAction: DismissDialogAction)=> {
     // 下拉
     if (dismissDialogAction.reason == DismissReason.SLIDE_DOWN) {
       // 关闭弹窗
       dismissDialogAction.dismiss()
     }
   }
   ```

关闭原因类型：

| 名称 | 值 | 描述 |
| --- | --- | --- |
| PRESS\_BACK | 0 | 点击三键back、左滑/右滑、键盘ESC。 |
| TOUCH\_OUTSIDE | 1 | 点击遮障层时。 |
| CLOSE\_BUTTON | 2 | 点击关闭按钮。 |
| SLIDE\_DOWN | 3 | 下拉关闭。该接口仅支持在半模态转场中使用。 |

### 分析结论

弹窗组件注册了onWillDismiss回调函数，然而未对侧滑场景做处理。

### 修改建议

对侧滑场景也进行关闭弹窗操作。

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
      Text('这是自定义弹窗')
        .fontSize(30)
        .height(100)
      Button('关闭弹窗')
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
struct CustomDialogPage {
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
    onWillDismiss: (dismissDialogAction: DismissDialogAction) => {
      console.info(`reason= ${dismissDialogAction.reason}`);
      console.info('dialog onWillDismiss');
      if (dismissDialogAction.reason == DismissReason.PRESS_BACK) {
        dismissDialogAction.dismiss();
      }
      if (dismissDialogAction.reason == DismissReason.TOUCH_OUTSIDE) {
        dismissDialogAction.dismiss();
      }
    },
    alignment: DialogAlignment.Center,
    offset: { dx: 0, dy: -20 },
    customStyle: false,
    cornerRadius: 20,
    width: 300,
    height: 200,
    borderWidth: 1,
  });

  // 在自定义组件即将析构销毁时将dialogController置空
  aboutToDisappear() {
    this.dialogController = null; // 将dialogController置空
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
      Button('click me')
        .onClick(() => {
          if (this.dialogController != null) {
            this.dialogController.open();
          }
        }).backgroundColor(0x317aff)
    }.width('100%').margin({ top: 5 })
  }
}
```

## 按照提示再侧滑一次退出应用但是无效

### 问题现象

打开应用，当侧滑退出应用时会有弹出提示"再侧滑一次退出应用"，再次侧滑还是无法退出。

### 定位过程

1. 查看hilog日志，搜索"HandleBackEvent"、"onBackPress return true"、"DialogWindow"等关键词，可以看到第一次侧滑手势触发了页面的onBackPress生命周期函数，并且创建了“再侧滑一次退出应用”提示弹窗。

   ```ts
   12-07 22:42:54.024 11211 11380 I C0420C/com.hm.example/WMSEvent: [] HandleBackEvent(3329): called
   12-07 22:42:54.024 11211 11380 I C03900/com.hm.example/Ace: [(-1:100000:singleton)] [com.hm.example][100000]: OnBackPressed called
   12-07 22:42:54.025 11211 11211 I C03925/com.hm.example/AceRouter: [(100000:100000:scope)] router user onBackPress return true
   12-07 22:42:54.032 11211 11211 I C0420A/com.hm.example/WMSLife: [] CreateAndConnectSpecificSession(373): name:pages/modal/Toast,id:645,parentId:642,type:1001,touchable:1
   12-07 22:42:54.032 11211 11211 I C0420A/com.hm.example/WMSLife: [] MakeSubOrDialogWindowDragableAndMoveble(224): Called 645.
   12-07 22:42:54.033 11211 11211 I C0420F/com.hm.example/WMSRecover: [] RegisterSessionRecoverCallbackFunc(320): persistentId = 645
   12-07 22:42:54.033 11211 11211 I C04200/com.hm.example/JsWindow: (5801)CreateJsWindow pages/modal/Toast
   12-07 22:42:54.034 11211 11211 I C04200/com.hm.example/JsWindowStage: (466)[NAPI]Create sub window pages/modal/Toast end
   12-07 22:42:54.034 11211 11211 I C04209/com.hm.example/WMSImms: [] SetLayoutFullScreen(1904): winId:645 pages/modal/Toast status:1
   12-07 22:42:54.034 11211 11211 I C04209/com.hm.example/WMSImms: [] SetLayoutFullScreenByApiVersion(1867): SetIgnoreViewSafeArea winId:645 status:1
   12-07 22:42:54.039 11211 11211 I C04200/com.hm.example/WMS: [] GetSurfaceNode(1473): name:pages/modal/Toast, id:645
   ```
2. 搜索"HandleBackEvent"、"Destroy"、"windowId"等关键词，发现第二次侧滑操作没有触发onBackPress函数，而是关闭了"再侧滑一次退出应用"的弹窗。

   ```ts
   12-07 22:42:55.247 11211 11380 I C0420C/com.hm.example/WMSEvent: [] HandleBackEvent(3329): called
   12-07 22:42:55.247 11211 11380 I C03900/com.hm.example/Ace: [(-1:100003:active)] [com.hm.example][100003]: OnBackPressed called
   12-07 22:42:55.535 11211 11211 I C04200/com.hm.example/JsWindow: (141)Destroy
   12-07 22:42:55.536 11211 11211 I C0420A/com.hm.example/WMSLife: [] Destroy(1364): Destroy start, id: 645, state_:2, needNotifyServer: 1, needClearListener: 1
   12-07 22:42:55.536 11211 11211 I C04200/com.hm.example/InputChannel: (145)Destroy WindowInputChannel, windowId:645
   12-07 22:42:55.536 11211 11211 I C04200/com.hm.example/InputChannel: (34)windowName: pages/modal/Toast, windowId: 645
   12-07 22:42:55.538   898  8485 I C01731/resource_schedule_service/SUSPEND_MSG: [(RecordWindowVisibleInfo):56] 20020440_com.hm.example_11211 visible window:1 windowId:645
   12-07 22:42:55.539  3195  3737 I C04207/com.ohos.sceneboard/WMSFocus: [] NotifyFocusStatus(5074): name: com.fbank.mobile.hm/EntryAbility/pages/modal/Toast, id: 645, isFocused: 0
   12-07 22:42:55.540  3195  3737 I C04207/com.ohos.sceneboard/WMSFocus: [] NotifyFocusStatus(5074): name: com.fbank.mobile.hm/EntryAbility/hm0, id: 642, isFocused: 1
   12-07 22:42:55.541 11211 11379 I C04207/com.hm.example/WMSFocus: [] UpdateFocus(959): Report update focus: 1, id: 642
   12-07 22:42:55.542 11211 11379 I C03900/com.hm.example/Ace: [(-1:100003:active)] [com.hm.example][fmBank][100000]: window focus
   12-07 22:42:55.544 11211 11380 I C04207/com.hm.example/WMSFocus: [] UpdateFocus(959): Report update focus: 0, id: 645
   12-07 22:42:55.545 11211 11380 I C03900/com.hm.example/Ace: [(-1:100000:active)] [com.hm.example][fmBank][100003]: window unfocus
   ```
3. 查看相关代码，发现侧滑页面使用了openCustomDialog来实现自定义弹窗（默认为模态窗口）。onBackPress函数中判断两次侧滑操作的时间间隔，间隔大于1秒则显示弹窗，间隔小于1秒则关闭应用。

   ```ts
   import { common } from "@kit.AbilityKit";
   import { ComponentContent, promptAction } from "@kit.ArkUI";
   import { BusinessError } from "@kit.BasicServicesKit";

   class Params {
     text: string = "";

     constructor(text: string) {
   	this.text = text
     }
   }

   @Builder
   function BuilderDialog(params: Params) {
     Column() {
       Text(params.text)
         .margin(30)
     }
     .backgroundColor(Color.Grey)
   }

   @Entry
   @Component
   struct Index {
     @State firstBackTimestamp: number = 0;
     uiContext = this.getUIContext();
     promptAction = this.uiContext.getPromptAction();
     contentNode: ComponentContent<Object> = new ComponentContent(this.uiContext, wrapBuilder(BuilderDialog), new Params('再侧滑一次退出应用'));

     onBackPress() {
       let now = Date.now();
       if (now - this.firstBackTimestamp < 1000) {
         let context = this.uiContext.getHostContext() as common.UIAbilityContext
         context.terminateSelf();
       } else {
         this.firstBackTimestamp = now;
         this.promptAction.openCustomDialog(this.contentNode).then(() => {
           console.info("OpenCustomDialog succeeded")
         }).catch((error: BusinessError) => {
           console.error(`OpenCustomDialog args error code is ${error.code}, message is ${error.message}`);
         })
       }
       return true
     }

     build() {
       Column() {
         Text("Hello World")
           .fontSize(30)
           .margin(30)
       }.width("100%")
     }
   }
   ```

### 分析结论

侧滑页面的onBackPress函数中实现了两次侧滑操作退出应用的逻辑，但是由于自定义弹窗默认为模态窗口，实际第二次侧滑不会触发onBackPress函数，而是关闭了弹窗，所以导致第二次侧滑无法退出应用。

### 修改建议

* 可以在自定义弹窗的生命周期函数onWillAppear、onWillDismiss进行两次侧滑退出应用的逻辑处理。
* 如果业务上不需要自定义弹窗，也可以使用showToast文本提示框提示用户二次侧滑。

  示例代码如下：

  ```ts
  import { common } from '@kit.AbilityKit';
  import { ComponentContent, promptAction } from '@kit.ArkUI';
  import { BusinessError } from '@kit.BasicServicesKit';

  class Params {
    text: string = '';

    constructor(text: string) {
      this.text = text;
    }
  }

  @Builder
  function BuilderDialog(params: Params) {
    Column() {
      Text(params.text)
        .margin(30);
    }
    .backgroundColor(Color.Grey);
  }

  @Entry
  @Component
  struct SwipeTwiceToExitApp {
    arr: string[] = ['solution1', 'solution2'];
    count: number = 3;
    @State text: string = this.arr[0];
    @State firstBackTimestamp: number = 0;
    solution: () => void = () => {
    };

    aboutToAppear(): void {
      this.solution = () => {
        this.solution1();
      };
    }

    uiContext = this.getUIContext();
    promptAction = this.uiContext.getPromptAction();
    contentNode: ComponentContent<Object> =
      new ComponentContent(this.uiContext, wrapBuilder(BuilderDialog), new Params('再侧滑一次退出应用'));
    dialogOptions: promptAction.DialogOptions = {
      showInSubWindow: false,
      onWillAppear: () => {
        this.firstBackTimestamp = Date.now();
        setTimeout(() => {
          this.closeDialog();
        }, 2000);
      },
      onWillDismiss: (dismissDialogAction: DismissDialogAction) => {
        if (dismissDialogAction.reason == 0) {
          this.closeDialog();
          let now = Date.now();
          if (now - this.firstBackTimestamp < 1000) {
            const context = this.uiContext.getHostContext() as common.UIAbilityContext;
            context.terminateSelf().catch(() => {
              console.error('terminateSelf failed');
            });
          }
        } else if (dismissDialogAction.reason == 1) {
          this.closeDialog();
        }
      },
    };

    closeDialog() {
      this.promptAction.closeCustomDialog(this.contentNode).then(() => {
        console.info('succeeded');
      }).catch((error: BusinessError) => {
        console.error(`CloseCustomDialog args error code is ${error.code}, message is ${error.message}`);
      });
    }

    openDialog() {
      this.promptAction.openCustomDialog(this.contentNode, this.dialogOptions).then(() => {
        console.info('succeeded');
      }).catch((error: BusinessError) => {
        console.error(`OpenCustomDialog args error code is ${error.code}, message is ${error.message}`);
      });
    }

    onBackPress() {
      this.solution();
      return true;
    }

    solution1() {
      this.openDialog();
    }

    solution2() {
      let now = Date.now();
      if (now - this.firstBackTimestamp < 1000) {
        const context = this.uiContext.getHostContext() as common.UIAbilityContext;
        context.terminateSelf().catch(() => {
          console.error('terminateSelf failed');
        });
      } else {
        this.firstBackTimestamp = now;
        try {
          this.promptAction.showToast({
            message: '再侧滑一次退出应用',
            duration: 1000
          });
        } catch (error) {
          console.error('showToast failed');
        }
      }
    }

    build() {
      Column() {
        Button(this.text)
          .fontSize(30)
          .margin(30)
          .onClick(() => {
            this.text = this.arr[this.count % 2];
            this.count++;
            if (this.text === 'solution1') {
              this.solution = () => {
                this.solution1();
              };
            } else {
              this.solution = () => {
                this.solution2();
              };
            }
          });
      }.width('100%');
    }
  }
  ```
