---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/audiovivid-avdemuxer
title: Audio Vivid解封装
breadcrumb: 指南 > 媒体 > AVCodec Kit（音视频编解码服务） > 音视频编解码 > Audio Vivid能力 > Audio Vivid解封装
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:48+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:2857e8e11a7c7119f29ebe9fd7b1aa092d0cc9f9bb082fc69877db2f5726bf16
---

获取到Audio Vivid封装的媒体文件（如mp4、flv）后，先调用解封装相关接口，选中音频轨，读取每一帧Audio Vivid，送入解码器中（可参考[Audio Vivid解码](audiovivid-audiodecoder.md)）。详细的API请参考[AVDemuxer模块](../harmonyos-references/capi-avdemuxer.md)。

完整示例请参考[AudioVividDemo](https://gitcode.com/HarmonyOS_Samples/guide-snippets/tree/master/AVCodecKit/AudioVividDemo)。

## 在CMake脚本中链接到动态库

```cmake
target_link_libraries(sample PUBLIC
libnative_media_codecbase.so libnative_media_core.so
libnative_media_acodec.so libnative_media_avdemuxer.so libnative_media_avsource.so
)
```

## 添加头文件

```
// 解封装头文件
#include "multimedia/player_framework/native_avdemuxer.h"
```

## 定义相关实例

* 定义解封装解码传递信息结构体，该结构体会在[AudioVividDemuxer类](audiovivid-avdemuxer.md#audiovividdemuxer类)里使用，用于保存选中音频轨的采样率、声道数、声道布局以及编解码器特定数据（codec config）等信息，供后续解码器配置使用。

```
// 解封装解码传递信息结构体
struct AudioSampleInfo {
    std::string audioCodecMime = "";
    int32_t audioSampleFormat = 0;
    int32_t audioSampleRate = 0;
    int32_t audioChannelCount = 0;
    int64_t audioChannelLayout = 0;
    std::vector<uint8_t> audioCodecConfig;
};
```

## AudioVividDemuxer类

* 该类封装了Audio Vivid解封装的NDK接口，使用该类完成Audio Vivid音源的解封装流程更加简便。具体参考[开发步骤](audiovivid-avdemuxer.md#开发步骤)。

```
class AudioVividDemuxer {
public:
    AudioVividDemuxer() = default;
    ~AudioVividDemuxer();
    int32_t Create(int32_t fd, int64_t fileSize);
    int32_t SelectAudioTrack();
    int32_t GetTrackId() const
    {
        return trackId_;
    }
    const AudioSampleInfo &GetAudioSampleInfo() const
    {
        return sampleInfo_;
    }
    int32_t ReadSample(OH_AVBuffer *buffer);
    int32_t Release();

private:
    OH_AVSource *source_ = nullptr;
    OH_AVDemuxer *demuxer_ = nullptr;
    AudioSampleInfo sampleInfo_;
    int32_t trackId_ = -1;
};
```

## 开发步骤

1. 获取待解封装文件的fd和文件大小。

   在ArkTS侧使用系统文件选择器选择Audio Vivid音源文件，通过fileIo获取文件描述符fd和文件大小fileSize，并通过NAPI接口传递给C++侧。

   ```ts
   try {
     const documentSelectOptions = new picker.DocumentSelectOptions();
     documentSelectOptions.maxSelectNumber = 1;
     documentSelectOptions.fileSuffixFilters = ['.mp4', '.m4a', '.flv', '.mkv'];
     const documentPicker = new picker.DocumentViewPicker(this.context);
     documentPicker.select(documentSelectOptions).then((result: Array<string>) => {
       if (result.length === 0) {
         hilog.info(DOMAIN, 'testTag', '未选择文件');
         return;
       }
       try {
         const inputFile = fileIo.openSync(result[0], fileIo.OpenMode.READ_ONLY);
         this.fileFd = inputFile.fd;
         const fileSize = fileIo.statSync(inputFile.fd).size;
         hilog.info(DOMAIN, 'testTag', '文件播放: %{public}s, fd: %{public}d, size: %{public}d',
           result[0], this.fileFd, fileSize);
         const s = importliblibentry.startFilePlayback(this.fileFd, fileSize);
         if (s) {
           this.isFilePlaying = true;
           hilog.info(DOMAIN, 'testTag', '文件播放开始');
         } else {
           fileIo.closeSync(this.fileFd);
           this.fileFd = -1;
           hilog.error(DOMAIN, 'testTag', 'startFilePlayback 返回失败');
         }
       } catch (e) {
         hilog.error(DOMAIN, 'testTag', '调用 startFilePlayback 异常: %{public}s', e.message);
         if (this.fileFd >= 0) {
           fileIo.closeSync(this.fileFd);
           this.fileFd = -1;
         }
       }
     }).catch((err: BusinessError) => {
       hilog.error(DOMAIN, 'testTag', '选择文件失败: %{public}s', JSON.stringify(err));
     });
   } catch (e) {
     hilog.error(DOMAIN, 'testTag', '创建文件选择器异常: %{public}s', e.message);
   }
   ```

   C++侧在NAPI接口中获取fd和文件大小，传递给播放管理器的文件模式初始化接口。

   ```
   static napi_value StartFilePlayback(napi_env env, napi_callback_info info)
   {
       size_t argc = 2;
       napi_value args[2] = {nullptr};
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
       int32_t fd = -1;
       int64_t fileSize = 0;
       if (argc >= 1) {
           napi_get_value_int32(env, args[0], &fd);
       }
       if (argc >= 2) {
           napi_get_value_int64(env, args[1], &fileSize);
       }
       if (fd < 0 || fileSize <= 0) {
           napi_throw_error(env, nullptr, "Invalid fd or file size");
           return nullptr;
       }
       AVCODEC_SAMPLE_LOGI("StartFilePlayback: fd = %{public}d, fileSize = %{public}lld", fd, (long long)fileSize);
       g_playbackManager = std::make_unique<AudioVividPlaybackManager>();
       int32_t ret = g_playbackManager->Initialize(fd, fileSize);
       if (ret != 0) {
           g_playbackManager = nullptr; // 及时释放，避免持有待由调用方关闭的文件描述符
           napi_throw_error(env, nullptr, "Failed to initialize file playback manager");
           return nullptr;
       }
       ret = g_playbackManager->Start();
       if (ret != 0) {
           g_playbackManager = nullptr;
           napi_throw_error(env, nullptr, "Failed to start file playback");
           return nullptr;
       }
       napi_value result;
       napi_get_boolean(env, true, &result);
       return result;
   }
   ```
2. 创建解封装实例。

   播放管理器文件模式初始化时，使用fd和文件大小创建解封装器并选中音频轨，获取的轨道信息用于后续解码器和渲染器配置。

   ```
   int32_t AudioVividPlaybackManager::Initialize(int32_t fd, int64_t fileSize)
   {
       isFileMode_ = true;
       // 创建解封装器并选中音频轨
       int32_t ret = demuxer_.Create(fd, fileSize);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to create demuxer");
           return -1;
       }
       ret = demuxer_.SelectAudioTrack();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to select audio track");
           return -1;
       }
       AudioSampleInfo sampleInfo = demuxer_.GetAudioSampleInfo();
       ret = decoder_.Create();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to create decoder");
           return -1;
       }
       ret = decoder_.Config(sampleInfo.audioSampleRate, sampleInfo.audioChannelCount, sampleInfo.audioChannelLayout,
           sampleInfo.audioCodecConfig.data(), static_cast<int32_t>(sampleInfo.audioCodecConfig.size()));
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to config decoder");
           return -1;
       }
       // 渲染声道布局只考虑声床，未获取到时使用默认声道布局
       int64_t renderChannelLayout = sampleInfo.audioChannelLayout;
       if (renderChannelLayout == 0) {
           renderChannelLayout = OH_AudioChannelLayout::CH_LAYOUT_UNKNOWN;
       }
       ret = renderer_.Create(sampleInfo.audioSampleRate, sampleInfo.audioChannelCount, renderChannelLayout);
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to create renderer");
           return -1;
       }
       renderer_.SetPlaybackManager(this);
       AVCODEC_SAMPLE_LOGI("AudioVividPlaybackManager initialized successfully in file mode");
       return 0;
   }
   ```

   Create()函数实现，该函数调用OH\_AVSource\_CreateWithFD创建数据源对象，调用OH\_AVDemuxer\_CreateWithSource创建解封装器。

   ```
   int32_t AudioVividDemuxer::Create(int32_t fd, int64_t fileSize)
   {
       // 创建数据源对象
       source_ = OH_AVSource_CreateWithFD(fd, 0, fileSize);
       if (source_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Create AVSource failed");
           return -1;
       }
       // 创建解封装器
       demuxer_ = OH_AVDemuxer_CreateWithSource(source_);
       if (demuxer_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Create AVDemuxer failed");
           return -1;
       }
       AVCODEC_SAMPLE_LOGI("Create AVDemuxer success");
       return 0;
   }
   ```
3. 选中音频轨。

   SelectAudioTrack()函数实现，该函数获取轨道数量后遍历所有轨道，选中类型为音频的轨道，并读取位深、声道数、声道布局、采样率、解码器类型以及编解码器特定数据（codec config）。

   ```
   int32_t AudioVividDemuxer::SelectAudioTrack()
   {
       if (source_ == nullptr || demuxer_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Demuxer is not created");
           return -1;
       }
       std::shared_ptr<OH_AVFormat> sourceFormat(OH_AVSource_GetSourceFormat(source_), OH_AVFormat_Destroy);
       if (sourceFormat == nullptr) {
           AVCODEC_SAMPLE_LOGE("Get source format failed");
           return -1;
       }
       int32_t trackCount = 0;
       OH_AVFormat_GetIntValue(sourceFormat.get(), OH_MD_KEY_TRACK_COUNT, &trackCount);
       for (int32_t index = 0; index < trackCount; index++) {
           std::shared_ptr<OH_AVFormat> trackFormat(OH_AVSource_GetTrackFormat(source_, index), OH_AVFormat_Destroy);
           if (trackFormat == nullptr) {
               continue;
           }
           // 获取轨道类型
           int32_t trackType = -1;
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_TRACK_TYPE, &trackType);
           // 判断当前轨道为音频轨
           if (trackType != MEDIA_TYPE_AUD) {
               continue;
           }
           // 选中音频轨
           int32_t ret = OH_AVDemuxer_SelectTrackByID(demuxer_, index);
           if (ret != AV_ERR_OK) {
               AVCODEC_SAMPLE_LOGE("Select audio track failed, ret: %{public}d", ret);
               return -1;
           }
           trackId_ = index;
           // 获取位深
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_AUDIO_SAMPLE_FORMAT, &sampleInfo_.audioSampleFormat);
           // 获取声道数
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_AUD_CHANNEL_COUNT, &sampleInfo_.audioChannelCount);
           // 获取声道布局
           OH_AVFormat_GetLongValue(trackFormat.get(), OH_MD_KEY_CHANNEL_LAYOUT, &sampleInfo_.audioChannelLayout);
           // 获取采样率
           OH_AVFormat_GetIntValue(trackFormat.get(), OH_MD_KEY_AUD_SAMPLE_RATE, &sampleInfo_.audioSampleRate);
           // 获取解码器类型
           const char *audioCodecMime = nullptr;
           if (OH_AVFormat_GetStringValue(trackFormat.get(), OH_MD_KEY_CODEC_MIME, &audioCodecMime)
               && audioCodecMime != nullptr) {
               sampleInfo_.audioCodecMime = audioCodecMime;
           }
           // 获取额外配置信息
           uint8_t *codecConfig = nullptr;
           size_t codecConfigSize = 0;
           if (OH_AVFormat_GetBuffer(trackFormat.get(), OH_MD_KEY_CODEC_CONFIG, &codecConfig, &codecConfigSize)
               && codecConfig != nullptr && codecConfigSize > 0) {
               sampleInfo_.audioCodecConfig.assign(codecConfig, codecConfig + codecConfigSize);
           }
           AVCODEC_SAMPLE_LOGI("Select audio track: %{public}d, mime: %{public}s, sampleRate: %{public}d, "
                               "channelCount: %{public}d",
               trackId_,
               sampleInfo_.audioCodecMime.c_str(),
               sampleInfo_.audioSampleRate,
               sampleInfo_.audioChannelCount);
           return 0;
       }
       AVCODEC_SAMPLE_LOGE("No audio track found");
       return -1;
   }
   ```
4. 读取每一帧数据。

   ReadSample()函数实现，该函数读取当前选中音频轨的一帧数据到传入的buffer中。

   ```
   int32_t AudioVividDemuxer::ReadSample(OH_AVBuffer *buffer)
   {
       if (demuxer_ == nullptr || trackId_ < 0 || buffer == nullptr) {
           AVCODEC_SAMPLE_LOGE("Invalid demuxer state or buffer");
           return -1;
       }
       return OH_AVDemuxer_ReadSampleBuffer(demuxer_, trackId_, buffer);
   }
   ```

   解码输入线程中循环调用ReadSample()读取音频帧并送入解码器，读取到流结束标志（EOS）后通知解码器流结束（可参考[Audio Vivid解码](audiovivid-audiodecoder.md)）。

   ```
   void AudioVividPlaybackManager::DecoderInputThread()
   {
       // 创建解封装读取缓冲
       OH_AVBuffer *sampleBuffer = OH_AVBuffer_Create(MAX_INPUT_BUFFER_SIZE);
       if (sampleBuffer == nullptr) {
           AVCODEC_SAMPLE_LOGE("Create sample buffer failed");
           return;
       }
       while (!shouldStop_.load()) {
           int32_t ret = demuxer_.ReadSample(sampleBuffer);
           if (ret != AV_ERR_OK) {
               AVCODEC_SAMPLE_LOGE("Read sample failed, ret: %{public}d", ret);
               break;
           }
           OH_AVCodecBufferAttr attr;
           OH_AVBuffer_GetBufferAttr(sampleBuffer, &attr);
           // 文件读取完毕，通知解码器流结束
           if (attr.flags & AVCODEC_BUFFER_FLAGS_EOS) {
               decoder_.NotifyEndOfStream();
               break;
           }
           ret = decoder_.PushInputBuffer(OH_AVBuffer_GetAddr(sampleBuffer), attr.size, attr.pts);
           if (ret != 0) {
               AVCODEC_SAMPLE_LOGE("Failed to push input buffer to decoder");
           }
       }
       OH_AVBuffer_Destroy(sampleBuffer);
       AVCODEC_SAMPLE_LOGI("DecoderInputThread exited");
   }
   ```
5. 释放解封装实例。

   Release()函数实现，该函数在解封装完成后调用，依次销毁解封装器和数据源对象。文件播放停止时即会释放解封装器，停止返回后UI侧即可安全关闭文件描述符。

   ```
   int32_t AudioVividDemuxer::Release()
   {
       if (demuxer_ != nullptr) {
           OH_AVDemuxer_Destroy(demuxer_);
           demuxer_ = nullptr;
       }
       if (source_ != nullptr) {
           OH_AVSource_Destroy(source_);
           source_ = nullptr;
       }
       return 0;
   }
   ```
