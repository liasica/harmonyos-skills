---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-faq-0002
title: 音视频后台播放会话及长时任务问题排查
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 常见问题 > 音视频后台播放会话及长时任务问题排查
category: harmonyos-faqs
scraped_at: 2027-01-01T09:24:34+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:72d3f15745fc6ef2d0fee5a26624e1cfc434014020352a1d37afe6e51d34b7d1
---

**Q：如何后台播放音乐？**

**A**：AVSession管控媒体播放。当第三方应用从前台切换到后台或进入锁屏状态时，媒体播放会强制暂停，且应用不会感知。若需开发后台播放功能，应在后台任务管理中启动长时任务播放音乐，并接入AVSession能力，允许控制中心的播控面板控制第三方应用的播放功能。

参考链接：[backgroundTaskManager.startBackgroundRunning](../harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerstartbackgroundrunning12)、[媒体会话提供方](../harmonyos-guides/using-avsession-developer.md)。

**Q：从服务端获取的生成式语音字符串，如何正常播放？**

**A**：处理方式如下：

1. 使用[HttpRequest](../harmonyos-references/js-apis-http.md#httprequest)的[request方法](../harmonyos-references/js-apis-http.md#request)，传入请求的url地址和可选的参数，发起HTTP数据请求，并在回调中根据实际的业务需求，解析服务端响应的内容（需根据不同的服务端返回内容格式，重写解析方法）。

   ```ts
   private async postHttp() {
       let httpRequest = http.createHttp();
       httpRequest.on('headersReceive', (header) => {
         hilog.info(0x0000, 'testTag', '---httpRequestSucess%{public}s', header);
       });
       let avPlayer: media.AVPlayer = await media.createAVPlayer();
       httpRequest.request(
         this.url,
         {
           method: http.RequestMethod.POST,
           header: {
             'contentType': 'application/json'
           },
           extraData: 'data to send',
           expectDataType: http.HttpDataType.STRING,
           usingCache: true,
           priority: 1,
           connectTimeout: 60000,
           readTimeout: 60000,
           usingProtocol: http.HttpProtocol.HTTP1_1,
           usingProxy: false
         }, async (err: BusinessError, data: http.HttpResponse) => {
         if (!err) {
           let strr = data.result as string;
           let lines = strr.split('\n');
           this.musics = '';
           for (let i = 0; i < lines.length; i++) {
             if (lines[i] && lines[i] !== '' && lines[i].startsWith('data:')) {
               let linei = lines[i].slice(5);
               let dataEntry: DataEntry = JSON.parse(linei) as DataEntry;
               let resultData: ResultData = dataEntry.data;
               let music = resultData.audio;
               if (music && music !== '') {
                 this.musics += music;
               }
             }
           }
           let fileName = this.save(this.musics);
           this.avPlayerDataSrcNoSeekDemo(avPlayer, fileName);
           httpRequest.destroy();
         } else {
           httpRequest.off('headersReceive');
           httpRequest.destroy();
         }
       }
       );
     }
   ```
2. 将服务端响应的字符串格式的数据转换成mp3格式的数据，并存储在本地应用沙箱目录下。

   ```ts
   save(music: string) {
       const arraybuffer = this.hexStringToArrayBuffer(music);
       let fileName = `temp_audio_${Date.now()}.mp3`;
       const filePath = `${this.context?.filesDir}/${fileName}`;
       const file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
       try {
         fs.writeSync(file.fd, arraybuffer);
       } finally {
         fs.closeSync(file);
       }
       return fileName;
     }

     hexStringToArrayBuffer(hex: string): ArrayBuffer {
       const len = hex.length / 2;
       const buffer = new ArrayBuffer(len);
       const uint8Array = new Uint8Array(buffer);
       for (let i = 0; i < len; i++) {
         uint8Array[i] = parseInt(hex.substr(i * 2, 2), 16);
       }
       return buffer;
     }
   ```
3. 使用AVPlayer播放存储在本地应用沙箱目录下的mp3音频文件。

   ```ts
   async avPlayerDataSrcNoSeekDemo(avPlayer: media.AVPlayer, fileName: string) {
       this.setAVPlayerCallback(avPlayer);
       let src: media.AVDataSrcDescriptor = {
         fileSize: -1,
         callback: (buf: ArrayBuffer, length: number) => {
           let num = 0;
           if (buf === undefined || length === undefined) {
             return -1;
           }
           num = fs.readSync(this.fd, buf);
           if (num > 0) {
             return num;
           }
           return -1;
         }
       };
       if (this.context !== undefined) {
         let pathDir = this.context.filesDir;
         let path = pathDir + `/${fileName}`;
         let file = fs.openSync(path);
         this.fd = file.fd;
         avPlayer.dataSrc = src;
       }
     }
   ```
4. 完整的demo如下：

   ```ts
   import { http } from '@kit.NetworkKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { fileIo as fs } from '@kit.CoreFileKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { audio } from '@kit.AudioKit';
   import { media } from '@kit.MediaKit';

   @Entry
   @Component
   export struct Player {
     // 在线链接，返回音频的16进制数据流
     private url: string = 'www.example.com';
     private context: Context | undefined = this.getUIContext().getHostContext();
     @State musics: string = '';
     fd: number = 0;

     build() {
       Column() {
         Button(`下载播放`).onClick(() => {
           this.postHttp();
         });
       }.width('100%');

     }
     private async postHttp() {
       let httpRequest = http.createHttp();
       httpRequest.on('headersReceive', (header) => {
         hilog.info(0x0000, 'testTag', '---httpRequestSucess%{public}s', header);
       });
       let avPlayer: media.AVPlayer = await media.createAVPlayer();
       httpRequest.request(
         this.url,
         {
           method: http.RequestMethod.POST,
           header: {
             'contentType': 'application/json'
           },
           extraData: 'data to send',
           expectDataType: http.HttpDataType.STRING,
           usingCache: true,
           priority: 1,
           connectTimeout: 60000,
           readTimeout: 60000,
           usingProtocol: http.HttpProtocol.HTTP1_1,
           usingProxy: false
         }, async (err: BusinessError, data: http.HttpResponse) => {
         if (!err) {
           let strr = data.result as string;
           let lines = strr.split('\n');
           this.musics = '';
           for (let i = 0; i < lines.length; i++) {
             if (lines[i] && lines[i] !== '' && lines[i].startsWith('data:')) {
               let linei = lines[i].slice(5);
               let dataEntry: DataEntry = JSON.parse(linei) as DataEntry;
               let resultData: ResultData = dataEntry.data;
               let music = resultData.audio;
               if (music && music !== '') {
                 this.musics += music;
               }
             }
           }
           let fileName = this.save(this.musics);
           this.avPlayerDataSrcNoSeekDemo(avPlayer, fileName);
           httpRequest.destroy();
         } else {
           httpRequest.off('headersReceive');
           httpRequest.destroy();
         }
       }
       );
     }
     save(music: string) {
       const arraybuffer = this.hexStringToArrayBuffer(music);
       let fileName = `temp_audio_${Date.now()}.mp3`;
       const filePath = `${this.context?.filesDir}/${fileName}`;
       const file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
       try {
         fs.writeSync(file.fd, arraybuffer);
       } finally {
         fs.closeSync(file);
       }
       return fileName;
     }

     hexStringToArrayBuffer(hex: string): ArrayBuffer {
       const len = hex.length / 2;
       const buffer = new ArrayBuffer(len);
       const uint8Array = new Uint8Array(buffer);
       for (let i = 0; i < len; i++) {
         uint8Array[i] = parseInt(hex.substr(i * 2, 2), 16);
       }
       return buffer;
     }
     async avPlayerDataSrcNoSeekDemo(avPlayer: media.AVPlayer, fileName: string) {
       this.setAVPlayerCallback(avPlayer);
       let src: media.AVDataSrcDescriptor = {
         fileSize: -1,
         callback: (buf: ArrayBuffer, length: number) => {
           let num = 0;
           if (buf === undefined || length === undefined) {
             return -1;
           }
           num = fs.readSync(this.fd, buf);
           if (num > 0) {
             return num;
           }
           return -1;
         }
       };
       if (this.context !== undefined) {
         let pathDir = this.context.filesDir;
         let path = pathDir + `/${fileName}`;
         let file = fs.openSync(path);
         this.fd = file.fd;
         avPlayer.dataSrc = src;
       }
     }
     setAVPlayerCallback(avPlayer: media.AVPlayer) {
       avPlayer.on('seekDone', (seekDoneTime: number) => {
         console.info(`AVPlayer seek succeeded, seek time is ${seekDoneTime}`);
       });
       avPlayer.on('error', (err: BusinessError) => {
         console.error(`Invoke avPlayer failed, code is ${err.code}, message is ${err.message}`);
         avPlayer.reset();
       });
       avPlayer.on('stateChange', async (state: string, reason: media.StateChangeReason) => {
         console.info(`${JSON.stringify(reason)}`);
         switch (state) {
           case 'idle':
             console.info('AVPlayer state idle called.');
             break;
           case 'initialized':
             console.info('AVPlayer state initialized called.');
             avPlayer.audioRendererInfo = {
               usage: audio.StreamUsage.STREAM_USAGE_MUSIC,
               rendererFlags: 0
             };
             avPlayer.prepare();
             break;
           case 'prepared':
             console.info('AVPlayer state prepared called.');
             avPlayer.play();
             break;
           case 'completed':
             console.info('AVPlayer state completed called.');
             avPlayer.stop();
             break;
           case 'stopped':
             console.info('AVPlayer state stopped called.');
             avPlayer.reset();
             break;
           case 'released':
             console.info('AVPlayer state released called.');
             break;
           default:
             console.info('AVPlayer state unknown called.');
             break;
         }
       });
     }
   }

   class DataEntry {
     data: ResultData = new ResultData;
   }

   class ResultData {
     audio: string = '';
   }
   ```

**Q：音视频后台播放场景开发流程、注意事项及特殊场景问题是什么？涉及接入AVSession和长时任务的使用。**

**A**：应用如果要实现后台播放或锁屏播放，需要同时满足：根据应用类型正确创建并接入AVSession；按需申请相应的长时任务避免应用进入挂起状态。其中，AVSession主要是提供后台播放控制，允许用户在后台控制音视频的播放、暂停、资源切换、进度控制、输出设备切换等播放控制功能；在后台播放音频使进程保活主要依赖对应的长时任务。

使用流程：

一、正确创建并接入AVSession：

通常，音视频后台播放场景的实现依赖于播控中心，建议开发者参考[播控中心接入流程](../harmonyos-guides/avsession-access-scene.md#接入流程)正确完成播控中心的接入。

注意，应用需创建对应类型的AVSession，

* 媒体类应用应创建'audio'或'video'类型的AVSession；
  + 应用需正确通过setAVMetadata[设置元数据](../doccenter-capabilities/avsession-access-scene.md#设置元数据信息)；至少完成一条[控制命令注册](../doccenter-capabilities/avsession-access-scene.md#控制命令的处理)；否则播控中心界面不显示。
  + 由于媒体类应用后台播放时需要依赖播控中心的界面对音视频后台播放进行播控操作，应用需注册相应的控制命令，应用播放状态（播放进度、状态、倍速等）也需及时通过setAVPlaybackState[更新播放相关的状态](../harmonyos-guides/avsession-access-scene.md#设置播放状态)。本地媒体播放场景下控制命令需要激活AVSession后才可以生效。
  + 应用切换资源时，应重新设置正确的元数据，并注意[更新播放相关的状态。](../harmonyos-guides/avsession-access-scene.md#设置播放状态)
  + 建议应用尽可能将播控中心的生命周期和对应长时任务的生命周期一致，特殊情况仍需按实际业务特殊处理。
* 通话类应用应创建'video\_call'或'voice\_call'类型的AVSession。

参考示例：

1. 正确初始化AVSession，同步开启长时任务：

   ```ts
   async initAvsession() {
       this.session = await AVSessionManager.createAVSession(this.context, 'SESSION_NAME', this.type);
       this.startContinuousTask(this.uiAbilityContext);
       this.setAVMetadata();
       this.registerSessionListener();
       this.session.activate();
     }
   ```

   ```ts
   private registerSessionListener() {
       this.session!.on('play', () => {
         console.info(`on play , do pause task`);
         this.controller.start();
       });
       this.session!.on('pause', () => {
         this.controller.pause();
       });
       this.session!.on('stop', () => {
         this.controller.stop();
       });
     }
   ```

   ```ts
   private setAVMetadata() {
       let metadata: AVSessionManager.AVMetadata = {
         assetId: '0',
         title: 'TITLE',
         mediaImage: 'IMAGE',
         duration: 91000,
       };
       this.session!.setAVMetadata(metadata).then(() => {
         console.info(`SetAVMetadata successfully`);
       }).catch((err: BusinessError) => {
         console.error(`Failed to set AVMetadata. Code: ${err.code}, message: ${err.message}`);
       });
     }
   ```
2. 设置播放状态：

   ```ts
   private setAVPlaybackState(currentState: AVSessionManager.AVPlaybackState) {
       this.session!.setAVPlaybackState(currentState, (err) => {
         if (err) {
           console.error(`Failed to set AVPlaybackState. Code: ${err.code}, message: ${err.message}`);
         } else {
           console.info(`SetAVPlaybackState successfully`);
         }
       });
     }
   ```
3. 销毁AVSession，同步取消长时任务：

   ```ts
   async destroySession() {
       this.unRegisterSessionListener();
       this.stopContinuousTask(this.uiAbilityContext);
       this.session?.destroy();
     }
   ```

   ```ts
   private unRegisterSessionListener() {
       this.session!.off('play');
       this.session!.off('pause');
       this.session!.off('stop');
     }
   ```

二、按需接入长时任务：

1. 在module.json5文件中添加后台运行权限[ohos.permission.KEEP\_BACKGROUND\_RUNNING。](../harmonyos-guides/permissions-for-all.md#ohospermissionkeep_background_running)
2. 创建、取消对应类型的长时任务：
   * 长时任务相关的模块为@ohos.resourceschedule.backgroundTaskManager和@ohos.app.ability.wantAgent，其余模块按实际需要导入。
   * 音视频播放，录制，音视频通话时退后台。在上述三种场景下，选择MODE\_AV\_PLAYBACK\_AND\_RECORD类型长时任务或对应类型的长时任务均可。例如在音视频播放场景下，选择AUDIO\_PLAYBACK或者MODE\_AV\_PLAYBACK\_AND\_RECORD任意一个即可。
   * 按需创建对应类型的长时任务并在对应的UIAbility标签下添加后台模式如'audioPlayback'或'avPlaybackAndRecord'。

   参考示例：

   * 开启长时任务。

     ```ts
     startContinuousTask(context?: common.UIAbilityContext) {
         let wantAgentInfo: wantAgent.WantAgentInfo = {
           wants: [
             {
               bundleName: context?.abilityInfo.bundleName,
               abilityName: context?.abilityInfo.name
             }
           ],
           actionType: wantAgent.OperationType.START_ABILITY,
           requestCode: 0,
           actionFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG],
         };
         try {
           wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
             try {
               let list: Array<string> = ['audioPlayback'];
               backgroundTaskManager.startBackgroundRunning(this.context, list, wantAgentObj)
                 .then(() => {
                   console.info('Operation startBackgroundRunning succeeded');
                 })
                 .catch((error: BusinessError) => {
                   console.error(`Failed to Operation startBackgroundRunning. code is ${error.code} message is ${error.message}`);
                 });
             } catch (error) {
               console.error(`Failed to Operation startBackgroundRunning. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
             }
           });
         } catch (error) {
           console.error(`Failed to Operation getWantAgent. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
         }
       }
     ```
   * 取消长时任务。

     ```ts
     stopContinuousTask(context?: common.UIAbilityContext) {
         backgroundTaskManager.stopBackgroundRunning(context).then(() => {
           console.info(`AVPlayerDemo Succeeded in operationing stopBackgroundRunning.`);
         }).catch((err: BusinessError) => {
           console.error(`AVPlayerDemo Failed to operation stopBackgroundRunning. Code is ${err.code}, message is ${err.message}`);
         });
       }
     ```
3. 设计合理的长时任务生命周期：
   * 应用音视频播放在设计后台播放场景时，关键是接入长时任务进行后台保活，防止应用进程被系统挂起。同时也需接入播控中心提供音频后台约束能力，允许通过控制中心的播控面板控制三方应用的播放功能。
   * 应用要按需设计长时任务接入，在音视频播放场景下，可以将长时任务和播控中心的生命周期一致。
   * 若音频在后台播放时被焦点打断，系统会自行检测和停止长时任务，音频重启播放时，需要再次申请长时任务。
   * 应用不可滥用长时任务，需妥善设计业务逻辑。例如在前台音视频已停止播放时，应及时取消相应的长时任务和AVSession。更多长时任务的约束与限制请参考：[长时任务约束与限制。](../harmonyos-guides/continuous-task.md#约束与限制)

音视频后台播放参考示例如下：

```ts
import { avSession as AVSessionManager } from '@kit.AVSessionKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
import { wantAgent, WantAgent, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  @State elapsedTime: number = 0;
  public updateTime: number = 0;
  @State currentState: AVSessionManager.AVPlaybackState = {
    state: AVSessionManager.PlaybackState.PLAYBACK_STATE_INITIAL, // 播放状态。
    position: {
      elapsedTime: 0, // 已经播放的位置，以ms为单位。
      updateTime: new Date().getTime(), // 应用更新当前位置时的时间戳，以ms为单位。
    },
  };
  public context: Context = this.getUIContext().getHostContext() as Context;
  public uiAbilityContext: common.UIAbilityContext | undefined = AppStorage.get('mUIAbilityContext');
  public type: AVSessionManager.AVSessionType = 'audio';
  public session: AVSessionManager.AVSession | undefined = undefined;
  public controller: VideoController = new VideoController();

  aboutToAppear(): void {
    this.initAvsession();
  }

  aboutToDisappear(): void {
    this.destroySession();
  }

  async initAvsession() {
    this.session = await AVSessionManager.createAVSession(this.context, 'SESSION_NAME', this.type);
    this.startContinuousTask(this.uiAbilityContext);
    this.setAVMetadata();
    this.registerSessionListener();
    this.session.activate();
  }

  async destroySession() {
    this.unRegisterSessionListener();
    this.stopContinuousTask(this.uiAbilityContext);
    this.session?.destroy();
  }

  private registerSessionListener() {
    this.session!.on('play', () => {
      console.info(`on play , do pause task`);
      this.controller.start();
    });
    this.session!.on('pause', () => {
      this.controller.pause();
    });
    this.session!.on('stop', () => {
      this.controller.stop();
    });
  }

  private unRegisterSessionListener() {
    this.session!.off('play');
    this.session!.off('pause');
    this.session!.off('stop');
  }

  private setAVPlaybackState(currentState: AVSessionManager.AVPlaybackState) {
    this.session!.setAVPlaybackState(currentState, (err) => {
      if (err) {
        console.error(`Failed to set AVPlaybackState. Code: ${err.code}, message: ${err.message}`);
      } else {
        console.info(`SetAVPlaybackState successfully`);
      }
    });
  }

  private setAVMetadata() {
    let metadata: AVSessionManager.AVMetadata = {
      assetId: '0',
      title: 'TITLE',
      mediaImage: 'IMAGE',
      duration: 91000,
    };
    this.session!.setAVMetadata(metadata).then(() => {
      console.info(`SetAVMetadata successfully`);
    }).catch((err: BusinessError) => {
      console.error(`Failed to set AVMetadata. Code: ${err.code}, message: ${err.message}`);
    });
  }

  startContinuousTask(context?: common.UIAbilityContext) {
    let wantAgentInfo: wantAgent.WantAgentInfo = {
      wants: [
        {
          bundleName: context?.abilityInfo.bundleName,
          abilityName: context?.abilityInfo.name
        }
      ],
      actionType: wantAgent.OperationType.START_ABILITY,
      requestCode: 0,
      actionFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG],
    };
    try {
      wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
        try {
          let list: Array<string> = ['audioPlayback'];
          backgroundTaskManager.startBackgroundRunning(this.context, list, wantAgentObj)
            .then(() => {
              console.info('Operation startBackgroundRunning succeeded');
            })
            .catch((error: BusinessError) => {
              console.error(`Failed to Operation startBackgroundRunning. code is ${error.code} message is ${error.message}`);
            });
        } catch (error) {
          console.error(`Failed to Operation startBackgroundRunning. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
        }
      });
    } catch (error) {
      console.error(`Failed to Operation getWantAgent. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
    }
  }

  stopContinuousTask(context?: common.UIAbilityContext) {
    backgroundTaskManager.stopBackgroundRunning(context).then(() => {
      console.info(`AVPlayerDemo Succeeded in operationing stopBackgroundRunning.`);
    }).catch((err: BusinessError) => {
      console.error(`AVPlayerDemo Failed to operation stopBackgroundRunning. Code is ${err.code}, message is ${err.message}`);
    });
  }

  build() {
    Column() {
      Video({
        src: $rawfile('free.mp4'),
        controller: this.controller,
      })
        .width('100%')
        .height(300)
        .onStart(() => {
          console.info('onStart');
          this.currentState.state = AVSessionManager.PlaybackState.PLAYBACK_STATE_PLAY;
          this.updateTime = new Date().getTime();
          this.currentState.position = { elapsedTime: this.elapsedTime, updateTime: this.updateTime };
          this.setAVPlaybackState(this.currentState);
          this.startContinuousTask(this.uiAbilityContext);
        })
        .onPause(() => {
          console.info('onPause');
          this.currentState.state = AVSessionManager.PlaybackState.PLAYBACK_STATE_PAUSE;
          this.updateTime = new Date().getTime();
          this.currentState.position = { elapsedTime: this.elapsedTime, updateTime: this.updateTime };
          this.setAVPlaybackState(this.currentState);
        })
        .onStop(() => {
          console.info('onStop');
          this.currentState.state = AVSessionManager.PlaybackState.PLAYBACK_STATE_STOP;
          this.updateTime = new Date().getTime();
          this.currentState.position = { elapsedTime: this.elapsedTime, updateTime: this.updateTime };
          this.setAVPlaybackState(this.currentState);
          this.stopContinuousTask(this.uiAbilityContext);
        })
        .onSeeked((playbackInfo: PlaybackInfo) => {
          console.info('onSeeked');
          this.elapsedTime = playbackInfo.time * 1000;
          this.updateTime = new Date().getTime();
          this.currentState.position = { elapsedTime: this.elapsedTime, updateTime: this.updateTime };
          this.setAVPlaybackState(this.currentState);
        })
        .onUpdate((playbackInfo: PlaybackInfo) => {
          console.info('onUpdate');
          this.elapsedTime = playbackInfo.time * 1000;
          this.currentState.position = { elapsedTime: this.elapsedTime, updateTime: this.updateTime };
        })

      Text(`应用当前播放进度：${this.elapsedTime}ms`)
      Text(`应用当前播放状态：${this.currentState.state}`)
    }
    .width('100%')
    .height('100%')
  }
}
```

**Q：应用后台切换音视频资源，是否需要取消和重新申请长时任务？**

**A**：应用后台切换音频一般在数秒内完成，故不需要取消、重新申请后台长时任务和AVSession，直接在播放器内切换资源，并重新设置新的AVSession元数据信息并注意同步正确的播控状态即可。

但是由于系统对长时任务有管控，不允许创建长时任务但是未实际进行相应的长时任务业务，否则会取消相应的长时任务。故应用切歌需要尽量在1分钟内重新起播，不能一直处于暂停或停止状态。

**Q：应用接入长时任务以及AVSession，切到后台无法播放音乐。**

**A**：应用需检查业务逻辑查看长时任务是否被取消，导致应用切后台后无法播放音乐，可以在音乐播放时申请长时任务，达到默认支持后台播放的效果，在播放器释放时取消长时任务。

应用后台播放时若进行资源切换等操作，不需要重新申请长时任务，直接进行资源切换即可。

**Q：长时任务是否有数量限制？**

**A**：参考[长时任务约束与限制](../harmonyos-guides/continuous-task.md#约束与限制)，

从API version 21开始，支持一个UIAbility同一时刻申请多个长时任务，最多可申请10个，具体实现可参考[startBackgroundRunning()](../harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerstartbackgroundrunning21)。

对于API version 20及之前版本，一个UIAbility（FA模型则为ServiceAbility）同一时刻仅支持申请一个长时任务，即在一个长时任务结束后才能继续申请。如果一个应用同时需要申请多个长时任务，需要创建多个UIAbility。

如果一个应用创建了多个UIAbility，一个UIAbility申请长时任务后，整个应用下的所有进程均不会被挂起。

**Q：音视频后台播放时，如何在后台显示播控中心组件？**

**A**：媒体类应用需要正确接入播控中心，并保证创建'video'或'audio'类型的AVSession；正确设置元数据；至少创建一条播控中心控制命令，播控中心组件才可以正确显示。

播控中心是一种系统设计的[实况窗](../design-guides/system-features-live-view-0000001955186861.md)，播控中心样式参考[播控中心](../design-guides/broadcasting-control-0000001957017133.md)。

其中，通知中心的播控页面需要相应的流起播时由播控中心发送相应通知得到，删除播控通知将收到播控中心的pause控制命令。

**Q：后台播放是发长时任务的通知还是发播控中心的通知，删除相应的通知后会怎样？**

**A**：从API version 20开始，申请AUDIO\_PLAYBACK类型长时任务但不接入AVSession，申请长时任务成功后会在通知栏显示通知（延迟发送）；接入AVSession后，后台任务模块不会发送通知栏通知，在应用音频流起播时由AVSession发送通知。

若删除AVSession的通知，应用会收到AVSession的pause控制命令，后台任务模块的通知将显示，若删除后台任务的通知，后台任务将停止。

对于API version 19及之前的版本，后台任务模块不会在通知栏显示通知，若接入AVSession，在应用音频流起播时，AVSession会发送通知。

**Q：特殊场景不接入AVSession如何使用长时任务开发后台播放？**

**A**：通常，应用后台播放需要同时接入AVSession和启动相应的长时任务。但在某些特殊场景下，如在后台进行导出媒体文件，使用三方投播组件在后台进行投播，应用不接入AVSession，此时可以创建MODE\_SPECIAL\_SCENARIO\_PROCESSING类型的长时任务进行后台播放支持。

**Q：接入AVSession和长时任务进行音视频后台播放开发时，AVSession的[activate()](../harmonyos-references/arkts-apis-avsession-avsession.md#activate10)和[deactivate()](../harmonyos-references/arkts-apis-avsession-avsession.md#deactivate10)是否会影响音视频后台播放？**

**A**：不会，AVSession的激活和去激活只影响本地媒体播放时播控中心控制命令是否有效。AVSession去激活后，在本地媒体播放场景下，AVSession的控制命令将无法传至应用。音视频后台播放的后台保活主要依赖长时任务，要保障应用执行相应的业务，否则系统会对应用进行管控，即应用退至后台会被挂起。

**Q：创建的AVSession类型为video时，切换至后台音频自动播放，为什么实况窗不展示？**

**A**：当AVSession类型设置为video时，系统将此会话标记为视频会话。切换到后台后只有音频播放（无视频画面），由于会话类型为video且当前无活跃的视频画面，实况窗无法展示。但在此场景下投播仍可正常投播并展示实况窗。应用在退至后台前，可以通过[setBackgroundPlayMode](../harmonyos-references/arkts-apis-avsession-avsession.md#setbackgroundplaymode24)设置后台播放模式，告知系统当应用退至后台时是否具有播放行为。对于[AVSessionType](../harmonyos-references/arkts-apis-avsession-t.md#avsessiontype10)为audio类型的应用，系统默认值为ENABLE\_BACKGROUND\_PLAY；AVSessionType为video类型的应用，系统默认值为DISABLE\_BACKGROUND\_PLAY。

**Q：创建的AVSession类型为audio时，投播场景为什么可以正常使用？**

**A**：audio只是媒体会话的类型，投播框架支持音频流。通过Cast+协议或DLNA协议将音视频资源投放到远端设备播放，Cast+/DLNA协议传输的是媒体流（URL/资源），远端设备根据资源本身的格式决定播放方式，与AVSession是audio还是video类型无关。当AVSession类型为audio时，切换至后台音频自动播放，实况窗可以正常展示，投播场景也可正常投播并展示实况窗。
