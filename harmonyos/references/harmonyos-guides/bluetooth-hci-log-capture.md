---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bluetooth-hci-log-capture
title: 如何抓取蓝牙HCI日志
breadcrumb: 指南 > 系统 > 网络 > Connectivity Kit（短距通信服务） > 蓝牙 > 蓝牙常见问题 > 如何抓取蓝牙HCI日志
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:49+08:00
doc_updated_at: 2026-09-23
content_hash: sha256:803d29e6431f6cef31ab8f588e84265855d939cf82825aefbb98627c91ef073e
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/cOGOO8W7RvuVGwwgwYDyVQ/zh-cn_image_0000002826631995.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=537DA50308A7A44D3901D4B1755C8B1102095A4CD278B92EB0C25837517B2C33)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Q4ysnebnTl-s6aLKhc5rjw/zh-cn_image_0000002826512055.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=437B3557CDA738B9EE52694C56E245DEE70AA955BCDB1F56DB97832C0753C127)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式**卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/B-EcytUxSVuDEeiYJ9E-Tg/zh-cn_image_0000002798152056.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDBFA7A0C5209770528E49CAFB541D8F8363BCB04502408F6ABCACDB856B858A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/Dl8K-JwzTIC-8PVjst9doA/zh-cn_image_0000002797992128.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF10414533A5EBA385CAFDA144A19DD16C4409A3C2DF1BB7E16621653679787C)

**说明** 

点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。

下拉通知栏的**开发者模式卡片**可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启**的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机**，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/PLv9XsyFSyik-P34kuWHnQ/zh-cn_image_0000002826631997.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=E90FD91B9AA37B109CC9E5B69BAF6C1EAA0F5FD662B82932BEF28D775D9E8E61)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZZh93zPgTN-D9fPaje-2iw/zh-cn_image_0000002826512057.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=377B009C12D3FBC8D889885654E7A225C67DEE3127E83B2DC4FCD2C63299D38B)

通过**华为分享**、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/LvQ3wKBaRs6Wy6oRnGkm0w/zh-cn_image_0000002798152058.png?HW-CC-KV=V1&HW-CC-Date=20261201T091949Z&HW-CC-Expire=31536000000&HW-CC-Sign=109C768D68BCD550F914ED93929C875F744B721E807ECC014E6ECD8CABCCC7E8)

**说明** 

抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。
