---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0015
title: 跨端全屏显示适配问题排查与解决
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 跨端全屏显示适配问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:aba974bcb0731d8302962b1b650312e083cbd89220889cc57274a37f20233146
---

## 平板全屏播放视频时四周有留白

### 问题现象

平板上横屏状态，应用全屏播放视频时，四周有空白边距，视频播放画面未充满屏幕。

### 定位过程

1. 应用中排查display.getDefaultDisplaySync或者windowSizeChange方法，确定应用有无监听屏幕尺寸的变化，并对布局进行调整。
2. 应用中排查视频全屏播放时，有无通过setWindowLayoutFullScreen设置窗口为全屏模式。
3. 排查视频播放组件是否设置了RenderFit属性，对视频画面填充方式进行了设置。

### 分析结论

应用未调用display或者on('windowSizeChange')方法监听屏幕尺寸变化，对视频播放组件的布局进行调整，未设置RenderFit属性来控制视频画面的填充方式，导致应用视频未能全屏播放，四周出现留白的问题。

### 修改建议

1. module.json5配置文件中[abilities标签](../harmonyos-guides/module-configuration-file.md#abilities标签)下orientation设置为auto\_rotation，随传感器旋转，在设备横竖屏切换时，窗口会随之旋转，示例如下:

   ```json
   {
     "module": {
       "name": "entry",
       "type": "entry",
       "description": "$string:module_desc",
       "mainElement": "EntryAbility",
       "deviceTypes": [
         "phone",
         "tablet",
         "2in1"
       ],
       "deliveryWithInstall": true,
       "installationFree": false,
       "pages": "$profile:main_pages",
       "abilities": [
         {
           "name": "EntryAbility",
           "srcEntry": "./ets/entryability/EntryAbility.ets",
           "description": "$string:EntryAbility_desc",
           "icon": "$media:layered_image",
           "label": "$string:EntryAbility_label",
           "startWindowIcon": "$media:startIcon",
           "startWindowBackground": "$color:start_window_background",
           "exported": true,
           "orientation": "auto_rotation",
           "skills": [
             {
               "entities": [
                 "entity.system.home"
               ],
               "actions": [
                 "ohos.want.action.home"
               ]
             }
           ]
         }
       ],
       "requestPermissions": [
         {
           "name": "ohos.permission.INTERNET"
         }
       ],
       "extensionAbilities": [
         {
           "name": "EntryBackupAbility",
           "srcEntry": "./ets/entrybackupability/EntryBackupAbility.ets",
           "type": "backup",
           "exported": false,
           "metadata": [
             {
               "name": "ohos.extension.backup",
               "resource": "$profile:backup_config"
             }
           ],
         }
       ]
     }
   }
   ```
2. 通过display.getDefaultDisplaySync或者windowSizeChange方法监听屏幕最新的尺寸变化，对视频播放界面的布局进行调整，示例如下：

   ```ts
   // 监听窗口尺寸变化
   this.windowClass.on('windowSizeChange', (data) => {
     console.info(`AVPlayerDemo Succeeded in enabling the listener for window size changes. Data:${data}`);
     let orientation = display.getDefaultDisplaySync().orientation;
     // 横屏
     if (orientation == display.Orientation.LANDSCAPE || orientation == display.Orientation.LANDSCAPE_INVERTED) {
       this.isLandscape = true;
     }
     // 竖屏
     if (orientation == display.Orientation.PORTRAIT || orientation == display.Orientation.PORTRAIT_INVERTED) {
       this.isLandscape = false;
     }
   });
   ```
3. 视频全屏播放时，通过setWindowLayoutFullScreen设置窗口为全屏模式，示例如下：

   ```ts
   setWindowLayOut() {
     // 监听全屏事件，设置沉浸式窗口
     this.windowClass.setWindowLayoutFullScreen(this.isFullScreen);
   }
   ```
4. 视频播放组件设置RenderFit属性，对视频画面填充方式进行设置，避免四周有大量留白，示例如下：

   ```ts
   XComponent({
     type: XComponentType.SURFACE,
     controller: this.xComponentController
   })
     .onLoad(() => {
       this.surfaceID = this.xComponentController.getXComponentSurfaceId();
     })
     .width('100%')
     .height('100%')
     .renderFit(RenderFit.RESIZE_CONTAIN);
   ```

完整示例如下：

```ts
import media from '@ohos.multimedia.media';
import { BusinessError } from '@ohos.base';
import { display } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  @Watch('setWindowLayOut') @State isFullScreen: boolean = false;
  @State isLandscape: boolean = false;
  @State isVideo: boolean = true;
  @State isPlay: boolean = false;
  @State flag: boolean = false;
  @State videoFiles: media.AVFileDescriptor[] = [];
  @State audioFiles: media.AVFileDescriptor[] = [];
  @State sourceFiles: media.AVFileDescriptor[] = [];
  @State currentIndex: number = 0;
  private avPlayer: media.AVPlayer | undefined = undefined;
  private xComponentController = new XComponentController();
  private surfaceID: string = '';
  private readonly OPERATE_STATE: Array<string> = ['prepared', 'playing', 'paused', 'completed'];
  context = this.getUIContext();
  uiAbilityContext = this.context.getHostContext() as common.UIAbilityContext;
  private windowClass = this.uiAbilityContext.windowStage.getMainWindowSync();

  setWindowLayOut() {
    // 监听全屏事件，设置沉浸式窗口
    this.windowClass.setWindowLayoutFullScreen(this.isFullScreen);
  }

  aboutToAppear(): void {
    // 初始化AVPlayer
    this.createAVPlayer();
    this.reset(true);
    try {
      // 监听窗口尺寸变化
      this.windowClass.on('windowSizeChange', (data) => {
        console.info(`AVPlayerDemo Succeeded in enabling the listener for window size changes. Data:${data}`);
        let orientation = display.getDefaultDisplaySync().orientation;
        // 横屏
        if (orientation == display.Orientation.LANDSCAPE || orientation == display.Orientation.LANDSCAPE_INVERTED) {
          this.isLandscape = true;
        }
        // 竖屏
        if (orientation == display.Orientation.PORTRAIT || orientation == display.Orientation.PORTRAIT_INVERTED) {
          this.isLandscape = false;
        }
      });
    } catch (exception) {
      console.error(`AVPlayerDemo Failed to enable the listener for window size changes. Cause:${exception}`);
    }
  }

  aboutToDisappear(): void {
    if (this.avPlayer) {
      this.avPlayer.off('error');
      this.avPlayer.off('stateChange');
      this.avPlayer.release();
    }
    try {
      this.windowClass.off('windowSizeChange');
    } catch (exception) {
      console.error(`AVPlayerDemo Failed to disable the listener for window size changes. Cause:${exception}`);
    }
  }

  build() {
    Column() {
      if (!this.isFullScreen) {
        Flex({ direction: FlexDirection.Row, justifyContent: FlexAlign.SpaceAround }) {
          Column() {
            Text('视频播放')
              .fontColor(this.isVideo ? Color.Blue : Color.Black)
              .fontSize(16)
              .fontWeight(this.isVideo ? 500 : 400)
              .lineHeight(22)
              .margin({ top: 17, bottom: 7 });
            Divider()
              .strokeWidth(2)
              .color('#007DFF')
              .opacity(this.isVideo ? 1 : 0);
          }
          .onClick(() => {
            this.isVideo = true;
            this.reset(true);
          });
        }
        .margin({ bottom: '8vp' });
      }

      Flex({
        direction: FlexDirection.Column,
        justifyContent: this.isFullScreen ? FlexAlign.Center : FlexAlign.Start
      }) {
        if (this.isVideo) {
          this.VideoPlayer();
        }
        if (!this.isFullScreen) {
          this.Buttons();
        }
      }
      .width('100%')
      .height('100%')
      .backgroundColor(this.isFullScreen ? Color.Black : Color.White);
    }
    .width('100%')
    .height('100%');
  }

  @Builder
  Buttons() {
    Column() {
      Scroll() {
        GridRow({
          columns: 2,
          gutter: { x: 5, y: 10 },
          direction: GridRowDirection.Row
        }) {
          GridCol({ span: 1, offset: 0, order: 0 }) {
            Button('播放').width(140).onClick(() => {
              this.play();
            });
          };

          GridCol({ span: 1, offset: 0, order: 0 }) {
            Button('暂停').width(140).onClick(() => {
              this.isPlay = false;
              if (this.avPlayer) {
                this.avPlayer.pause();
              }
            });
          };

          GridCol({ span: 1, offset: 0, order: 0 }) {
            Button('进入全屏').width(140).onClick(() => {
              this.isFullScreen = true;
            });
          };
        }
        .margin({ bottom: 20, top: 20 })
        .borderRadius(20);
      }
      .scrollBar(BarState.Off);
    };
  }

  @Builder
  VideoPlayer() {
    Stack({
      alignContent: this.isFullScreen ? (this.isLandscape ? Alignment.Bottom : Alignment.Center) : Alignment.Bottom
    }) {
      Stack() {
        if (!this.isPlay) {
          // $r('app.media.startIcon')指向资源文件，缺失该文件会编译报错，用户根据自身需求，自行替换。
          Image($r('app.media.startIcon'))
            .width(50)
            .height(50)
            .zIndex(2)
            .onClick(() => {
              this.play();
            });
        }
        Column() {
          XComponent({
            type: XComponentType.SURFACE,
            controller: this.xComponentController
          })
            .onLoad(() => {
              this.surfaceID = this.xComponentController.getXComponentSurfaceId();
            })
            .width('100%')
            .height('100%')
            .renderFit(RenderFit.RESIZE_CONTAIN);
        }
        .zIndex(1)
        .onClick(() => {
          this.playOrPause();
        });
      }
      .width('100%')
      .height(this.isFullScreen ? (this.isLandscape ? '100%' : 260) : '100%');
    }
    .height(this.isFullScreen ? '100%' : 260)
    .backgroundColor(Color.Black)
    .width('100%');
  }

  // 注册avplayer回调函数
  setAVPlayerCallback(avPlayer: media.AVPlayer) {
    avPlayer.on('timeUpdate', (time: number) => {
      console.info(`AVPlayerDemo AVPlayer timeUpdate. time is ${time}`);
    });
    // error回调监听函数,当avPlayer在操作过程中出现错误时调用 reset接口触发重置流程
    avPlayer.on('error', (err: BusinessError) => {
      console.error(`AVPlayerDemo Invoke avPlayer failed, code is ${err.code}, message is ${err.message}`);
      avPlayer.reset(); // 调用reset重置资源，触发idle状态
    });

    // 状态机变化回调函数
    avPlayer.on('stateChange', async (state: string) => {
      switch (state) {
        case 'idle': // 成功调用reset接口后触发该状态机上报
          console.info('AVPlayerDemo AVPlayer state idle called.');
          if (avPlayer && this.sourceFiles.length > this.currentIndex) {
          }
          break;
        case 'initialized': // avplayer 设置播放源后触发该状态上报
          console.info('AVPlayerDemo AVPlayer state initialized called.');
          this.reset();
          if (this.isVideo) {
            avPlayer.surfaceId = this.surfaceID;
          }
          avPlayer.prepare();
          break;
        case 'prepared': // prepare调用成功后上报该状态机
          console.info('AVPlayerDemo AVPlayer state prepared called.');
          this.flag = true;
          avPlayer.setSpeed(media.PlaybackSpeed.SPEED_FORWARD_1_00_X);
          avPlayer.seek(1, media.SeekMode.SEEK_PREV_SYNC);
          break;
        case 'completed': // prepare调用成功后上报该状态机
          console.info('AVPlayerDemo AVPlayer state completed called.');
          this.isPlay = false;
          break;
        case 'playing': // play成功调用后触发该状态机上报
          console.info('AVPlayerDemo AVPlayer state playing called.');
          break;
        case 'paused': // pause成功调用后触发该状态机上报
          console.info('AVPlayerDemo AVPlayer state paused called.');
          break;
        case 'stopped': // stop接口成功调用后触发该状态机上报
          console.info('AVPlayerDemo AVPlayer state stopped called.');
          break;
        case 'released':
          console.info('AVPlayerDemo AVPlayer state released called.');
          break;
        default:
          console.info('AVPlayerDemo AVPlayer state unknown called.');
          break;
      }
    });
  }

  reset(sourceFlag?: boolean) {
    this.isPlay = false;
    this.flag = false;
    if (sourceFlag) {
      this.currentIndex = 0;
      this.isFullScreen = false;
      if (this.isVideo) {
        this.sourceFiles = this.videoFiles;
      } else {
        this.sourceFiles = this.audioFiles;
      }
      if (this.avPlayer) {
        this.avPlayer.reset();
      }
    }
  }

  async play() {
    if (!this.avPlayer || this.OPERATE_STATE.indexOf(this.avPlayer.state) === -1 ||
      this.OPERATE_STATE.indexOf(this.avPlayer.state) === 1) {
      console.error('AVPlayerDemo play failed. no avPlayer or state is not prepared/paused/completed');
      return;
    }
    this.isPlay = true;
    if (this.avPlayer.state === 'completed') {
      this.avPlayer.seek(1, media.SeekMode.SEEK_PREV_SYNC);
    }
    this.avPlayer.play();
  }

  playOrPause() {
    if (this.avPlayer) {
      if (this.isPlay) {
        this.isPlay = false;
        this.avPlayer.pause();
      } else {
        this.play();
      }
    }
  }

  createAVPlayer() {
    media.createAVPlayer().then((video: media.AVPlayer) => {
      if (video != null) {
        this.avPlayer = video;
        this.setAVPlayerCallback(this.avPlayer);
        if (this.avPlayer) {
          // 网络链接根据实际情况替换成用户自己的链接，否则无法正常运行
          this.avPlayer.url = 'XXXX';
        }
        console.info('AVPlayerDemo createAVPlayer success');
      } else {
        console.error('AVPlayerDemo createAVPlayer fail');
      }
    }).catch((error: BusinessError) => {
      console.error(`AVPlayerDemo AVPlayer catchCallback, error message:${error.message}`);
    });
  }
}
```

## 手机端应用在PC端无法全屏展示

### 问题现象

手机端应用在PC上仍显示为手机样式UI，无法打开全屏。

效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/5lxwW9wgRSKQjFgjfFl_Jg/zh-cn_image_0000002796377070.png?HW-CC-KV=V1&HW-CC-Date=20261222T020857Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD3F27B9BA55BF2E4CC4051593E44C2C0BCB497D15AD4A268DE8792BDF17E927 "单击放大")

