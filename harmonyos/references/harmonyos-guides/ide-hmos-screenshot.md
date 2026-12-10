---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-screenshot
title: 截屏
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 截屏
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5fb9b3b2ef53022534609864c1a5b92a10c1b24b9c5c34f8e83ce475c6630e2d
---

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备。
2. 点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/jnwuaoDFQBWzdbR7ja_POQ/zh-cn_image_0000002798591418.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3280268ACF9BDCA77AA243D82107C05683350D6D88BE9FB3D959B229ABE4BE "单击放大")图标打开日志面板，选择HiLog。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/atUB7uPxSTmtBj6jDr7wZA/zh-cn_image_0000002827031311.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=138C090181F5141CE45E51BBED240EC16FF069616C4C8F2F5BBC4CB6C0EEB5F8 "单击放大")，选择保存路径后即可截取屏幕截图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/-T_qoGcWSWmsGDbpPICVgA/zh-cn_image_0000002798751336.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=409C9C7128C6238981F04B2DECDCE6E66D332B3695145B3494DB1D4AAFB629DB)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```
