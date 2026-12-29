---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-audio-ripple-animation
title: 基于AudioRenderer和AudioCapturer实现音频波形动画
breadcrumb: 最佳实践 > 行业场景解决方案 > 影音娱乐 > 基于AudioRenderer和AudioCapturer实现音频波形动画
category: best-practices
scraped_at: 2026-12-29T10:56:52+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:c51925dbd77653172a02a9b210a6b76d46593605d00f4098db8afe6028b74257
---

## 概述

音频波形动画是音频数据的线性波形显示，其中，水平X轴用于衡量时间，垂直Y轴用于衡量振幅，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/BQw44n7AR9KV9MuYg793PQ/en-us_image_0000003600201395.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=59CA37479F77F6E1B5C0D7A32FE011DACBA697D20B90CC67ECD216A1ABAD8605)

由于音频波形可以清晰地显示振幅变化，因此非常适合于直观显示声音、音乐等的音量大小变化，常用于用户在录音或播放录音过程中实时展示音量大小的场景。

本文将介绍以下两种音频波形场景的实现：

* [基于AudioRenderer实现音频播放波形](bpta-audio-ripple-animation.md#基于audiorenderer实现音频播放波形)
* [基于AudioCapturer实现音频录制波形](bpta-audio-ripple-animation.md#基于audiocapturer实现音频录制波形)

## 实现原理

dBFS是描述音频信号在数字系统中的幅度的单位，在波形显示中，通常使用dBFS衡量数字音频中的信号强度。其计算公式如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/qsdO8r-fRUWsrhK6_Sme2Q/en-us_image_0000003600081907.png?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=51022699955C1A00C77F0712406DA1290C005790D3B4800A1C8851251DD328FE)

其中，A表示当前采样点的振幅值（即该时刻音频数据的瞬时数值）。Amax表示在当前位深下，系统所能表示的最大振幅值。

在波形动画实现中，首先将音频采样数据转换为dBFS值，然后将这些值映射为画布上的垂直高度，并通过动画逐帧向左平移，重复以上步骤后，即可实现音频波形的动态显示。

## 基于AudioRenderer实现音频播放波形

### 场景描述

开发者在开发录音播放等场景时，为了体现当前播放音量的大小，需要实现音频播放波形，下面将介绍如何基于AudioRenderer实现音频播放波形。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/4-O6cnvyRtSJTB7-mGb0Og/en-us_image_0000003600141854.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B5EC88BCF91B3FB2E7C18926D15323BA64C0D48536F1141655B7109767ABA0)

### 实现原理

在基于[Interface (AudioRenderer)](../harmonyos-references/arkts-apis-audio-audiorenderer.md)实现音频播放波形场景中，需要定时计算获取音频的dBFS。因为需要定时绘制dBFS，所以需要计算这一段时间内的平均音频位深。然后，根据平均位深计算当前的dBFS，将对应高度的线条绘制到画布上。最后，通过动画移动画布，从而实现音频播放波形。

### 开发步骤

1. 初始化AudioRenderer，在回调函数writeData()中需要计算位深的总数，便于后续计算其平均值。

   ```typescript
   this.renderer.on('writeData', (buffer: ArrayBuffer) => {
     let lastLen: number = this.fileSize - this.readOffset;
     let readLen: number = lastLen >= buffer.byteLength ? buffer.byteLength : lastLen;
     try {
       fileIo.readSync(this.playFile?.fd, buffer, { offset: this.readOffset, length: readLen });
     } catch (error) {
       Logger.error(TAG, `writeData error. message:${(error as BusinessError).message}`);
     }

     this.readOffset += readLen;
     AppStorage.setOrCreate('RWOffset', this.readOffset);
     if (this.readOffset >= this.fileSize) {
       this.readOffset = 0;
     }
     // sum samples
     let samples: Int16Array = new Int16Array(buffer);
     for (let i = 0; i < samples.length; i++) {
       let val: number = samples[i] / Constants.VOLUME_MAX;
       this.sampleValSum += val * val;
       this.sampleValCnt += 1;
     }
   });
   ```

   **说明** 

   为了后续波形显示，此处在处理音频数据时，将当前获取的位深进行了平方。
2. 根据音频数据的位深计算对应的dBFS。例如，在画布移动6px后，根据这段时间的总位深sampleValSum及其采样的数量sampleValCnt计算平均位深，再根据平均位深计算这段时间的dBFS。

   ```typescript
   calculateDecibel(): number {
     if (this.sampleValCnt === 0) {
       return 0;
     }
     let rms: number = this.sampleValSum / this.sampleValCnt;
     // calculate dBFS
     let dBFS: number = Math.max(Constants.MIN_DB, Math.min(0, 20 * Math.log10(rms)));
     this.sampleValCnt = 0;
     this.sampleValSum = 0;

     return (dBFS + Math.abs(Constants.MIN_DB)) / Math.abs(Constants.MIN_DB);
   }
   ```
