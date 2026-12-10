---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-profile-manager
title: Profile Manager
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > Profile Manager
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:232577907d90a0b99c0d2b5c875ac3f4d4a38909b22e906853678de96e3d1769
---

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/depalIsvS3e_QziIJzQoyA/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FE73C2EA2DE9CF7F934E9C762450A04119E0F577F6F0C8D2EC4501DBB03C709 "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Ld0hbYX9SVqZcbqMl3LJKw/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AA6BB865172D6DAC84CD06C9F10CA3BDB788C0026A8F23D3B3F75ADF35694CF "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](ide-previewer-multi-profile.md)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/KqENWo6aS8Wq_eniiPkQcA/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E1ABB5AED8935F849CF142CB189509C818918C5CC7E329A498352C6C25483B4)
2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/K56Vv337SN-2Ns-jMipg_A/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADB0E6837550DB716FAE93E58ED3BC349E74903678F92A6B0383F08D50B56408)
3. 在**Create Profile**界面，填写新增设备的信息，如**Profile ID**（设备型号）、**Device type**（设备类型）、**Resolution**（分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/lCIYK-OdROmR6eyC_wNnZA/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=23E25D5F19ABE4A9FF2D9FE4BC9C03F44936968052F935222D12F679D4887E02)
4. 设备信息填写完成后，单击**OK**完成创建。
