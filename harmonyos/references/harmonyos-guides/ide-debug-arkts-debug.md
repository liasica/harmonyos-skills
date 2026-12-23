---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c8957191915b2c5c3a32feecedc44e520d73c4a7f2b43fd1f6d7ee737ae5d859
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/Sg-Bc9mBQ7O_DJzy6aYwqg/zh-cn_image_0000002810591490.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=A869305CF1C7F347F93F32D3FD239CC4AC56BBD99BA8018BFDD3A644E43EA6A4)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Nx1OskxnTI-JcLTPLZMIQA/zh-cn_image_0000002810431496.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62CBA58860951A4AB6494560E5A48885F6AD8D122470AF260EC7C66DE0676B8)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/6B3swvu5Q-2x9RejxLT27g/zh-cn_image_0000002838711411.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=F064C934ED81DA111DF1042CD68657934776732B905BFCBECE371963953C8AF3)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/Jy59aAztSamPBxQcANCKVg/zh-cn_image_0000002838591405.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF5888E6C39D448E727A66D6F2F31B44C69DEDC424DBE2ED52D5A495E566B97 "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/iC0iekJyQ4WjMPXqkU5HTQ/zh-cn_image_0000002810431490.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=06EA049EB3B3B022AF190426707A82919D52FE573ACC3C01428C44B807EC57C3)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/-wLjjJ54QOmbwX6qpD4jRA/zh-cn_image_0000002810431488.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=021BF0132C1CC617017A5060CCA87A0C458F00CBCFCB606FEF5ADC75D65D14A9)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/NakvnIEGQYehilSN7RZtfw/zh-cn_image_0000002838591403.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71FD17C89CDCD55ADE168B1945AC6843BEE1D7FDFB7D70583233E8C5263A48C)
