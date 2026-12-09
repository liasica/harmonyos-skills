---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debugger
title: 使用调试器
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > 使用调试器
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:fbef48a683f718d7164b5e2a9b328d92f1b47cb4b5d86c9a6fa89a45a8700a80
---

调试界面有两个窗格，分别是“调试器”和“调试器控制台”。第一个窗格“调试器”，用于调试功能；第二个窗格“调试器控制台”用于展示已加载的ets/js。

## 调试器窗格

调试器面板显示三个独立的窗格：

* 左侧区域是堆栈：当应用暂停时，堆栈区会显示当前代码所引用的代码位置。
* 右侧区域是变量：显示当前运行位置上下文变量，开发者可以在此窗口添加需要监控的变量或表达式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/8l8pswAaTmeFtnEECCMNbQ/zh-cn_image_0000002827031059.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2938A8679970A3F2128C1A03F3E3F17CBA33D3711F4E8067D14B4278C2A02F)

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

点击继续图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/QEfhBjpgS4apnOaaLmj2rg/zh-cn_image_0000002798591176.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDE76ADF11798CC246DA8B4B8FD7ECC9DEB0E63FFF6CCC0090D050C1A284F697)，如果命中下一个断点，展示对应的堆栈和变量信息；如果未命中断点，设备上的应用正常运行，变量信息会消失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/6hIIqlICSBSV_XnGhDO8Yg/zh-cn_image_0000002798751088.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=7822125A9E27E681E5E8ACD703143FE3D847EB458D279D41AC4DF5AD15FF6E8A)

### 单步跳过

点击单步跳过![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/iJlMwiuOQK6pZeZAHsnLFQ/zh-cn_image_0000002798591162.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=53639A195BA0AB5F655FF4F37BC4133D61C0EA1812F07280332B6AF982E5B717)，当前代码执行到下一行代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/YrAMDVGPROWz3ZhHRH3C1g/zh-cn_image_0000002798591178.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC635177174BDAB1C9C87D869D3AF9CF2D1337CDB00943B893C869BB1F887D16)

### 单步执行

点击单步执行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/g7W1E8aARX6nbyA-0IGLCA/zh-cn_image_0000002798591170.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0C330EFB4B49E73161DEF10299E95B453BE586C503FD163BF7AE69B47EF6B9)，当前调试断点进入到方法内部。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/5sACWSlIQfqo7MSfMNCMaw/zh-cn_image_0000002827031055.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2AB9E9F627C69623386DCDD22B7E54FE41735A8AD1B539EC70A321130FF019C)

### 单步停止

点击单步停止![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/W7yqieqfRg-jdVkxv2k67A/zh-cn_image_0000002827191007.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ABB24F341EBEAF7F3F54087FD63F57081168075DF1FD90BDBACFC8B7C642366)，调试节点会从方法内部回到调用处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/iKPXLa6QQBqu979Sv4ljWA/zh-cn_image_0000002798591168.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BDB0ED4C0C6E0A53176D189289C40AA73F61139A611C0846BB1325AA65BD6F2)

### 运行到光标处

点击运行到光标处![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/a7DgjbtfQYybkmSEtHunqw/zh-cn_image_0000002827031053.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=07DABFD9ADBEE5BA3E9654D57CFAF83232A8140E622CFDB245F7F0E6343D14A1)，代码停留在光标停留处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/mONztR9sSbCt9Bh57nMEOg/zh-cn_image_0000002798751082.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ABA984CF1E403595472313EF102F2E968280C00D7900FE33590639A855B3D89)

### 重启调试

点击重启调试![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/-RbQNnITRQi8mpxoQe6eeA/zh-cn_image_0000002827191005.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=124E902AEED8DAE0B1AED5CAC46ACEB2084FCA9149A7804029D63712D23E4D3A)，重新启动代码调试。

## 调试控制台窗格

用于展示已加载的ets/js。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/MpWPm9oXSamvHl9kNzF6Gg/zh-cn_image_0000002827031051.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE07671C0A214D145749C3BC6689270C6CCCC02C7536041384796F966A42BCCC)
