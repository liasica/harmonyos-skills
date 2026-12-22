---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/avsession-kit-faq-0003
title: 播控中心通知栏功能与权限常见问题
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音视频播控（AVSession） > 常见问题 > 播控中心通知栏功能与权限常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:52+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:7f56e7fd21941414abfb584b096019f18a5bbfcc843b94c2dad204c003a2d6b3
---

**Q：播控中心通知栏的触发条件、显示效果、删除效果以及常见问题分别是什么？**

**A**：

1. 通知栏播控显示方式：
   1. 正确接入AVSession：
      * 对于媒体类应用[接入AVSession](../harmonyos-guides/avsession-access-scene.md)，创建AVSession时需要选择会话类型（[AVSessionType](../harmonyos-references/arkts-apis-avsession-t.md#avsessiontype10)）为'audio'或者'video'。
      * 在创建完成AVSession后，还必须要设元数据，并至少注册一个控制命令（播放、暂停等），播控中心才能正常显示。
   2. 通知栏播控显示条件：

      正确接入AVSession后，通知栏播控页会随音频流启动时，通过AVSession发通知，此时可以正常显示通知栏播控。若通知栏播控消失，则下次应用内音频流启动时恢复。
   3. 通知栏播控自动删除：

      当播控中心状态为暂停状态时，会启动10min的计时，若持续10min均为暂停状态，通知栏播控将会自动删除。
2. 通知栏播控删除时的回调监听：
   1. 删除通知栏播控时，播控中心将发出pause命令，若已[激活AVSession](../harmonyos-references/arkts-apis-avsession-avsession.md#activate10)，可以通过[on('pause')](../harmonyos-references/arkts-apis-avsession-avsession.md#onpause10)监听到播控中心发出的pause命令。
   2. 通过监听长时任务取消：HarmonyOS6.0前，后台接入长时任务时，若删除通知栏播控，对应的长时任务将会被同步删除。HarmonyOS6.0后，删除通知栏播控后，将会发送长时任务通知，继续删除长时任务通知才会取消对应的长时任务。
3. 通知栏播控显示效果：

   参考[播控中心](../design-guides/broadcasting-control-0000001957017133.md)和[实况窗](../design-guides/system-features-live-view-0000001955186861.md)，播控中心是一种系统设计的实况窗。通知栏播控包括通知中心、锁屏页的播控展示。

**Q：浏览器应用在网页播放视频时，消息中心自动出现播控卡片，是否由系统自动触发？**

**A**：是的，播控卡片由系统自动触发。当网页中的音视频流启动时，系统会自动创建AVSession并接入播控中心，通知中心随之显示播控卡片。这是系统AVSession Kit的默认行为，无需应用手动接入AVSession。

**Q：通知栏实现播放、暂停控制是否需要ohos.permission.NOTIFICATION\_CONTROLLER权限？**

**A**：不需要。ohos.permission.NOTIFICATION\_CONTROLLER是系统权限，未开放给三方应用使用。通过AVSession Kit接入播控中心即可实现通知栏的播放、暂停控制，无需申请该权限。
