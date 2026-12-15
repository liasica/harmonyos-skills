---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/audiovivid-audiorenderer
title: Audio Vivid播放
breadcrumb: 指南 > 媒体 > AVCodec Kit（音视频编解码服务） > 音视频编解码 > Audio Vivid能力 > Audio Vivid播放
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:48+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:72f0c1abbc66053fc8d722c022fe0858843e3ede608a0a3cc2c59ea4a5e92a61
---

在获取到解码后的Audio Vivid的PCM数据和元数据之后，可以调用OHAudio的相关播放接口，进行Audio Vivid格式音源的渲染播放。详细的API说明请参考[OHAudio API参考](../harmonyos-references/capi-ohaudio.md)。

完整示例请参考[AudioVividDemo](https://gitcode.com/HarmonyOS_Samples/guide-snippets/tree/master/AVCodecKit/AudioVividDemo)。

## 在CMake脚本中链接到动态库

```cmake
target_link_libraries(sample PUBLIC libohaudio.so)
```

## 添加头文件

```
#include <ohaudio/native_audiorenderer.h>
#include <ohaudio/native_audiostreambuilder.h>
```

## 定义相关实例

* 定义渲染上下文结构体，该结构体会在[AudioRenderWrapper类](audiovivid-audiorenderer.md#audiorenderwrapper类)里使用，用于保存渲染器的运行状态。

```
struct AudioRenderContext {
    bool eos = false;
    int32_t errorCode = 0;
    std::atomic<bool> isStarted{false};
};
```

## AudioRenderWrapper类

* 该类封装了OHAudio渲染播放的NDK接口，用于渲染播放Audio Vivid解码输出的PCM数据和元数据，使用该类完成Audio Vivid的渲染播放流程更加简便。具体参考[开发步骤](audiovivid-audiorenderer.md#开发步骤)。

```
class AudioRenderWrapper {
public:
    AudioRenderWrapper() = default;
    ~AudioRenderWrapper();
    int32_t Create(int32_t sampleRate, int32_t channelCount, int64_t channelLayout);
    int32_t Start();
    int32_t Stop();
    int32_t Release();
    void SetPlaybackManager(AudioVividPlaybackManager *playbackManager);

private:
    int32_t SetupCallbacks();
    OH_AudioRenderer *renderer_ = nullptr;
    OH_AudioStreamBuilder *builder_ = nullptr;
    AudioRenderContext context_;
    AudioVividPlaybackManager *playbackManager_ = nullptr;
    int32_t sampleRate_ = AudioConfig::SAMPLE_RATE;
    int32_t channelCount_ = AudioConfig::CHANNEL_COUNT;
    int64_t channelLayout_ = AudioConfig::CHANNEL_LAYOUT;
    static int32_t OnWriteDataWithMetadataCallback(OH_AudioRenderer *renderer, void *userData, void *audioData,
        int32_t audioDataSize, void *metadata, int32_t metadataSize);
    static int32_t OnRenderStreamEventCallback(OH_AudioRenderer *renderer, void *userData, OH_AudioStream_Event event);
    static int32_t OnRenderInterruptEventCallback(
        OH_AudioRenderer *renderer, void *userData, OH_AudioInterrupt_ForceType type, OH_AudioInterrupt_Hint hint);
    static int32_t OnRenderErrorCallback(OH_AudioRenderer *renderer, void *userData, OH_AudioStream_Result error);
};
```

## 开发步骤

开发者可以通过以下几个步骤来实现一个简单的播放功能。

1. 创建构造器并配置音频流参数。

   OHAudio提供OH\_AudioStreamBuilder接口，遵循构造器设计模式，用于构建音频流。在Audio Vivid播放场景下，需要选择OH\_AudioStream\_Type为AUDIOSTREAM\_TYPE\_RENDERER，创建一个渲染播放类型的音频构造器。

   Audio Vivid音源搭配系统空间音频渲染算法，播放效果和体验最佳。系统会根据输出音频流的工作场景（OH\_AudioStream\_Usage），选择使用对应的空间音频渲染效果，当前支持的工作场景包括音乐、电影和有声读物。

   Create()函数实现，该函数创建音频流构造器，设置采样率、声道数、声道布局、采样格式和工作场景，并设置音频流的编码类型为Audio Vivid编码类型（AUDIOSTREAM\_ENCODING\_TYPE\_AUDIOVIVID）。

   ```
   int32_t AudioRenderWrapper::Create(int32_t sampleRate, int32_t channelCount, int64_t channelLayout)
   {
       sampleRate_ = sampleRate;
       channelCount_ = channelCount;
       channelLayout_ = channelLayout;
       int32_t ret = OH_AudioStreamBuilder_Create(&builder_, AUDIOSTREAM_TYPE_RENDERER);
       if (ret != 0 || builder_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Create AudioStreamBuilder failed");
           return -1;
       }
       OH_AudioStreamBuilder_SetLatencyMode(builder_, AUDIOSTREAM_LATENCY_MODE_NORMAL);
       OH_AudioStreamBuilder_SetSamplingRate(builder_, sampleRate_);
       OH_AudioStreamBuilder_SetChannelCount(builder_, channelCount_);
       OH_AudioStreamBuilder_SetSampleFormat(builder_, AUDIOSTREAM_SAMPLE_S24LE);
       OH_AudioStreamBuilder_SetRendererInfo(builder_, AUDIOSTREAM_USAGE_MUSIC);
       OH_AudioStreamBuilder_SetChannelLayout(builder_, static_cast<OH_AudioChannelLayout>(channelLayout_));
       OH_AudioStreamBuilder_SetEncodingType(builder_, AUDIOSTREAM_ENCODING_TYPE_AUDIOVIVID);
       ret = SetupCallbacks();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("SetupCallbacks failed");
           return ret;
       }
       ret = OH_AudioStreamBuilder_GenerateRenderer(builder_, &renderer_);
       if (ret != 0 || renderer_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("GenerateRenderer failed");
           return -1;
       }
       return 0;
   }
   ```

   声道布局只考虑声床；未获取到声道布局时，可以传入CH\_LAYOUT\_UNKNOWN使用默认声道布局。文件模式下播放管理器按此方式创建渲染器。

   ```
   // 渲染声道布局只考虑声床，未获取到时使用默认声道布局
   int64_t renderChannelLayout = sampleInfo.audioChannelLayout;
   if (renderChannelLayout == 0) {
       renderChannelLayout = OH_AudioChannelLayout::CH_LAYOUT_UNKNOWN;
   }
   ret = renderer_.Create(sampleInfo.audioSampleRate, sampleInfo.audioChannelCount, renderChannelLayout);
   ```
2. 设置音频回调函数。

   OHAudio使用回调模式进行音频流数据的写入，以及各种音频事件的上报，应用可以按需选择需要监听的音频事件。

   为了避免不可预期的行为，在设置音频回调函数时，请确认OH\_AudioRenderer\_Callbacks的每一个回调都被自定义的回调方法或空指针初始化。

   对于Audio Vivid播放场景，需要另外使用OH\_AudioRenderer\_WriteDataWithMetadataCallback进行PCM和元数据写入。

   SetupCallbacks()函数实现，该函数注册音频流事件、中断事件、异常事件回调，并注册同时写入PCM数据和元数据的回调。

   ```
   int32_t AudioRenderWrapper::SetupCallbacks()
   {
       OH_AudioRenderer_Callbacks callbacks;
       callbacks.OH_AudioRenderer_OnWriteData = nullptr;
       callbacks.OH_AudioRenderer_OnStreamEvent = OnRenderStreamEventCallback;
       callbacks.OH_AudioRenderer_OnInterruptEvent = OnRenderInterruptEventCallback;
       callbacks.OH_AudioRenderer_OnError = OnRenderErrorCallback;
       int32_t ret = OH_AudioStreamBuilder_SetRendererCallback(builder_, callbacks, this);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("SetRendererCallback failed");
           return -1;
       }
       OH_AudioRenderer_WriteDataWithMetadataCallback metadataCallback = OnWriteDataWithMetadataCallback;
       ret = OH_AudioStreamBuilder_SetWriteDataWithMetadataCallback(builder_, metadataCallback, this);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("SetWriteDataWithMetadataCallback failed");
           return -1;
       }
       return 0;
   }
   ```

   OnWriteDataWithMetadataCallback()回调函数实现。该回调从播放管理器获取解码后的PCM数据和元数据并写入回调提供的buffer，拷贝长度不能超过回调提供的buffer大小，数据不足时补静音。

   ```
   int32_t AudioRenderWrapper::OnWriteDataWithMetadataCallback(OH_AudioRenderer *renderer, void *userData, void *audioData,
       int32_t audioDataSize, void *metadata, int32_t metadataSize)
   {
       (void)renderer;
       AudioRenderWrapper *wrapper = static_cast<AudioRenderWrapper *>(userData);
       if (wrapper->playbackManager_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("PlaybackManager not set, cannot pull data");
           memset(audioData, 0, audioDataSize);
           if (metadata && metadataSize > 0) {
               memset(metadata, 0, metadataSize);
           }
           return 0;
       }
       uint8_t *pcmData = nullptr;
       int32_t pcmSize = 0;
       uint8_t *metadataData = nullptr;
       int32_t metadataSizeOut = 0;
       int32_t ret =
           wrapper->playbackManager_->GetDecodedDataToRender(&pcmData, &pcmSize, &metadataData, &metadataSizeOut);
       if (ret == 0 && pcmData != nullptr) {
           // 拷贝长度不能超过回调提供的buffer大小，防止越界
           int32_t pcmCopySize = pcmSize < audioDataSize ? pcmSize : audioDataSize;
           memcpy(audioData, pcmData, pcmCopySize);
           if (pcmCopySize < audioDataSize) {
               memset((uint8_t *)audioData + pcmCopySize, 0, audioDataSize - pcmCopySize);
           }
           if (metadata && metadataSize > 0 && metadataData != nullptr) {
               int32_t metaCopySize = metadataSizeOut < metadataSize ? metadataSizeOut : metadataSize;
               memcpy(metadata, metadataData, metaCopySize);
               if (metaCopySize < metadataSize) {
                   memset((uint8_t *)metadata + metaCopySize, 0, metadataSize - metaCopySize);
               }
           }
           if (pcmData) {
               delete[] pcmData;
               pcmData = nullptr;
           }
           if (metadataData) {
               delete[] metadataData;
               metadataData = nullptr;
           }
       } else {
           memset(audioData, 0, audioDataSize);
           if (metadata && metadataSize > 0) {
               memset(metadata, 0, metadataSize);
           }
       }
       return 0;
   }
   ```
3. 使用配置好的构造器，构造播放音频流。

   构造播放音频流在Create()函数中通过OH\_AudioStreamBuilder\_GenerateRenderer完成。播放管理器初始化时创建渲染器，并通过SetPlaybackManager()设置回调数据的来源。

   ```
   ret = renderer_.Create(SAMPLE_RATE, PCM_CHANNEL_COUNT, CHANNEL_LAYOUT);
   if (ret != 0) {
       AVCODEC_SAMPLE_LOGE("Failed to create renderer");
       return -1;
   }
   renderer_.SetPlaybackManager(this);
   ```
4. 使用音频流。

   可以使用以下接口，实现对音频流的控制，完成开始播放、暂停播放、停止播放、清除缓存等基本操作。

   Start()函数实现，该函数调用OH\_AudioRenderer\_Start开始播放。

   ```
   int32_t AudioRenderWrapper::Start()
   {
       if (renderer_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Renderer is null");
           return -1;
       }
       int32_t ret = OH_AudioRenderer_Start(renderer_);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Start renderer failed, ret: %{public}d", ret);
           return -1;
       }
       context_.isStarted.store(true);
       context_.eos = false;
       AVCODEC_SAMPLE_LOGI("AudioRenderWrapper started");
       return 0;
   }
   ```

   Stop()函数实现，该函数调用OH\_AudioRenderer\_Stop停止播放。

   ```
   int32_t AudioRenderWrapper::Stop()
   {
       if (renderer_ == nullptr) {
           return -1;
       }
       context_.eos = true;
       context_.isStarted.store(false);
       int32_t ret = OH_AudioRenderer_Stop(renderer_);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Stop renderer failed, ret: %{public}d", ret);
           return -1;
       }
       AVCODEC_SAMPLE_LOGI("AudioRenderWrapper stopped");
       return 0;
   }
   ```

   在不再使用该条音频流时，可以释放播放实例，以便更好地管理内存。

   | 接口 | 说明 |
   | --- | --- |
   | OH\_AudioRenderer\_Start | 开始播放 |
   | OH\_AudioRenderer\_Pause | 暂停播放 |
   | OH\_AudioRenderer\_Stop | 停止播放 |
   | OH\_AudioRenderer\_Flush | 释放缓存数据 |
   | OH\_AudioRenderer\_Release | 释放播放实例 |
5. 释放播放实例和构造器。

   当播放实例和构造器不再使用时，需要释放相关资源。Release()函数实现，该函数释放播放实例和构造器。

   ```
   int32_t AudioRenderWrapper::Release()
   {
       if (renderer_ != nullptr) {
           OH_AudioRenderer_Release(renderer_);
           renderer_ = nullptr;
       }
       if (builder_ != nullptr) {
           OH_AudioStreamBuilder_Destroy(builder_);
           builder_ = nullptr;
       }
       context_.eos = false;
       context_.errorCode = 0;
       context_.isStarted.store(false);
       return 0;
   }
   ```
