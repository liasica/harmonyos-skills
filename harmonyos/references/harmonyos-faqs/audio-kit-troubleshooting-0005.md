---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-troubleshooting-0005
title: AudioCapturer录音失败
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 故障排查 > AudioCapturer录音失败
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:48+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5bd949945e27cdeb586db8afab0774a5bac5e1dd38c59b142339c4d40caafbe3
---

## 问题现象

AudioCapturer录音失败，如何定位？

## 定位过程

1. 检查麦克风权限是否申请成功：
   * module.json5配置文件中是否已[声明麦克风权限](../harmonyos-guides/declare-permissions.md)：ohos.permission.MICROPHONE。
   * 代码中是否已主动[向用户申请权限](../harmonyos-guides/request-user-authorization.md)。
   * 用户是否已同意麦克风权限。当权限未申请成功时，调用audio.createAudioCapturer时会失败，报错信息如下：

     ```txt
     17:02:44.042   55177-55177   C02B8B/com.exa...AudioCapturer  com.examp...udiodemo  E     [CreateAudioCapturerNativeObject]Capturer Create failed
     17:02:44.042   55177-55177   C02B8B/com.exa...AudioCapturer  com.examp...udiodemo  E     [Construct]failed to CreateAudioCapturerNativeObject
     17:02:44.042   55177-55177   C01320/com.exa...diodemo/JsEnv  com.examp...udiodemo  W     [source_map145]the stack without line info
     17:02:44.043   55177-55177   A03D00/com.exa...diodemo/JSAPP  com.examp...udiodemo  E     Invoke createAudioCapturer failed, code is 6800301, message is system error
     ```
2. 确认权限申请成功后，需要调用audioCapturer.start起录音流开始录音，具体可参考[使用AudioCapturer开发音频录制功能](../harmonyos-guides/using-audiocapturer-for-recording.md)。
3. 音频录制需要在前台启动，启动后可以退后台（需要申请[长时任务](../harmonyos-guides/continuous-task.md)）。在后台启动录制将会失败。因焦点打断被暂停的录音流，后台重新启动录制也会失败，但是可以[设置静音打断模式](../harmonyos-guides/using-audiocapturer-for-recording.md#设置静音打断模式)，将打断策略从停止录音切换为静音录制。

## 分析结论

调用麦克风录音，属于隐私敏感功能，需要遵循系统的安全规范以及开发步骤。

## 修改建议

针对以上问题，排查并修复对应的功能。
