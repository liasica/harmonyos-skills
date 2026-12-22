---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/core-speech-kit-faq-0004
title: 文本转语音引擎播报与回调常见问题
breadcrumb: FAQ > AI功能开发 > 机器学习 > 基础语音（Core Speech） > 常见问题 > 文本转语音引擎播报与回调常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:28+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:bea75c3a113e73d4cf1568f415eaf95f2205126e0104e10dd5b1d88f911f5295
---

**Q：问题步骤如下：**

1. 启动程序进入App的主页。点击播报按钮，文本转语音（textToSpeech，以下简称：tts）实例开始播报。
2. 点击进入详情页面按钮，详情页面的tts实例开始播报。
3. 在详情页面点击返回到主页按钮，详情页面的tts实例在aboutToDisappear()方法中被释放。
4. 返回到主页后再次点击主页的播报按钮，主页的tts实例监听器回调错误信息，日志显示引擎未初始化的异常（1002300007）。

两个页面使用的是不同的tts实例对象，为什么详情页面的tts实例释放后会影响到主页tts实例的播报？引擎初始化代码如下：

```ts
private async init() {
    const extraParams: Record<string, Object> = {
        "style": 'interaction-broadcast',
        "locate": 'CN',
        // 可选，设置引擎名称
        "name": 'EngineName'
    };
    const params: textToSpeech.CreateEngineParams = {
        language: 'zh-CN',
        online: 1,
        person: 0,
        extraParams: extraParams
    };
    this._ttsEngine = await textToSpeech.createEngine(params);
    this.registerListener(
        () => { this._listener?.onStart?.(); },
        () => { this._listener?.onStop?.(); },
        () => { this._listener?.onCompleted?.(); },
        (code, message) => { this._listener?.onError?.(code, message); }
    );
}
```

释放引擎代码如下：

```ts
release() {
    // 释放资源
    this.unregisterListener();
    this._ttsEngine?.shutdown();
    this._ttsEngine = null;
}
```

**A**：该问题是两个页面引擎名称相同导致的，可以在引擎参数的name属性中使用UUID，或是其他命名方式，只需保证引擎名称不重复即可，此时第二个页面使用this.textToSpeech.release()就会只释放当前页面的引擎资源且不影响第一个页面。创建引擎参数修改参考如下：

```ts
// 初始化引擎
  async init() {
    // 1. 生成唯一 UUID，确保每个页面的引擎名称不重复
    let uuid = util.generateRandomUUID(true);

    const extraParams: Record<string, Object> = {
      "style": 'interaction-broadcast',
      "locate": 'CN',
      // 【关键点】设置唯一的引擎名称，避免多实例冲突
      "name": `Engine-${this._pageName}-${uuid}`
    };

    const params: textToSpeech.CreateEngineParams = {
      language: 'zh-CN',
      online: 1,
      person: 0,
      extraParams: extraParams
    };

    try {
      // 创建引擎
      this._ttsEngine = await textToSpeech.createEngine(params);
      console.info(`[${this._pageName}] TTS 引擎初始化成功, Name: ${extraParams.name}`);
    } catch (err) {
      let error = err as BusinessError;
      console.error(`[${this._pageName}] TTS 初始化失败: ${error.code}, ${error.message}`);
    }
  }
```

完整示例参考如下：

