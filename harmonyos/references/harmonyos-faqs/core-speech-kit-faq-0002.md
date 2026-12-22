---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/core-speech-kit-faq-0002
title: 文本转语音音量与回调问题排查
breadcrumb: FAQ > AI功能开发 > 机器学习 > 基础语音（Core Speech） > 常见问题 > 文本转语音音量与回调问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:28+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e8cd730fea6be9ef6794417ecf48233a356757ac5c9d0d06a451ba9578bdb4e9
---

**Q：textToSpeech文字转语音播报音量无法调节？**

**A**：原因分析：textToSpeech语音播报接口，默认播放通道是小艺语音助手。小艺音量只有在播报过程中才可通过音量上下键调节，在简短的播报场景，当用户发现音量过大或过小去调节音量时，播报已经结束，此时无法通过音量上下键调节小艺音量。这种场景下给用户的错觉是textToSpeech语音播报的音量无法调节。

解决方案：

1. 去设置里调整小艺音量：设置->声音和振动->小艺。
2. 在语音播报过程中，通过音量上下键调节。
3. 开发者使用textToSpeech接口时，主动把播放通道设置为媒体（没有音频播放的情况下音量上下键调整的是媒体音量）。设置方法：[SpeakParams->extraParams->soundChannel](../harmonyos-references/hms-ai-texttospeech.md#speakparams)。

**Q：在文本转语音的textToSpeech监听中，onData回调未触发，相关的日志也未打印，如何解决？**

**A**：参考文本转语音[SpeakParams](../harmonyos-references/hms-ai-texttospeech.md#speakparams)合成播报音频流的extraParams参数，关于合成类型<'playType', number>的介绍如下：

* 0：仅合成不播报，返回音频流。
* 1：合成与播报不返回音频流。

不传参时默认为1。

若希望获取onData回调，需要设置'playType'为0。
