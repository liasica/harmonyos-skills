---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-profile-manager
title: Profile Manager
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > Profile Manager
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e33e115df52f62b6dad68ca111daafe5d4598d6c66c38f12d6681ef30f17c219
---

由于真机设备型号众多，不同设备型号的屏幕分辨率可能各不相同。因此，在HarmonyOS应用/元服务开发过程中，为了适配多种设备型号，可能需要查看不同设备上的界面显示效果。对此，DevEco Studio的预览器提供了Profile Manager功能，支持开发者自定义预览设备Profile（包含分辨率和语言），从而可以查看HarmonyOS应用/元服务在不同设备上的预览显示效果。当前支持自定义设备分辨率及系统语言。

定义设备后，可以在Previewer右上角，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/dpM6fIuNScyZFM1upumphg/zh-cn_image_0000002821742423.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE174558F26FC34E346C0D33FFE18103B53233F36CBD45C8C49AD6D8589F3B3D "单击放大")按钮，打开Profile Manager，切换预览设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/0Ttd8Jk-Sh6pcIPdoIoIHQ/zh-cn_image_0000002792862514.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=92F429ADF6868B76DE443B950BB668ED53695CDF72DAEF5827F365C86C6024D8 "单击放大")

同时，Profile Manager还支持多设备预览功能，具体请参考[查看多端设备预览效果](ide-previewer-multi-profile.md)。

下面以自定义一款Phone设备为例，介绍设备Profile Manager的使用方法。

1. 在预览器界面，打开Profile Manager界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/enPR3Rd7TLyiLYrholPPzA/zh-cn_image_0000002792862508.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=070CDC4B70C2CF09DF94C4FDF05114FAA243B178864A01AB211BFBC93473CAC0)
2. 在Profile Manager界面，单击**+ New Profile**按钮，添加设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/JdiWJo80QF64HRavilCIBw/zh-cn_image_0000002821742419.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA9FBE87056AB96379F6B752835EB85DDF43567DC76FF91AB41764F3E6630DC8)
3. 在**Create Profile**界面，填写新增设备的信息，如**Profile ID**（设备型号）、**Device type**（设备类型）、**Resolution**（分辨率）和**Language and region**（语言和区域）等。其中Device type只能选择module.json5中deviceTypes字段已定义的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/5IYu9hmbTHGl6QV-Mc2Edw/zh-cn_image_0000002793022474.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF75FAB0CAD4332E3E90D74700B0CB5ECEF1C88899E62ED7673C482D344C33F9)
4. 设备信息填写完成后，单击**OK**完成创建。
