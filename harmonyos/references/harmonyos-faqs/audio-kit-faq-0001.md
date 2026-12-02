---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-faq-0001
title: 音频播放与通话场景投播及路由常见问题
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 常见问题 > 音频播放与通话场景投播及路由常见问题
category: harmonyos-faqs
scraped_at: 2026-12-03T00:09:22+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:82b681aaebcdea8c934835fcd0be83dc2bdb91d7dab34f0f589ae76756819c32
---

**Q：音频播放场景，有没有API可以切换扬声器或听筒播放声音？**

**A：**方案一：[AVCastPicker](../harmonyos-references/ohos-multimedia-avcastpicker.md#avcastpicker)投播组件：

* 支持用户在页面手动切换不同的音频输出设备。
* 支持有线耳机、蓝牙耳机等外接设备间的切换。

方案二：setDefaultOutputDevice：

* 包括AudioRenderer的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiorenderer.md#setdefaultoutputdevice12)（C接口[OH\_AudioRenderer\_SetDefaultOutputDevice](../harmonyos-references/capi-native-audiorenderer-h.md#oh_audiorenderer_setdefaultoutputdevice)）和AudioSessionManager的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)（C接口[OH\_AudioSessionManager\_SetDefaultOutputDevice](../harmonyos-references/capi-native-audio-session-manager-h.md#oh_audiosessionmanager_setdefaultoutputdevice)）。
* 当使用AudioRenderer播放音频时，可直接使用setDefaultOutputDevice切换扬声器和听筒，但优先级低于AudioSessionManager的setDefaultOutputDevice。
* 三方SDK播放器、AVPlayer等其他播放方式，可使用AudioSessionManager的setDefaultOutputDevice实现，使用前需要调用[activateAudioSession](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#activateaudiosession12)激活。
* AudioSessionManager的setDefaultOutputDevice优先级低于AVCastPicker。如果使用AVCastPicker切换过发声设备，再次调用AudioSessionManager切换设备将不生效。
* 仅支持VOIP场景，即[StreamUsage](../harmonyos-references/arkts-apis-audio-e.md#streamusage)为语音消息、VOIP语音通话或者VOIP视频通话的场景。如果无法配置音频流参数，可调用[setAudioSessionScene](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setaudiosessionscene20)设置音频会话场景[AudioSessionScene](../harmonyos-references/arkts-apis-audio-e.md#audiosessionscene20)为VoIP语音通话音频会话场景。
* 插入蓝牙耳机等外接设备时，不支持切换。

补充说明，如需在连接蓝牙耳机等外接设备时将音频输出切换到扬声器，可使用AudioSessionManager的[setMediaOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setmediaoutputdevice)接口设置媒体音频输出设备，该接口支持在蓝牙设备连接后指定输出设备为扬声器。可基于HarmonyOS 7.0(26.0.0) Beta1版本验收。

使用示例代码如下：

```ts
import { audio } from '@kit.AudioKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { AVCastPicker, avSession } from '@kit.AVSessionKit';

let audioRenderer: audio.AudioRenderer;
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_8000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_1, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // 音频流使用类型
  rendererFlags: 0 // 音频渲染器标志。
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};

let audioManager = audio.getAudioManager(); // 需要先创建AudioManager实例。
let audioSessionManager = audioManager.getSessionManager(); // 再调用AudioManager的方法创建AudioSessionManager实例。
let strategy: audio.AudioSessionStrategy = {
  concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_PAUSE_OTHERS
};
let sessionAv: avSession.AVSession;

@Entry
@Component
export struct SwitchAudioDeviceDemo {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  audioData: Uint8Array = genTestPCM(); // 测试PCM数据，按需替换为其他音频数据源
  writeOffset = 0;
  @State renderIsSpeaker: boolean = false;
  @State sessionIsSpeaker: boolean = false;

  async aboutToAppear(): Promise<void> {
    audioRenderer = await audio.createAudioRenderer(audioRendererOptions);
    await this.init(); //初始化

    audioSessionManager.activateAudioSession(strategy).then(() => { //激活audioSession
      console.info('Succeeded in activating audio session.');
    }).catch((err: BusinessError) => {
      console.error(`Failed to activate audio session. Code: ${err.code}, message: ${err.message}`);
    });

    sessionAv = await avSession.createAVSession(this.context, 'voiptest', 'voice_call');
  }

  async aboutToDisappear(): Promise<void> {
    await audioRenderer.release();

    await sessionAv.destroy();

    await audioSessionManager.deactivateAudioSession().then(() => {
      console.info('Succeeded in deactivating audio session.');
    }).catch((err: BusinessError) => {
      console.error(`Failed to deactivate audio session. Code: ${err.code}, message: ${err.message}`);
    });
  }

  build() {
    Column({ space: 10 }) {
      Button('播放音频数据')
        .width('100%')
        .onClick(async () => {
          await audioRenderer.start();
        });
      Button('停止播放')
        .width('100%')
        .onClick(async () => {
          console.info('renderer status' + audioRenderer.state);
          this.stopAndFlush();
        });

      Row() {
        Text('AudioRenderer切换播放设备：');
        Toggle({ type: ToggleType.Switch, isOn: this.renderIsSpeaker })
          .onChange((isOn: boolean) => {
            this.renderIsSpeaker = isOn;
            audioRenderer.setDefaultOutputDevice(isOn ? audio.DeviceType.SPEAKER :
              audio.DeviceType.EARPIECE)
              .then(() => {
                console.info('AudioRenderer Succeeded in setting default output device.');
              }).catch((err: BusinessError) => {
              console.error(`AudioRenderer setDefaultOutputDevice Fail: ${err}`);
            });
          });
        Text(`${this.renderIsSpeaker ? '扬声器' : '听筒'}`);
      }
      .width('100%')
      .justifyContent(FlexAlign.Start);

      Row() {
        Text('AudioSession   切换播放设备：');
        Toggle({ type: ToggleType.Switch, isOn: this.sessionIsSpeaker })
          .onChange((isOn: boolean) => {
            this.sessionIsSpeaker = isOn;
            audioSessionManager.setDefaultOutputDevice(isOn ? audio.DeviceType.SPEAKER :
              audio.DeviceType.EARPIECE)
              .then(() => {
                console.info('AudioSession Succeeded in setting default output device.');
              }).catch((err: BusinessError) => {
              console.error(`AudioSession setDefaultOutputDevice Fail: ${err}`);
            });
          });
        Text(`${this.sessionIsSpeaker ? '扬声器' : '听筒'}`);
      }
      .width('100%')
      .justifyContent(FlexAlign.Start);

      AVCastPicker({}).width('50').height('50');
    }
    .padding(20)
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height('100%');
  }

  async init() {
    audioRenderer.on('writeData', (buffer: ArrayBuffer) => {
      if (!this.audioData) {
        return audio.AudioDataCallbackResult.INVALID;
      }
      let bufferView = new Uint8Array(buffer);
      let writeLen = Math.min(buffer.byteLength, this.audioData.byteLength - this.writeOffset);
      if (writeLen <= 0) {
        this.writeOffset = 0;
        console.info('Play Done');
        return audio.AudioDataCallbackResult.INVALID;
      }
      bufferView.set(this.audioData.slice(this.writeOffset, this.writeOffset + writeLen));
      this.writeOffset += writeLen;
      return audio.AudioDataCallbackResult.VALID;
    });
  }

  async stopAndFlush() {
    console.info('renderer status' + audioRenderer.state);
    audioRenderer.stop().then(() => {
      console.error('Renderer stop ok.');
    }).catch((err: BusinessError) => {
      console.error('Renderer stop failed. ', err);
    });
    audioRenderer.flush().then(() => {
      console.error('Renderer flush ok.');
    }).catch((err: BusinessError) => {
      console.error('renderer flush err. ' + err);
    });
    this.writeOffset = 0;
  }
}

function genTestPCM(): Uint8Array {
  const sampleRate = 8000;
  const noteDuration = 0.5;
  const amplitude = 0.35;

  const freqMap: Record<number, number> = {
    1: 523.25, // C5
    2: 587.33, // D5
    3: 659.25, // E5
    4: 698.46, // F5
    5: 783.99, // G5
    6: 880.00, // A5
  };

  const melody = [
    1, 1, 5, 5, 6, 6, 5, 0,
    4, 4, 3, 3, 2, 2, 1, 0,
    5, 5, 4, 4, 3, 3, 2, 0
  ];

  const samplesPerNote = Math.floor(sampleRate * noteDuration); // 4000
  const totalSamples = samplesPerNote * melody.length; // 96,000
  const buffer = new ArrayBuffer(totalSamples * 2); // 192,000 bytes
  const view = new DataView(buffer);

  let idx = 0;
  for (const note of melody) {
    const freq = note ? freqMap[note] : 0;
    for (let i = 0; i < samplesPerNote; i++) {
      const t = i / sampleRate;
      const wave = freq ? amplitude * Math.sin(2 * Math.PI * freq * t) : 0;
      const sample = Math.round(wave * 32767);
      const clamped = Math.max(-32768, Math.min(32767, sample));
      view.setInt16(idx * 2, clamped, true);
      idx++;
    }
  }
  return new Uint8Array(buffer);
}
```

**Q：在语音消息、VoIP语音通话或VoIP视频通话场景的通话类应用场景下，应用如何实现音频输出设备切换功能？开发者可以选择通过调用setDefaultOutputDevice等API进行自动切换，也可以创建对应类型的AVSession并接入AVCastPicker，由用户手动选择音频输出设备，设备切换范围为本机设备（扬声器、听筒切换）和蓝牙/有线耳机等非投播外设的切换，不同方式存在哪些优先级关系和功能限制，如何灵活组合使用？**

**A：**一、不使用AVCastPicker切换音频输出设备：

使用setDefaultOutputDevice切换本机音频默认输出设备可以允许开发者自动切换通话场景下的音频输出设备。

媒体类应用场景下无自动音频输出设备切换方法。

参考[音频设备路由管理](../harmonyos-guides/audio-device.md)，推荐使用[AVCastPicker组件](../harmonyos-references/ohos-multimedia-avcastpicker.md#avcastpicker)手动切换设备，也可使用Class (AVCastPickerHelper)的[select](../harmonyos-references/arkts-apis-avsession-avcastpickerhelper.md#select14)接口拉起AVCastPicker设备选择界面进行选择。

1. 获取所有可切换输出音频设备列表信息：

   参考[获取输出设备信息](../harmonyos-guides/audio-output-device-management.md#获取输出设备信息)，可使用[getDevices](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#getdevices9)，[getDevicesSync](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#getdevicessync10)方法获取音频设备列表。关键参数[DeviceFlag](../harmonyos-references/arkts-apis-audio-e.md#deviceflag)是音频设备类型。

   或者使用[getAvailableDevices](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#getavailabledevices12)获取音频可选设备列表，相比[getDevices](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#getdevices9)和[getDevicesSync](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#getdevicessync10)方法更细化，可以根据[DeviceUsage](../harmonyos-references/arkts-apis-audio-e.md#deviceusage12)按用途分类获取设备。
2. 使用setDefaultOutputDevice切换本机音频默认输出设备：

   setDefaultOutputDevice接口的设备切换范围为本机设备（扬声器、听筒切换）。

setDefaultOutputDevice是切换**本机**音频默认输出设备，是一个受限制的自动选择音频输出设备的接口，参考[实现音频输出设备路由切换](../harmonyos-guides/audio-output-device-switcher.md#媒体类应用实现输出设备路由切换)以下为两者对比：

差异点：

* Interface(AudioRenderer)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiorenderer.md#setdefaultoutputdevice12)切换**本机**音频默认输出设备不受[AVCastPicker](../harmonyos-references/ohos-multimedia-avcastpicker.md#avcastpicker)影响；Interface(AudioSessionManager)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)切换本机音频默认输出设备优先级低于[AVCastPicker](../harmonyos-references/ohos-multimedia-avcastpicker.md#avcastpicker)的设备选择，后者使用后前者不再生效。
* Interface(AudioRenderer)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiorenderer.md#setdefaultoutputdevice12)为流级别，优先级低于应用级别的Interface(AudioSessionManager)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)，后者使用后前者不再生效。
* Interface(AudioSessionManager)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)，在AudioSessionManager创建后随时调用，系统会记录应用设置的默认本机内置发声设备，但只有激活AudioSession后才能生效，且需设置[AudioSessionScene](../harmonyos-references/arkts-apis-audio-e.md#audiosessionscene20)为VoIP场景。
* Interface(AudioSessionManager)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)不限于使用AudioRenderer播放音频。

相同点：

* 两者均仅在启动播放的[StreamUsage](../harmonyos-references/arkts-apis-audio-e.md#streamusage)为语音消息、VoIP语音通话或VoIP视频通话时才生效。均仅支持听筒、扬声器和系统默认设备。
* 应用启动播放时，若**外接设备如蓝牙耳机或有线耳机已接入，系统优先从外接设备发声**，此时调用本接口会记录设置的本机内置发声设备，外设移除后生效。

1. 使用setCommunicationDevice通话场景下异步强制选择扬声器：

setCommunicationDevice是面向通话场景的自动设备强制选择的接口，优先级高，当前仅支持选择扬声器。

**说明** 

[setCommunicationDevice](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#setcommunicationdevice9)接口由于功能设计变化，将在后续版本废弃，**不建议开发者使用**。推荐使用AVSession提供的[设备切换组件](../harmonyos-guides/using-switch-call-devices.md)，实现通话设备切换。

其设备选择类型为通信设备类型[CommunicationDeviceType](../harmonyos-references/arkts-apis-audio-e.md#communicationdevicetype9)，是系统预置的可用于通话场景的设备，当前仅支持选择扬声器，应用可以使用[AudioRoutingManager](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md)的[isCommunicationDeviceActive](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#iscommunicationdeviceactive9)函数获取指定通信设备的激活状态，使用[AudioRoutingManager](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md)的[setCommunicationDevice](../harmonyos-references/arkts-apis-audio-audioroutingmanager.md#setcommunicationdevice9)设置通信设备的激活状态，通过激活设备来实现通话场景音频设备的切换。

二、使用AVCastPicker切换音频输出设备：

AVCastPicker切换音频输出设备范围包括本机设备（扬声器、听筒切换）和蓝牙/有线耳机等非投播外设的切换。涉及外设的音频输出设备切换建议使用AVCastPicker。

与setDefaultOutputDevice不同，通话类场景使用AVCastPicker切换音频输出设备适合的音频流类型为VoIP语音通话或VoIP视频通话，语音消息暂不支持。

使用[AVCastPicker组件](../harmonyos-references/ohos-multimedia-avcastpicker.md#avcastpicker)手动切换设备，通话类应用参考[通话设备切换组件](../harmonyos-guides/using-switch-call-devices.md)，媒体类应用参考[AVCastPicker投播组件](../harmonyos-guides/distributed-playback-guide.md)。仅用于用户手动切换设备，不提供自动强制选择设备的接口。

也可使用Class (AVCastPickerHelper)的[select](../harmonyos-references/arkts-apis-avsession-avcastpickerhelper.md#select14)接口拉起AVCastPicker设备选择界面进行手动选择。

参考示例：

index.ets:

```ts
import AudioCapabilityManager from '../viewmodel/AudioCapabilityManager';
import { PickerComponent } from '../view/PickerComponent';

@Entry
@Component
struct Index {
  @State audioCapabilityManager: AudioCapabilityManager = new AudioCapabilityManager();
  @Provide('pageInfos') pathStack: NavPathStack = new NavPathStack();

  @Builder
  pagesMap(name: string) {
    if (name === 'picker') {
      PickerComponent({
        audioCapabilityManager: $audioCapabilityManager
      })
    }
  }

  build() {
    Navigation(this.pathStack) {
      Row() {
        Column({ space: 50 }) {
          Button('自动和手动切换音频输出设备')
            .onClick(() => {
              this.pathStack.pushPathByName('picker', 0);
            })
        }
      }
      .justifyContent(FlexAlign.Center)
      .alignItems(VerticalAlign.Center)
      .size({
        width: $r('app.string.full_width'),
        height: $r('app.string.full_height')
      })
    }
    .hideToolBar(true)
    .hideTitleBar(true)
    .mode(NavigationMode.Stack)
    .navDestination(this.pagesMap)
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
  }
}
```

AudioCapabilityManager.ets:

```ts
import { audio } from '@kit.AudioKit';
import { fileIo } from '@kit.CoreFileKit';
import { avSession } from '@kit.AVSessionKit';
import { resourceManager } from '@kit.LocalizationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { image } from '@kit.ImageKit';

class Options {
  public offset: number = 0;
  public length: number = 0;
}

export default class AudioCapabilityManager {
  public pixelMap: image.PixelMap | undefined = undefined;
  public preferOutputDevice: audio.AudioDeviceDescriptors | undefined = undefined;
  public deviceDesc: audio.AudioDeviceDescriptors | undefined = undefined;
  private session: avSession.AVSession | undefined = undefined;
  public audioRenderer: audio.AudioRenderer | undefined = undefined;
  public audioManager: audio.AudioManager | undefined = undefined;
  public audioRoutingManager: audio.AudioRoutingManager | undefined = undefined;
  private audioSource: string = 'output.pcm';
  private audioRendererInfo: audio.AudioRendererInfo = {
    usage: audio.StreamUsage.STREAM_USAGE_VIDEO_COMMUNICATION,
    rendererFlags: 0
  };
  private audioStreamInfo: audio.AudioStreamInfo = {
    samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000,
    channels: audio.AudioChannel.CHANNEL_2,
    sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
    encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
  };
  private audioRendererOption: audio.AudioRendererOptions = {
    streamInfo: this.audioStreamInfo,
    rendererInfo: this.audioRendererInfo
  };
  private appContext: UIContext;
  private file: resourceManager.RawFileDescriptor;
  private bufferSize: number;
  private writeDataCallback = (buffer: ArrayBuffer) => {
    let curLength = buffer.byteLength;
    if (this.bufferSize >= this.file.length + this.file.offset) {
      this.bufferSize = this.file.offset;
    } else if (this.bufferSize + buffer.byteLength > this.file.length + this.file.offset) {
      curLength = this.file.length + this.file.offset - this.bufferSize;
    }
    let options: Options = {
      offset: this.bufferSize,
      length: curLength
    };
    fileIo.readSync(this.file.fd, buffer, options);
    this.bufferSize += buffer.byteLength;
  };

  constructor() {
    this.appContext = AppStorage.get('context') as UIContext;
    this.file = this.appContext.getHostContext()!.resourceManager.getRawFdSync(this.audioSource);
    this.bufferSize = this.file.offset;

  }

  async init() {
    try {
      if (!this.appContext) {
        this.appContext = AppStorage.get('context') as UIContext;
      }
      this.session = await avSession.createAVSession(this.appContext.getHostContext()!, 'VOIP', 'video_call');
      await this.session.activate();

      let calldata: avSession.AVCallState = {
        state: avSession.CallState.CALL_STATE_ACTIVE,
        muted: false
      };

      this.session.setAVCallState(calldata).then(() => {
        console.info('setAVCallState successfully');
      }).catch((err: BusinessError) => {
        console.error(`setAVCallState BusinessError: code: ${err.code}, message: ${err.message}`);
      });

      await this.initRenderer();
      await this.observerDevices();

    } catch (error) {
      console.error(`init catch error, code: ${error.code}, message: ${error.message}`);
      return;
    }
  }

  async observerDevices() {
    try {
      this.audioManager = audio.getAudioManager();
      if (!this.audioManager) {
        console.error('get audioManager failed');
        return;
      }
      this.audioRoutingManager = this.audioManager.getRoutingManager();

      this.audioRoutingManager.on('preferOutputDeviceChangeForRendererInfo', this.audioRendererInfo,
        (desc: audio.AudioDeviceDescriptors) => {
          if (!this.audioRoutingManager) {
            return;
          }
          this.preferOutputDevice = desc;
          console.info(`currentPreferOutputDevice is ${this.preferOutputDevice[0].deviceType}`);
        });

      this.audioRoutingManager.on('deviceChange', audio.DeviceFlag.OUTPUT_DEVICES_FLAG, () => {
        this.getDevices();
      });
    } catch (error) {
      console.error(`observerDevices catch error, code: ${error.code}, message: ${error.message}`);
    }
  }

  public getDevices() {
    console.info(`Succeeded in getting devices, AudioDeviceDescriptors, preferOutputDevice:${this.audioRoutingManager?.getPreferredOutputDeviceForRendererInfoSync(this.audioRendererInfo)[0].deviceType}`);

    this.audioRoutingManager?.getDevices(audio.DeviceFlag.OUTPUT_DEVICES_FLAG,
      (err: BusinessError, audioDeviceDescriptors: audio.AudioDeviceDescriptors) => {
        if (err) {
          console.error(`Failed to get devices. Code: ${err.code}, message: ${err.message}`);
        } else {
          this.deviceDesc = audioDeviceDescriptors;
          audioDeviceDescriptors.forEach(
            (item) => console.info(`Succeeded in getting devices, AudioDeviceDescriptors:${item.deviceType},${item.deviceRole}`)
          );
        }
      });
  }

  async cancelObserverDevices() {
    try {
      if (!this.audioRoutingManager) {
        this.audioRoutingManager = audio.getAudioManager().getRoutingManager();
      }
      this.audioRoutingManager.off('preferOutputDeviceChangeForRendererInfo');
    } catch (error) {
      console.error(`cancelObserverDevices catch error, code: ${error.code}, message: ${error.message}`);
      return;
    }
  }

  async initRenderer() {
    if (this.audioRenderer !== undefined) {
      return;
    }
    audio.createAudioRenderer(this.audioRendererOption, (err, renderer) => {
      if (err) {
        console.error(`audioRenderer create : Error: ${JSON.stringify(err)}`);
        return;
      }

      this.audioRenderer = renderer;
      if (this.audioRenderer !== undefined) {
        this.audioRenderer.on('writeData', this.writeDataCallback);
      }
    });
  }

  async startRenderer() {
    if (!this.audioRenderer) {
      return;
    }
    await this.audioRenderer.start();
  }

  async stopRenderer() {
    if (!this.audioRenderer) {
      return;
    }
    await this.audioRenderer.stop();
  }

  async releaseRenderer(): Promise<void> {
    if (this.audioRenderer) {
      await this.audioRenderer.release();
      this.closeResource(this.audioSource);
      this.audioRenderer = undefined;
    }
  }

  async closeResource(fileName: string): Promise<void> {
    if (this.appContext) {
      let mgr = this.appContext.getHostContext()!.resourceManager;
      await mgr.closeRawFd(fileName).then(() => {
        console.info('case closeRawFd success fileName: ' + fileName);
      }).catch((error: BusinessError) => {
        console.error('case closeRawFd err: ' + error);
      });
    }
  }

  async destroySession() {
    try {
      if (this.session) {
        await this.session?.deactivate();
        await this.session?.destroy();
      }
    } catch (error) {
      console.error('case closeRawFd err: ' + error);
    }
  }
}
```

PickerComponent.ets：

```ts
import { AVCastPicker, AVCastPickerState, AVCastPickerStyle } from '@kit.AVSessionKit';
import AudioCapabilityManager from '../viewmodel/AudioCapabilityManager';
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { avSession } from '@kit.AVSessionKit';

@Component
export struct PickerComponent {
  private avCastPicker: avSession.AVCastPickerHelper | undefined = undefined;
  @State avCastPickerColor: Color = Color.White;
  @State callingEnable: boolean = true;
  @Link audioCapabilityManager: AudioCapabilityManager;
  public audioSessionManager: audio.AudioSessionManager = this.initAudioSessionManager();
  public audioManager: audio.AudioManager | undefined = undefined;
  @State currentDefaultOutputDevice: audio.DeviceType | undefined = undefined;
  @State isAudioSessionActivate: boolean = false;
  @State isAudioRenderSet: boolean = true;

  private initAudioSessionManager() {
    this.audioManager = audio.getAudioManager();
    this.audioSessionManager = this.audioManager.getSessionManager();
    this.activateAudioSession();
    this.onCurrentOutputDeviceChanged();
    return this.audioSessionManager;
  }

  private activateAudioSession() {
    let strategy: audio.AudioSessionStrategy = {
      concurrencyMode: audio.AudioConcurrencyMode.CONCURRENCY_MIX_WITH_OTHERS
    };
    this.audioSessionManager.setAudioSessionScene(audio.AudioSessionScene.AUDIO_SESSION_SCENE_MEDIA);

    this.audioSessionManager.activateAudioSession(strategy).then(() => {
      console.info('activateAudioSession SUCCESS');
      this.isAudioSessionActivate = true;
    })
      .catch((err: BusinessError) => {
        console.error(`ERROR: ${err}`);
      });
  }

  private deactivateAudioSession() {
    this.audioSessionManager.deactivateAudioSession().then(() => {
      console.info('deactivateAudioSession SUCCESS');
      this.isAudioSessionActivate = false;
    }).catch((err: BusinessError) => {
      console.error(`ERROR: ${err}`);
    });
  }

  private onCurrentOutputDeviceChanged() {
    let currentOutputDeviceChangedCallback =
      (currentOutputDeviceChangedEvent: audio.CurrentOutputDeviceChangedEvent) => {
        this.currentDefaultOutputDevice = this.audioSessionManager.getDefaultOutputDevice();
        console.info(`reason of audioSessionStateChanged: ${currentOutputDeviceChangedEvent.changeReason} `);
      };
    this.audioSessionManager.on('currentOutputDeviceChanged', currentOutputDeviceChangedCallback);
  }

  private translateDeviceType(type: audio.DeviceType): string {
    switch (type) {
      case audio.DeviceType.EARPIECE:
        return '听筒';
      case audio.DeviceType.SPEAKER:
        return '扬声器';
      case audio.DeviceType.WIRED_HEADSET:
        return '有线耳机带麦克风';
      case audio.DeviceType.WIRED_HEADPHONES:
        return '有线耳机无麦克风';
      case audio.DeviceType.BLUETOOTH_SCO:
        return '蓝牙设备SCO连接';
      case audio.DeviceType.BLUETOOTH_A2DP:
        return '蓝牙设备A2DP连接';
      case audio.DeviceType.USB_HEADSET:
        return 'USB耳机带麦克风';
      case audio.DeviceType.DEFAULT:
        return '默认设备类型';
      default:
        return '未知设备';
    }
  }

  async selectCastDevice() {
    let context = this.getUIContext().getHostContext();

    this.avCastPicker = new avSession.AVCastPickerHelper(context!);

    const avCastPickerOptions: avSession.AVCastPickerOptions = {
      sessionType: 'voice_call',
    };

    this.avCastPicker.select(avCastPickerOptions).then(() => {
      console.info('select successfully');
    }).catch((err: BusinessError) => {
      console.error(`AVCastPicker.select failed with err: ${err.code}, ${err.message}`);
    });
  }

  build() {
    NavDestination() {
      Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.SpaceBetween }) {
        this.getDevices();
        this.devicesList();
        this.bottomAVCastPicker();
      }
      .width('100%')
      .height('100%')
    }
    .size({
      width: $r('app.string.full_width'),
      height: $r('app.string.full_height')
    })
    .onWillAppear(async () => {
      await this.audioCapabilityManager.init();
      this.audioCapabilityManager.getDevices();
      this.isAudioSessionActivate = this.audioSessionManager.isAudioSessionActivated();
      this.audioSessionManager.on('audioSessionDeactivated', () => {
        this.isAudioSessionActivate = false;
      });
    })
    .onWillDisappear(async () => {
      await this.audioCapabilityManager.stopRenderer();
      this.callingEnable = true;

      this.audioCapabilityManager.cancelObserverDevices();
      await this.audioCapabilityManager.destroySession();
      this.audioSessionManager.off('audioSessionDeactivated');
    })
    .backgroundColor($r('app.color.default_window_background'))
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
  }

  @Builder
  bottomAVCastPicker() {
    Row() {
      Button() {
        Image($r('app.media.phone_fill'))
          .size({
            width: $r('app.float.default_button_image_width'),
            height: $r('app.float.default_button_image_height')
          });
      }
      .backgroundColor(this.callingEnable ? $r('app.color.default_calling_color') :
        $r('app.color.default_cancel_color'))
      .size({
        width: $r('app.float.default_button_width'),
        height: $r('app.float.default_button_height')
      })
      .type(ButtonType.Circle)
      .margin({
        bottom: $r('app.float.default_button_margin_bottom'),
        left: $r('app.float.default_button_margin_space')
      })
      .enabled(this.callingEnable)
      .onClick(async () => {
        await this.audioCapabilityManager.audioRenderer?.setDefaultOutputDevice(audio.DeviceType.SPEAKER);
        await this.audioCapabilityManager.startRenderer();
        await this.audioCapabilityManager.observerDevices();
        this.callingEnable = false;
      });

      Button() {
        Image($r('app.media.xmark'))
          .size({
            width: $r('app.float.default_button_image_width'),
            height: $r('app.float.default_button_image_height')
          });
      }
      .backgroundColor(this.callingEnable ? $r('app.color.default_cancel_color') :
        $r('app.color.default_calling_color'))
      .size({
        width: $r('app.float.default_button_width'),
        height: $r('app.float.default_button_height')
      })
      .type(ButtonType.Circle)
      .margin({ bottom: $r('app.float.default_button_margin_bottom') })
      .enabled(!this.callingEnable)
      .onClick(async () => {
        await this.audioCapabilityManager.stopRenderer();
        this.callingEnable = true;
      });

      Button('Picker接口')
        .onClick(() => {
          this.selectCastDevice();
        })
        .visibility(this.callingEnable ? Visibility.Hidden : Visibility.Visible)
        .size({
          width: $r('app.float.default_button_width'),
          height: $r('app.float.default_button_height')
        })
        .type(ButtonType.Circle)
        .margin({
          bottom: $r('app.float.default_button_margin_bottom')
        })

      Button() {
        AVCastPicker({
          normalColor: this.avCastPickerColor,
          activeColor: this.avCastPickerColor,
          pickerStyle: AVCastPickerStyle.STYLE_PANEL,
          onStateChange: (state: AVCastPickerState) => {
            console.info(`change avcastpicker: ${state}`);
          }
        })
          .size({
            width: $r('app.float.default_button_AVCastPicker_width'),
            height: $r('app.float.default_button_AVCastPicker_height')
          });
      }
      .visibility(this.callingEnable ? Visibility.Hidden : Visibility.Visible)
      .size({
        width: $r('app.float.default_button_width'),
        height: $r('app.float.default_button_height')
      })
      .type(ButtonType.Circle)
      .margin({
        bottom: $r('app.float.default_button_margin_bottom'),
        right: $r('app.float.default_button_margin_space')
      })
    }
    .size({
      width: $r('app.string.full_width'),
      height: '10%'
    })
    .justifyContent(FlexAlign.SpaceBetween)
    .alignItems(VerticalAlign.Bottom)
  }

  @Builder
  devicesList() {
    Column() {

      if (this.audioCapabilityManager.preferOutputDevice) { //获取最高优先级输出设备
        Text('preferOutputDevice' +
        this.translateDeviceType(this.audioCapabilityManager!.preferOutputDevice![0].deviceType))
      }
      Text(this.isAudioSessionActivate ? 'AudioSession已激活' : 'AudioSession已停用');
      if (!this.isAudioRenderSet) {
        Text('应用DefaultOutputDevice' +
        this.translateDeviceType(this.currentDefaultOutputDevice))
      }
      Row() {
        Button(this.isAudioRenderSet ? '使用audioRender中' : '使用audioSession中')
          .onClick(() => {
            this.isAudioRenderSet = !this.isAudioRenderSet;
          })
      }

      if (this.audioCapabilityManager?.deviceDesc &&
        this.audioCapabilityManager.deviceDesc.length > 0) {
        ForEach(this.audioCapabilityManager.deviceDesc,
          (item: audio.AudioDeviceDescriptor) => {
            Button('setDefaultOutputDevice' + this.translateDeviceType(item.deviceType))
              .onClick(() => {
                const targetDeviceManager = this.isAudioRenderSet ?
                  this.audioCapabilityManager.audioRenderer : this.audioSessionManager;

                if (item.deviceType != audio.DeviceType.EARPIECE &&
                  item.deviceType != audio.DeviceType.SPEAKER &&
                  item.deviceType != audio.DeviceType.DEFAULT) {
                  return;
                }

                targetDeviceManager?.setDefaultOutputDevice(item.deviceType)
                  .then(() => {
                    this.currentDefaultOutputDevice = this.audioSessionManager.getDefaultOutputDevice();
                    console.info(`SetDefaultOutputDevice Success! DeviceType: ${this.translateDeviceType(this.currentDefaultOutputDevice)}`);
                  })
                  .catch((err: BusinessError) => {
                    console.error(`SetDefaultOutputDevice Fail: ${err}`);
                  });
              })
              .width('90%')
              .padding(10)
              .backgroundColor(Color.Blue)
              .borderRadius(8)
              .margin({ top: 6, bottom: 6 });
          });
        Button('setDefaultOutputDevice' + this.translateDeviceType(audio.DeviceType.DEFAULT))
          .onClick(() => {
            const targetDeviceManager = this.isAudioRenderSet ?
              this.audioCapabilityManager.audioRenderer : this.audioSessionManager;
            targetDeviceManager?.setDefaultOutputDevice(audio.DeviceType.DEFAULT)
              .then(() => {
                this.currentDefaultOutputDevice = this.audioSessionManager.getDefaultOutputDevice();
                console.info(`SetDefaultOutputDevice Success! DeviceType: ${this.translateDeviceType(this.currentDefaultOutputDevice)}`);
              })
              .catch((err: BusinessError) => {
                console.error(`SetDefaultOutputDevice Fail: ${err}`);
              });
          })
          .width('90%')
          .padding(10)
          .backgroundColor(Color.Blue)
          .borderRadius(8)
          .margin({ top: 6, bottom: 6 });

      } else {
        Text('未检测到音频设备')
          .fontSize(16)
          .fontColor(Color.Gray);
      }
      Row() {
        Button(`强选扬声器`)
          .onClick(() => {
            this.audioCapabilityManager!.audioRoutingManager!
              .setCommunicationDevice(audio.CommunicationDeviceType.SPEAKER,
                true, (err: BusinessError) => {
                  if (err) {
                    console.error(`Failed to set the active status of the device. ${err}`);
                    return;
                  }
                  console.info('Callback invoked to indicate that the device is set to the active status.');
                });
          })
      }
    }
    .width('100%')
  }

  @Builder
  getDevices() {
    Column() {
      Button('获取可用音频设备')
        .onClick(async () => {
          this.audioCapabilityManager.getDevices();
        })
        .width('50%')
        .padding(8)
        .backgroundColor(Color.Blue)
        .borderRadius(8)
    }
    .alignItems(HorizontalAlign.Center) // 水平居中对齐
    .width('100%')
  }
}
```

**Q：使用AVCastPicker组件是否需要接入AVSession？**

**A：****建议接入AVSession**，通话类应用参考[通话设备切换组件](../harmonyos-guides/using-switch-call-devices.md)，媒体类应用参考[AVCastPicker投播组件](../harmonyos-guides/distributed-playback-guide.md)，两类场景均需创建对应类型的AVSession，并选择对应的AVSessionType，通话类应用选择'voice\_call'和'video\_call'类型，媒体类应用选择'audio'或'video'类型。

若使用Class (AVCastPickerHelper)的[select](../harmonyos-references/arkts-apis-avsession-avcastpickerhelper.md#select14)接口拉起AVCastPicker设备选择界面进行手动选择，也需创建对应类型的AVSession，且在[options](../harmonyos-references/arkts-apis-avsession-i.md#avcastpickeroptions14)参数内的sessionType与创建AVSession对应的AVSessionType相同。

若**不接入AVSession**，直接使用AVCastPicker进行设备切换，也可切换音频输出设备，但仅能切换本机音频（不区分扬声器和听筒）和非投播外设，参考[不接入AVSession使用AVCastPicker组件切换音频输出设备](../architecture-guides/avplayer_audio-0000002293630521.md)。注意，此时AVCastPicker组件需使用customPicker，否则不显示默认组件。

**Q：创建'audio'或'video'类型的AVSession并接入AVCastPicker组件能不能选择听筒扬声器设备切换？**

**A：**针对本机音频输出切换，仅[通话设备切换组件](../harmonyos-guides/using-switch-call-devices.md)，即创建'voice\_call'和'video\_call'类型的AVSession并接入AVCastPicker组件时，可以切换本机听筒、扬声器输出。创建'audio'或'video'类型的AVSession并接入AVCastPicker组件仅可选择本机音频输出，无法区分听筒、扬声器。

**Q：音频文件非PCM格式，无法使用AudioRenderer播放，但又希望使用Interface(AudioRenderer)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiorenderer.md#setdefaultoutputdevice12)进行音频路由切换怎么办？**

**A：**使用Interface(AudioSessionManager)中的[setDefaultOutputDevice](../harmonyos-references/arkts-apis-audio-audiosessionmanager.md#setdefaultoutputdevice20)进行音频路由切换，不受AudioRenderer播放的限制。也可以参考[音频转码转换格式](../architecture-guides/socialcontact-v1_2-ts_23-0000002371749653.md)，将原音频解码为PCM数据使用AudioRenderer播放。

注：AudioRenderer也可以播放由PCM直接封装的WAV格式文件。

**Q：如何在H5页面中播放音频，并且实现扬声器听筒切换？**

**A：**使用AudioRenderer播放音频，详情可以参考AudioRenderer[开发步骤和注意事项](../harmonyos-guides/using-audiorenderer-for-playback.md#开发步骤及注意事项)以及[完整示例代码](../harmonyos-guides/using-audiorenderer-for-playback.md#完整示例)。

* 调用setDefaultOutputDevice()方法进行听筒和扬声器的切换。

  参考示例代码如下：

  ```ts
  class OutputDeviceChange {
    // 扬声器播放
    async changeToSpeaker() {
      audioRenderer.setDefaultOutputDevice(audio.DeviceType.SPEAKER).then(() => {
        console.info('setDefaultOutputDevice to SPEAKER Success!');
      }).catch((err: BusinessError) => {
        console.error(`setDefaultOutputDevice Fail: ${err}`);
      });
    }
    // 听筒播放
    async changeToEarpiece() {
      audioRenderer.setDefaultOutputDevice(audio.DeviceType.EARPIECE).then(() => {
        console.info('setDefaultOutputDevice to EARPIECE Success!');
      }).catch((err: BusinessError) => {
        console.error(`setDefaultOutputDevice Fail: ${err}`);
      });
    }
    // AudioRenderer播放音频
    async startRenderer() {
      await audioRenderer.start();
    }
  }
  ```

* 使用javaScriptProxy()接口在前端页面调用应用侧函数，详情可以参考[如何建立应用侧与h5侧的交互通道](../harmonyos-guides/web-in-page-app-function-invoking.md#如何建立应用侧与h5侧的交互通道)。

完整示例代码参考如下：

```screen
import { audio } from '@kit.AudioKit';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { webview } from '@kit.ArkWeb';

// 设置AudioRenderer参数
let audioRenderer: audio.AudioRenderer;
let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_8000, // 采样率。
  channels: audio.AudioChannel.CHANNEL_1, // 通道。
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE, // 采样格式。
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW // 编码格式。
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_VOICE_COMMUNICATION, // 音频流使用类型：音乐。根据业务场景配置，参考StreamUsage。
  rendererFlags: 0 // 音频渲染器标志。
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};

class OutputDeviceChange {
  // 扬声器播放
  async changeToSpeaker() {
    audioRenderer.setDefaultOutputDevice(audio.DeviceType.SPEAKER).then(() => {
      console.info('setDefaultOutputDevice to SPEAKER Success!');
    }).catch((err: BusinessError) => {
      console.error(`setDefaultOutputDevice Fail: ${err}`);
    });
  }
  // 听筒播放
  async changeToEarpiece() {
    audioRenderer.setDefaultOutputDevice(audio.DeviceType.EARPIECE).then(() => {
      console.info('setDefaultOutputDevice to EARPIECE Success!');
    }).catch((err: BusinessError) => {
      console.error(`setDefaultOutputDevice Fail: ${err}`);
    });
  }
  // AudioRenderer播放音频
  async startRenderer() {
    await audioRenderer.start();
  }
}

@Entry
@Component
struct PlayPcmDataDemo {
  //申明需要注册的对象
  @State testObj: OutputDeviceChange = new OutputDeviceChange();
  webviewController: webview.WebviewController = new webview.WebviewController();
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  audioData: Uint8Array = generateTestPCM(); // 测试PCM数据，按需替换为其他音频数据源
  writeOffset = 0;

  async aboutToAppear(): Promise<void> {
    audioRenderer = await audio.createAudioRenderer(audioRendererOptions);
    await this.init(); //初始化
  }

  async aboutToDisappear(): Promise<void> {
    await audioRenderer.release();
    this.stopAndFlush();
    try {
      this.webviewController.deleteJavaScriptRegister('testObjName');
    } catch (error) {
      console.error(`ErrorCode:${(error as BusinessError).code},Message:${(error as BusinessError).message}`);
    }
  }

  build() {
    Column() {
      // web组件加载本地html页面
      Web({ src: $rawfile('SetOutputDevice.html'), controller: this.webviewController })
        .geolocationAccess(false)
        .fileAccess(false)
        // 将对象注入web
        .javaScriptProxy({
          object: this.testObj,
          name: 'testObjName',
          methodList: ["startRenderer", "changeToEarpiece", "changeToSpeaker"],
          controller: this.webviewController,
        })
        .javaScriptAccess(true);
    };
  }

  async init() {
    audioRenderer.on('writeData', (buffer: ArrayBuffer) => {
      if (!this.audioData) {
        return audio.AudioDataCallbackResult.INVALID;
      }
      let bufferView = new Uint8Array(buffer);
      let writeLen = Math.min(buffer.byteLength, this.audioData.byteLength - this.writeOffset);
      if (writeLen <= 0) {
        this.writeOffset = 0;
        console.info('Play Done');
        return audio.AudioDataCallbackResult.INVALID;
      }
      bufferView.set(this.audioData.slice(this.writeOffset, this.writeOffset + writeLen));
      this.writeOffset += writeLen;
      return audio.AudioDataCallbackResult.VALID;
    });
  }

  async stopAndFlush() {
    console.info('renderer status' + audioRenderer.state);
    audioRenderer.stop().then(() => {
      console.error('Renderer stop ok.');
    }).catch((err: BusinessError) => {
      console.error('Renderer stop failed. ', err);
    })
    ;
    audioRenderer.flush().then(() => {
      console.error('Renderer flush ok.');
    }).catch((err: BusinessError) => {
      console.error('renderer flush err. ' + err);
    });
    this.writeOffset = 0;
  }
}

function generateTestPCM(): Uint8Array {
  const sampleRate = 8000;
  const noteDuration = 0.5;
  const amplitude = 0.35;

  const freqMap: Record<number, number> = {
    1: 523.25, // C5
    2: 587.33, // D5
    3: 659.25, // E5
    4: 698.46, // F5
    5: 783.99, // G5
    6: 880.00  // A5
  };

  const melody = [
    1, 1, 5, 5, 6, 6, 5, 0,
    4, 4, 3, 3, 2, 2, 1, 0,
    5, 5, 4, 4, 3, 3, 2, 0
  ];

  const samplesPerNote = Math.floor(sampleRate * noteDuration); // 4000
  const totalSamples = samplesPerNote * melody.length; // 96,000
  const buffer = new ArrayBuffer(totalSamples * 2); // 192,000 bytes
  const view = new DataView(buffer);

  let idx = 0;
  for (const note of melody) {
    const freq = note ? freqMap[note] : 0;
    for (let i = 0; i < samplesPerNote; i++) {
      const t = i / sampleRate;
      const wave = freq ? amplitude * Math.sin(2 * Math.PI * freq * t) : 0;
      const sample = Math.round(wave * 32767);
      const clamped = Math.max(-32768, Math.min(32767, sample));
      view.setInt16(idx * 2, clamped, true);
      idx++;
    }
  }
  return new Uint8Array(buffer);
}
```

html页面参考如下：

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<body>
<div align="center">
<button type="button" onclick="audioPlay()" style="width: 450px; height: 120px;font-size: 50px;">Play</button>
<p id="demo"></p>
<script>
    function audioPlay() {
        let str = testObjName.startRenderer();
        document.getElementById("demo").innerHTML = str;
    }
</script>

<button type="button" onclick="changeToEarpiece()" style="width: 450px; height: 120px;font-size: 50px;">ChangeEarpiece</button>
<p id="demo1"></p>
<script>
    function changeToEarpiece() {
        let str = testObjName.changeToEarpiece();
        document.getElementById("demo1").innerHTML = str;
    }
</script>

<button type="button" onclick="changeToSpeaker()" style="width: 450px; height: 120px;font-size: 50px;">ChangeSpeaker</button>
<p id="demo2"></p>
<script>
    function changeToSpeaker() {
        let str = testObjName.changeToSpeaker();
        document.getElementById("demo2").innerHTML = str;
    }
</script>
</div>
</body>
</html>
```