```ts
import { textToSpeech } from '@kit.CoreSpeechKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { util } from '@kit.ArkTS'; // 用于生成UUID

class TtsWrapper {
  private _ttsEngine: textToSpeech.TextToSpeechEngine | null = null;
  private _pageName: string = '';

  constructor(pageName: string) {
    this._pageName = pageName;
  }

  // 初始化引擎
  async init() {
    // 1. 生成唯一 UUID，确保每个页面的引擎名称不重复
    let uuid = util.generateRandomUUID(true);

    const extraParams: Record<string, Object> = {
      "style": 'interaction-broadcast',
      "locate": 'CN',
      // 【关键点】设置唯一的引擎名称，避免多实例冲突
      "name": `Engine-${this._pageName}-${uuid}`
    };

    const params: textToSpeech.CreateEngineParams = {
      language: 'zh-CN',
      online: 1,
      person: 0,
      extraParams: extraParams
    };

    try {
      // 创建引擎
      this._ttsEngine = await textToSpeech.createEngine(params);
      console.info(`[${this._pageName}] TTS 引擎初始化成功, Name: ${extraParams.name}`);
    } catch (err) {
      let error = err as BusinessError;
      console.error(`[${this._pageName}] TTS 初始化失败: ${error.code}, ${error.message}`);
    }
  }

  // 播报文本
  speak(text: string, ctx: UIContext) {
    if (!this._ttsEngine) {
      console.error(`[${this._pageName}] 引擎为空`);
      return;
    }

    let speakParams: textToSpeech.SpeakParams = {
      requestId: util.generateRandomUUID(true),
      extraParams: {
        "speed": 1.0,
        "volume": 1.0,
        "pitch": 1.0,
        "audioType": 1
      }
    };

    this._ttsEngine.speak(text, speakParams);
    try {
      ctx.getPromptAction().showToast({ message: `[${this._pageName}] 正在播报...` });
    } catch (error) {
      console.error(`显示提示失败: ${error.code}, ${error.message}`);
    }
  }

  // 释放资源
  release() {
    if (this._ttsEngine) {
      this._ttsEngine.shutdown();
      this._ttsEngine = null;
      console.info(`[${this._pageName}] TTS 引擎已释放`);
    }
  }
}

@Entry
@Component
struct Index {
  // 路由栈
  @Provide('pageInfos') pageInfos: NavPathStack = new NavPathStack();

  // 主页面的 TTS 实例
  private homeTts: TtsWrapper = new TtsWrapper('HomePage');

  async aboutToAppear() {
    // 初始化主页 TTS
    await this.homeTts.init();
  }

  @Builder
  PageMap(name: string) {
    if (name === 'DetailPage') {
      DetailComponent();
    }
  }

  build() {
    Navigation(this.pageInfos) {
      Column({ space: 20 }) {
        Text('TTS 多实例冲突解决演示')
          .fontSize(24)
          .fontWeight(FontWeight.Bold)
          .margin({ top: 20 })

        // 1. 主页播报测试
        Button('1. 主页播报 (Home Speak)')
          .width('80%')
          .onClick(() => {
            this.homeTts.speak('这是主页的语音播报，引擎正常工作。', this.getUIContext());
          })

        // 2. 跳转到详情页
        Button('2. 进入详情页 (Go to Detail)')
          .width('80%')
          .backgroundColor(Color.Orange)
          .onClick(() => {
            this.pageInfos.pushPath({ name: 'DetailPage' });
          })
      }
      .width('100%')
      .height('100%')
    }
    .mode(NavigationMode.Stack)
    .navDestination(this.PageMap)
    .title('Home Page')
  }
}

@Component
struct DetailComponent {
  @Consume('pageInfos') pageInfos: NavPathStack;
  // 详情页的 TTS 实例
  private detailTts: TtsWrapper = new TtsWrapper('DetailPage');

  async aboutToAppear() {
    // 初始化详情页 TTS
    await this.detailTts.init();
  }

  // 【关键】页面销毁时释放资源
  aboutToDisappear() {
    console.info('详情页销毁，释放详情页 TTS 资源');
    this.detailTts.release();
  }

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('详情页面')
          .fontSize(24)
          .fontWeight(FontWeight.Bold)
          .margin({ top: 50 })

        Button('3. 详情页播报 (Detail Speak)')
          .width('80%')
          .onClick(() => {
            this.detailTts.speak('这是详情页的播报。返回后，我将被销毁。', this.getUIContext());
          })

        Button('返回主页 (Back)')
          .width('80%')
          .backgroundColor(Color.Gray)
          .onClick(() => {
            this.pageInfos.pop();
          })
      }
      .width('100%')
      .height('100%')
    }
    .title('Detail Page')
  }
}
```

**Q：使用TTS播报时，soundChannel类型没有合适的类型满足司外快场景，需要播报时不影响导航播报、音乐播放、打电话等？**

