---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-screenshot
title: 截屏
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 截屏
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:8f74e4ca3597310ac89b586cedde74a7288bcc8e015686d4c67914cda043e8de
---

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备。
2. 点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/rU7zaPVJRXaQ8IAO2QFrCA/zh-cn_image_0000002798591418.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F2560090A68A0079767630C607E8854F8D2DBA504589A60FFFF7075481B0ACD "单击放大")图标打开日志面板，选择HiLog。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/eT8-Ar5gTseMemwpcUx1-Q/zh-cn_image_0000002827031311.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1075619454EB875E6996C281B6ED2605A3D4703FDF6AD39A06DC105DD36D6E4 "单击放大")，选择保存路径后即可截取屏幕截图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Mb5kj1zCTayw6dT0OnchBg/zh-cn_image_0000002798751336.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B76E1421D7EB9BD61B8BB7598936EDA817A6FF208F9AA121F52B3143D142D27)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```
