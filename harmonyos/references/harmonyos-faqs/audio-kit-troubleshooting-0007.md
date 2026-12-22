---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-troubleshooting-0007
title: 退出视频播放页面后，还有短暂声音残留
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 故障排查 > 退出视频播放页面后，还有短暂声音残留
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:48+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:d64416094bbe5a4f05f8efa5d50feb36f4033ca4483573ac47f0f908ff2cf582
---

## 问题现象

页面中有正在播放的视频，此时退出页面，仍然有短暂的声音残留。

## 定位过程

查看应用的代码，搜索release关键词进行定位，查看在页面的相关生命周期（onDestroy()）中是否通过AVPlayer.release()方法销毁播放资源。当应用没有主动调用该方法进行资源的销毁时，视频播放依赖于系统的资源回收机制进行停止和资源释放，这个过程会延迟一个短暂的时间，导致退出页面后，还有短暂的声音残留。

## 分析结论

应用并未在页面的相关生命周期（onDestroy()或onPageHide()）中调用AVPlayer.release()方法销毁播放资源，导致退出播放页面后，仍然有短暂的声音残留。

## 修改建议

建议应用在页面销毁时主动停止并释放视频资源，参考[销毁播放资源](../harmonyos-references/arkts-apis-media-avplayer.md#release9)。
