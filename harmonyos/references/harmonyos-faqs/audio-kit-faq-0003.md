---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-faq-0003
title: 音频录制配置、权限设备与数据流问题排查
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 常见问题 > 音频录制配置、权限设备与数据流问题排查
category: harmonyos-faqs
scraped_at: 2026-12-03T00:09:22+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:dacc36677e50884f2e160685c87fc4c193d07838be77c898daadc6f443e2f27c
---

**Q：使用AVRecorder录制WAV封装格式的音频文件，编码格式只能使用Audio\_G711MU，采样率只能选择8000Hz。语音识别要求输入数据为16000Hz采样率、PCM编码格式的音频数据。使用AVRecorder录制WAV音频后，如何将音频文件识别为文字？**

**A**：[AVRecorder](../harmonyos-references/arkts-apis-media-avrecorder.md)录制WAV封装格式的音频文件时，目前只支持采样率为8000Hz的G711MU编码格式，不支持录制采样率16000Hz的PCM编码格式的WAV音频文件。可以通过三方库[@ohos/mp4parser(V2.0.7)](https://ohpm.openharmony.cn/#/cn/detail/@ohos%2Fmp4parser)调用ffmpeg命令，将AVRecorder录制G711MU编码的音频文件转换为语音识别支持的PCM音频文件，然后通过语音识别将录制的音频文件识别为文字。

1. 使用[AVRecorder](../harmonyos-references/arkts-apis-media-avrecorder.md)录制WAV封装格式的音频文件，编码格式为G711MU、采样率8000Hz、单声道、比特率64000bps：

   ```ts
   let avProfile: media.AVRecorderProfile = {
         audioChannels: 1, // 音频声道数目，单声道
         audioBitrate: 64000, // 音频比特率
         audioSampleRate: 8000, // 音频采样率
         audioCodec: media.CodecMimeType.AUDIO_G711MU, // 音频编码格式
         fileFormat: media.ContainerFormatType.CFT_WAV, // 音频封装格式
       };
   ```
2. 使用[@ohos/mp4parser(V2.0.7)](https://ohpm.openharmony.cn/#/cn/detail/@ohos%2Fmp4parser)调用ffmpeg命令，生成采样率16000Hz、采样位数16位、单通道的PCM音频文件用于语音识别：

   ```ts
   async convert2PCM(wavFilePath: string, pcmFilePath: string) {
       try {
         if (fileIo.accessSync(pcmFilePath)) {
           fileIo.unlinkSync(pcmFilePath);
         }
       } catch (err) {
         console.error(`Failed to unlink ${pcmFilePath}, ${JSON.stringify(err)}`);
         return;
       }

       let callback: ICallBack = {
         callBackResult: (code: number) => {
           if (code === 0) {
             console.info(`Convert succeed`);
           } else {
             console.info(`Convert failed`);
           }
         },
       };
       let cmd = `ffmpeg -i ${wavFilePath} -acodec pcm_s16le -ar 16000 -ac 1 -f s16le ${pcmFilePath}`;
       MP4Parser.ffmpegCmd(cmd, callback);
     }
   ```
3. 启动语音识别，读取PCM音频文件，通过[writeAudio](../harmonyos-references/hms-ai-speechrecognizer.md#writeaudio)接口持续写入待识别音频数据，并监听识别结果：

   ```ts
   onStart: (sessionId: string, eventMessage: string) => {
           console.info(`onStart, sessionId: ${sessionId} eventMessage: ${eventMessage}`);
           let audioBuf = new Uint8Array(bufSize);
           try {
             this.pcmFile = fileIo.openSync(pcmFilePath, fileIo.OpenMode.READ_ONLY);
           } catch (err) {
             console.error(`Failed to open pcm file ${pcmFilePath}, ${JSON.stringify(err)}`);
             this.asrEngine?.finish(this.sessionId);
           }
           let intervalId = setInterval(() => {
             try {
               if (this.asrEngine?.isBusy()) {
                 return;
               }
               let readLen = fileIo.readSync(this.pcmFile?.fd, audioBuf.buffer.slice(0));
               if (readLen === 0) {
                 clearInterval(intervalId);
                 this.asrEngine?.finish(this.sessionId);
               }
               this.asrEngine?.writeAudio(this.sessionId, audioBuf);
             } catch (err) {
               this.asrEngine?.finish(this.sessionId);
               console.error(`Failed to write audio data, ${JSON.stringify(err)}`);
             }
           }, intervalMS);
         },
   ```

完整参考代码如下：

```ts
import { abilityAccessCtrl, common, Permissions } from '@kit.AbilityKit';
import { media } from '@kit.MediaKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';
import { ICallBack, MP4Parser } from '@ohos/mp4parser';
import { speechRecognizer } from '@kit.CoreSpeechKit';
import { util } from '@kit.ArkTS';

const bufSize: number = 1280;
const intervalMS: number = 40;
const wavFileName: string = 'example.wav';
const pcmFileName: string = 'example.pcm';

function reqPermissionsFromUser(permissions: Array<Permissions>, context: common.UIAbilityContext): void {
  let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
  atManager.requestPermissionsFromUser(context, permissions)
    .catch((err: BusinessError) => {
      console.error(`Failed to request permissions from user, code: ${err.code}, message: ${err.message}`);
    });
}

@Entry
@Component
struct WavAudioRecognizeDemo {
  private context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private asrEngine?: speechRecognizer.SpeechRecognitionEngine;
  private avRecorder?: media.AVRecorder = undefined;
  private wavFile?: fileIo.File = undefined;
  private pcmFile?: fileIo.File = undefined;
  private sessionId: string = '';

  aboutToAppear(): void {
    const permissions: Permissions[] = ['ohos.permission.MICROPHONE'];
    reqPermissionsFromUser(permissions, this.context);
  }

  async startAudioRecording(context: common.Context): Promise<void> {
    try {
      this.avRecorder = await media.createAVRecorder();
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to create avRecorder, error code: ${err.code}, message: ${err.message}`);
      return;
    }

    try {
      this.avRecorder.on('stateChange', (state: media.AVRecorderState, reason: media.StateChangeReason) => {
        console.info(`AVRecorder state is changed to ${state}, reason: ${reason}`);
      });
      this.avRecorder.on('error', (error: BusinessError) => {
        console.error(`Error occurred in avRecorder, error code: ${error.code}, message: ${error.message}`);
      });
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to set avRecorder callback, error code: ${err.code}, message: ${err.message}`);
    }
    let avProfile: media.AVRecorderProfile = {
      audioChannels: 1, // 音频声道数目，单声道
      audioBitrate: 64000, // 音频比特率
      audioSampleRate: 8000, // 音频采样率
      audioCodec: media.CodecMimeType.AUDIO_G711MU, // 音频编码格式
      fileFormat: media.ContainerFormatType.CFT_WAV, // 音频封装格式
    };
    let avConfig: media.AVRecorderConfig = {
      audioSourceType: media.AudioSourceType.AUDIO_SOURCE_TYPE_MIC,
      profile: avProfile,
      url: 'fd://35',
    };

    try {
      let path: string = context.filesDir + `/${wavFileName}`;
      this.wavFile = fileIo.openSync(path, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to open file, error code: ${err.code}, message: ${err.message}`);
    }
    if (this.wavFile !== undefined) {
      avConfig.url = 'fd://' + this.wavFile.fd;
    }

    try {
      if (this.avRecorder.state === 'idle' || this.avRecorder.state === 'stopped') {
        await this.avRecorder.prepare(avConfig);
      }
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to prepare avRecorder, error code: ${err.code}, message: ${err.message}`);
    }

    try {
      if (this.avRecorder.state === 'prepared') { // 仅在prepared状态下调用start为合理状态切换。
        await this.avRecorder.start();
      }
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to start avRecorder, error code: ${err.code}, message: ${err.message}`);
    }
  }

  async stopAudioRecording() {
    try {
      if (this.avRecorder?.state === 'started' || this.avRecorder?.state === 'paused') {
        await this.avRecorder.stop();
      }
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to stop avRecorder, error code: ${err.code}, message: ${err.message}`);
    }

    try {
      await this.avRecorder?.release();
      this.avRecorder = undefined;
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to release avRecorder, error code: ${err.code}, message: ${err.message}`);
    }

    try {
      if (this.wavFile !== undefined) {
        await fileIo.close(this.wavFile.fd);
      }
    } catch (error) {
      let err = error as BusinessError;
      console.error(`Failed to close fd, error code: ${err.code}, message: ${err.message}`);
    }
  }

  async convert2PCM(wavFilePath: string, pcmFilePath: string) {
    try {
      if (fileIo.accessSync(pcmFilePath)) {
        fileIo.unlinkSync(pcmFilePath);
      }
    } catch (err) {
      console.error(`Failed to unlink ${pcmFilePath}, ${JSON.stringify(err)}`);
      return;
    }

    let callback: ICallBack = {
      callBackResult: (code: number) => {
        if (code === 0) {
          console.info(`Convert succeed`);
        } else {
          console.info(`Convert failed`);
        }
      },
    };
    let cmd = `ffmpeg -i ${wavFilePath} -acodec pcm_s16le -ar 16000 -ac 1 -f s16le ${pcmFilePath}`;
    MP4Parser.ffmpegCmd(cmd, callback);
  }

  async startRecognizer(pcmFilePath: string) {
    if (this.asrEngine) {
      console.error(`Recognizer is running`);
      return;
    }
    this.sessionId = util.generateRandomUUID();

    let createParams: speechRecognizer.CreateEngineParams = {
      online: 1,
      language: 'zh-CN',
    };
    try {
      this.asrEngine = await speechRecognizer.createEngine(createParams);
    } catch (err) {
      console.error(`Failed to invoke createEngine, ${JSON.stringify(err)}`);
      return;
    }

    // 创建回调对象
    let setListener: speechRecognizer.RecognitionListener = {
      // 开始识别成功回调
      onStart: (sessionId: string, eventMessage: string) => {
        console.info(`onStart, sessionId: ${sessionId} eventMessage: ${eventMessage}`);
        let audioBuf = new Uint8Array(bufSize);
        try {
          this.pcmFile = fileIo.openSync(pcmFilePath, fileIo.OpenMode.READ_ONLY);
        } catch (err) {
          console.error(`Failed to open pcm file ${pcmFilePath}, ${JSON.stringify(err)}`);
          this.asrEngine?.finish(this.sessionId);
        }
        let intervalId = setInterval(() => {
          try {
            if (this.asrEngine?.isBusy()) {
              return;
            }
            let readLen = fileIo.readSync(this.pcmFile?.fd, audioBuf.buffer.slice(0));
            if (readLen === 0) {
              clearInterval(intervalId);
              this.asrEngine?.finish(this.sessionId);
            }
            this.asrEngine?.writeAudio(this.sessionId, audioBuf);
          } catch (err) {
            this.asrEngine?.finish(this.sessionId);
            console.error(`Failed to write audio data, ${JSON.stringify(err)}`);
          }
        }, intervalMS);
      },
      // 事件回调
      onEvent: (sessionId: string, eventCode: number, eventMessage: string) => {
        console.info(`onEvent, sessionId: ${sessionId} eventCode: ${eventCode} eventMessage: ${eventMessage}`);
      },
      // 识别结果回调，包括中间结果和最终结果
      onResult: (sessionId: string, result: speechRecognizer.SpeechRecognitionResult) => {
        console.info(`onResult, sessionId: ${sessionId} result: ${JSON.stringify(result)}`);
      },
      // 识别完成回调
      onComplete: (sessionId: string, eventMessage: string) => {
        console.info(`onComplete, sessionId: ${sessionId} eventMessage: ${eventMessage}`);
        this.asrEngine?.shutdown();
        this.asrEngine = undefined;
        if (this.pcmFile) {
          try {
            fileIo.closeSync(this.pcmFile.fd);
          } catch (err) {
            console.error(`Failed to close file ${this.pcmFile}, ${JSON.stringify(err)}`);
          }
        }
      },
      // 错误回调
      onError: (sessionId: string, errorCode: number, errorMessage: string) => {
        console.error(`onError, sessionId: ${sessionId} errorCode: ${errorCode} errorMessage: ${errorMessage}`);
        this.asrEngine?.shutdown();
        this.asrEngine = undefined;
        if (this.pcmFile) {
          try {
            fileIo.closeSync(this.pcmFile.fd);
          } catch (err) {
            console.error(`Failed to close file ${this.pcmFile}, ${JSON.stringify(err)}`);
          }
        }
      },
    };
    // 设置回调
    this.asrEngine.setListener(setListener);

    let audioParam: speechRecognizer.AudioInfo = {
      audioType: 'pcm',
      sampleRate: 16000,
      soundChannel: 1,
      sampleBit: 16,
    };
    let extraParam: Record<string, Object> = {
      'recognitionMode': 1,
      'maxAudioDuration': 60000,
    };

    let recognizerParams: speechRecognizer.StartParams = {
      sessionId: this.sessionId,
      audioInfo: audioParam,
      extraParams: extraParam,
    };
    try {
      this.asrEngine?.startListening(recognizerParams);
    } catch (err) {
      console.error(`Failed to invoke startListening, ${JSON.stringify(err)}`);
      return;
    }
  }

  build() {
    Column({ space: 20 }) {
      Button('Start Recorder')
        .width('100%')
        .onClick(() => {
          this.startAudioRecording(this.context);
        });

      Button('Stop Recorder')
        .width('100%')
        .onClick(() => {
          this.stopAudioRecording();
        });

      Button('Convert to PCM')
        .width('100%')
        .onClick(() => {
          let wavFilePath = this.context.filesDir + `/${wavFileName}`;
          let pcmFilePath = this.context.filesDir + `/${pcmFileName}`;
          console.info(`WAV File Path: ${wavFilePath}, PCM File Path: ${pcmFilePath}`);
          this.convert2PCM(wavFilePath, pcmFilePath);
        });

      Button('Start Recognizer')
        .width('100%')
        .onClick(() => {
          let pcmFilePath = this.context.filesDir + `/${pcmFileName}`;
          this.startRecognizer(pcmFilePath);
        });
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .alignItems(HorizontalAlign.Center);
  }
}
```

**Q：怎么判断设备正在录音，麦克风正在被占用？涉及隐私或敏感的业务场景需要此状态提示用户。**

**A**：判断设备是否正在录音的方法如下：

1. 通过AudioStreamManager音频流管理的[getCurrentAudioCapturerInfoArray](../harmonyos-references/arkts-apis-audio-audiostreammanager.md#getcurrentaudiocapturerinfoarray9)接口获取当前音频采集器的信息。
2. 遍历获取到的音频采集器的信息，调用[getMaxAmplitudeForInputDevice](../harmonyos-references/arkts-apis-audio-audiovolumegroupmanager.md#getmaxamplitudeforinputdevice12)接口获取每个采集器音频流的最大电平值，当电平值大于0，说明设备采集到声音，设备正在录音。

示例代码如下：

```ts
import { audio } from '@kit.AudioKit';

