---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a18ae236fa7f4f44b5b50958030244c695dd0125c2232c2a4c31dd7b38b522a9
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/ZkK6ylc1Sw-kI4DXc2v9uw/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8C000A1FE4E69561D0E54E99E41644B0ACA8676A9560F6FC6D2A84588B9CB4C)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/z1qJi--aSl-KQWtkE6ajiQ/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=D645A48827BD9B6E37025A3BF20EBCE5401889B581813A5055839DE72BDE27CA)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/WmRf30h5Rs-Y7hdFTDVGhg/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=58E48B410F8A1988E283D1155C81603F01F066D75572A87E873A02129ABE376D)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/fV8aIVcuSqyZTU86Pi7XDA/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C7BD0BD2B42650DB4E6629BB9CE3895E0F7A1CFC0E3746FE08D30D7D79A32EA "点击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/Q3jaHxxTSFqf-BrbCKt00Q/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=512FD0AE0EF66AB8CC7811DF1B9B0279CBF6630F932F080795810DA56B19BAA8)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/z6yEsI39Sm2OXOwFjh2-fQ/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEE6030EDCB83B048FC132722336E0E9378A23ACFA65A0963D50E29371CD753)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/XwdqcT_eQGKeZzBvIk468g/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AA8FF1C115D25C6F8874604DF527D9C739B48CEAF31AA05F498CB122D2B11FF)