3. 将数据绘制到画布上，通过移动画布实现音频波形动效。

   ```typescript
   drawOnPlay(): void {
     let drawCanvas = this.forwardCanvas;
     let xPos = this.drawXPos + this.dWidth + 2 * Constants.LINE_SPACE;
     if (xPos >= 2 * this.dWidth) {
       drawCanvas = 1 - drawCanvas;
       xPos = xPos % (2 * this.dWidth);
     }
     let context: CanvasRenderingContext2D = drawCanvas === 0 ? this.context0 : this.context1;
     let h: number = this.audioRendererMgr === undefined ? 0 :
       this.audioRendererMgr.calculateDecibel() * (this.dWidth / Constants.CANVAS_ASPECT_RADIO);
     // draw straight lines
     context.lineCap = 'round';
     context.lineWidth = 2;
     context.strokeStyle = 'rgba(10, 89, 247, 0.6)';
     context.beginPath();
     context.moveTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO);
     context.lineTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO + h);
     context.moveTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO);
     context.lineTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO - h);
     context.stroke();

     this.drawXPos += Constants.LINE_SPACE;
   }
   ```

## 基于AudioCapturer实现音频录制波形

### 场景描述

开发者在开发通讯软件的语音录制发送、音乐录制等场景时，为了体现当前录制音量的大小，需要实现音频录制波形。下面将介绍如何基于AudioCapturer实现音频录制波形。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/tjzlxY8PRWmeaoO6r5OmMg/en-us_image_0000003600201396.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FC1FD7FE31C4C92103A4584F8C1D1313A0E208816C3F57E7976DB9467D7C3CB)

### 实现原理

在基于[Interface (AudioCapturer)](../doccenter-references/api/arkts-apis-audio-audiocapturer.md)实现音频录制波形场景中，需要在readData()的回调函数中获取对应的位深，再计算对应的dBFS，其他实现步骤与基于AudioRenderer实现音频播放波形类似。

### 开发步骤

1. 初始化AudioCapturer，在回调函数readData()中需要计算位深的总数，便于后续计算其平均值。

   ```typescript
   this.capturer.on('readData', (buffer: ArrayBuffer) => {
     let options: WriteOptions = { offset: this.writeOffset, length: buffer.byteLength };
     fileIo.writeSync(this.recordFile?.fd, buffer, options);
     this.writeOffset += buffer.byteLength;
     AppStorage.setOrCreate('RWOffset', this.writeOffset);
     // sum samples
     let samples = new Int16Array(buffer);
     for (let i = 0; i < samples.length; i++) {
       let val = samples[i] / Constants.VOLUME_MAX;
       this.sampleValSum += val * val;
       this.sampleValCnt += 1;
     }
   });
   ```
2. 根据音频数据的位深计算对应的dBFS。例如，在画布移动6px后，根据这段时间的总位深sampleValSum及其采样的数量sampleValCnt计算平均位深，再根据平均位深计算这段时间的dBFS。

   ```typescript
   calculateDecibel(): number {
     if (this.sampleValCnt === 0) {
       return 0;
     }
     let rms: number = this.sampleValSum / this.sampleValCnt;
     // calculate dBFS
     let dBFS: number = Math.max(Constants.MIN_DB, Math.min(0, 20 * Math.log10(rms)));
     this.sampleValCnt = 0;
     this.sampleValSum = 0;

     return (dBFS + Math.abs(Constants.MIN_DB)) / Math.abs(Constants.MIN_DB);
   }
   ```
3. 将数据绘制到画布上，通过移动画布实现音频波形动效。

   ```typescript
   drawOnRecord() {
     let drawCanvas: number = this.forwardCanvas;
     let xPos: number = this.drawXPos + this.dWidth + Constants.LINE_SPACE;
     if (xPos >= 2 * this.dWidth) {
       drawCanvas = 1 - drawCanvas;
       xPos -= 2 * this.dWidth;
     }
     let context: CanvasRenderingContext2D = drawCanvas === 0 ? this.context0 : this.context1;
     let h: number = this.audioCapturerMgr.calculateDecibel() * (this.dWidth / Constants.CANVAS_ASPECT_RADIO);
     // draw straight lines
     context.lineCap = 'round';
     context.lineWidth = 2;
     context.strokeStyle = 'rgba(10, 89, 247, 0.6)';
     context.beginPath();
     context.moveTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO)
     context.lineTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO + h);
     context.moveTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO)
     context.lineTo(xPos, this.dWidth / Constants.CANVAS_ASPECT_RADIO - h);
     context.stroke();

     this.drawXPos += Constants.LINE_SPACE;
   }
   ```

## 示例代码

* [实现音频动效](https://gitcode.com/harmonyos_samples/audio-ripple-animation)
