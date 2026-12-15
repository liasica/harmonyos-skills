---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/audiovivid-audiodecoder
title: Audio Vivid解码
breadcrumb: 指南 > 媒体 > AVCodec Kit（音视频编解码服务） > 音视频编解码 > Audio Vivid能力 > Audio Vivid解码
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:48+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:f8ac70b81123f32d8630ca14314044487ac1aba09a50b0ffa02ce4815bcfe57e
---

获取解封装后的数据，送入解码器中，使用解码器获取PCM和Metadata元数据。详细的API请参考[AudioCodec模块](../harmonyos-references/capi-audiocodec.md)。

完整示例请参考[AudioVividDemo](https://gitcode.com/HarmonyOS_Samples/guide-snippets/tree/master/AVCodecKit/AudioVividDemo)。

Audio Vivid解码当前支持的规格如下表所示。

| 规格项 | 支持范围 |
| --- | --- |
| 支持采样率 | 32000，44100，48000，96000，192000 |
| 支持码率范围 | 16000~3075000 |
| 支持声道数 | 1~16 |
| 支持的位深 | S16，S24 |

## 在CMake脚本中链接到动态库

```cmake
target_link_libraries(entry PUBLIC libace_napi.z.so libnative_media_core.so libnative_media_codecbase.so
    libnative_media_acodec.so libnative_media_avmuxer.so libohaudio.so libhilog_ndk.z.so)
```

## 添加头文件

```
// 解码器头文件
#include <multimedia/player_framework/native_avcodec_audiocodec.h>
#include <multimedia/player_framework/native_avbuffer.h>
```

## 定义相关实例

* 定义解码输出数据结构体，该结构体会在[AudioVividDecoder类](audiovivid-audiodecoder.md#audiovividdecoder类)里使用，用于保存解码后的PCM数据和元数据，以及呈现时间戳和流结束标志。

```
struct AudioVividDecoderData {
    uint8_t *pcmData = nullptr;
    int32_t pcmSize = 0;
    uint8_t *metadata = nullptr;
    int32_t metadataSize = 0;
    int64_t presentationTimeUs = 0;
    bool eos = false;
};
```

* 定义解码上下文结构体，该结构体会在[AudioVividDecoder类](audiovivid-audiodecoder.md#audiovividdecoder类)里使用，用于保存输入、输出buffer队列及其同步原语，以及流结束状态和错误码。

```
struct AudioVividDecoderContext {
    std::mutex inputMutex;
    std::condition_variable inputCond;
    std::queue<uint32_t> inputBufferIndices;
    std::queue<OH_AVBuffer *> inputBufferQueue;
    std::mutex outputMutex;
    std::condition_variable outputCond;
    std::queue<AudioVividDecoderData> outputQueue;
    bool eos = false;
    int32_t errorCode = 0;
};
```

## AudioVividDecoder类

* 该类封装了Audio Vivid解码的NDK接口，用于将解封装读取的Audio Vivid码流解码为PCM数据和元数据，使用该类完成Audio Vivid的解码流程更加简便。具体参考[开发步骤](audiovivid-audiodecoder.md#开发步骤)。

```
class AudioVividDecoder {
public:
    AudioVividDecoder() = default;
    ~AudioVividDecoder();
    int32_t Create();
    int32_t Config(int32_t sampleRate, int32_t channelCount, int64_t channelLayout,
        const uint8_t *codecConfig = nullptr, int32_t codecConfigSize = 0);
    int32_t Start();
    int32_t PushInputBuffer(uint8_t *data, int32_t size, int64_t presentationTimeUs = 0);
    AudioVividDecoderData *GetOutputBuffer();
    int32_t NotifyEndOfStream();
    void FreeOutputBuffer();
    int32_t Stop();
    int32_t Release();
    AudioVividDecoderContext *GetContext()
    {
        return &context_;
    }

private:
    int32_t SetCallback();
    int32_t Configure();
    OH_AVCodec *decoder_ = nullptr;
    AudioVividDecoderContext context_;
    int32_t sampleRate_ = AudioConfig::SAMPLE_RATE;
    int32_t channelCount_ = AudioConfig::CHANNEL_COUNT;
    int64_t channelLayout_ = AudioConfig::CHANNEL_LAYOUT;
    std::vector<uint8_t> codecConfig_;
};
```

## 开发步骤

开发者可以通过以下几个步骤来实现一个简单的解码功能。

1. 创建解码实例。

   Create()函数实现，该函数调用OH\_AudioCodec\_CreateByMime创建Audio Vivid解码器实例。

   ```
   int32_t AudioVividDecoder::Create()
   {
       decoder_ = OH_AudioCodec_CreateByMime(OH_AVCODEC_MIMETYPE_AUDIO_VIVID, false);
       if (decoder_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Create AudioVivid decoder failed");
           return -1;
       }
       AVCODEC_SAMPLE_LOGI("Create AudioVivid decoder success");
       return 0;
   }
   ```
2. 配置解码器。

   Config()函数实现，该函数保存采样率、声道数、声道布局，以及解封装获取的编解码器特定数据（codec config），随后依次调用Configure()配置解码参数、SetCallback()注册回调，并调用OH\_AudioCodec\_Prepare通知系统解码器准备完成。

   ```
   int32_t AudioVividDecoder::Config(int32_t sampleRate, int32_t channelCount, int64_t channelLayout,
       const uint8_t *codecConfig, int32_t codecConfigSize)
   {
       sampleRate_ = sampleRate;
       channelCount_ = channelCount;
       channelLayout_ = channelLayout;
       if (codecConfig != nullptr && codecConfigSize > 0) {
           codecConfig_.assign(codecConfig, codecConfig + codecConfigSize);
       }
       int32_t ret = Configure();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Configure failed");
           return ret;
       }
       ret = SetCallback();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("SetCallback failed");
           return ret;
       }
       ret = OH_AudioCodec_Prepare(decoder_);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Prepare failed, ret: %{public}d", ret);
           return -1;
       }
       AVCODEC_SAMPLE_LOGI(
           "Config AudioVivid decoder: sampleRate=%{public}d, channelCount=%{public}d", sampleRate_, channelCount_);
       return 0;
   }
   ```

   文件模式下，解码器的采样率、声道数、声道布局和codec config均来自解封装获取的音频轨信息（可参考[Audio Vivid解封装](audiovivid-avdemuxer.md)）。

   ```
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
   ```

   Configure()函数实现，该函数设置采样格式（S24LE）、声道数、采样率、声道布局，并在获取到codec config时设置OH\_MD\_KEY\_CODEC\_CONFIG，最后调用OH\_AudioCodec\_Configure完成配置。

   ```
   int32_t AudioVividDecoder::Configure()
   {
       OH_AVFormat *format = OH_AVFormat_Create();
       if (format == nullptr) {
           AVCODEC_SAMPLE_LOGE("AVFormat create failed");
           return -1;
       }
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_AUDIO_SAMPLE_FORMAT, SAMPLE_S24LE);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_AUD_CHANNEL_COUNT, channelCount_);
       OH_AVFormat_SetIntValue(format, OH_MD_KEY_AUD_SAMPLE_RATE, sampleRate_);
       OH_AVFormat_SetLongValue(format, OH_MD_KEY_CHANNEL_LAYOUT, channelLayout_);
       // 编解码器特定数据（codec config），由解封装获取，无则不设置
       if (!codecConfig_.empty()) {
           OH_AVFormat_SetBuffer(format, OH_MD_KEY_CODEC_CONFIG, codecConfig_.data(), codecConfig_.size());
       }
       int32_t ret = OH_AudioCodec_Configure(decoder_, format);
       OH_AVFormat_Destroy(format);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Configure decoder failed, ret: %{public}d", ret);
           return -1;
       }
       return 0;
   }
   ```
3. 设置回调函数。

   SetCallback()函数实现，该函数注册错误、格式变化、输入、输出回调。onNeedInputBuffer回调将输入buffer存入输入队列并通知输入流程；onNewOutputBuffer回调从输出buffer拷贝解码后的PCM数据，通过OH\_MD\_KEY\_AUDIO\_VIVID\_METADATA获取元数据，根据buffer属性的AVCODEC\_BUFFER\_FLAGS\_EOS标志记录流结束状态，将结果存入输出队列后释放输出buffer。

   ```
   int32_t AudioVividDecoder::SetCallback()
   {
       auto onError = [](OH_AVCodec *codec, int32_t errorCode, void *userData) {
           AVCODEC_SAMPLE_LOGE("Decoder error: %{public}d", errorCode);
       };
       auto onFormatChange = [](OH_AVCodec *codec, OH_AVFormat *format, void *userData) {
           AVCODEC_SAMPLE_LOGI("Decoder format change");
       };
       auto onNeedInputBuffer = [](OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData) {
           AudioVividDecoderContext *context = static_cast<AudioVividDecoderContext *>(userData);
           std::unique_lock<std::mutex> lock(context->inputMutex);
           context->inputBufferIndices.push(index);
           context->inputBufferQueue.push(buffer);
           context->inputCond.notify_all();
       };
       auto onNewOutputBuffer = [](OH_AVCodec *codec, uint32_t index, OH_AVBuffer *buffer, void *userData) {
           AudioVividDecoderContext *context = static_cast<AudioVividDecoderContext *>(userData);
           AudioVividDecoderData outputData;
           OH_AVCodecBufferAttr attr;
           OH_AVBuffer_GetBufferAttr(buffer, &attr);
           outputData.pcmSize = attr.size;
           outputData.presentationTimeUs = attr.pts;
           outputData.eos = (attr.flags & AVCODEC_BUFFER_FLAGS_EOS) != 0;
           uint8_t *pcmAddr = OH_AVBuffer_GetAddr(buffer);
           if (pcmAddr && attr.size > 0) {
               outputData.pcmData = new uint8_t[attr.size];
               memcpy(outputData.pcmData, pcmAddr, attr.size);
           }
           OH_AVFormat *format = OH_AVBuffer_GetParameter(buffer);
           uint8_t *metadata = nullptr;
           size_t metadataSize = 0;
           OH_AVFormat_GetBuffer(format, OH_MD_KEY_AUDIO_VIVID_METADATA, &metadata, &metadataSize);
           if (metadata && metadataSize > 0) {
               outputData.metadataSize = metadataSize;
               outputData.metadata = new uint8_t[metadataSize];
               memcpy(outputData.metadata, metadata, metadataSize);
           }
           {
               std::unique_lock<std::mutex> lock(context->outputMutex);
               context->outputQueue.push(outputData);
               context->outputCond.notify_all();
           }
           OH_AudioCodec_FreeOutputBuffer(codec, index);
       };

       int32_t ret = OH_AudioCodec_RegisterCallback(
           decoder_, {onError, onFormatChange, onNeedInputBuffer, onNewOutputBuffer}, &context_);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("RegisterCallback failed, ret: %{public}d", ret);
           return -1;
       }
       return 0;
   }
   ```
4. 启动解码。

   Start()函数实现，该函数调用OH\_AudioCodec\_Start启动解码器。

   ```
   int32_t AudioVividDecoder::Start()
   {
       if (decoder_ == nullptr) {
           AVCODEC_SAMPLE_LOGE("Decoder is null");
           return -1;
       }
       int32_t ret = OH_AudioCodec_Start(decoder_);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Start decoder failed, ret: %{public}d", ret);
           return -1;
       }
       AVCODEC_SAMPLE_LOGI("AudioVivid decoder started");
       return 0;
   }
   ```

   播放管理器在Start()中启动解码器，并创建解码输入线程和解码输出线程，驱动整条文件解码链路。

   ```
   if (isFileMode_) {
       // 文件模式：解封装->解码->渲染
       ret = decoder_.Start();
       if (ret != 0) {
           AVCODEC_SAMPLE_LOGE("Failed to start decoder");
           return -1;
       }
       decoderInputThread_ = std::thread(&AudioVividPlaybackManager::DecoderInputThread, this);
       decoderOutputThread_ = std::thread(&AudioVividPlaybackManager::DecoderOutputThread, this);
   ```
5. 音频写入解码器。

   PushInputBuffer()函数实现，该函数等待输入buffer可用后，将码流数据拷贝到输入buffer（拷贝长度不能超过输入buffer容量），设置buffer属性并调用OH\_AudioCodec\_PushInputBuffer送入解码器。

   ```
   int32_t AudioVividDecoder::PushInputBuffer(uint8_t *data, int32_t size, int64_t presentationTimeUs)
   {
       if (decoder_ == nullptr || data == nullptr || size <= 0) {
           AVCODEC_SAMPLE_LOGE("Invalid parameters");
           return -1;
       }

       std::unique_lock<std::mutex> lock(context_.inputMutex);
       if (context_.inputBufferIndices.empty()) {
           context_.inputCond.wait_for(lock, std::chrono::milliseconds(100), [this] { // 等待100ms输入
               return !context_.inputBufferIndices.empty() || context_.eos;
           });
       }
       if (context_.inputBufferIndices.empty()) {
           AVCODEC_SAMPLE_LOGE("No input buffer available");
           return -1;
       }

       uint32_t index = context_.inputBufferIndices.front();
       context_.inputBufferIndices.pop();
       OH_AVBuffer *buffer = context_.inputBufferQueue.front();
       context_.inputBufferQueue.pop();
       lock.unlock();
       uint8_t *bufferAddr = OH_AVBuffer_GetAddr(buffer);
       if (bufferAddr == nullptr) {
           AVCODEC_SAMPLE_LOGE("input buffer nullptr");
           return -1;
       }
       int32_t capacity = OH_AVBuffer_GetCapacity(buffer);
       if (size > capacity) {
           size = capacity;
       }
       memcpy(bufferAddr, data, size);
       OH_AVCodecBufferAttr attr = {presentationTimeUs, size, 0, AVCODEC_BUFFER_FLAGS_NONE};
       OH_AVBuffer_SetBufferAttr(buffer, &attr);
       int32_t ret = OH_AudioCodec_PushInputBuffer(decoder_, index);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Push input buffer failed, ret: %{public}d", ret);
           return -1;
       }
       return 0;
   }
   ```

   解码输入线程中循环调用ReadSample()读取音频帧并送入解码器，读取到流结束标志（EOS）后通知解码器流结束（可参考[Audio Vivid解封装](audiovivid-avdemuxer.md)）。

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
6. 通知流结束。

   NotifyEndOfStream()函数实现，该函数获取一个输入buffer，设置AVCODEC\_BUFFER\_FLAGS\_EOS标志后送入解码器，通知解码器输入流结束。当解封装器读取到文件末尾（ReadSample返回带AVCODEC\_BUFFER\_FLAGS\_EOS标志的帧）时调用（可参考[Audio Vivid解封装](audiovivid-avdemuxer.md)），用于触发解码器输出剩余缓存数据，解码输出线程收到解码侧EOS后结束播放流程（可参考[Audio Vivid播放](audiovivid-audiorenderer.md)）。

   ```
   int32_t AudioVividDecoder::NotifyEndOfStream()
   {
       if (decoder_ == nullptr) {
           return -1;
       }
       std::unique_lock<std::mutex> lock(context_.inputMutex);
       if (context_.inputBufferIndices.empty()) {
           context_.inputCond.wait_for(lock, std::chrono::milliseconds(1000), [this] { // 1000ms
               return !context_.inputBufferIndices.empty() || context_.eos;
           });
       }
       if (context_.inputBufferIndices.empty()) {
           AVCODEC_SAMPLE_LOGE("No input buffer available for EOS");
           context_.eos = true;
           context_.outputCond.notify_all();
           return -1;
       }
       uint32_t index = context_.inputBufferIndices.front();
       context_.inputBufferIndices.pop();
       OH_AVBuffer *buffer = context_.inputBufferQueue.front();
       context_.inputBufferQueue.pop();
       lock.unlock();
       OH_AVCodecBufferAttr attr = {0, 0, 0, AVCODEC_BUFFER_FLAGS_EOS};
       OH_AVBuffer_SetBufferAttr(buffer, &attr);
       int32_t ret = OH_AudioCodec_PushInputBuffer(decoder_, index);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Push EOS buffer failed, ret: %{public}d", ret);
           return -1;
       }
       AVCODEC_SAMPLE_LOGI("AudioVivid decoder notified EOS via buffer flag");
       return 0;
   }
   ```
7. 获取解码输出。

   GetOutputBuffer()函数实现，该函数从输出队列获取一帧解码数据，将PCM数据和元数据的所有权转移给返回的结构体。

   ```
   AudioVividDecoderData *AudioVividDecoder::GetOutputBuffer()
   {
       std::unique_lock<std::mutex> lock(context_.outputMutex);
       // 等100ms输入
       context_.outputCond.wait_for(lock, std::chrono::milliseconds(100),
           [this] { return !context_.outputQueue.empty() || context_.eos; });
       if (context_.outputQueue.empty()) {
           return nullptr;
       }
       AudioVividDecoderData &frontData = context_.outputQueue.front();
       AudioVividDecoderData *data = new AudioVividDecoderData();
       data->pcmData = frontData.pcmData;
       data->pcmSize = frontData.pcmSize;
       data->metadata = frontData.metadata;
       data->metadataSize = frontData.metadataSize;
       data->presentationTimeUs = frontData.presentationTimeUs;
       data->eos = frontData.eos;
       frontData.pcmData = nullptr;
       frontData.metadata = nullptr;
       return data;
   }
   ```

   FreeOutputBuffer()函数实现，该函数释放输出队列中已消费的输出数据。

   ```
   void AudioVividDecoder::FreeOutputBuffer()
   {
       std::unique_lock<std::mutex> lock(context_.outputMutex);
       if (!context_.outputQueue.empty()) {
           context_.outputQueue.pop();
       }
   }
   ```

   解码输出线程中循环获取解码输出并压入播放数据队列，供渲染回调拉取（可参考[Audio Vivid播放](audiovivid-audiorenderer.md)）；收到解码输出EOS时标记播放完成并通知渲染回调。

   ```
   void AudioVividPlaybackManager::DecoderOutputThread()
   {
       while (!shouldStop_.load()) {
           AudioVividDecoderData *outputData = decoder_.GetOutputBuffer();
           if (outputData == nullptr) {
               std::this_thread::sleep_for(std::chrono::milliseconds(10)); // 10：示例代码等待解码数据输出10ms
               continue;
           }
           // 解码输出EOS，文件播放完成
           if (outputData->eos) {
               delete outputData;
               decoder_.FreeOutputBuffer();
               isFinished_.store(true);
               decodedQueueCond_.notify_all();
               AVCODEC_SAMPLE_LOGI("Decoder output EOS, playback finished");
               break;
           }
           if (outputData->pcmData && outputData->pcmSize > 0) {
               std::lock_guard<std::mutex> lock(decodedQueueMutex_);
               decodedDataQueue_.push(outputData);
               decodedQueueCond_.notify_one();
           } else {
               if (outputData->pcmData) {
                   delete[] outputData->pcmData;
               }
               if (outputData->metadata) {
                   delete[] outputData->metadata;
               }
               delete outputData;
           }
           decoder_.FreeOutputBuffer();
       }
       AVCODEC_SAMPLE_LOGI("DecoderOutputThread exited");
   }
   ```
8. 停止和释放实例。

   Stop()函数实现，该函数置位流结束标志并唤醒等待流程，调用OH\_AudioCodec\_Stop停止解码器，最后清空输入队列。

   ```
   int32_t AudioVividDecoder::Stop()
   {
       if (decoder_ == nullptr) {
           return -1;
       }
       context_.eos = true;
       context_.inputCond.notify_all();
       context_.outputCond.notify_all();
       int32_t ret = OH_AudioCodec_Stop(decoder_);
       if (ret != AV_ERR_OK) {
           AVCODEC_SAMPLE_LOGE("Stop decoder failed, ret: %{public}d", ret);
           return -1;
       }
       context_.inputBufferIndices = std::queue<uint32_t>();
       context_.inputBufferQueue = std::queue<OH_AVBuffer *>();
       AVCODEC_SAMPLE_LOGI("AudioVivid decoder stopped");
       return 0;
   }
   ```

   不再使用解码器时需要释放相关资源。可使用Release()函数在清空解码器后销毁解码实例，并释放输出队列中残留的PCM数据和元数据。

   ```
   int32_t AudioVividDecoder::Release()
   {
       if (decoder_ != nullptr) {
           OH_AudioCodec_Flush(decoder_);
           OH_AudioCodec_Destroy(decoder_);
           decoder_ = nullptr;
       }
       {
           std::unique_lock<std::mutex> lock(context_.outputMutex);
           while (!context_.outputQueue.empty()) {
               AudioVividDecoderData &data = context_.outputQueue.front();
               if (data.pcmData) {
                   delete[] data.pcmData;
               }
               if (data.metadata) {
                   delete[] data.metadata;
               }
               context_.outputQueue.pop();
           }
       }
       context_.eos = false;
       context_.errorCode = 0;
       return 0;
   }
   ```
