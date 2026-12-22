---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/core-speech-kit-troubleshooting-0002
title: 语音识别自动停止或初始化失败问题解决方案
breadcrumb: FAQ > AI功能开发 > 机器学习 > 基础语音（Core Speech） > 故障排查 > 语音识别自动停止或初始化失败问题解决方案
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:28+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:d7c4475fb7bd817b84daa000e3a66c194e29710e235a2f269a685b0d93250769
---

## 问题现象

使用speechRecognizer.startListening接口语音实时转文字，说话时稍有停顿就自动停止，如何解决？

## 定位过程

在[speechRecognizer.startListening](../harmonyos-references/hms-ai-speechrecognizer.md#startlistening)接口的传参[StartParams](../harmonyos-references/hms-ai-speechrecognizer.md#startparams)中的extraParams可以设置Voice Activity Detection(VAD)后端点设置，具体规格如下：

* <'vadBegin', number>，Voice Activity Detection(VAD)前端点设置。
  + 参数范围是[500,10000]
  + 可选，不传参时默认为10000ms。
* <'vadEnd', number>，Voice Activity Detection(VAD)后端点设置。
  + 参数范围是[500,10000]
  + 可选，不传参时默认为800ms。

前端点设置越短，检测语音开始的静音时长阈值越短。当环境静音时长超过此阈值，系统判定为语音开始。

后端点设置越短，停顿后结束识别的时长也会越短，默认的800ms小于1s，所以会让用户在感官上认为稍有停顿识别就自动停止。

## 分析结论

开发者使用了默认后端点设置的800ms，小于1s，导致了用户在感官上认为稍有停顿语音识别就结束了。

## 修改建议

建议开发者可以显式地设置vadEnd参数大于1s，让用户可以有更多的时间进行停顿而不终止语音识别。
