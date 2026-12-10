---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-reverse
title: 反向调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 反向调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c45f27dd5ad4f7f8d7619bdfeb437b798d2eba826ed1983d8e64904a86f3ff54
---

针对C/C++开发场景，鸿蒙电脑DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式。
* 反向Step Over回退到历史行。
* 反向Resume执行到历史断点。
* 在程序执行历史的记录点上查看全局、静态、局部变量值。

## 前提条件

在**文件 > 设置 > 扩展 > C++调试**界面，勾选**开启反向调试**后点击**应用**，开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/v7iLcBy7RHem4GkM3aK0pQ/zh-cn_image_0000002798751164.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=88EE3DC59CF1F61FAFAD366287E3E53A59DDDFA79361F20636F718695D653828)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在调试器中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/rUykDYzMS5a2IXLxzn9YIg/zh-cn_image_0000002827191085.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=6710B0CF29A928AFA8BBBD9A2691DB20ADA5E43308161CC587A9499B8E4F30A8 "单击放大")

   需要查看历史调试信息时，点击“Open Reverse Mode”按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/3CWdcO7VTP-RJZ21hqixCg/zh-cn_image_0000002798591244.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBDEE2C77824F112E93D12075871AD5613F90C6D9E1FEB86B624F38A3D1D37EC "单击放大")进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/VioqxMyZQl-pebHg2cBE5A/zh-cn_image_0000002827191095.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=31D12752DBBF83D5FB59B1DE9A0201CAF8A51A328E91683F2CB7176AE8752E4C)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/iDyoVHPLTzuObHsZe7fMTQ/zh-cn_image_0000002798751170.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B16A176E4849AF6ED6B1703BF32C5C6E955B59BFE7E7139ABF1413DE79E8B08)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/eo9G-EnkSgiTD69rLrExXw/zh-cn_image_0000002827031139.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C4E1FB298B3FE2C1661814C8E937679E270FD82972305438C0F3C43BBF2F332 "单击放大")：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/i1gFQpX7RdK8L4ZWetD2zg/zh-cn_image_0000002798591254.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBA4B5E12B6260FB41D86DF3BDD4CA852E7BB250E485E748C8D58BCDC7CEF90D "单击放大")：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/YqX_J-N4RgqBzrEtoIQeSg/zh-cn_image_0000002798751166.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F49CB4820BE6AE59425762B292F3263993AF414575F7613D76B607D10B4BB77 "单击放大")：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ekWhsLnnTu2TmZX3wOhSiQ/zh-cn_image_0000002798751162.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1BF6079CEDD6AF4A88086211D475E726F2D96F514F8474CEE82A28EB18C531)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

## 时间线视图

进入反向调试模式后，支持C++调试流程中停留过的历史断点和历史行之间的跳转和调试信息查看。

图中的红点表示历史停留过的断点或行，点击跳转到对应断点或行，并显示相关栈帧信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/F-4UMUxvQHW_V4Q3ym9y9A/zh-cn_image_0000002798591252.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B798A2CD04E3CA6D1BED77E2DEC2F9B6BC1539D5F95961415BB6440006A2732)