const audioManager = audio.getAudioManager();
const audioVolumeManager: audio.AudioVolumeManager = audioManager.getVolumeManager();
const audioStreamManager = audioManager.getStreamManager();

@Entry
@Component
export struct AudioRecordingCheckDemo {
  @State isRecording: boolean = false;
  intervalID = -1;

  aboutToDisappear(): void {
    if (this.intervalID > -1) {
      clearInterval(this.intervalID);
    }
  }

  build() {
    Column({ space: 20 }) {
      Button('检查设备是否正在录音')
        .onClick(async () => {
          this.intervalID = setInterval(async () => {
            this.isRecording = await this.checkMicIsRecording();
          }, 500);
        });
      Text(`设备是否正在录音：${this.isRecording}`);
    }
    .justifyContent(FlexAlign.Center)
    .padding(30)
    .height('100%')
    .width('100%');
  }

  //获取麦克风是否在录音
  async checkMicIsRecording(): Promise<boolean> {
    try {
      const audioVolumeGroupManager: audio.AudioVolumeGroupManager =
        await audioVolumeManager.getVolumeGroupManager(audio.DEFAULT_VOLUME_GROUP_ID);
      let array = await audioStreamManager.getCurrentAudioCapturerInfoArray();
      console.info(`checkCapturerChanges size: ${array.length}`); //存在录音流不一定正在录音
      for (let changeInfo of array) {
        for (let deviceDescriptor of changeInfo.deviceDescriptors) {
          let maxAmplitude = await audioVolumeGroupManager.getMaxAmplitudeForInputDevice(deviceDescriptor);
          if (maxAmplitude > 0) { //录音设备电平值大于0，说明录音设备采集到声音
            console.warn(`checkCapturerChanges true maxAmplitude:${maxAmplitude} deviceType:${deviceDescriptor.deviceType}}`);
            return true;
          }
        }
      }
    } catch (err) {
      console.error(`checkCapturerChanges error:${JSON.stringify(err)}`);
      throw new Error(`checkCapturerChanges error:${JSON.stringify(err)}`);
    }
    return false;
  }
}
```

**Q：怎么采集录音数据流，如何避免不断的写入文件，浪费性能？**

**A**：处理方式如下：

1. 定义[Queue](../harmonyos-references/js-apis-queue.md)队列用于缓存音频数据。
2. 通过[AudioCapturer](../harmonyos-references/arkts-apis-audio-audiocapturer.md)录音时，在回调函数[on('readData')](../harmonyos-references/arkts-apis-audio-audiocapturer.md#onreaddata11)中不断的将音频数据存入队列。
3. 在需要使用音频数据的时候，从队列中读取数据。

示例代码如下：

```screen
import { audio } from '@kit.AudioKit';
import { abilityAccessCtrl, common } from '@kit.AbilityKit';
import { fileIo as fs } from '@kit.CoreFileKit';
import { Queue } from '@kit.ArkTS';

