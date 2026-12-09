---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-profile-manager
title: Profile Manager
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > Profile Manager
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4b84d01594c8db6d945b460de4be8d7c10ae8c110fda0bf15ddfab8d9aa0552b
---

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/NEqjF8imTqKduwajNsrD-w/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE873DF4FF4B198EC09C138D4AA4FC0F2761BE0B0F7CE8CD2DE2B234702F8E2C "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/PM18lt2QTOagKqrZ6rH00g/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFBBCD8EA1BAA12A75582408B0459F250F969D79D8821153711EE04C7602629E "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](ide-previewer-multi-profile.md)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/7hwK1rQeR7iB2DdQ2wj_CQ/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=D063F880CDAE87E6B4459559BECFECDCADC90ED0DDC99E99640EC9A75C6E972F)
2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/wIKAhRXiQuSk-vh0wJxigw/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B8C4D6B2F9657D6C55099C16F9CB016F6ABBD55D2A1EDC92184D74C3BEF2619)
3. 在**Create Profile**界面，填写新增设备的信息，如**Profile ID**（设备型号）、**Device type**（设备类型）、**Resolution**（分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pDYO-Mu3SzigvFC35V7smg/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FADF55756A552CA9384B900C6195910506648AA0FF89D158007D1C1F5B7E5E7)
4. 设备信息填写完成后，单击**OK**完成创建。