### 定位过程

1. 排查项目代码中所有module.json5配置文件中的deviceTypes配置项，是否包含了'2in1'选项。
2. 排查项目代码中UI相关的代码，是否针对PC端使用自适应布局和响应式布局，做了一多适配的逻辑。

### 分析结论

1. 项目代码中的module.json5配置文件中的deviceTypes配置项，未包含'2in1'。
2. 项目代码中未使用响应式布局逻辑进行设备屏幕的尺寸的监听，导致页面UI在PC端展示变形。

### 修改建议

1. 修改项目中的所有module.json5配置文件中的deviceTypes配置项，新增'2in1'项。如果项目中包含多个模块，每个模块的module.json5都需要修改deviceTypes配置。
2. 监听屏幕尺寸，获取相应的断点进行保存。

   ```ts
   smListener: mediaquery.MediaQueryListener =
     this.getUIContext().getMediaQuery().matchMediaSync('(orientation: landscape)');
   mdListener: mediaquery.MediaQueryListener =
     this.getUIContext().getMediaQuery().matchMediaSync('(520vp<=width<840vp)');
   lgListener: mediaquery.MediaQueryListener = this.getUIContext().getMediaQuery().matchMediaSync('(840vp<=width)');

   // 注册媒体属性变更回调事件，监听屏幕尺寸在页面初始化的时候完成注册。
   public register() {
     this.smListener = this.getUIContext().getMediaQuery().matchMediaSync('(320vp<=width<520vp)');
     this.smListener.on('change', this.isBreakpointSM);
     this.mdListener = this.getUIContext().getMediaQuery().matchMediaSync('(520vp<=width<840vp)');
     this.mdListener.on('change', this.isBreakpointMD);
     this.lgListener = this.getUIContext().getMediaQuery().matchMediaSync('(840vp<=width)');
     this.lgListener.on('change', this.isBreakpointLG);
   }

   // 保存屏幕尺寸的断点
   private updateCurrentBreakpoint(breakpoint: string) {
     if (this.currentBreakpoint !== breakpoint) {
       this.currentBreakpoint = breakpoint;
       AppStorage.set<string>('currentBreakpoint', this.currentBreakpoint);
     }
   }

   private isBreakpointSM = (mediaQueryResult: mediaquery.MediaQueryResult) => {
     if (mediaQueryResult.matches) {
       this.updateCurrentBreakpoint('sm');
     }
   };

   private isBreakpointMD = (mediaQueryResult: mediaquery.MediaQueryResult) => {
     if (mediaQueryResult.matches) {
       this.updateCurrentBreakpoint('md');
     }
   };

   private isBreakpointLG = (mediaQueryResult: mediaquery.MediaQueryResult) => {
     if (mediaQueryResult.matches) {
       this.updateCurrentBreakpoint('lg');
     }
   };
   ```