let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_2, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};

let audioCapturerInfo: audio.AudioCapturerInfo = {
  source: audio.SourceType.SOURCE_TYPE_MIC, // 音源类型：Mic音频源。根据业务场景配置，参考SourceType。
  capturerFlags: 0 // 音频采集器标志。
};

@Entry
@Component
export struct AudioCapturerDataDemo {
  atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  capturerDemo = new CapturerDemo(this.context, audioStreamInfo, audioCapturerInfo);

  async aboutToAppear(): Promise<void> {
    await this.atManager.requestPermissionsFromUser(this.context, ['ohos.permission.MICROPHONE']); //权限申请
  }

  async aboutToDisappear(): Promise<void> {
    await this.capturerDemo.stop();
    await this.capturerDemo.release();
  }

  build() {
    Column({ space: 20 }) {
      Button('录制start').width('100%')
        .onClick(async () => {
          await this.capturerDemo.init();
          await this.capturerDemo.start();
        });

      Button('录制stop').width('100%')
        .onClick(async () => {
          await this.capturerDemo.stop();
          await this.capturerDemo.release();
        });
    }
    .justifyContent(FlexAlign.Center)
    .padding(30)
    .height('100%')
    .width('100%');
  }
}

class CapturerDemo {
  audioStreamInfo: audio.AudioStreamInfo;
  audioCapturerInfo: audio.AudioCapturerInfo;
  context: common.UIAbilityContext;
  bufferQueue = new Queue<ArrayBuffer>();
  audioCapturer?: audio.AudioCapturer;

