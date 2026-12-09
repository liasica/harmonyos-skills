---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b14c38510b3c1ee1f2c3d14ca41365a150e36493843ff57d3b17b0d8113444ce
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YV_5jY8TQGm8aX4Fl6OuAg/zh-cn_image_0000002798751116.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1758738B1099B587F1CEDA4EBDED30DCAE2C21275D2EC784B23A4F815849ADB5)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/lKe51f78Q4ah3kcjXGxByg/zh-cn_image_0000002798591198.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BF1DC668E40E4DEC94098389E3C16D4D2D7712157BD9C2B016E5099FBBD7E6E)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/L6keQSgoQdeGzqbne1xr7A/zh-cn_image_0000002827191039.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD17A12F67D96F8E07D6BC0DC221907771D9EC699D53E662D7C2A3195F567C34 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/bLXJiHfOQqSKINAVgJ8Ogg/zh-cn_image_0000002827191041.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ED8101E77D17FAC62AD7772EFFAEDDCFE2DDDE81CCDF7EABC719A4CEAFE812F)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/DLQ-rOM4QvqwvWRGAu2kyA/zh-cn_image_0000002827191043.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A825F1184FB39065C8D91BD43847523C0C63A578C9D8C88A7DFB55C63C415A5)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/vyGzw5zoRICbmAtANWg2tQ/zh-cn_image_0000002798751110.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=86A9C9ABCA7B47A3C9A6FB2CC4FF201894D9EE65336D6E2954EAF9EAE74FE899)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/5NAMADOxS4qqO8dDOumTog/zh-cn_image_0000002827031087.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=99798EE8531434D5C3D7E642E9EA2E26BCBF5D7A6F79A423510DCE484E6CED8E)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/v-Pmk46vSEKhcLt7A2klIA/zh-cn_image_0000002798751114.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=917DBB9831FD55797D8CE3415187A3930B0BFA07BB9FE180856AC913E9268E75 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/YS_a45iXSoiojEgSpkKGUQ/zh-cn_image_0000002827031091.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23A196B163B184B53E7A22FDA56B75FEB4DC4230DF599527E2C6995C9F6C3AE "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/p-1xUEV3QT2hJZoeGo7z4w/zh-cn_image_0000002798591196.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CD298ED8F15E73176BD92D9505A80B362F4DC755BFBF8AA53A076D51B9D163E)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/wYdfbgmGT5qBzN7Li1BcuQ/zh-cn_image_0000002798591204.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=A462EF47A2AF8D8910956312B9A96C90428EA6684DF146BDC2156A5EF7772245)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/HZEM49YsQjWHihap9kIkEw/zh-cn_image_0000002827031083.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF2BFB434916D1AE65EDB4F67D479BE35D3091A57E3AF35E32F499C6313D8032 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/HGFreWFRS42ekAOMq_Fpag/zh-cn_image_0000002798591202.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C86ADCE6F1B388C3EBF4554CC44E4DFAF080081222DA16075B2E0B672726D4A0)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/fFkHgR7qTByj-uhIGQsYhw/zh-cn_image_0000002798591194.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=0955588FCD23BE6A8CB2B85CFDDD7BF992E9CE14F8148A2BDD8C587D6469F399)
