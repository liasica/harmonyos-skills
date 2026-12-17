---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-simulator
title: 使用仿真器运行轻量级智能穿戴应用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用仿真器运行轻量级智能穿戴应用
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5216040ad597f44552bcd6ffb6cc304a80038113519a3c1ecf9faf7ff02c0ab5
---

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/-6dVHJKESLS3zit-pUtaDw/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBC1E8061A94DFF74F4BBE7184B68DEF1ED89AD301484B5DC8D1418ECEF59A17)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/L_WY5k3tSQm4JuU4zDpmug/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7A1C6CD43A358888822F599A093CA154A946C3AA3166F5E9A1E38AA61E6844D)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/iRxSSgZgSwuaSCofNOTDrQ/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=047BDAD201922E070A8501B15E73D78A9D1AD18AAA6AB62552741BE6F5FC7F74)按钮，在弹框中选择设备形状和分辨率，点击**OK**按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/W7Au0Fl8SdKebyl3CFS-KQ/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8C7E1A64F6125C344370C1566C347DE4BF52A3127420860C9BA3FC6D00C7671 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/vRYhHPeCTYeT2qFoCzbPPQ/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD3D4D45BC283A02887412FDC57894238CE5B348E0EE13DF4725BFD8B6F85E1)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：**控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on**开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：**调节屏幕亮度。
  + **Manual：**手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/pXi2M-4ATt-Ov-hEDMyUoA/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=05EDEAF3CC83E4EFC11229C49F18231A7A17C21480D63C84A088F3EF3E55CF8E)
  + **Automatic：**自动调节。
* **Resolution：**运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](ide-run-simulator.md#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](../harmonyos-references/js-apis-system-sensor.md)模块监听传感器值的变化，使用[@system.geolocation](../harmonyos-references/js-apis-system-location.md)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/YVWBx0doQne-tetN99OD1Q/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BADA60C67D8836C89C1AEFFC173CA26B63600A9C2052AFBCB43552AA17AC966)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](../harmonyos-references/js-apis-system-battery.md)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/5gpyItL1QmqhLmsNuKDYhA/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D919C84BA030B681B1ACE63FA31284273F5EA477CBC65A7E848BDB90E648AC8)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Rgf9adAoSLqMysBXeTC-kw/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F519ADD5F518F018571C3E87E1E437B7365CDE7AD8D87538DF696EEFE5200F3)

### 调试

* **Screen coordinate system****：**开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/L6aXrTZqRhK0vPOgT7lX8g/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D6EF21CBD982E1BC73FCEBBBC6C2D584672CAC3ECC754D0EA496521E3D1FB7 "单击放大")
* **Show device mask****：**关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/_HDTmM4XQiutQLk4UgjB4Q/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DC13F75524B503C16859BE00DA3D5B8BF1C78F73AFE6E8043610D4B50842248 "单击放大")