  constructor(context: common.UIAbilityContext, audioStreamInfo: audio.AudioStreamInfo,
    audioCapturerInfo: audio.AudioCapturerInfo) {
    this.context = context;
    this.audioStreamInfo = audioStreamInfo;
    this.audioCapturerInfo = audioCapturerInfo;
  }

  // 初始化
  async init() {
    let audioCapturerOptions: audio.AudioCapturerOptions = {
      streamInfo: this.audioStreamInfo,
      capturerInfo: this.audioCapturerInfo
    };
    try {
      this.audioCapturer = await audio.createAudioCapturer(audioCapturerOptions); // 创建AudioCapturer实例。
      console.info(`createAudioCapturer success`);
      this.audioCapturer.on('readData', (buffer: ArrayBuffer) => {
        this.bufferQueue.add(buffer.slice(0)); //录音数据入队列
      });
    } catch (err) {
      console.error(`createAudioCapturer failed, code is ${err.code}, message is ${err.message}`);
    }
  }

  // 开始一次音频采集。
  async start() {
    try {
      this.bufferQueue = new Queue<ArrayBuffer>();
      await this.audioCapturer?.start();
      console.info(`start success`);
    } catch (err) {
      console.error(`Capturer start failed. ${JSON.stringify(err)}`);
    }
  }

