---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/bluetooth-hci-log-capture
title: 如何抓取蓝牙HCI日志
breadcrumb: 指南 > 系统 > 网络 > Connectivity Kit（短距通信服务） > 蓝牙 > 蓝牙常见问题 > 如何抓取蓝牙HCI日志
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:15+08:00
doc_updated_at: 2026-09-23
content_hash: sha256:e5539b1834670893fee3ca5ae60cb60ff53219c683447746d92f22f48d33f4cf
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/HZHGAip8QluqLxho7SbMWQ/zh-cn_image_0000002843858147.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=B565712A1DB20C7725D6EFAC7FD7FA5662BCA6E226D84524D771431EC4FE7AF9)

### 步骤二：连接蓝牙设备进行调试

开启手机蓝牙，连接需要调试的蓝牙外设，进行设备连接调试或问题复现操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/qjB268eDTM6A8QjcSsOwnw/zh-cn_image_0000002843778167.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4EE3C64DD442A4C5CC4B8E2118B8F78027966997D150727C3F64263D8D3A411)

### 步骤三：一键采集HCI日志

连接调试操作完毕后，下拉通知栏，点击**开发者模式**卡片，卡片下方会显示**收集**按钮，点击即可一键采集HCI日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/GzqrJgmxTSmaFq42NrGH2g/zh-cn_image_0000002815738376.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBFA54F04CB33B212CC2DEE65C59EC3E6D6926A4C7638DE3C9C53EA63A292AAB)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/pwGbW5ajTOWIgGeRitRr4A/zh-cn_image_0000002815578406.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=D911BF84ACEAB02230F74B77D8179A8D25E7D9B520BC822AB03EA1B36A6E20E5)

**说明** 

点击"收集"后，系统开始采集HCI日志，采集过程约30秒，请耐心等待。

下拉通知栏的**开发者模式卡片**可以被移除，移除后将无法抓取HCI日志。若卡片已被移除，需在保证**开发者模式开启**的情况下，**重启手机**，卡片才可重新生效。请勿随意移除开发者模式卡片。

### 步骤四：查看与导出HCI日志

采集完成后，进入手机文件管理，选择**我的手机**，点击**Documents**目录，即可找到日志压缩包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/5SG2lsSnRLSZrk3fCznnkA/zh-cn_image_0000002843858149.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=855DC329D188A4FC5F344E84DCD788D231D448EA29D3B957554466A0F556DAD0)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/l5S8QuPqQBS5UpiaaI9e6A/zh-cn_image_0000002843778169.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=F622A72158648152ED137D96D45598B360FC3B4C8C9A8C0A0C20FEC75A17840A)

通过**华为分享**、**三方应用**等方式，将日志压缩包分享到PC侧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/WyFAYPxvSlqeVazRo8lMQw/zh-cn_image_0000002815738378.png?HW-CC-KV=V1&HW-CC-Date=20261226T232815Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B55C63437EA00B2191A1631A94CE9A0B53A6475AD582A8B529B1BEB82E25B50)

**说明** 

抓取的HCI日志仅保存在手机本地，不自动上传，日志文件完全由手机用户管理。

### 步骤五：在PC侧分析HCI日志

将日志压缩包从手机导出至PC后，使用蓝牙HCI日志分析工具（如Ellisys Bluetooth Analyzer、Wireshark等）打开日志文件进行分析。