**A**：根据不同播报需求，有以下三种替代方案。

短提示音播放。

短提示音（如订单到达提示）改用[SoundPool](../harmonyos-references/js-apis-inner-multimedia-soundpool.md)配合通知通道播放，低延迟且不抢占导航音频通道。

TTS长文本播报。

将soundChannel设置为13（导航类型音频通道），该通道不中断后台音乐，配合queueMode使用可控制播报实时性。

自定义音频渲染。

使用playType设置为0仅合成不播报，在onData回调中获取PCM音频流后自建[AudioRenderer](../harmonyos-references/arkts-apis-audio-audiorenderer.md)，并设置混音焦点模式，由应用自行控制是否申请音频焦点。

完整示例代码如下：

```ts
import { textToSpeech } from '@kit.CoreSpeechKit';
import { audio } from '@kit.AudioKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

export class TtsPlayer {
  private ttsEngine: textToSpeech.TextToSpeechEngine | null = null;
  private audioRenderer: audio.AudioRenderer | null = null;
  private requestId: string = '';
  private readonly TAG: string = 'TtsPlayer';
  private readonly DOMAIN: number = 0xFF00;

  // 初始化TTS引擎和AudioRenderer
  async init(): Promise<void> {
    // 1.创建TTS引擎
    let extraParam: Record<string, Object> = {
      'style': 'interaction-broadcast',
      'locate': 'CN',
      'name': 'OrderTtsEngine'
    };
    let initParamsInfo: textToSpeech.CreateEngineParams = {
      language: 'zh-CN',
      person: 0,
      online: 1,
      extraParams: extraParam
    };
    this.ttsEngine = await textToSpeech.createEngine(initParamsInfo);
    // 2.创建AudioRenderer（用于播放onData回调中的PCM数据）
    await this.createAudioRenderer();
    // 3.设置TTS监听器
    this.ttsEngine.setListener({
      onStart: (requestId: string) => {
        hilog.info(this.DOMAIN, this.TAG, `播报开始, requestId: ${requestId}`);
      },
      onComplete: (requestId: string) => {
        hilog.info(this.DOMAIN, this.TAG, `播报完成, requestId: ${requestId}`);
        // 所有PCM已写入，drain等待播完再stop
        this.audioRenderer?.drain().then(() => {
          this.audioRenderer?.stop();
          hilog.info(this.DOMAIN, this.TAG, 'AudioRenderer已停止，等待下次播报');
        });
      },
      onStop: (requestId: string) => {
        hilog.info(this.DOMAIN, this.TAG, `播报停止, requestId: ${requestId}`);
        this.audioRenderer?.stop();
      },
      onData: (requestId: string, audioData: ArrayBuffer) => {
        hilog.info(this.DOMAIN, this.TAG, `收到音频数据, size: ${audioData.byteLength}`);
        // 核心：将TTS合成的PCM数据写入AudioRenderer播放
        this.audioRenderer?.write(audioData);
      },
      onError: (requestId: string, errCode: number) => {
        hilog.error(this.DOMAIN, this.TAG, `播报错误, requestId: ${requestId}, errCode: ${errCode}`);
        this.audioRenderer?.stop();
      }
    });
  }

  // 创建AudioRenderer
  private async createAudioRenderer(): Promise<void> {
    // TTS合成的PCM格式：22050Hz/单声道/16bit
    // 默认使用22050采样率，如仍变调可尝试24000
    let audioStreamInfo: audio.AudioStreamInfo = {
      samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_22050,
      channels: audio.AudioChannel.CHANNEL_1,
      sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
      encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
    };
    // playType=0时，播放通道由AudioRenderer.usage决定
    // STREAM_USAGE_VOICE_ASSISTANT为语音助手通道（不中断后台音乐）
    let audioRendererInfo: audio.AudioRendererInfo = {
      content: audio.ContentType.CONTENT_TYPE_MUSIC,
      usage: audio.StreamUsage.STREAM_USAGE_VOICE_ASSISTANT,
      rendererFlags: 0
    };
    let audioRendererOptions: audio.AudioRendererOptions = {
      streamInfo: audioStreamInfo,
      rendererInfo: audioRendererInfo
    };
    this.audioRenderer = await audio.createAudioRenderer(audioRendererOptions);
    hilog.info(this.DOMAIN, this.TAG, 'AudioRenderer创建成功');
  }

  // 播报文本（导航通道，不中断后台音乐）
  speak(text: string): void {
    if (!this.ttsEngine) {
      hilog.error(this.DOMAIN, this.TAG, 'TTS引擎未初始化');
      return;
    }
    this.requestId = `tts_${Date.now()}`;
    let extraParam: Record<string, Object> = {
      'queueMode': 0,
      'speed': 1,
      'volume': 2,
      'pitch': 1,
      'languageContext': 'zh-CN',
      'audioType': 'pcm',
      'soundChannel': 13, // playType=0时此参数无效，通道由AudioRenderer.usage控制
      'playType': 0 // 0=仅合成返回PCM音频流，应用通过onData自行播放
    };
    let speakParams: textToSpeech.SpeakParams = {
      requestId: this.requestId,
      extraParams: extraParam
    };
    // 先启动AudioRenderer，再调用TTS speak
    // 确保onData回调触发时AudioRenderer已处于RUNNING状态
    this.audioRenderer?.start().then(() => {
      this.ttsEngine!.speak(text, speakParams);
      hilog.info(this.DOMAIN, this.TAG, `TTS speak已调用, requestId: ${this.requestId}`);
    }).catch((err: Error) => {
      hilog.error(this.DOMAIN, this.TAG, `AudioRenderer启动失败: ${err.message}`);
    });
  }

  // 停止播报
  stop(): void {
    if (this.ttsEngine) {
      this.ttsEngine.stop();
    }
    this.audioRenderer?.stop();
  }

  // 释放引擎和AudioRenderer
  shutdown(): void {
    if (this.audioRenderer) {
      this.audioRenderer.drain().then(() => {
        this.audioRenderer?.stop();
        this.audioRenderer?.release();
        this.audioRenderer = null;
      });
    }
    if (this.ttsEngine) {
      this.ttsEngine.shutdown();
      this.ttsEngine = null;
    }
  }
}
```

