---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-navigation-scenarios
title: 导航定位场景低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 导航定位场景低功耗规则
category: best-practices
scraped_at: 2026-12-19T07:35:35+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:699aad93f2a985cb6b2f740a4fece12bab82386390fccedff698f54b03d0eebf
---

## 规则

* 导航类应用需设置正确的应用类型，并使用系统自带的导航场景音效算法，避免冗余处理。
* 在导航类应用无语音播报等语音输出时，禁止持续向系统写入音频空数据。

## 开发步骤

为了避免导航类应用无法使用系统低功耗方案，确保正确设置usage类型。配置音频渲染参数并创建AudioRenderer实例时，设置usage类型为audio.StreamUsage.STREAM\_USAGE\_NAVIGATION。

```typescript
import { audio } from '@kit.AudioKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_44100,
  channels: audio.AudioChannel.CHANNEL_1,
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_NAVIGATION,
  rendererFlags: 0
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};
audio.createAudioRenderer(audioRendererOptions, (err, data) => {
  if (err) {
    hilog.error(0x0000, 'Sample', `Invoke createAudioRenderer failed, code is ${err.code}, message is ${err.message}`);
    return;
  } else {
    hilog.info(0x0000, 'Sample', 'Invoke createAudioRenderer succeeded.');
    let audioRenderer = data;
  }
});
```

## 调测验证

* 通过以下命令查看日志确认：

  ```screen
  hdc shell
  hilog | grep usage
  ```
* 执行效果如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/ht_I7OGmTdOrkzsaYpYJ4w/zh-cn_image_0000002810551306.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=570AA177B993BCFBCD3309EFD16690B5E45E26FD52C57688F622337C7AF8EDDC "单击放大")

## 结果对比

* 优化前：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/ixYU6mGtT7yJYBIJLI5FBw/zh-cn_image_0000002838671241.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2D29CAC51D55C62B2CF7A7C3DBDFB14022B2046E1CD4E85BACCB80BDC524847 "单击放大")

* 优化后，图中字段证明系统低功耗方案使能成功（根据实验室测试功耗，功耗负载降低约43.89%。）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/IYCkcTsnQU-Lt_0X6OBSPg/zh-cn_image_0000002810391300.png?HW-CC-KV=V1&HW-CC-Date=20261218T233535Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E2720F4D74F760C584C196F6B86D19D5F9383AAE8367FD2EB7B3B5AA3C47EC7 "单击放大")
