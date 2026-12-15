---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-simulator
title: 使用仿真器运行轻量级智能穿戴应用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用仿真器运行轻量级智能穿戴应用
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7f64f2678db8a8b122eeb830cf97223c4f95c1926968b4f1fe00033b39151819
---

DevEco Studio提供的**Simulator**可以运行和调试Lite Wearable设备上的HarmonyOS应用，兼容签名与不签名两种类型的HAP。

## 操作步骤

1. 在DevEco Studio右上角的设备框中选择**Huawei Lite Wearable Simulator。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/R7FZ0SppQXWjCJ_PTjlgIw/zh-cn_image_0000002821822589.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AC56FFDEB3437D8ED9F89DD3BB7FB4166719C9E579F53CB7246E9796F3DA9F)
2. 点击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/bfu_tSKcQkiEiXuTwj6X0g/zh-cn_image_0000002792862698.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7CB7ABE7C8281D205168F6814CCA4F34067FE3540EB5CF3CC6D2A49E58853DD)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/gbYVOC2ERq2liVLo2gPOMw/zh-cn_image_0000002792862688.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F803C8ECE22DC369E1FE56789A0EFBC9BBAC81DC67F2185D82143B9C9A2BE8)按钮，在弹框中选择设备形状和分辨率，点击**OK**按钮，开始运行或调试应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/JHLR3GhwQuWDa_MOqHeP9A/zh-cn_image_0000002793022652.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=653A1B00C657FEA78E706FF86465E55831868001C6A797BA11D7C76125476890 "单击放大")
3. DevEco Studio会启动编译构建和安装，完成后应用即可运行在Simulator上。

## 功能介绍

在Simulator界面中，点击设备上方的**More**可展开更多功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/YqSIzcp1Tiyt8XhmWFMY6w/zh-cn_image_0000002793022658.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DED3592EF912B7CF48B9399EF0B37FB01ED6CC697EA70B1F7A1FCC3D256108B)

### 屏幕

* **Turn screen on：**控制屏幕开关。
* **Keep screen on：**控制屏幕是否保持常亮状态。关闭开关时，息屏计时结束后，屏幕自动关闭，同时**Turn screen on**开关自动关闭。开启屏幕后，打开**Keep screen on**开关才能使屏幕常亮。
* **Brightness adjustment mode：**调节屏幕亮度。
  + **Manual：**手动调节，可拖动滑动条，或直接输入亮度。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/0r-45uR4RLOlSSC2awN3xQ/zh-cn_image_0000002821742603.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=282E1F910DCCDE5BB058587B3B472A38C10971E5DD589F1E19B0DD2C2FB39913)
  + **Automatic：**自动调节。
* **Resolution：**运行/调试模式下暂不支持调整分辨率，如需调整，请停止运行后，按照[操作步骤](ide-run-simulator.md#section1332819367496)选择分辨率。

### 传感器

仿真器提供了虚拟传感器来模拟硬件传感器的能力。在该界面，您可以调节不同的传感器来测试您的应用，使用[@system.sensor](../harmonyos-references/js-apis-system-sensor.md)模块监听传感器值的变化，使用[@system.geolocation](../harmonyos-references/js-apis-system-location.md)模块监听地理位置的变化。仿真器提供以下虚拟传感器：

* **On-body status**：传感器所在设备穿戴状态，包括已穿戴和未穿戴。
* **Barometer：**气压传感器用于测量环境气压，单位为Pa。
* **Heart rate：**心率传感器用于测量心率数值，拖动滑动条，或直接输入心率大小。
* **Step count：**计步传感器用于统计行走步数，拖动滑动条，或直接输入步数。
* **Geographic location：**输入经度、纬度，模拟设备所处的地理位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/m12Z230sSCSOn4c4Z-5tJA/zh-cn_image_0000002792862692.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D5E51F73615F874C8D5BD5D34EF5090362DA6DFE3150DFE75E570388FA3682)

### 电池

您可以通过仿真器模拟不同的电池状态，包括以下三种充电状态，也可以手动输入或拖动滑动条来改变电量大小。在应用中，您可以通过[@system.battery](../harmonyos-references/js-apis-system-battery.md)模块查询仿真器的剩余电量以及充电状态。

* Not charging：未充电。
* Charging：正在充电。
* Wireless charging：无线充电。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ytImQDAWSC6XiUqJ90t80A/zh-cn_image_0000002821822591.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=F72A3A9E9FF430F937A52B610B99B8ADF98D3DB1C5A8593E696DBD16DDC1155F)

### 设备设置

您可以更改设备的语言和地区，当前仅运行模式可以更改，调试模式暂不支持。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/14-jGOPyR6iVV8gUvPhEZw/zh-cn_image_0000002792862686.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EC84BE204FDE4BE2E1C77227B115B77E691A5C5EF1CB0B828C69C6DCB7591B2)

### 调试

* **Screen coordinate system****：**开启屏幕坐标系后，将光标移动到表盘上时，会显示屏幕坐标。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/mSpkOmaSShq32rXDTCwctw/zh-cn_image_0000002821822601.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=877B3E190AF94790001F71F665303FA2AB9016D51D677571B8BA28B8DE44D3CE "单击放大")
* **Show device mask****：**关闭开关后，表盘周围的表冠颜色淡化。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/KDo5peZ0Sw2YifSJJb9sZg/zh-cn_image_0000002821822597.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6D58EDAA770F7D515EF01040E2E6542C97728A52BF33776845E0A4811B02F30 "单击放大")
