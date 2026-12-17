---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-breakpoint
title: 使用断点
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 使用断点
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:46+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:4a7ad83b0f848b8ef82903e04885703c1646caa2d06710d915194b463ea65f99
---

鸿蒙电脑DevEco Studio ArkTS代码调试支持行断点、日志断点等多种不同类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行。在暂停时，可以检查变量，对表达式求值。然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线。当设置断点后，相应的代码行旁会出现断点图标，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/u1gpJG9WQtyoLqwEXxKtiA/zh-cn_image_0000002838447015.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2EE5F5B8B385735D2CEDEA95F7DB02ACD0CBA70017489F48EA13B2D5EF224B3)

   在设置的断点红点处，鼠标右键选择**编辑断点**，在表达式输入框中设置表达式作为条件。此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/vSqaIpUsR9C3Ne4Nll4xXA/zh-cn_image_0000002810327062.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BCC72373471DC2CA6738963A52EA0C3F9F3B943E7ADC4A6F56488EDF5D3D13A)
3. 点击调试图标 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/m-hDekkjRROn2royqGPeaA/zh-cn_image_0000002810327054.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC4B92705F8F9E338BAD6E2090A0B13997471A102F8DD804FD71F2A0DCCAF3F4 "单击放大")，开始调试。如果应用已经在运行，请点击附加调试图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/pe5X6EnhQgOSYKjwfkD4Aw/zh-cn_image_0000002810167070.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F2EC39BAC499CE08A48E1847257FFFC3BABF75B17A3C60BBD039ACA2151888)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/_udq41djRbCMa6LKa6lmzQ/zh-cn_image_0000002838447003.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FC954C29CD0CC0049A4D402D434BFE4797C79A8E26BB197D02B24C9988D6D13)

## 日志断点

日志断点可以帮助开发者减少在业务代码中添加额外的日志代码。在编辑器行号侧边栏单击鼠标右键，选择**添加记录点**设置日志断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/xzVWCGDFSsGzaKPjGC6Cxw/zh-cn_image_0000002838366989.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=22FD4385F0D4921BA2D1C42B87BA7E9C1EB536D1EBBBECCBDE39738BEABA6436)

在日志消息输入框中添加需要记录的模板字符串表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/5MXTXvy8SI6s6ignWKlGqQ/zh-cn_image_0000002838366997.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=E00EB41911163D91616AB1B8D094F51D3881216E03C27B81645BF10108D14071)

## 临时断点

临时断点允许开发者在光标停留处设置断点，点击调试器![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/zXZZ66RbSoGX8Er-Ukbo7Q/zh-cn_image_0000002810167074.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=096A2E61D9C5663D09A09F004EDC40BB82B39A741771CCA85DBA2B7F796CDCF5 "单击放大")图标，断点运行至光标停留处。该断点只生效一次，生效后该断点会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/V2-EKaDGQzS3c6QvUp9Big/zh-cn_image_0000002838447013.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=51872D5496E1A96E90C7487965A79DAB062B077358C895ADE06052128AAAC4D9 "单击放大")

## 命中数断点

命中数断点允许开发者设置断点命中次数，当达到命中次数时才会触发断点。在编辑器行号侧边栏单击鼠标右键，选择**添加命中数断点**，在输入框中输入命中次数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/dC5JzuwXQESwilvVDLFSiQ/zh-cn_image_0000002810327060.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DCDF22E97A6624AABD3F5734B03B0702B9D01EB8B6541326661E2FA226D107E)

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。在[断点管理](ide-hmos-debug-arkts-breakpoint.md#section168791742202819)中，勾选**Caught Exceptions/Uncaught Exceptions**，开启异常断点。

* **Caught Exceptions**："caught" 表示已被捕获的异常。当程序执行到已捕获的异常时，它会被捕获并由catch语句块进行处理，程序可以继续执行。
* **Uncaught Exceptions**："uncaught" 表示未捕获的异常，当程序执行到未捕获的异常时，它会停止运行并抛出错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/R8n2nEa5Rq-8iWytX-_6dA/zh-cn_image_0000002810327070.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=4539FB26EF603D5BAA1EF87DF01B2D994965BE41AB2200514CFBC80C33184A8C)

## 断点管理

点击编辑器左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/PI7QuaXPQqOsXLI4-GSwLw/zh-cn_image_0000002838366999.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=914381B1755E7C9F06320C4584E5E257D0AEE5D04A448BB00C6348DCFE32D500 "单击放大")图标，打开断点管理界面进行断点管理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/b64RzS3NS5Szq2BlExYlWQ/zh-cn_image_0000002810167080.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=38850347F03DE71E2ABACE7F3628CBBFDBFFCD7252ACE43634B9E485670E67B7)

### 批量操作断点

在断点管理窗口中，**Ctrl + 鼠标左键**可以选择多个断点。选中后点击鼠标右键，选择**全部禁用**、**全部启用**或**全部删除**可对断点批量禁用、使能或移除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/BrCor_2NQU60OBJJ75n3RA/zh-cn_image_0000002838367003.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D7E677D36B97F5B89FAA4D081962A400B449B7824448389B10F6E3DC11DEB67)
