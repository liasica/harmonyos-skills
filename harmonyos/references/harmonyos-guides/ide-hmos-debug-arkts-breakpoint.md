---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:dde07c027fa4331b5069e002ade00a7ee5ed2b10b7c7d1414c662f2368c57029
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/0ONxhvYdR9SLB8JXlu5qAw/zh-cn_image_0000002798751116.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E93151A58755B1AFB674E13532B020B467C48AE27839267B592DD0DF6FCA98E)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/MPqj6_L2QYWXrmKTEy4s9Q/zh-cn_image_0000002798591198.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF5910D9288801F092D78209F04452E0FF3C8CA8F8BE1B2856EFA4F318EF78DA)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/38W9M35pQvqjGPaP-0IN_Q/zh-cn_image_0000002827191039.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1740705F4A116A1773701415086CFA383B295DE2E6641310094EB0815C2CD81 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Fn61ygDbQlu8xH2TPxJz0w/zh-cn_image_0000002827191041.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7ECCE8FFEA734CC8B08E0ADD190F9B640C88804E7A60A76C1FE9CC80E532837)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/_s9bDK93RiK_cFiSxMykTA/zh-cn_image_0000002827191043.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB4DEAE00E2BF7B676DAC5A1CDAB5600C299CAC8C04FF8D6DE3938759EFFD155)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/XSeFh1wgSxuiYVyqVXns0g/zh-cn_image_0000002798751110.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB13EBD431B624F2F258A50D00851A03DEEED3BCF8ABF825CA44A81E8E13DC07)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/l-UDvu7lTZG5Z_kHEMu90g/zh-cn_image_0000002827031087.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2F5342E5E6EB4019D53AE61655A5C9A132FC12E32E3F31DC318634B1563B3E0)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/W1mvIIBmR0ObTn_P_rqVnw/zh-cn_image_0000002798751114.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B8071ECDEFC2B6DF00B7784B24EFC70B026877E10597AE0779D84A18187CF87 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/QHXO562LRGi_24mMP7eC3Q/zh-cn_image_0000002827031091.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD8E7E1D31EF14E77F86B1D6B6F029A25C6D03465ADC7CF90C06A5AEB81E10F5 "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l8PawxEhTU6xPtlYdtLSHA/zh-cn_image_0000002798591196.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=92CE0D8AEE80FD227D675C30D3722EA801D4A432C10D3F1F518FD80FC70B5065)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Wc__NSIaRc28Mr_2fw1JLw/zh-cn_image_0000002798591204.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDFB63A146290CBC6F9B181C3EAD17557B41E657AEE6C10B6BC48F8A3A14837D)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/ZTJpmgnRTb2Gc9sMfFdyvg/zh-cn_image_0000002827031083.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=370744DE9C474EF61424FB358CC442E90A3F214D878D8B7712D1003A48B5AE91 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/0i7rsB0rQyq68DSqfzg6aw/zh-cn_image_0000002798591202.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D54351BE2DAF332046424A31EFA41C60FA0A553D9AAEA3DCCBFE636F16F3BD0)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/lFTUQS4OSBO0DjJasWlvcw/zh-cn_image_0000002798591194.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2DE8080316D42FAAADD2CAFFFF34C69F49554F1C27D160C8F504F2D4DBD962C)