```ts
import { media } from '@kit.MediaKit';
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { common } from '@kit.AbilityKit';

export class SoundPoolPlayer {
  private soundPool: media.SoundPool | null = null;
  private soundId: number = -1;
  private streamId: number = 0;
  private readonly TAG: string = 'SoundPoolPlayer';
  private readonly DOMAIN: number = 0xFF00;

  // 初始化SoundPool（音乐通道）
  async init(context: common.UIAbilityContext): Promise<void> {
    // 1.创建SoundPool实例，指定音乐通道
    let audioRendererInfo: audio.AudioRendererInfo = {
      usage: audio.StreamUsage.STREAM_USAGE_MUSIC, // 不抢占导航
      rendererFlags: 0
    };
    this.soundPool = await media.createSoundPool(5, audioRendererInfo);
    // 2.设置加载完成回调（play须在此回调后执行）
    this.soundPool.on('loadComplete', (soundId: number) => {
      this.soundId = soundId;
      hilog.info(this.DOMAIN, this.TAG, `音频加载完成, soundId: ${soundId}`);
    });
    // 3.设置播放完成回调
    this.soundPool.on('playFinished', () => {
      hilog.info(this.DOMAIN, this.TAG, '播放完成');
    });
    // 4.设置错误回调
    this.soundPool.on('error', (error: BusinessError) => {
      hilog.error(this.DOMAIN, this.TAG, `错误码: ${error.code}, 错误信息: ${error.message}`);
    });
    // 5.加载音频资源（从rawfile目录读取）
    let fileDescriptor = await context.resourceManager.getRawFd('order_notify.mp3');
    this.soundId = await this.soundPool.load(
      fileDescriptor.fd,
      fileDescriptor.offset,
      fileDescriptor.length
    );
  }

  // 播放订单提示音
  async play(): Promise<void> {
    if (!this.soundPool || this.soundId === -1) {
      hilog.error(this.DOMAIN, this.TAG, 'SoundPool未初始化或音频未加载');
      return;
    }
    let playParameters: media.PlayParameters = {
      loop: 0, // 不循环
      rate: 1, // 正常速率
      leftVolume: 0.5, // 左声道音量0.0-1.0
      rightVolume: 0.5, // 右声道音量0.0-1.0
      priority: 0 // 优先级
    };
    this.streamId = await this.soundPool.play(this.soundId, playParameters);
  }

  // 释放资源
  async release(): Promise<void> {
    if (this.soundPool) {
      if (this.soundId !== -1) {
        await this.soundPool.unload(this.soundId);
      }
      this.soundPool.off('loadComplete');
      this.soundPool.off('playFinished');
      this.soundPool.off('error');
      await this.soundPool.release();
      this.soundPool = null;
    }
  }
}
```