  // 停止采集。
  async stop() {
    try {
      await this.audioCapturer?.stop();
      this.handleAudioData(); //根据业务，处理音频数据
      console.info(`stop success`);
    } catch (err) {
      console.error(`Capturer stop failed. ${JSON.stringify(err)}`);
    }
  }

  // 销毁实例，释放资源。
  async release() {
    try {
      await this.audioCapturer?.release();
      console.info(`release success`);
    } catch (err) {
      console.error(`Capturer release failed. ${JSON.stringify(err)}`);
    }
  }

  handleAudioData() {
    // 以下示例将bufferQueue数据保存到文件，根据业务需要调整
    let filePath = this.context.cacheDir + '/StarWars10s-2C-48000-4SW.pcm';
    let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
    let offset = 0;
    for (let buff of this.bufferQueue) {
      fs.writeSync(file.fd, buff, {
        offset: offset,
        length: buff.byteLength
      });
      offset += buff.byteLength;
    }
    fs.close(file);
  }
}
```

**Q：音频录制时，如何在连接蓝牙耳机之后指定蓝牙作为音频输入设备？**

**A**：处理方式如下：

1. API 20后，在PC/2in1设备上，在需要切换设备的通话界面创建AVInputCastPicker组件，实现音频输入设备的选择。具体实现可参考：[切换通话输入设备](../harmonyos-guides/using-switch-call-devices.md#切换通话输入设备)。
2. API 21后，应用可使用[AudioSessionManager](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md)的[setBluetoothAndNearlinkPreferredRecordCategory](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setbluetoothandnearlinkpreferredrecordcategory21)设置应用程序的输入设备选择偏好，当蓝牙或星闪设备上线时生效。
3. API 21后，应用可使用[AudioSessionManager](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md)的[selectMediaInputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#selectmediainputdevice21)选择音频输入设备。

**Q：AudioCapturer录制音频过程中，麦克风权限被禁止，此时AudioState状态为多少？**

**A**：AudioState状态仍然是STATE\_RUNNING，但是后续录到的是静音数据。

**Q：SOURCE\_TYPE\_VOICE\_RECOGNITION语音识别源类型为什么在连接车载蓝牙时候无法录音了？**

**A**：SOURCE\_TYPE\_VOICE\_RECOGNITION语音识别源暂时不支持车载蓝牙。

**Q：使用AudioCapturer录制的是pcm格式的音频，无法直接播放，能否录制可以直接播放的音频？**

**A**：可以使用添加文件头的方法将pcm格式的音频数据封装成wav格式。wav格式的音频可以直接播放。

1. 使用AudioCapturer录制音频：

   开发步骤及完整示例可以参考[使用AudioCapturer开发音频录制功能](../harmonyos-guides/using-audiocapturer-for-recording.md)。
2. 将录制的pcm文件转换成wav格式。

   通过对pcm文件添加文件头，封装成wav格式的音频文件，具体步骤可查看pcmToWav类。

完整示例代码如下：

```ts
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo as fs } from '@kit.CoreFileKit';
import { abilityAccessCtrl, common, Permissions } from '@kit.AbilityKit';
import { fileIo } from '@kit.CoreFileKit';

