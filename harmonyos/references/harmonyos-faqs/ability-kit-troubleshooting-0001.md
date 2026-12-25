---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0001
title: UIAbility启动退出问题排查与解决
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > UIAbility启动退出问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-26T07:53:23+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:12ec7d90e69d850f90a64ca9d9a97bc05d1118c8e0321198d24663ecc8f18490
---

## 应用二次侧滑退出到桌面，背景声音还在继续播放

### 问题现象

应用打开，在前台时点击播放背景音乐，连续侧滑2次，中间应用提示"再按一次退出"，退至手机桌面，此时背景音乐还在继续播放。

### 定位过程

根据应用运行过程中HIlog日志进行排查：

1. 应用在启动时即申请了后台长时任务，根据关键词"startBackgroundRunning"可过滤出来，如下所示：

   ```txt
   06-30 14:19:57.882   60087-61546   C01711/com.hm...NTINUOUS_TASK  [StartBackgroundRunningExecuteCB:271] RequestStartBackgroundRunning isBatch: 0, bgModeSize: 0
   06-30 14:19:57.889   60087-61546   C01711/com.hm...CKGROUND_TASK  [StartBackgroundRunning:201] BackgroundTaskMgrProxy read notificationId -1, continuousTaskId 14
   06-30 14:19:57.889   60087-61546   C01711/com.hm...NTINUOUS_TASK  [StartBackgroundRunningExecuteCB:276] notification -1, continuousTaskId 14
   ```
2. 应用通过2次侧滑退到手机桌面，通过日志中关键字"onBackPress return true"，说明重写了onBackPress的方法；关键字"app is inBackground"则表明应用是进入后台状态，并不是进程结束。

   ```txt
   06-30 14:27:36.433   60087-61785   C03900/com.hm.example/Ace            com.hm.example    I     [(-1:100000:singleton)] [com.hm.example][entry][100000]: OnBackPressed called
   06-30 14:27:36.433   60087-60087   C03922/com.hm.example/AceNavigation  com.hm.example    I     [(100000:100000:scope)] can't find destination node to process back press
   06-30 14:27:36.434   60087-60087   C03925/com.hm.example/AceRouter      com.hm.example    I     [(100000:100000:scope)] router user onBackPress return true
   06-30 14:27:36.434   60087-60087   C03900/com.hm.example/Ace            com.hm.example    I     [(100000:100000:scope)] router consumed backpressed event
   06-30 14:27:36.751   60087-61785   C03900/com.hm.example/Ace            com.hm.example    I     [(-1:100000:singleton)] [com.hm.example][entry][100000]: OnBackPressed called
   06-30 14:27:36.751   60087-60087   C03922/com.hm...AceNavigation        com.hm.example    I     [(100000:100000:scope)] can't find destination node to process back press
   06-30 14:27:36.752   60087-60087   C03900/com.hm.example/Ace            com.hm.example    E     [(100000:100000:scope)] Error calling onBackPress
   06-30 14:27:36.753   60087-60087   A03D00/com.hm.example/JSAPP          com.hm.example    I     Ability onBackPressed
   06-30 14:27:36.753   60087-60087   C04200/com.hm...neSessionImpl        com.hm.example    I     (3012)PerformBack: Transfer back event to host session needMoveToBackground 1
   06-30 14:27:36.764   60087-60087   A03D00/com.hm.example/JSAPP          com.hm.example    I     [@umeng][common][lifecycle]:AbilityLifecycleCallback onWindowStageInactive ability: ${ability} windowStage: ${windowStage}
   06-30 14:27:36.770   60087-60087   A03D00/com.hm.example/JSAPP          com.hm.example    I     Ability onBackground1:::true
   06-30 14:27:36.770   60087-60087   C01332/com.hm.example/UIAbility      com.hm.example    I     [js_ui_ability.cpp:1408]end, name: onBackground, time: 2
   06-30 14:27:36.770   60087-60087   C04202/com.hm.example/WMSMain        com.hm.example    I     [] GoBackground(170): reason: 0
   06-30 14:27:36.771   60087-60087   C03900/com.hm.example/Ace            com.hm.example    I     [(-2:100000:singleton)] [com.hm.example][entry][100000]: window background
   06-30 14:27:36.776   60087-60087   C01406/com.hm.example/OHOS::RS       com.hm.example    I     RSSurfaceNode::SetAbilityState, surfaceNodeId:[258071699914753], ability state: background
   06-30 14:27:36.777   60087-60087   A03D00/com.hm.example/JSAPP          com.hm.example    I     [@umeng][common][lifecycle]:AbilityLifecycleCallback onAbilityBackground ability: ${ability}
   06-30 14:27:36.777   60087-60087   C02D07/com.hm.example/ObserverMgr    com.hm.example    I     start to handle background
   06-30 14:27:37.559   60087-60087   C03F00/com.hm.example/ArkCompiler    com.hm.example    I     [gc] app is inBackground
   ```

### 分析结论

应用通过侧滑回到手机桌面处理逻辑并不是结束进程，而是进入后台状态。此时在长时任务的情况下，仍然可以播放背景音乐。

### 修改建议

