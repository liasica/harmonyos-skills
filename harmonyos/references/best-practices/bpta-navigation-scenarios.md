---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-navigation-scenarios
title: 导航定位场景低功耗规则
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 前台任务低功耗 > 前台资源合理使用 > 导航定位场景低功耗规则
category: best-practices
scraped_at: 2026-12-29T10:56:55+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:3147b3b75bc44cdb56922b632e63bff8c57f7274c6fab55d4a0048bd26248678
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/9VUI4DpqR6KiyR083prHgw/en-us_image_0000003600082194.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=75E8BF06ED643C6D6B59F710EE627BCD76D9C5183566FBF6BEDC802E8BF63CEB)

## 结果对比

* 优化前：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/GvUP9__XQ3SMrJvIGS0DeA/en-us_image_0000003600142141.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=874BDCF3BA366F57CBBAE6703F35BFF4545BA6F25F40888AFE417A65A42DFB94)
* 优化后，图中字段证明系统低功耗方案使能成功（根据实验室测试功耗，功耗负载降低约43.89%。）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/TvHVFFLrQw6rObnrUE7cSg/en-us_image_0000003600201683.png?HW-CC-KV=V1&HW-CC-Date=20261229T025655Z&HW-CC-Expire=31536000000&HW-CC-Sign=0632008F2D88F36C1321D7050E3411E53E9D1A7E81B095F1B64BD88EA5D8CB5B)
