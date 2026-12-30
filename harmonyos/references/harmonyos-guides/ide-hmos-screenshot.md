---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-screenshot
title: 截屏
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 截屏
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:9ee0b9ce0a8912438800d97305950f0d672be5be1d407ca5f130ef174f9c764c
---

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备。
2. 点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t1iszGdSRsqsxur3PY_AuA/zh-cn_image_0000002838367197.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=817744900A948AFE66137428354A06CDF8FB28771F03E217D2739E6E3B91A4D8 "单击放大")图标打开日志面板，选择HiLog。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/EHFV-LbqSa-oQVmyPBVBTQ/zh-cn_image_0000002810327266.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=55B03FD5E906AE62B1243FDB2322BC00A8BF9657C95DEFE3D06C0FF4F7798650 "单击放大")，选择保存路径后即可截取屏幕截图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/wYcgR1e0Sdmiqw6xoedWRQ/zh-cn_image_0000002838447205.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=A945E20546BDF6020D95C8F3C25C4C245BDA5E32101A73605008BC9DE6525E13)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```
