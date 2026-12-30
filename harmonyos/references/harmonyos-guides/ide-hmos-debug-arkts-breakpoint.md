---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:51+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:28010f0b3869efce2682f039c6884056be87923006f062617c00444e972bde9f
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/2BiLAuDCQdKOI7zMW83HtQ/zh-cn_image_0000002838447015.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=CADC2BB954C324878FE430C42D87D24E143765090A726DA5A12055CF79CFFD62)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/d9Eb_0fzQ3OjDiaLRQRkAQ/zh-cn_image_0000002810327062.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AF06C021BB650DBA6038DBF5149C500185C2DB79D5DFE4DE6360A9B1DE41FE)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/8YlMLczdTIy1N9TY9NRdCw/zh-cn_image_0000002810327054.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD96EFA9969EB73A4DF956D6CA998A92422F8CDF7551EF573619138E37E2500 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/fJ6CsJHjTT2zTCymiOFHQA/zh-cn_image_0000002810167070.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=E72B045520CFC47B63EFC73486391E71110B2A9A858AB04CAD2CC9100078DEB7)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/97s3ihukTYOGOredkfkiUw/zh-cn_image_0000002838447003.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=152B219BDA0AC91126266D51E5C514BF4C0C1A88C4D01272A67BF9F74388387F)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/YFIb-eEIRxKyibDiWPPEUg/zh-cn_image_0000002838366989.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=314A33F5E099776BB511F697E87B8ACD5646E449A797183DDC80A024959C18C4)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/99e-aRg4SKiXPM3ZytoF3Q/zh-cn_image_0000002838366997.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A5B093CF29B5CB3F24A11CD999936B3B955CC8C821B3127CB94265A6E5A707E)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KNILBTmLTlm7m5gYJCBoqw/zh-cn_image_0000002810167074.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=A798B8B10454321CA8E7A2F56F638A3ADFB5B4715BCA8B12419EAFC1E00D8290 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/lNCuIkbkTM279UVJE7AAJg/zh-cn_image_0000002838447013.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=179B820D733BBFE41045EBC70D29D41A3EBF7738286D611276708EAEAE72E434 "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/rScN5-T1QAubbXASa_k2kg/zh-cn_image_0000002810327060.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6C51F038661AB1B2F1F91A5318C440801B03D1AAAD8C72165EB8FA0469F2C79)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/3b3Mt1gfQqqcrLLVcqBXXw/zh-cn_image_0000002810327070.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=29D98C074F40475E009F170AA55E370D9BFBB4B6B534A253E03DEC497E43E1C9)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/8RUZOWauSRaGDVwtyUgdgQ/zh-cn_image_0000002838366999.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B81C9428DDCBE6647C8AEEF4A3E4655EC6B96809B0B2B31E6C94F0EBCA322D "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/daqzqPxiTXSIgxkBBEUqtw/zh-cn_image_0000002810167080.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=1200903FB78DF58E830C177BF55A823F47812777E9F9B89C377CF5B6136EC8D7)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jZcvpbJUQ_2Pkt5oMsGJVA/zh-cn_image_0000002838367003.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA8E7BD92C39676ADB194C4669C048BC44689475DB5CDBBDCED76C2C2D41F47F)