const TAG = 'AudioCapturerDemo';
const permissions: Permissions[] = ['ohos.permission.MICROPHONE'];

class Options {
  offset?: number;
  length?: number;
}

let audioCapturer: audio.AudioCapturer | undefined = undefined;
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_2, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioCapturerInfo: audio.AudioCapturerInfo = {
  source: audio.SourceType.SOURCE_TYPE_MIC, // 音源类型：Mic音频源。根据业务场景配置，参考SourceType。
  capturerFlags: 0 // 音频采集器标志。
};
let audioCapturerOptions: audio.AudioCapturerOptions = {
  streamInfo: audioStreamInfo,
  capturerInfo: audioCapturerInfo
};
let file: fs.File;
let readDataCallback: Callback<ArrayBuffer>;

async function initArguments(context: common.UIAbilityContext) {
  let bufferSize: number = 0;
  let path = context.cacheDir;
  let filePath = path + '/StarWars10s-2C-48000-4SW.pcm';
  file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
  readDataCallback = (buffer: ArrayBuffer) => {
    let options: Options = {
      offset: bufferSize,
      length: buffer.byteLength
    };
    fs.writeSync(file.fd, buffer, options);
    bufferSize += buffer.byteLength;
  };
}

// 初始化，创建实例，设置监听事件。
async function init() {
  audio.createAudioCapturer(audioCapturerOptions, (err, capturer) => { // 创建AudioCapturer实例。
    if (err) {
      console.error(`Invoke createAudioCapturer failed, code is ${err.code}, message is ${err.message}`);
      return;
    }
    console.info(`${TAG}: create AudioCapturer success`);
    audioCapturer = capturer;
    if (audioCapturer !== undefined) {
      audioCapturer.on('readData', readDataCallback);
    }
  });
}

// 开始一次音频采集。
async function start() {
  if (audioCapturer !== undefined) {
    let stateGroup = [audio.AudioState.STATE_PREPARED, audio.AudioState.STATE_PAUSED, audio.AudioState.STATE_STOPPED];
    if (stateGroup.indexOf(audioCapturer.state.valueOf()) ===
      -1) { // 当且仅当状态为STATE_PREPARED、STATE_PAUSED和STATE_STOPPED之一时才能启动采集。
      console.error(`${TAG}: start failed`);
      return;
    }

    // 启动采集。
    audioCapturer.start((err: BusinessError) => {
      if (err) {
        console.error('Capturer start failed.');
      } else {
        console.info('Capturer start success.');
      }
    });
  }
}

