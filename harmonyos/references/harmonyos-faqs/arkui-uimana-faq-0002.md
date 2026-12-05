---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-faq-0002
title: 穿戴侧应用开发方案
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 常见问题 > 穿戴侧应用开发方案
category: harmonyos-faqs
scraped_at: 2026-12-05T10:28:37+08:00
doc_updated_at: 2026-12-04
content_hash: sha256:3c0210d93c15a10c4dc211ced8d1bef808dd4be718a1edb20ba35247f752c437
---

**Q：穿戴侧应用开发目前只能用JS实现吗，请问是否有ArkTS实现方案？**

**A：**根据穿戴设备类型不同，采用不同实现方案进行应用开发：

* 智能穿戴：支持HarmonyOS 5及以上的智能穿戴设备主要有[Watch 5](../doccenter-multi-device/bpta-smartwatch.md#section0753201313919)，使用ArkTS语言开发，可以参考[穿戴侧应用开发](../connectivity-Guides/watch-dev-0000001119195134.md)。
* 轻量级智能穿戴：如HUAWEI Watch GT系列、Watch D系列、Fit系列，可以参考[兼容JS的类Web开发范式（ArkUI.Lite）](../harmonyos-references/arkui-js-lite-comp.md)进行开发。
* 智能穿戴设备兼容FA模型，可以将使用JS构建的轻量级智能穿戴项目迁移到智能穿戴设备上继续使用，实现功能的延续与适配。详细参考[FA工程迁移指导](../best-practices/bpta-smartwatch.md#section14111733132515)。

**Q：ArkTS是否有支持手表类的特有显示效果的UI组件？**

**A：**可在UI文档中查找命名为Arc开头的组件，例如[ArcList](../harmonyos-references/ts-container-arclist.md)等。

**Q：Watch5手表设备是否能用于GT5端APP的测试和调试？**

**A：**Watch5手表无法调试GT5端APP，GT5属于轻量级智能穿戴而Watch5属于智能穿戴两者在功能和硬件能力上有一定的区别。

**Q：如果想开发轻量级智能穿戴HarmonyOS应用，需要用什么版本的API开发？**

**A：**API版本详细参考[轻量级智能穿戴产品系列支持API表](../lite-wearable-guides/lite-wearable-bpta-guide.md)。

**Q：Watch5系列，支持低功耗蓝牙开发吗？**

**A：**Watch5系列是支持的。当前Watch5系列已支持ArkTS开发，并且在[低功耗蓝牙](../harmonyos-references/js-apis-bluetooth-ble.md)文档的支持设备中有Wearable设备。

**Q：如何将使用JS构建的轻量级智能穿戴项目迁移到智能穿戴设备上继续使用，实现功能的延续与适配？**

**A：**以轻量级智能穿戴开发实践同源工程为例，按照如下步骤，可以将使用JS构建的项目迁移到智能穿戴设备上：[FA工程迁移指导](../best-practices/bpta-smartwatch.md#section14111733132515)。

**Q：智能穿戴设备上可以开发哪些场景的APP功能？**

**A：**可以在智能穿戴设备上实现[地图应用](https://gitcode.com/HarmonyOS_Samples/SmartWatchMap)、[短视频应用](https://gitcode.com/HarmonyOS_Samples/SmartWatchShortVideo)、[车控应用](https://gitcode.com/HarmonyOS_Samples/SmartWatchCarControl)等。更多场景可以参考[项目](https://gitcode.com/HarmonyOS_Samples)。

**Q：是否所有华为手表都支持ArkWeb？**

**A：**并非所有手表都支持ArkWeb。Wearable智能表在HarmonyOS 5+上支持ArkTS语言和ArkWeb；Lite Wearable运动表在HarmonyOS 5+上仅支持JS语言和部分ArkUI开发，不支持ArkWeb。具体支持请参考[兼容JS的类Web开发范式](../harmonyos-references/arkui-js-lite-comp.md)和[最佳实践](../lite-wearable-guides/lite-wearable-bpta-guide.md)。

**Q：穿戴侧应用如何获取心率和步数等健康数据？**

**A：**可以接入[@ohos.sensor（传感器）](../harmonyos-references/js-apis-sensor.md)订阅对应传感器数据。使用[sensor.on(SensorId.HEART\_RATE)](../doccenter-references/api/js-apis-sensor.md#sensoronsensoridheart_rate9)订阅心率传感器数据，调用后系统会按设定频率通过callback持续上报心率数据，从回调函数返回的[HeartRateResponse](../harmonyos-references/js-apis-sensor.md#heartrateresponse)中获取心率值。使用[sensor.on(SensorId.PEDOMETER)](../doccenter-references/api/js-apis-sensor.md#sensoronsensoridpedometer9)订阅计步器传感器数据，从回调函数返回的[PedometerResponse](../harmonyos-references/js-apis-sensor.md#pedometerresponse)中获取行走步数。

**Q：轻量级智能穿戴设备是否支持通过蓝牙传输数据？**

**A：**支持。如Watch FIT 5支持[低功耗蓝牙](../harmonyos-references/js-apis-bluetooth-ble.md)，可以在手表端创建蓝牙连接进行数据传输。

**Q：华为Watch和GT系列是否支持第三方应用上架？个人开发者开发的应用能否通过审核在GT系列使用？**

**A：**华为Watch和GT系列均支持第三方应用上架。个人开发者完成实名认证后开发的应用可以通过审核在GT系列上架使用。

**Q：WATCH ULTIMATE手表是否支持HarmonyOS应用真机调试？**

**A：**HUAWEI WATCH ULTIMATE属于轻量级智能穿戴设备，需要通过在其他平台手机上安装调测助手进行应用安装调试，具体调试方法参考[轻量级智能穿戴调试指导](../lite-wearable-guides/lite-wearable-bpta-guide.md)。

**Q：哪些手表属于智能穿戴设备，哪些属于轻量级智能穿戴设备？**

**A：**WATCH 5、WATCH 6、WATCH 7、HUAWEI WATCH ULTIMATE 2、超新星儿童表都属于智能穿戴设备，系统是HarmonyOS 5.0及以上版本（具体支持版本与设备型号有关），开发语言是ArkTS。WATCH 3系列、WATCH 4系列手表也属于智能穿戴设备，但是系统是HarmonyOS 4.X及以下版本，开发语言是JS和Java。手环、Fit、GT、WATCH D都属于轻量级智能穿戴设备，开发语言目前会一直保持使用JS。智能穿戴设备可以通过WiFi与电脑连接到同一个网络后直接调试，轻量级智能穿戴设备的调试方法参考[轻量级智能穿戴调试指导](../lite-wearable-guides/lite-wearable-bpta-guide.md)。

**Q：WATCH FIT 3上@system.sensor.subscribeCompass接口不存在（typeof为undefined），与文档中“Lite Wearable12+”的版本标注不一致，是什么原因？**

**A：**@system.sensor.subscribeCompass接口在规范层面自API 12起定义，“Lite Wearable12+”标注为接口规范层面的起始版本声明。轻量级智能穿戴设备中该能力自API 23开始支持，即WATCH FIT 5及之后产品才能使用，因此WATCH FIT 3上该接口不存在。所有接口均需硬件支持，仅支持真机调试，实际可用性以设备硬件实现为准。各产品系列支持的API版本可参考[轻量级智能穿戴产品系列支持API表](../lite-wearable-guides/lite-wearable-bpta-guide.md)。
