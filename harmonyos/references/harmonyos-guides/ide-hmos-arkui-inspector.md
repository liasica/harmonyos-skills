---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:64b1471e1d82682c312eecd8193b4288a83c45b39fe70229cfc1d495caa56346
---

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](ide-hmos-arkui-inspector.md#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](ide-hmos-arkui-inspector.md#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](ide-hmos-arkui-inspector.md#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 使用约束

* 已连接设备并运行应用或启动调试。
* 仅支持查看运行在前台的应用。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/_q0V7YHSR-qQgXYB6XniXg/zh-cn_image_0000002792001126.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2FF3DABD83770A395E88C1C739DA2FC19CA0C85B95734E0BCAFAB8CC84110A "点击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/UoFsUtpJQSyVpil3BWyOMg/zh-cn_image_0000002820681085.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EE90FF86030C9B28ACB21BEB2183AC305757026BE5E8E9C557C0DF70C04E84B)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/B0y12nFiRsK7Bzl9p-ws4g/zh-cn_image_0000002820721089.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0BDB3EEE930AA7020D934D9F2B0BD78BC7C37767252F252D847D429DFFEFFD8)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/WXab5J4AQT2YKRXr1X5mvQ/zh-cn_image_0000002792001122.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A8DB8DF1C017AA2534CC8DB7FCDB7287F32C3E73A3E0445AD2C6FC712AB3024 "点击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/J5WOBjCxQrOlrYY9sXB8SQ/zh-cn_image_0000002792001120.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D99F58D673D93702CF9B6F23AFA92F605503872B0AD5A70C76C31EED2DC821B)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/JH9C0mqFQWyhYBzxMkPSgw/zh-cn_image_0000002791841150.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEE6FEF70C17562DB4093566135AFD981CDBDF5EACD18A5EF0A42740DF175DA2)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/Iv_zmrXKQ0iHPgl8aUox8w/zh-cn_image_0000002820721091.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=98BF2271D14314304D7ECB3DB3F5063E7D5DCD3E4758F8848308F05FDB563367)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/ALs8vsmxRYyqsf7uyCpRgg/zh-cn_image_0000002820721087.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6637053098C3B7C2C815D7BCB12AF69156AB2736538A9841CB9020E6CF49429C)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zmIhCw1uRty5wk6HZ4ZnFA/zh-cn_image_0000002820681079.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=87783E732DA5904DE4537FD62352A1610F33F1E5BC55ED223A49C0A8FBA20BB6)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/0U-ml5lYQ329qeKBV_GQFA/zh-cn_image_0000002820721093.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F764ABA66600C928D79ED3E6CF943C2B21043E69DD31E9F238056988B8C996)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/LQ_3vQzxRdeEbsPiiwss9w/zh-cn_image_0000002791841146.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=694FA2B95744A335F5697D6E8716AEC1314A607ED5DD982363B5209512ADAEC5)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/2hDG5rEHSa-b21x1m_gSGQ/zh-cn_image_0000002791841148.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=5820507D9C2692BF8A8E2FE67236833960629472ED646EF403ABEA4723B7C47F)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/TrsPvCfOTr2qS6uWutmeEg/zh-cn_image_0000002792001124.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2D48577160E004C569D0BFA843052D7AAD91D4E3C4E03F2C76411342ABE1BDF)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/xBSM2l8OQKOSLv9hWUO8Fw/zh-cn_image_0000002820681083.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F0390D4EFEE09BDF8450F2582C3FE4984413901B55F15FFB90732B6C2E6D19)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/95TnAbbXQSK-mQw3mZChiQ/zh-cn_image_0000002820721085.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AC5BAD6FF164DC3B05C8D5E121C4D21ABC8B466772840E5C79854014BDC3EC6)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/T4fyvpAzQl-Kebj5fjkAJw/zh-cn_image_0000002820681081.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5579296B12BB8E693E696B10DEA14A34BF47AA7B1514C283075EED1C7BABF12 "点击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/7dfmX79iRj-FZSyvnQmBwQ/zh-cn_image_0000002791841152.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B55B8CF9CF14B5F615943C470CBDBEAC3C318D5C221622ECFA71E4D4F02DF056)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/LNB5BnpIT1OlaKkWpePtsQ/zh-cn_image_0000002820681087.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=3964F2A166834CCABF0E51BEE3CBB1A3890B6A1EB38329B5A312E51C4A0931D7)