// 停止采集。
async function stop() {
  if (audioCapturer !== undefined) {
    // 只有采集器状态为STATE_RUNNING或STATE_PAUSED的时候才可以停止。
    if (audioCapturer.state.valueOf() !== audio.AudioState.STATE_RUNNING &&
      audioCapturer.state.valueOf() !== audio.AudioState.STATE_PAUSED) {
      console.info('Capturer is not running or paused');
      return;
    }

    // 停止采集。
    audioCapturer.stop((err: BusinessError) => {
      if (err) {
        console.error('Capturer stop failed.');
      } else {
        console.info('Capturer stop success.');
      }
    });
  }
}

// 销毁实例，释放资源。
async function release() {
  if (audioCapturer !== undefined) {
    // 采集器状态不是STATE_RELEASED或STATE_NEW状态，才能release。
    if (audioCapturer.state.valueOf() === audio.AudioState.STATE_RELEASED ||
      audioCapturer.state.valueOf() === audio.AudioState.STATE_NEW) {
      console.info('Capturer already released');
      return;
    }

    // 释放资源。
    audioCapturer.release((err: BusinessError) => {
      if (err) {
        console.error('Capturer release failed.');
      } else {
        fs.closeSync(file);
        console.info('Capturer release success.');
      }
    });
  }
}

async function requestPermissions(permissions: Permissions[], context: common.UIAbilityContext): Promise<boolean> {
  let permissionGrant = true;
  let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
  await atManager.requestPermissionsFromUser(context, permissions)
    .then((data) => {
      let grantStatus: number[] = data.authResults;
      let length: number = grantStatus.length;
      for (let i = 0; i < length; i++) {
        if (grantStatus[i] === 0) {
          console.info(`Request ${permissions[i]} succeed`);
        } else {
          permissionGrant = false;
          console.info(`Request ${permissions[i]} rejected`);
        }
      }
    })
    .catch((err: BusinessError) => {
      permissionGrant = false;
      console.error(`Request permission failed, err: ${JSON.stringify(err)}`);
    });
  return permissionGrant;
}

@Entry
@Component
struct Index {
  private microphoneGranted: boolean = false;
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private pcmTranslater = new pcmToWav(this.context);

  aboutToAppear(): void {
    requestPermissions(permissions, this.context).then((granted: boolean) => {
      this.microphoneGranted = granted;
      console.info(`Microphone Permission Granted ${this.microphoneGranted}`);
    });
  }

  build() {
    Scroll() {
      Column() {
        Row() {
          Column() {
            Text('初始化').fontColor(Color.Black).fontSize(16).margin({ top: 12 });
          }
          .backgroundColor(Color.White)
          .borderRadius(30)
          .width('45%')
          .height('25%')
          .margin({ right: 12, bottom: 12 })
          .onClick(async () => {
            let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
            initArguments(context);
            init();
          });

          Column() {
            Text('开始录制').fontColor(Color.Black).fontSize(16).margin({ top: 12 });
          }
          .backgroundColor(Color.White)
          .borderRadius(30)
          .width('45%')
          .height('25%')
          .margin({ bottom: 12 })
          .onClick(async () => {
            start();
          });
        };

        Row() {
          Column() {
            Text('停止录制').fontSize(16).margin({ top: 12 });
          }
          .id('audio_effect_manager_card')
          .backgroundColor(Color.White)
          .borderRadius(30)
          .width('45%')
          .height('25%')
          .margin({ right: 12, bottom: 12 })
          .onClick(async () => {
            stop();
          });

          Column() {
            Text('释放资源').fontColor(Color.Black).fontSize(16).margin({ top: 12 });
          }
          .backgroundColor(Color.White)
          .borderRadius(30)
          .width('45%')
          .height('25%')
          .margin({ bottom: 12 })
          .onClick(async () => {
            release();
          });
        }
        .padding(12);

        Button('PCM转码WAV')
          .width('100%')
          .onClick(async () => {
            let filepath = this.context.cacheDir + '/StarWars10s-2C-48000-4SW.pcm';
            await this.pcmTranslater.pcmTranslate(filepath);
          });
      }
      .height('100%')
      .width('100%')
      .backgroundColor('#F1F3F5');

    };
  }
}

interface WavHeader {
  riff: string,
  fileSize: number,
  wave: string,
  fmtChunkMarker: string,
  fmtSize: number,
  formatType: number,
  channels: number,
  sampleRate: number,
  byteRate: number,
  blockAlign: number,
  bitsPerSample: number,
  dataChunkMarker: string,
  dataSize: number
};

// pcm转wav工具类
class pcmToWav {
  private context: Context;