应用在自定义侧滑退出应用时应结束应用进程，而不是进入后台。ArkTS提供了UIAbilityContext.[terminateSelf](../harmonyos-references/js-apis-inner-application-uiabilitycontext.md#terminateself)和UIAbilityContext.[terminateSelfWithResult](../harmonyos-references/js-apis-inner-application-uiabilitycontext.md#terminateselfwithresult)两个接口用于主动退出停止。参考代码：

```ts
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  private message: string = '连续侧滑2次退出应用';
  private firstBackTimestamp: number = 0;
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  promptAction = this.getUIContext().getPromptAction();

  build() {
    Column() {
      Text(this.message)
        .fontWeight(FontWeight.Bold);
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.Center);
  }

  onBackPress(): boolean | void {
    let now = Date.now();
    if (now - this.firstBackTimestamp < 1000) {
      this.context.terminateSelf();
    } else {
      this.firstBackTimestamp = now;
      this.promptAction.showToast({
        message: '再侧滑一次退出应用',
        duration: 1000
      });
    }
    return true;
  }
}
```

## 应用启动时出现黑屏

### 问题现象

应用启动后，在页面内容出现前显示黑屏。

### 定位过程

查看启动页在资源加载完成前，是否使用过渡动效或页面。若没有使用过渡动效或页面，启动页资源加载完成前无显示内容，导致黑屏。

### 分析结论

启动页未设置资源加载完成前的替代显示内容，导致加载好内容前无显示内容，出现黑屏，影响用户体验。

### 修改建议

启动页设置资源加载完成前的替代显示内容。

```ts
import { window } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct StartDemo {
  @State loading: boolean = true;
  @State isShow: boolean = false;

  aboutToAppear() {
    let context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    window.getLastWindow(context).then((windowClass) => {
      windowClass.setWindowLayoutFullScreen(true);
    });
    // 加载好内容后到时才显示，避免闪屏
    setTimeout(() => {
      this.isShow = true;
    }, 2000);

    // 模拟页面内容加载
    setTimeout(() => {
      this.loading = false;
    }, 3000);
  }

  build() {
    Column() {
      if (!this.loading && this.isShow) {
        // 加载好的页面内容
        Stack() {
          Text('Hello World')
            .fontSize(20);
        }
        .width('100%')
        .height('100%')
        .backgroundColor(Color.White);
      } else {
        // 未加载好页面内容时使用图片替代
        Stack() {
          Image($r('app.media.beauty')) // $r('app.media.beauty')需要替换为开发者需要的图片资源文件
            .width('100%')
            .height('100%')
            .objectFit(ImageFit.Fill);
        }
        .width('100%')
        .height('100%');
      }
    }
    .backgroundColor(Color.Black)
    .width('100%')
    .height('100%');
  }
}
```

## 退出应用时的动画效果异常

### 问题现象

退出应用时，退出动效像闪退一样，而非由大变小的退出动画效果。

### 定位过程

1. 排查应用的退出方式，直接采用killAllProcesses()方法会导致应用退出时动效异常。

   ```ts
   import { UIAbility } from '@kit.AbilityKit';

   export default class MyAbility extends UIAbility {
     onBackground() {
       let applicationContext = this.context.getApplicationContext();
       applicationContext.killAllProcesses();
     }
   }
   ```
2. 排查应用是否重写了onBackPress()方法，若应用在onBackPress()方法中采用同步退出方式会造成退出动效异常。

   ```ts
   @Entry
   @Component
   struct IndexComponent {
     @State textColor: Color = Color.Black;

     onBackPress() {
       new process.ProcessManager().exit(0);
       return true;
     }

     build() {
       Column() {
         Text('Hello World')
           .fontColor(this.textColor)
           .fontSize(30)
           .margin(30)
       }.width('100%')
     }
   }
   ```

## 分析结论

1. killAllProcesses()方法会杀死应用所在的整个进程，立即结束应用的所有活动。这种退出方式无动画过渡，会造成退出时像闪退一样的动效异常。
2. 应用重写了onBackPress()方法，但在onBackPress()方法中采用同步退出方式，造成退出时像闪退一样的动效异常。

## 修改建议

修改应用退出方式，建议使用terminateSelf()这种退出方式，它用于停止当前Ability自身，提供了动画过渡，用户体验较好。

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
@Entry
@Component
struct IndexComponent {
  @State textColor: Color = Color.Black;
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;

  onPageShow() {
    this.textColor = Color.Blue;
    console.info('IndexComponent onPageShow');
  }

  onPageHide() {
    this.textColor = Color.Transparent;
    console.info('IndexComponent onPageHide');
  }

  onBackPress() {
    this.textColor = Color.Red;
    console.info('IndexComponent onBackPress');
    this.context.terminateSelf((err: BusinessError) => {
      if (err.code) {
        // 处理业务逻辑错误
        console.error(`terminateSelf failed, code is ${err.code}, message is ${err.message}`);
        return;
      }
      // 执行正常业务
      console.info('terminateSelf succeed');
    });
  }

  build() {
    Column() {
      Text('Hello World')
        .fontColor(this.textColor)
        .fontSize(30)
        .margin(30)
    }.width('100%')
  }
}
```
