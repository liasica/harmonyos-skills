---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/audio-kit-troubleshooting-0006
title: 播放视频，耳机断开链接后暂停播放，再次链接后未恢复播放
breadcrumb: FAQ > 媒体开发 > 音频和视频 > 音频（Audio） > 故障排查 > 播放视频，耳机断开链接后暂停播放，再次链接后未恢复播放
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:48+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:f5ff81237d817966fcadb4963005898b736386b59dbe58c5597f917040572864
---

## 问题现象

播放视频，耳机断开连接后暂停播放，耳机再次连接后未恢复播放。

## 定位过程

1. 检查是否有音频设备连接状态发生变化的监听。
2. 如果有监听，检查在监听函数里是否有再次连接后开启播放的逻辑。

## 分析结论

未增加音频设备连接状态的监听函数或无再次连接时播放视频的逻辑，导致耳机再次连接时无法继续播放。

## 修改建议

有线耳机或无线蓝牙耳机添加音频设备连接状态发生变化的监听，在监听里完成再次连接后开启播放的逻辑。

```ts
import audio from '@ohos.multimedia.audio';

@Entry
@Component
struct AudioConnectPlayExample {
  private controller: VideoController = new VideoController();
  private videoSrc: string = 'https://xxxxxxxxxx.mp4'; // 具体的视频地址
  private audioManager = audio.getAudioManager();
  private isPlay = false;

  aboutToAppear(): void {
    let audioRoutingManager = this.audioManager.getRoutingManager();
    // 注册音频输出设备改变状态事件
    audioRoutingManager.on('deviceChange', audio.DeviceFlag.OUTPUT_DEVICES_FLAG,
      (deviceChanged: audio.DeviceChangeAction) => {
        // 设备连接状态变化，0为连接，1为断开连接
        if (deviceChanged.type === 1 && this.isPlay) {
          this.controller.pause();
        } else if (deviceChanged.type === 0 && !this.isPlay) {
          this.controller.start();
        }
      });
  }

  aboutToDisappear(): void {
    let audioRoutingManager = this.audioManager.getRoutingManager();
    // 注销音频输出设备改变状态事件
    audioRoutingManager.off('deviceChange');
  }

  build() {
    Column() {
      Video({
        src: this.videoSrc,
        controller: this.controller
      })
        .onStart(() => {
          this.isPlay = true;
        })
        .onPause(() => {
          this.isPlay = false;
        })
    }
  }
}
```
