---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-screenshot
title: 截屏
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 截屏
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a5464a9f3a7222fcb507076d4cb5afd913794854bb3c30b55c3eb0ecfc558ae8
---

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备或模拟器。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/gZG-HxQERqug_WVYT5PDIw/zh-cn_image_0000002793023534.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4CEB6C8C01FE94264E20BE33D3DF366A1AD98BB605EF199FB99733D559F7AAE)，即可截取屏幕截图。

   截图的图片将直接显示在DevEco Studio中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/xjnipYXGTLaggZJQ5Wbcxg/zh-cn_image_0000002821823475.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A8731F8B2931503052F2C959BDF1B28DCE53134281DD386BC5440EB6AB1E12A)
4. （可选）在图片显示区域右击，选择**Copy Path/Reference...**可以查看截屏的本地存储路径或者在菜单栏下方查看本地存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/KYADGw2KRUSv8GWB-QMJQw/zh-cn_image_0000002792863566.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B17E63A952ACFBA9D6C96FD6A22B82279FD5CDDA99D082530F5180AF2966B1)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```
