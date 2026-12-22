---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-troubleshooting-0004
title: 应用打开时中断了听书功能
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 故障排查 > 应用打开时中断了听书功能
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:48+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:bc1fb452480dc9ff25bcfb608c906e0336fdce13891bdbd8a9a8e3adfd789140
---

## 问题现象

用户在使用听书功能的情况下，打开应用在广告页面时，听书功能被中断掉，进入应用后也没恢复。

## 定位过程

1. 应用中搜索AudioRenderer或者AVPlayer相关接口，查看应用是否有播放音频的功能，简单示例如下：

   ```ts
   audioRenderer.start((err: BusinessError) => {
     if (err) {
       console.error(`Renderer start failed, code is ${err.code}, message is ${err.message}`);
     } else {
       console.info('Renderer start success.');
     }
   });
   ```

   ```ts
   avPlayer.play((err: BusinessError) => {
     if (err) {
       console.error(`Failed to play,error message is ${err.message}`);
     } else {
       console.info('Succeeded in playing');
     }
   });
   ```
2. 应用中搜索AudioConcurrencyMode并发模式，查看应用有无使用音频会话，自定义音频中断策略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/XCbqsoLyQluXDSHmOUfTEQ/zh-cn_image_0000002797169176.png?HW-CC-KV=V1&HW-CC-Date=20261222T020948Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C96E86149C78D2D119DEF75182B7CC255BB8A97BDA03C939E3408B62D92F7BE "单击放大")

## 分析结论

1. 应用中未采用音频会话[AudioSession](../harmonyos-guides/audio-playback-concurrency.md#音频焦点策略)自定义音频中断策略，应用会按照系统默认焦点策略处理多个音频流之间的并发播放；
2. 先播听书音频流类型是电子书，后播音乐音频流类型是音乐时，按照[音频焦点策略](../harmonyos-guides/audio-playback-concurrency.md#音频焦点策略)，会停止先播听书音频流，使其永久失焦，即使后播音频流结束，先播的听书音频流也不会恢复播放。

## 修改建议

1. 在使用系统默认焦点策略的情况下，先播音乐的音频流类型是电子书，可调整后播音乐的音频流类型。
   * 调整后播音乐的音频流类型为游戏，这时的默认焦点策略是先播和后播的两个音频流并发播放，不会中断先播的听书功能，可通过调整音频流使用类型[StreamUsage](../harmonyos-references/arkts-apis-audio-e.md#streamusage)为STREAM\_USAGE\_GAME实现。
   * 调整后播音乐的音频流类型为闹钟或者语音信息，这时的默认焦点策略是暂停先播的听书功能，待后播音频流结束后，先播的听书功能会恢复播放，可通过调整音频流使用类型[StreamUsage](../harmonyos-references/arkts-apis-audio-e.md#streamusage)为STREAM\_USAGE\_ALARM或者STREAM\_USAGE\_VOICE\_MESSAGE实现。

2. 应用中采用音频会话[AudioSession](../harmonyos-guides/audio-playback-concurrency.md#音频焦点策略)自定义音频中断策略，AudioSession将在系统默认策略的基础上，进行适当的策略调整。
   * 应用设置音频会话为并发模式[CONCURRENCY\_MIX\_WITH\_OTHERS](../harmonyos-guides/audio-session-management.md#音频会话策略)，系统将直接采取并发策略，允许先播电子书和后播音频并发播放。
   * 应用设置音频会话为暂停模式[CONCURRENCY\_PAUSE\_OTHERS](../harmonyos-guides/audio-session-management.md#音频会话策略)，先播电子书和后播音频的系统默认焦点策略是停止先播电子书，设置的AudioSession会话策略为Pause模式，其优先级低于默认策略Stop模式，满足AudioSession调整原则，最终系统按照暂停策略(Pause)先暂停先播音频电子书，待后播音频结束后，先播电子书会恢复播放。
