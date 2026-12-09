---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-customize-screen-configuration
title: 自定义屏幕配置
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 修改模拟器 > 自定义屏幕配置
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:78c36e60327d35c78bb1c4a4b46bd341676207fcf57594813876a413c1c90ea9
---

从DevEco Studio 6.0.0 Beta1版本开始，模拟器支持自定义屏幕配置，支持在创建新的模拟器时自定义，具体请参考[创建模拟器](ide-emulator-create.md)，或者对已创建的模拟器进行修改，具体参考以下步骤。

## 使用约束

* Phone类型的模拟器支持自定义屏幕配置。
* 从DevEco Studio 6.0.1 Beta1版本开始，新增Foldable、Tablet和2in1类型的模拟器支持自定义屏幕配置。
* 从26.0.0版本开始，新增Car类型的模拟器支持自定义屏幕配置。

## 操作步骤

1. 在模拟器关闭状态下，点击模拟器的修改按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/aXxonB5XQbOxg4B6z_HoNg/zh-cn_image_0000002821821977.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDFD9A48F85108B3ACDC880F73A091B41FCA3145168561D9B4A39FAE9421F0C1)，进入Virtual Device Configure界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/WxJOjiNhQay35nXXnFJacA/zh-cn_image_0000002793022026.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8B5D638ED1804BF2B99EF9A73394291A83D70C45318FC338056A113E5ACE25D "单击放大")
2. 点击**Customize**按钮，可以自定义设备的屏幕尺寸、分辨率和DPI配置，取值范围参考界面提示。
   * **Screen size：**屏幕的对角线长度，单位为inch。
   * **Resolution**：分辨率，宽度和高度，单位为px。
   * **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。

   确认所有参数后，点击**Finish**完成修改，并保存为新的预置配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/lYgfD8L8T9OACgf7Dc31Gw/zh-cn_image_0000002821741983.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=03818E3723C87D7C8E960352EC859689FFEE750E34D15623EEBA99C952B642A8 "单击放大")
