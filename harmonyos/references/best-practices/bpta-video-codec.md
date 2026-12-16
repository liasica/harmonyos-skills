---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-video-codec
title: 视频场景编解码低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 视频场景编解码低功耗规则
category: best-practices
scraped_at: 2026-12-16T17:15:24+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:3313b64a29c9ef7a6bce432aa7aa7c86ef8fbe9c2b426fee232cf1934816c4fc
---

## 规则

* 视频应用需使用视频硬件编解码器。
* 视频场景应使用专用硬件解码器(VDEC)，其功耗效率显著优于CPU软解码。因此，应使用平台的视频硬件编解码器进行视频播放。

## 开发步骤

调用OH\_AVCodec相关接口，使用视频硬件编解码器处理视频。

```cpp
// To create a decoder using a codec name, if the application has special requirements, such as selecting a decoder that supports a certain resolution specification, 
// the capability can be queried first, and then the decoder can be created based on the codec name.
OH_AVCapability *capability = OH_AVCodec_GetCapability(OH_AVCODEC_MIMETYPE_VIDEO_AVC, false);
const char *name = OH_AVCapability_GetName(capability);
// Create a decoder through mimetype
// Hard solution: Create H264 decoder. When there are multiple optional decoders, the system will create the most suitable decoder
OH_AVCodec *videoDec = OH_VideoDecoder_CreateByMime(OH_AVCODEC_MIMETYPE_VIDEO_AVC);
// Hard solution: Create H265 decoder
OH_AVCodec *videoDecH = OH_VideoDecoder_CreateByMime(OH_AVCODEC_MIMETYPE_VIDEO_HEVC);
```

## 调测验证

* 方法一：在命令提示符窗口中，输入hdc shell top命令，查看当前系统的top进程的CPU占用率。如果av\_codec\_service进程的CPU负载率超过 5%，则说明视频硬解码已启用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/x9A_TO3GSue0VsTl25m4Og/zh-cn_image_0000002835387553.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ECAB461BAD9F5DA1602C27E7D314C39936F3BEEAD85B430D098F25A92973852 "单击放大")

* 方法二：通过DevEco Studio Profiler抓取systrace

  具体使用方法请参考[基础耗时：Time分析](../harmonyos-guides/ide-insight-session-time.md)。通过systrace确认av\_codec\_service进程的负载，如下图所示。业务频繁唤醒且有实际函数运行，说明视频处于硬解码状态。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Y5FEtnqaQDGIl-_DGq2WhQ/zh-cn_image_0000002835547525.png?HW-CC-KV=V1&HW-CC-Date=20261216T091524Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E8DCCE304188F49C6ECFE60CD8B6821AFC76194FB8D8B3618D808F1BF17E1BD "单击放大")
