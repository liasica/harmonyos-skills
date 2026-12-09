---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bluetooth-hci-log-capture
title: 如何抓取蓝牙HCI日志
breadcrumb: 指南 > 系统 > 网络 > Connectivity Kit（短距通信服务） > 蓝牙 > 蓝牙常见问题 > 如何抓取蓝牙HCI日志
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:00+08:00
doc_updated_at: 2026-09-23
content_hash: sha256:dc2be27b8e6e5fc6ffdcaeee07923f52a7f60b4effe3284924ff4949812b5879
---

## 简介

蓝牙/全场景开发者，可以通过开发者模式，一键采集蓝牙连接HCI日志，高效完成APP连接性能调试。该功能具有以下特点：

* 一键采集：操作简单，下拉通知栏点击开发者模式卡片，点击收集按钮即可完成HCI日志采集。
* 本地管理：抓取的HCI日志保存在文件管理可访问路径下，日志文件由手机用户管理。

**说明** 

蓝牙HCI日志抓取功能面向开发者提供便捷高效的蓝牙HCI日志抓取能力。

开发者抓取蓝牙HCI日志功能从API版本26.0.0开始支持，目前支持Phone、Tablet。

Release版本出于数据安全与隐私保护，会屏蔽HCI日志中蓝牙报文的payload数据，仅保留Header信息，因此若HCI日志报文数据解析不完整属正常现象。

## 操作步骤

### 步骤一：开启开发者模式

在调测手机上进入开发者模式，开启方法请参考 **[开启开发者选项](ide-developer-mode.md#section530763213432)**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Hu1Ha7YcT9Kl74EPUHbPYw/zh-cn_image_0000002829707379.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6E87E74983360F7C27976A7EDFB31090170EBFEEB985639407C6D55A9386639)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/ReXqJ_9rQD6NwVTK5CpR-w/zh-cn_image_0000002829747319.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAED8DD9820B62A8F1BE334D59A3E256118C25F31740723F1BEBC738B24BB797)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式**卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/NNOwtDllRd2hAz1A2osZPw/zh-cn_image_0000002801307470.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25A41CCAF9AD1BF24368E4A56B487279CC3B5696A3B37F1C32945BC240715CC)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/VQ6hXDrcTz6pgx0AXdc32w/zh-cn_image_0000002801147522.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C1453BDAC61CD0A609A58265DC1EF35310E8B6B95E4ECDB8B99B9764B65118)

**说明** 

点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。

下拉通知栏的**开发者模式卡片**可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启**的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机**，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/y3cOm_FMQQmIkbtQRvCKdA/zh-cn_image_0000002829707381.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=20F34972B5E95D53C99883237EED95BBE558CF42E36F9F218C50CCB18289DA01)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/mAyXybvwT-u9H-xFRiYdLQ/zh-cn_image_0000002829747321.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFC8849E28AD7AAA9307FAFC749D66E6C00DEC14839C14066E5801EEF76B219A)

通过**华为分享**、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/MXvBCVuiT-auoSO_vfIUEQ/zh-cn_image_0000002801307472.png?HW-CC-KV=V1&HW-CC-Date=20261209T043800Z&HW-CC-Expire=31536000000&HW-CC-Sign=D797A09520336B55B458335AA6C805801C710B815A101754F8A817CD0A5B6919)

**说明** 

抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。
