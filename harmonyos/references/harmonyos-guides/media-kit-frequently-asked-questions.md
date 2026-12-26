---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/media-kit-frequently-asked-questions
title: Media Kit常见问题
breadcrumb: 指南 > 媒体 > Media Kit（媒体服务） > Media Kit常见问题
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:41+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:fe37735705755ecf0a97477a7043658e24d64d4d0fad057f7a86b7146d22f586
---

## 常见问题

### AVPlayer播放RTSP视频流时，修改播放地址并重建Surface导致画面黑屏

**问题现象**

当AVPlayer播放RTSP（Real Time Streaming Protocol，实时流传输协议）视频流，并处于initialized状态时，修改播放地址并重建Surface导致画面黑屏。

**可能原因**

当AVPlayer已处于playing状态时，切换页面不会重新进入initialized状态，页面B的surfaceId无法生效，导致视频渲染到无效Surface，出现黑屏现象。

**解决措施**

在页面切换时主动更新surfaceId：当切换到带视频的页面时，获取当前页面XComponent的surfaceId，并设置到AVPlayer上。setSurface()必须在播放器处于initialized状态之后、prepared状态之前调用。

SurfaceId获取方式可参考[getXComponentSurfaceId](../harmonyos-references/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9)，需要在Surface实际创建完成后调用才能获取到有效值。

### 实现AVPlayer相关功能时直接运行和调试运行出现运行效果不一致

**问题现象**

直接运行时surfaceId赋值经常失败，但调试运行（打断点）时能稳定赋值成功。

**可能原因**

在调试运行阶段，断点暂停了执行流程，恰好给了Surface创建完成的时间窗口。调试模式下断点引发了延迟，Surface有足够时间完成创建。

在直接运行阶段，getXComponentSurfaceId需要在Surface实际创建完成后调用才能获取到有效值。直接运行时，onLoad回调触发时Surface可能尚未创建完成，导致获取到空的或者无效的SurfaceId。

**解决措施**

在页面切换时主动更新surfaceId：当切换到带视频的页面时，获取当前页面XComponent的surfaceId，并设置到AVPlayer上。setSurface()必须在播放器处于initialized状态之后、prepared状态之前调用。

SurfaceId获取方式可参考[getXComponentSurfaceId](../harmonyos-references/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9)，需要在Surface实际创建完成后调用才能获取到有效值。
