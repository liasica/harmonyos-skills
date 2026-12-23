---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debugger
title: 使用调试器
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > 使用调试器
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:57+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:8201b5e89c0bae969a90eec9185fd9b07abd47faf68fad119f33c7b1c9fddfb3
---

调试界面有两个窗格，分别是“调试器”和“调试器控制台”。第一个窗格“调试器”，用于调试功能；第二个窗格“调试器控制台”用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/dYkBYIdMQ--zEOuD98AFpQ/zh-cn_image_0000002810167036.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60780055C8B3D13FDC46B816217053A4E85137D689BDDB261F873C34E1F3495)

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

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/89V6mZqGQXyOM7Y7habSfA/zh-cn_image_0000002838446975.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D318DBE5E88C7D050C29D1CA033CD4B38FCC2BEF6314A67410CC1334F30D102)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/pv1BdF-cQLGN7tjsVYYwjg/zh-cn_image_0000002838446979.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=7686C51D70B81A9621B845F44EB07EA9AD6E465679B96F66C3D5724E92AD794A)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/wtKbeFSlT1KRKnmyp4m5jw/zh-cn_image_0000002810327030.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EF8E808D35929F5619C2DE83EE1E6F57291D6E2290420422BB2D1BC0C544D2D)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/sTF52TzHRX-iJA4L9gOJMw/zh-cn_image_0000002838366967.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F6C043C5D30A53108BF766C2A35560B41C3488EDA5B730D1F9CD4B312BC4CD)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ABIN3cE5Rsq-opXmu_xETg/zh-cn_image_0000002838446971.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=732D6698F839CCF49E06DF2979B0C375495277BE08370CCE3C2AAFB0924EF27B)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/gv18Qs8wRYSDDjs3RXshSw/zh-cn_image_0000002838366959.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=A65F12A5FB3819641411AF61567D32D345A02E80391ED108A35340724FD7A524)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/Ygv64ffHQHiwLCITu8Khvw/zh-cn_image_0000002838366961.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BEC8CEE325CC44C9038012668231B9D8809C42330F4931A080C8EDCCAC77C06)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/fwR4BoGdT2G-N7XwibE2Dw/zh-cn_image_0000002810167050.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=763F3A2B0C2FE310E414BA7E8F70E1FCB7BE25301EA4D7CA3261DC826D810226)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/h1GSAfPDQFqSKKgu67wU8g/zh-cn_image_0000002838446973.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=7922A1C2802C4B0F664DACA22B27B0DBBCF36E2CE0C28849C4D731186DECC5D7)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/v75vSuTpQmqMs78u3PBtXg/zh-cn_image_0000002810167048.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=182B7812A144EC199A43139F0796255636A3AEBEA0D7ED51F229FFFD15C835D9)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Q0pqkndaTMq79dJAbsb1xw/zh-cn_image_0000002810327032.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=0060E49CB196749F92362448F1F013FB88552722E072B0438ACF5FAEC581E863)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/a9lpmWReT3Gk1m34JHd-wA/zh-cn_image_0000002838366963.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=042E05D8CE93268E2FA1860F0A2D105EEEBA38F3BE35A6B0C6099A8D2797AD6D)
