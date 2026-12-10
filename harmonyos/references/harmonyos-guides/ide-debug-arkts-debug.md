---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:0995616f7e7b523469605e5206a3d63c631b526fe4739ffd008096d3fad5d755
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/auPMkmaKSOCTpg54INgYzg/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CDABA1ACB4CF2E3CE1BD189600D6CE2955E52BEEAEF7CBB037928C27B8F7B87)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/ME0de3FpQ7mZYpi1EOfNTQ/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=47DA4D1708152DEB5D1B2242593D3F3DC7E41336C561999B4EAE8D05F3212FAE)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/5JtZ3QV8QOiP1Pjb_6OJVQ/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3EC895354F302AF7156BEAC367C732D431FB9682F1A60D516BC417270BCC919)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/xokMSPH5THqF5GgP6RRbMA/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=220497D39E9D976E6D20F917FCD5E6C79364A0939820F2BD2D2354B593BE887A "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/iZm_8sm7RO6GyGzTliYcMA/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3EB4CD35D5A8B3CD24EECF0E64C70AB405A8ADC30AF7C25FE93B6F49E12B088)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/1UgKRDqLSZ27mOI7S4f0-g/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C961914F638F1EAAC7201D2454BA7DBBAB1DC1FE9C43F25B28B969D1B80402)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/QgALWJhxQyarp8U0vD6qMA/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=C872B9FF4A24D7C4FB4E8F7E3F96CF502B155F12D36ADF087A147B91C828274B)
