---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f94326d2c14a6edd4a278a459bd9b0c1172223d4f81a3141af8b3a81f5101bf1
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/YdB1-5BFRa2Y4w6OLUGBVQ/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA477D3D1D307780301BACE7A493AEE7771E65416342F65CDF520324B6243279)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/qGRX07loSICu-ZsE4CnS4g/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F598EE2CD00A6E354F4F34135C8CEBCB370A1FF0C45D4EF90400FA828DF33C0)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/-_GrcpaVSZqFhAAR3qCN4Q/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D9E754481E5FFA57276815BF34366E844B59B5737523E4214070934C5821D46)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/LMMaDAkaQEyCFPc5GHE2Ow/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=EACA9F49C51C11B66BF571CBFBF63AC7445FBEE2FAF31B37C898FEDE6B28371D)
