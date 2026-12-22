---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/avcodec-kit-faq-0003
title: 视频压缩实现分辨率进度与方案选型常见问题
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音视频编解码（AVCodec） > 常见问题 > 视频压缩实现分辨率进度与方案选型常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:53+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:0243bb0dfe28d61c3cebba2994a84e4eea845ccf4b6488c02956e39618c2f64c
---

**Q：当视频文件体积过大，需要减小其容量以利于存储或传输，那么如何通过视频压缩技术来实现呢？**

**A**：可通过videoCompressor压缩视频质量，或者通过AVCodec Kit、AVTranscoder转码或者改变源视频文件的编码参数（格式、码率）达到缩小视频大小的目的。

* 方案一：可以使用videoCompressor压缩视频质量实现视频压缩。
* 方案二：AVCodec Kit视频编码功能能够将未经压缩的视频数据传输至视频编码器进行编码处理。应用程序可以设定所需的编码格式、比特率、帧率等参数，并对编码输出进行控制，从而实现视频文件的压缩目的，编码器参数可参考[设置正确的音频编解码参数](../harmonyos-guides/obtain-supported-codecs.md#设置正确的音频编解码参数)。详细demo请参考：AVCodecSample。
* 方案三：采用AVTranscoder实现视频转码功能，支持通过减少比特率和分辨率等方式来实现视频的压缩。详细demo请参考：UseAVTranscoderVideo。

**Q：通过videoCompressor压缩视频是否可以指定压缩分辨率？**

**A**：压缩质量支持COMPRESS\_QUALITY\_HIGH、COMPRESS\_QUALITY\_MEDIUM、COMPRESS\_QUALITY\_LOW参数，V1.0.6版本无法指定压缩分辨率。

**Q：通过videoCompressor压缩视频时如何获取压缩进度？**

**A**：从V1.0.7版本开始支持获取压缩进度，请前往[@ohos/videocompressor](https://ohpm.openharmony.cn/#/cn/detail/@ohos%2Fvideocompressor)三方库文档查看使用方式。

**Q：三种方案的适用场景及其对应的编码和封装格式是什么？**

**A**：三种方案的适用场景及其对应的编码和封装格式如下表所示：

| 方案 | 适用场景 | 编码格式 | 封装格式 | 解封装格式 |
| --- | --- | --- | --- | --- |
| 方案一： videoCompressor | 指定视频压缩质量CompressQuality，无需设置编码参数 | AVC(H.264)、 HEVC(H.265) | MP4 | MP4、MPEG-TS |
| 方案二： AVCodec Kit | 未经压缩的视频数据传输至视频编码器，进行编码参数设置 | AVC(H.264)、 HEVC(H.265) | MP4 | MP4、MPEG-TS、FMP4、FLV、MKV、AVI、MPEG-PS |
| 方案三： AVTranscoder | 将已压缩编码的视频文件按照指定参数转换为另一种格式的视频 | AVC(H.264)、 HEVC(H.265) | MP4 | MP4、MPEG-TS、FMP4、FLV、MKV、AVI、MPEG-PS |
