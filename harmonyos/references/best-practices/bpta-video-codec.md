---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-video-codec
title: 视频场景编解码低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 视频场景编解码低功耗规则
category: best-practices
scraped_at: 2026-12-19T07:35:35+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:9b0efc4981bf5c1c389dbaa98b6efaddacddb52ffff0ef0d4caaf5a14a36be49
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/YnyP1PxWT1mxfBDNd4ps0w/zh-cn_image_0000002838671705.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17FABB3B139A750BE532E75CF75941D4742D7B95BCDB0EFC6510F5E99D68E9E "单击放大")

* 方法二：通过DevEco Studio Profiler抓取systrace

  具体使用方法请参考[基础耗时：Time分析](../harmonyos-guides/ide-insight-session-time.md)。通过systrace确认av\_codec\_service进程的负载，如下图所示。业务频繁唤醒且有实际函数运行，说明视频处于硬解码状态。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/pL8UmQreR76GWGuQWhX7Pg/zh-cn_image_0000002838551687.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=093FD504076803E0325697AB5ED6EDFC237115A43C29B13B484C68C95DF21E53 "单击放大")
