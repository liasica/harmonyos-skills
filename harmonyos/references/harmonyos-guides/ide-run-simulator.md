---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-simulator
title: 使用仿真器运行轻量级智能穿戴应用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用仿真器运行轻量级智能穿戴应用
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:632782399157e7d20f460e8224775a802b3569fad39c6c7fb5ae9cf3d328c3ad
---

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/u0vviCIzQY6InqxuxXP5FA/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C636D283C0C798A75FFDD7DA80A32EFD8AB65B53507F672DABB15FF0CEFB94)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/6XzkrzjOS9WZwwCFHILxCg/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3532D63B35492F0C3936E46CA4A724F70CF706B84F29009AAEE3E616FDE8AF81)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/qEQTpIagQEaOpknZZLY7AA/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBCB1722906891FFB37FD39AFF29095D2C1FDF44C2BEFA429489848E18643BFB)按钮，在弹框中选择设备形状和分辨率，点击**OK**按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kLqivKw8QcW_IujbOqPK4w/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7444E69CCC515FCD0158719E66FD71D8FED508ABBDEF87704BE1B673F982D6 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/cTklrSewQUWoS-SI17iklw/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=727588B8ED4C591A9105CFAA166F373B753F38BB9964C6CBCF9617A9BB635B62)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：**控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on**开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：**调节屏幕亮度。
  + **Manual：**手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/eKg82MfPR2a6ozA-7bgpgw/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B770461C3CD978593D91256C9AADE82296A66B0CB578EB6091A7316ECDE2F13A)
  + **Automatic：**自动调节。
* **Resolution：**运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](ide-run-simulator.md#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](../harmonyos-references/js-apis-system-sensor.md)模块监听传感器值的变化，使用[@system.geolocation](../harmonyos-references/js-apis-system-location.md)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/13IEpBWmQs2ALzUJ6mtGNQ/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F52B67F1EE50DE74DE326F15423B92B7961776673F60572762D8690CD2B1D74)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](../harmonyos-references/js-apis-system-battery.md)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/FEQAUZIGTBe5OSgHgjrIRw/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=5442BBF60BEC0B8A69FD0052BD7F7EFBC291CB5BC895F7404A03E737A6C14B22)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/TXqZMmWvQ-6L3jyWTW6YlQ/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4119AB60E5E64E63C2BC78CDD42DB3AAD3829EDC2470579B39C60979313ED43F)

### 调试

* **Screen coordinate system****：**开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/b-PRj_AWRmmYam6J_jJ3yQ/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F0757299C6602592FBE7ADBB2AA34405A221A64FCCF7CAD453B8E708D7011B "单击放大")
* **Show device mask****：**关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/GMhydXggQtGmvX_K7zu5iw/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=95920A4E93A0B6133FD12BE09605D9D651B5326214E93BA3AF75C34DFC8C3CD4 "单击放大")
