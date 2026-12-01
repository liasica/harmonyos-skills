---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:bc8dd031898a472d096f1096ae6ca8e1c0b850213a2be44519924b8e7f9d8f13
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/beDF4uJmQzu4siWaW0N75w/zh-cn_image_0000002820681095.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=24AB35785532CCE989424908ADC03DCF694D5A831AE8138755883712398704B8)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HSeMx5wPQayzGXCnhBdMCg/zh-cn_image_0000002820721101.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=2472B6F418DD0DA4897536477839CDA1D06FE8328B1A6FD048CC1C5245BA9EBF)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/MWOsKYeMRZCW_iiukoyckg/zh-cn_image_0000002791841160.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=439DCAA8A81499BB16F0A2CC05EAAADC82566617EB59D045EC8E9D071DF12DF2 "点击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/HRfnHL0fTAiTatrX1yC0uQ/zh-cn_image_0000002820681099.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=36A993AA022F1A01F75179F5259D6D71C88F1910F49A75CDFAB7D6DF4CA1AA54)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4h51THZJRoGeFvqYu1EJqg/zh-cn_image_0000002792001140.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=3270DB8B6E1AE5A9DEC7C40101F5396B16DD92EFE56A64E1BCC5433E417D89E9)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/U7hmKmkRRwevEShnpR-Tew/zh-cn_image_0000002791841162.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF2D44FE9DB5A73B3F4DBEF19F49ADC07E6598D90F10830850B1D03ADB9B6A7)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/RB_oxf23S2KhltEcZUIC1A/zh-cn_image_0000002820721105.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=899C4603F33777B2165190F53B05287ADB7ABB1FA153A43065A54E98D14AB794)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ihDI5R1eS3O3MXLu7tsxdQ/zh-cn_image_0000002820681093.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2D3673AA92196250F165F58D4CBFB6C75CDB0F08599BAEACAAE443DB63F8A7B "点击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/BQpg9qBqQ0-jn-QmhFzV3Q/zh-cn_image_0000002791841158.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1298B1745F79A6E69B5EC84636D16001217B3866F990D0F28F58B95D191D08C "点击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/kmrzW6ohTZeIkRtlXaX_lQ/zh-cn_image_0000002791841164.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=C296401C98E232956099BBD2F8A7CC6E180E42C194551A538EB0424D9E6D233F)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/0R7c-6MqTZS8K4j9SFqrdQ/zh-cn_image_0000002792001136.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D37E3C857492CA8C69FD2B7DEB1DDAFD37C264D7B7CECBB8D17081D7477135A)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/otDyECTaQwmcJwKYO2fV-w/zh-cn_image_0000002820681101.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5E3AFE10BED6E89B2974FA22EB569675C8C0DA47E6BBE1024757F18B4DC4DBC "点击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/P3j6cFuMS_iQyVY9bCxKyA/zh-cn_image_0000002792001134.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE1C83E9E537A578EF37B6AFAD1BF6C0A94B3B32041071D344425946624A2062)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/n6S-68UFSLegd0cGrjVQBA/zh-cn_image_0000002792001132.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1514B531CB3568CE4C667359D240F8C89B1FDF3F42135F6E29660F609CFA928)
