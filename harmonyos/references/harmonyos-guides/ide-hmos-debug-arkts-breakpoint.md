---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:653e1fa5c7c056b78ab399eef85fef75e120835bb3b93edc5cbdce0d12b53c23
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/gPeOAsrJTauo4p1cBzlH4g/zh-cn_image_0000002798751116.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5DB05AC1B6A93E2599E1B783439A18C935420E114C760D4DF005D4254EDB5F8)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/9PJFdQuMSdu38AbTVf7nww/zh-cn_image_0000002798591198.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=623AD82D9CA3D7166EF5279E7D90311113BED8767DE4AD86E7094732B46F7F6D)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ym1X7wOrSrq0Ju7i39nG0w/zh-cn_image_0000002827191039.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=77670374A7A726328936E97DF2F125088D297FE6831AC51948ECA01A6A45DC13 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/ghhSRVNZQgCrj9Z6vx054A/zh-cn_image_0000002827191041.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=A30FF991A8D23109FEA5E2504AAF81D5C5BC6D4973FABE0081D8B6BE3301AED0)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/-9LvzLCPRBCoXtj6fqpVyw/zh-cn_image_0000002827191043.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A027BEB02175D22A6DF24E3E643870B5BF5B2904B719875ABFC2A8973947B31)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/jON2fTySRyWobxssbPMfSw/zh-cn_image_0000002798751110.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC64F73D59369D0F2671043765B056B28908E08366C99F428701584D9D96B55)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/ETEOtJfsSf6R28yfqBEIIA/zh-cn_image_0000002827031087.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=62C416D7B8BA1A728531047FA735681FCC9DE96E9D7401E0CB362C712510ED33)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/3Ti3AaBTTaaOz8qytq15fA/zh-cn_image_0000002798751114.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FB4A95345504B58396D8488A1B2E6CCE02C8DE02A6CFA1634FE1535FBC8F31E "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/QOvgECypQLa9KSQ6jN2IbA/zh-cn_image_0000002827031091.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3306A8B4D1D4F1FCA660619DED830850C2A8FFB5D114C6AA867032771ED59C83 "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/HO88921pQWWdCYIN1-sFOg/zh-cn_image_0000002798591196.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4E33F137221E821A457C80AF111B0E74BAD647A662C772BE1874019F8DAACA9)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/HAa8EyDcTqW4wv5hPQx2Gg/zh-cn_image_0000002798591204.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC198F73B505570012B02B39693ED64E218D57ECB5791A33541E67B5A41114B)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rG8XJrW_QweFc6nputNWKw/zh-cn_image_0000002827031083.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FF893ADCF2126BE76E5A98A1BF941FCD2E913736C13DB92331B89647B614087 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/igUrxKGPSZ-D7OB_hPKrwg/zh-cn_image_0000002798591202.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=24BD4EA6CE9B1B6E402C0EE48208E24D1E0492756A6BEFB8A7C5583758AC3312)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/2cKOUCCsQyq3F3ln2MhjpQ/zh-cn_image_0000002798591194.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E49087C58157D0E2C2EDF06C69DDAFE6EDD60E006730670B49F78581C791D8)
