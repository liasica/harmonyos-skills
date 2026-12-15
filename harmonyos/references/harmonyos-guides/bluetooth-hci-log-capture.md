---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bluetooth-hci-log-capture
title: 如何抓取蓝牙HCI日志
breadcrumb: 指南 > 系统 > 网络 > Connectivity Kit（短距通信服务） > 蓝牙 > 蓝牙常见问题 > 如何抓取蓝牙HCI日志
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:29+08:00
doc_updated_at: 2026-09-23
content_hash: sha256:c269f8e749ddb8ba3b3bf44fa0b252c1ecc9e9932ddd0b41b1a756db6edb92df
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/z7LFSt1KSyi7ylajyxUBMg/zh-cn_image_0000002834385491.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=7537D971DB64D953DFE6005CA2ABCF551AC14FD724838FCFBE9B2F8419F5F314)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/wBOrV-GHQRKDcQ5lOtItuw/zh-cn_image_0000002805985802.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFB5C90F9EA32F9B79B1AE1448120639A854D7487C490EA7FE1FA67D9076E62E)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式**卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/-4MkgQ8JSEG1I7cXQjZ9xA/zh-cn_image_0000002834465485.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=05EF81D76A401E14458B0979F3C68C8B4CECABF10A2F9BD67844D85C5108BDE3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/zN8LQa42Q8e9SOORLw_glw/zh-cn_image_0000002806145736.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE269B3AB95C48F484E7C433C90AAADC4F6AE471638269CF52A5AD355D938E29)

**说明** 

点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。

下拉通知栏的**开发者模式卡片**可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启**的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机**，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/RnNNU_0ERair5UrtxSpqwA/zh-cn_image_0000002834385493.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=65D0AB5D3E3452654498B4ABEB6377EA9109FFF04F480CB0BAC12BEEA6EFD418)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/GJ393ptMT1qO2OZIx5el-g/zh-cn_image_0000002805985804.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=12B5518C5F0C7460634FE14D4B31727E0108D27ECFA1800018B3152854697021)

通过**华为分享**、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/gVxxECzESX-n_SIXM1Zy-w/zh-cn_image_0000002834465487.png?HW-CC-KV=V1&HW-CC-Date=20261215T145729Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4A8736F446EA7603EA6A1172016979C4BBD92417A91B68F5A714D3F89E3CE1)

**说明** 

抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。
