---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-profile-manager
title: Profile Manager
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > Profile Manager
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:8304422986ff9c17079c7320384d9332f766bc9aa67459825fd068567e450b47
---

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/If0lY7FESkS9p3woC0nVfw/zh-cn_image_0000002838590815.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D81EE91436AABF99E0BEE843E6E0A5798EBB200DDF9AF6551B40BA6CC604858 "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/nd798RegS6CaMxGeENfkwg/zh-cn_image_0000002838590817.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F03B36ADFDA4B3E8DB9F6ED0AF6B1ECEA1EB4E12F90B70416A16CD02DD5B092 "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](ide-previewer-multi-profile.md)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/_Gr4tgQtSd6lnXJkhapdwQ/zh-cn_image_0000002810430906.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A515889DF2F92DC3B6B381F2018EEB84CB0CE294DF26E19C93E63A7C33B078)
2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/XkWQ776aTC6E3AlqqeL0UA/zh-cn_image_0000002838710831.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=68752687EDF0268B258D8AFDDA9DE35D5D8670655A742A34C8B8806D36ACCFD6)
3. 在**Create Profile**界面，填写新增设备的信息，如**Profile ID**（设备型号）、**Device type**（设备类型）、**Resolution**（分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/4Q2kPC2bSDuMSwJAktrz9Q/zh-cn_image_0000002810590902.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=474CB13A61CFE1B8DA0FD170E68BA8CAA203A78C991C1554D053E76A679956C4)
4. 设备信息填写完成后，单击**OK**完成创建。
