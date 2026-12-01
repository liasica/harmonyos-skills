---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debugger
title: 使用调试器
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > 使用调试器
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:02e73e91cccbb0f45ce920814fb8f0a09ee1a5aa1e8ebd2187423b47432f9af7
---

调试界面有两个窗格，分别是“调试器”和“调试器控制台”。第一个窗格“调试器”，用于调试功能；第二个窗格“调试器控制台”用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/EiSKvuY5RoG6zOzwRAjl6A/zh-cn_image_0000002820681207.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F608B124E4657B1B2727EF4C83A1917F452CCBA329F2FA7CFBD7F6CF2ED67A)

调试器窗格有多个按钮：

**表1** 调试器按钮

| 按钮 | 名称 | 快捷键 | 功能 |
| --- | --- | --- | --- |
|  | 继续 | **F9** | 当程序执行到断点时停止执行，单击此按钮程序继续执行。 |
|  | 单步跳过 | **F8** | 在单步调试时，直接前进到下一行（如果函数中存在子函数，不会进入子函数内单步执行，而是将整个子函数当作一步执行）。 |
|  | 单步执行 | **F7** | 在单步调试时，遇到子函数后，进入子函数并继续单步执行。 |
|  | 单步停止 | **Shift+F8** | 在单步调试执行到子函数内时，单击单步停止会执行完子函数剩余部分，并跳出返回到上一层函数。 |
|  | 停止 | **Ctrl+F2** | 停止调试任务。 |
|  | 运行到光标处 | **Alt+F6** | 断点执行到鼠标停留处。 |
|  | 重启调试 | **Ctrl+F5** | 重新启动调试。 |

### 继续

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/rHM78MbBRm6RyCTJjJdGjg/zh-cn_image_0000002820681219.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCC7BE21347BFE453D43E32B1757128FC5C2C7535839C6E56F5A5B19AD0BFCAF)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/QSl7RxMDTlS0hpBxXk-gfA/zh-cn_image_0000002791841274.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=85499893619E07F5DE92C3ED1A8441D1CCD711C6051A721C3E87314168BD3F47)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rkwfBS8hQZOcqq9wdNCxug/zh-cn_image_0000002792001258.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F3C222691C299987ED79805E454CA521BEFB7F12C21C66843B7BF48606A5463)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Wk_pz8uNRxujz7UqdeGs5g/zh-cn_image_0000002820721213.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA58A639B1008D8B4634E9713282AE477FEE3BFDA2FA27AEC6D908B567321C94)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ECD18qZ-RE68qB9u9F588g/zh-cn_image_0000002791841266.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C97D95F4C08D3A1B41F73F8418DB983C0D355A55E0A2B96CF8B88A969B53006)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/KoBdXpNxS1uKBasfpCf-zQ/zh-cn_image_0000002820721223.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3298846820244A72EE2016C4B4FC9D0AF9CB1A053BC7542F56BE195233B0355)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/ArVQo16jSjySLMOL7TsgVA/zh-cn_image_0000002791841278.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EE117C7240F52FAAABA95B24CA5A92092B49A3AD5DCC5FC91D151D49F78E66E)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/mMA0kwyDTlahLz-nqGSRbw/zh-cn_image_0000002792001244.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D773E0BC50297416F8F79AE965AB113EB44BCE4CB18D0162761CB6A5D60EDD6)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/kJHWg6E9TXGGIsuE6aqpdg/zh-cn_image_0000002820681205.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=62A1F5D2057EC4B891782B9FD64E352E8987B3A346EA6C515C47137EC04BD97E)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/3fBj2XfgRVCdBqdLYl5S9Q/zh-cn_image_0000002791841272.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F50D04C01550672C6C842441C0A080654885F820F4DF43ABF76D1B47E90E0F4)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Z9AAg8mkTEW-wahJFeiI5g/zh-cn_image_0000002792001252.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=37CA7ADCED55A66F923FC19070D8899F48326539613212C05D4C5905E20028D4)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/-tNVk0dmToKE3QK-oBTj2w/zh-cn_image_0000002791841270.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E5DFF1FD765F456213F4FBC53489CC9AE1212A18E305A06310CF7F3CFF81E0F)