```ts
import { common } from '@kit.AbilityKit';
import { SoundPoolPlayer } from './SoundPoolPlayer';
import { TtsPlayer } from './TtsPlayer';

@Entry
@Component
struct Index {
  private soundPoolPlayer: SoundPoolPlayer = new SoundPoolPlayer();
  private ttsPlayer: TtsPlayer = new TtsPlayer();

  async aboutToAppear(): Promise<void> {
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    // 初始化SoundPool（音乐通道）
    await this.soundPoolPlayer.init(context);
    // 初始化TTS引擎
    await this.ttsPlayer.init();
  }

  aboutToDisappear(): void {
    // 释放资源，避免内存泄漏
    this.soundPoolPlayer.release();
    this.ttsPlayer.shutdown();
  }

  build() {
    Column({ space: 20 }) {
      Button('播放订单提示音')
        .onClick(() => {
          this.soundPoolPlayer.play();
        })
      Button('TTS播报订单（导航通道）')
        .onClick(() => {
          this.ttsPlayer.speak('您有新的订单，请及时处理');
        })
      Button('停止播报')
        .onClick(() => {
          this.ttsPlayer.stop();
        })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}
```

**Q：文本转语音组件在文字内容未完全播放完成时，会执行onComplete回调。**

**A**：合成或播报结束后，[onComplete](../harmonyos-references/hms-ai-texttospeech.md#oncomplete)监听都会触发，可以确认此时的[CompleteResponse](../harmonyos-references/hms-ai-texttospeech.md#completeresponse)的type值（0：合成结束，1：播报结束）。

**Q：文本转语音引擎在调用speak()方法开始说话时就回调了onComplete，导致回调状态错乱。**

**A**：speak()方法开始会有个合成语音的动作，合成或播报结束后分别回调[onComplete](../harmonyos-references/hms-ai-texttospeech.md#oncomplete)接口，可以根据返回type值（0：合成结束，1：播报结束）的不同进行接下来不同逻辑处理的区分。

**Q：文本转语音怎么实现暂停和继续播报？**

**A**：当需要停止合成及停止播报时，可调用ttsEngine.stop()方法，再次开始使用ttsEngine.speak()方法。若要实现暂停后继续播放，有两种方式：

1. speak()获取的是音频流，根据音频流做对应的估算。
2. 可以参考[Speech Kit](../harmonyos-references/speech-api.md)(场景化语音服务)，该服务提供一套基于[Core Speech Kit](../harmonyos-references/core-speech-api.md)(基础语音服务)的播控UI组件，可满足暂停后继续播放的需求。

**Q：文本转语音如何实现后台播报？**

**A**：文本转语音当前支持后台播报，在[CreateEngineParams](../harmonyos-references/hms-ai-texttospeech.md#createengineparams)参数中的extraParams字段，设置'isBackStage': true时，tts支持后台播报。

**Q：文本转语音时，文本过长时如何顺畅，有序播放？**

**A**：tts是一边播一边合成的，文本过长的情况，可以先分割文本，建议以逗号、句号或者换行符为分隔符，用分割后的文本分次合成。

因为onData模式不能保证数据按序到达，需要对收到的数据，根据数据内容进行排序，然后合成。