3. 通过判断断点，刷新UI页面。以下代码片段以tab元素为例。

   ```ts
   @StorageProp('currentBreakpoint') currentBreakpoint: string = 'sm'; // 初始化默认为手机

   build() {
     Column() {
       Tabs({
         barPosition: this.currentBreakpoint === BreakpointConstants.BREAKPOINT_LG ? BarPosition.Start : BarPosition.End,
       }) {
         // tab内容

       }
       .barWidth(this.currentBreakpoint === 'lg' ?
         $r('app.float.barWidth') : StyleConstants.FULL_WIDTH)
       .barHeight(this.currentBreakpoint === 'lg' ?
         StyleConstants.SIXTY_HEIGHT : $r('app.float.back_width'))
       .vertical(this.currentBreakpoint === 'lg')
     }
   }
   ```

4. 对页面其他元素或组件，采用相应的自适应布局或响应式布局进行相应的改造。

   效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/N1wwyU1-TMCcM-Y6eDJZsg/zh-cn_image_0000002796378374.png?HW-CC-KV=V1&HW-CC-Date=20261222T020857Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C8B8DC62376BEF0F3B3BE9AA4EE6288FD453663EB71F9DE595D83E82B92495B "单击放大")

PC上进行全屏展示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/-CQOWY5eSh2f4Xmz3IPYhw/zh-cn_image_0000002825018323.png?HW-CC-KV=V1&HW-CC-Date=20261222T020857Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E20A095BB1E2CB3E3C231070A17290B90DE1DB1FF305D1DC6512094CAACBFDC "单击放大")
