---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-troubleshooting-0008
title: 如何优化OHAudio音频播放卡顿的问题
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 故障排查 > 如何优化OHAudio音频播放卡顿的问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:48+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:8b98d4bb2066f45cd9512df65936d77e2b8b7cdf34214190523812475bc133d9
---

## 问题现象

使用OHAudio native播放单声道采样为8000的单声道音频PCM，出现卡顿现象。示例代码如下：

```cpp
int32_t writeAudioData(OH_AudioRenderer* renderer, void* context, void* buffer, int32_t length){
  Audio* pAudio = (Audio*)context;
  AVData aVData;
  if (pAudio->pQueue->Pop(aVData)) {
    memcpy(buffer, aVData.frameBuffer, aVData.size);
    length = aVData.size;
    OH_LOG_INFO(LOG_APP, "这里播放音频length:%{public}d", length);
  }
  return 0;
}
```

## 定位过程

检查OH\_AudioData\_Callback\_Result (*OH\_AudioRenderer\_OnWriteDataCallback)(OH\_AudioRenderer* renderer, void\* userData,void\* audioData, int32\_t audioDataSize)回调中往audioData中所填待播放数据长度是否是audioDataSize。

## 分析结论

缓存区间长度audioDataSize较大导致往audioData中所填待播放数据长度小于audioDataSize。过大的buffer会导致声音延迟增加，或者在所填充数据不足audioDataSize时出现噪音。

## 修改建议

* 可以通过调用OH\_AudioStreamBuilder\_SetFrameSizeInCallback将audioDataSize设为20ms音频数据对应的帧长。保证往audioData中填满audioDataSize长度的待播放数据，否则会导致音频服务播放杂音。
* 在使用OH\_AudioRenderer\_OnWriteDataCallback写入音频数据时，如果无法填满回调所需长度的数据，返回AUDIO\_DATA\_CALLBACK\_RESULT\_INVALID，系统不会处理该段音频数据，然后再次向应用请求数据，确认数据填满后返回AUDIO\_DATA\_CALLBACK\_RESULT\_VALID。
