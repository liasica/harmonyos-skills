---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e2d2710a683ba6e943d9d794a347d9b0021a98d3fd7b3c88c43547fd86fd3da6
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/HjySOFIzT8-n3OKIxRypLw/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=760AFDC9C3FEF4A1A65393258CF9077AB0A4D30085934D799F83E361052BFF65)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/XNc7UsrXRFulHFaGJ8g8kA/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C390529DA847B7C4104B498C062BEC2734DC2C4DB81BFFC951DED2D4B1B6EF2)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/IhZJzWrmToSnlbjzRZV-nA/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6619E74E4A881EA41DD34F86AA027743AD8F2476942533C975CD81918273E95D)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/sB4hVqYDSPKET4KZdo6K1Q/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BB3FF6F328CCD5B9E7692C87F380DABDBA452CE83CA93D1C9E1A4ADBE5C071D "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/YJbmjj_aTsu4bRNqTADf7A/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D596210286A4CB6F0ACFAF03C2DB49FAE1FFA443EF45F84EF959CA81DA4C38)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/qz-gtVgMRAipImM048zqnA/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=25730BBF0D75CD5906B7C9A2B7A023E1EC5D30DA3F7B2F6D61D4C7589E4842F0)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/QkIJAB2CRJK3q4GH201lNQ/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EE3B88D2BE6E271E0E0D0EB097CB0959498F80F88B692419DF973B41F7AF2F5)