  constructor(context: Context) {
    this.context = context;
  }

  // wav文件需要的文件头
  waveHeader: WavHeader = {
    riff: 'RIFF', // "RIFF"
    fileSize: 0, // 文件大小减去8
    wave: 'WAVE', // ”WAVE“
    fmtChunkMarker: 'fmt ', // "fmt "
    fmtSize: 16, // 16
    formatType: 1, // 1（表示PCM）
    channels: 2, // 声道数
    sampleRate: 48000, // 采样率
    byteRate: 48000 * 2 * 2, // 每秒字节数(SampleRate * Channels * BitsPerSample / 8)
    blockAlign: 2 * 2, // 帧大小(channels * BitsPerSample / 8)
    bitsPerSample: 16, // 采样位数
    dataChunkMarker: 'data', // ”data“
    dataSize: 0, // 数据大小
  };

  setString(idx: number, str: string, view: DataView) {
    for (let i = 0; i < str.length; i++) {
      view.setInt8(idx++, str.charCodeAt(i));
    }
  }

  /**
   * 为pcm文件封装wav头
   * @param pcmFilePath 保存录制的pcm数据的沙箱文件路径
   */
  async pcmTranslate(pcmFilePath: string) {
    // 创建一个大小为44字节的缓冲区，用于存储wav文件的头部信息，再将其写入输出文件
    let fileSize = 0;
    try {
      fileSize = fileIo.statSync(pcmFilePath).size;
    } catch (err) {
      console.error(`failed to get file size, ${JSON.stringify(err)}`);
    }
    this.waveHeader.fileSize = fileSize + 44 - 8;
    this.waveHeader.dataSize = fileSize;

    let idx: number = 0;
    let buffer: ArrayBuffer = new ArrayBuffer(44);
    let bufferView: DataView = new DataView(buffer);
    // riff
    this.setString(idx, this.waveHeader.riff, bufferView);
    idx += 4;
    // file size
    bufferView.setInt32(idx, this.waveHeader.fileSize, true);
    idx += 4;
    // wave
    this.setString(idx, this.waveHeader.wave, bufferView);
    idx += 4;
    // fmt
    this.setString(idx, this.waveHeader.fmtChunkMarker, bufferView);
    idx += 4;
    // fmt size
    bufferView.setInt32(idx, this.waveHeader.fmtSize, true);
    idx += 4;
    // format type
    bufferView.setInt16(idx, this.waveHeader.formatType, true);
    idx += 2;
    // channels
    bufferView.setInt16(idx, this.waveHeader.channels, true);
    idx += 2;
    // sample rate
    bufferView.setInt32(idx, this.waveHeader.sampleRate, true);
    idx += 4;
    // byte rate
    bufferView.setInt32(idx, this.waveHeader.byteRate, true);
    idx += 4;
    // block align
    bufferView.setInt16(idx, this.waveHeader.blockAlign, true);
    idx += 2;
    // bits per sample
    bufferView.setInt16(idx, this.waveHeader.bitsPerSample, true);
    idx += 2;
    // data
    this.setString(idx, this.waveHeader.dataChunkMarker, bufferView);
    idx += 4;
    // data size
    bufferView.setInt32(idx, this.waveHeader.dataSize, true);

    // 将PCM数据从输入文件写入输出文件，使用fs.readSync读取输入文件的数据，并写入输出文件，直到读取完毕
    let path = this.context.filesDir + '/output.wav'; // output wav file path
    let inputFile: fileIo.File | undefined;
    let outputFile: fileIo.File | undefined;
    try {
      inputFile = fileIo.openSync(pcmFilePath, fileIo.OpenMode.READ_ONLY);
      outputFile = fileIo.openSync(path, fileIo.OpenMode.CREATE | fileIo.OpenMode.TRUNC | fileIo.OpenMode.WRITE_ONLY);
      // write wav header
      fileIo.writeSync(outputFile.fd, buffer);
      // write pcm data
      let readSize = 0;
      let readBuf = new ArrayBuffer(1024 * 1024);
      do {
        readSize = fileIo.readSync(inputFile.fd, readBuf);
        fileIo.writeSync(outputFile.fd, readBuf, { length: readSize });
      } while (readSize > 0);
    } catch (err) {
      console.error(`Failed to write file, ${JSON.stringify(err)}`);
    } finally {
      if (inputFile) {
        fileIo.closeSync(inputFile);
      }
      if (outputFile) {
        fileIo.closeSync(outputFile);
      }
    }
  }

}
```
