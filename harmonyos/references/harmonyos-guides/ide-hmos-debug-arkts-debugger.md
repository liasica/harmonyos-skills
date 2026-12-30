---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debugger
title: 使用调试器
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > 使用调试器
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:ac10d9330a4486408da840fc7425b3cfee99659ae88a6ae5286c96c4c0501b23
---

调试界面有两个窗格，分别是“调试器”和“调试器控制台”。第一个窗格“调试器”，用于调试功能；第二个窗格“调试器控制台”用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/yLR5zniLSJ61dsZ6zjZw5g/zh-cn_image_0000002810167036.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E070A784A3AF6737F364BA4098510A7F717DF35933108F062FBC64245042633)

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

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/L6ZAiUyYRcmmaeWXbXN2hQ/zh-cn_image_0000002838446975.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=660C1DB7AAB48A5E831DA281B37DD7BE9832F22F7F1251E806D8AD98B5939057)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/3E5AikJCQNuTjqxjlZKLEQ/zh-cn_image_0000002838446979.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC2B202BE8BDC7BB7F73291B68621C670B4B9F9A58CAF56E99B7672CDE66E86)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/LCtV05B4QvGuJNSKTnIcZQ/zh-cn_image_0000002810327030.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF205C6EF4CF66503223564EC65C6205C192DDBE7726C8722DB2124BECF0BF5)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/Bqur2Yd4QGO6zyVPYfsPIQ/zh-cn_image_0000002838366967.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=0150747ABB871F1898A2A60A849F2231DFEC54E210FCB9F4177F0455B78A6F4D)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Eh9tN7IsRUuMUxoueDJxqQ/zh-cn_image_0000002838446971.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=222C8A2DD7DB5489215AD490D47CCCA57D4CA0044738C63F86C7549886799067)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/F5GCTSqTRT-TLE95lXuWng/zh-cn_image_0000002838366959.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65D7132CC26B37C25227591D00F153DFD0D7FE55049A0885D638E8ACA6EBE70)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/yL4lR5z9TjGVCJVwsvDQbA/zh-cn_image_0000002838366961.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=754D2F384EEE994C3ED9732C97FB2C42F303AA7A5EFBBD058497BDDB8A46CAA2)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/jEbDDtVASgqggsAJ1y4KVQ/zh-cn_image_0000002810167050.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=7733F492229B01AB0A4AEA220C35EE6B5CE1EFC0E467D8765C46A11F69938AB3)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/BQ1jaG9tTuqY9Dun0Et4aA/zh-cn_image_0000002838446973.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=397F2F7F4DFDABCB136E8D1221170396A7CDCB9240980EDA45D69DE5022AF585)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/afoSesinTBW9A5jPuqnm6g/zh-cn_image_0000002810167048.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=461D31AC6F396864C54F442369CD02CC6859BDDCB0379E20C3E0E0CD10C0D370)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/1X7CskQNTKi7xNx3s4RnzA/zh-cn_image_0000002810327032.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=F783C83278C926106E726777D6724275A0644E0D7B3BBBAC343EA188A73E1782)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/fdwlSlFkT0uKOoCUJCXR6g/zh-cn_image_0000002838366963.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=312722048ABC7FF0D7AABA59D6FEDE9E9E498E1BDD36A5B440A6265B2AF5451C)
