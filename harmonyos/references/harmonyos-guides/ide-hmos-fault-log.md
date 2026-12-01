---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-fault-log
title: FaultLog
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > FaultLog
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4fddc28c16c4380638495daa1e41a2971b0463f804a6211f74bc581b16599fec
---

当应用运行发生错误使应用进程终止时，应用将会抛出错误日志以通知应用崩溃的原因，开发者可通过查看错误日志分析应用崩溃的原因及引起崩溃的代码位置。

FaultLog由系统自动从设备进行收集，包括如下几类故障信息：

* AppFreeze：应用冻屏。
* CPP Crash：C/C++运行时崩溃。
* JS Crash：JS运行时崩溃。
* System Freeze：系统无响应。
* [ASan](ide-hmos-asan.md)（Address-Sanitizer）：C/C++内存错误检测。
* [HWASan](ide-hmos-hwasan.md)（Hardware-Assisted Address Sanitizer）：硬件辅助的C/C++内存错误检测。
* [TSan](ide-hmos-tsan.md)（ThreadSanitizer）：C/C++线程数据竞争检测。
* [UBSan](ide-hmos-ubsan.md)（Undefined Behavior Sanitizer）：C/C++未定义行为检测。

**说明** 

调试模式（debug和attach）下，DevEco Studio会屏蔽当前工程的AppFreeze和System Freeze等超时检测，避免调试过程出现超时检测影响开发者调试。

当前支持屏蔽的AppFreeze故障类型：

* THREAD\_BLOCK\_3S/THREAD\_BLOCK\_6S：应用主线程卡死检测，卡住3秒/6秒。
* APP\_INPUT\_BLOCK：输入响应超时。

当前支持屏蔽的System Freeze故障类型：

* LIFECYCLE\_TIMEOUT：app、ability生命周期切换超时。

## 查看FaultLog日志

### 查看设备历史抛出的FaultLog日志

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/v5dJqfnxQS2Rtgf8C6v3-A/zh-cn_image_0000002820681109.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=AECFE5EEDBAA4838FCF7D660398B09309BDF58E567DB74933593EF532DA75D14 "点击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_w_wkXCCR5GSn17gcF7WdA/zh-cn_image_0000002820681105.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=9669558A7282AB6D0FE9C2BF450A24CCA960A9CCEDD60A8838851261621D2082)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/8wI1m9J2TxmXomM4kDkLTA/zh-cn_image_0000002820681107.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E47CA5C116987682C5323D75D4420449F1A13B7F8E979380D853FDA75C958E)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/c6XRxNZxSMGTp0ybDc6NEA/zh-cn_image_0000002820681113.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A43FD66188679B21D8535D587F08236998D94B040B8626A0A7684B8E1574575)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/WbiUL98rQbGLC3sBQyrLJA/zh-cn_image_0000002791841178.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F2112399B3871CB08B41130761A6F7C1F1D9B11A302566AADD3B9F6750A2A49)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/As7R90mQRUKHpUDCoRUMbg/zh-cn_image_0000002791841174.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BA3C4F4188D4CED66099A6E5C956079CD0969930C76DC8F33EC8251128C1627)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  + 在当前选中节点右键点击**导出故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/UJWSCdIjQISiEiCpOilhTw/zh-cn_image_0000002820681111.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F06585E38B220F63C7F6CB2B22FC3945462C1AD655FA236586C2BF997B9712C)
  + 点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/s3jlH7VaRcqIxs5CVWH10w/zh-cn_image_0000002791841176.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BDA654BAF770428E5686C67A44F67E8B3B1B0B80A1B15AEA7113C8E6302736)，弹出子选项后进一步点击**导出选中的故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/fP_-omijRh2cxFz1Tc95dg/zh-cn_image_0000002820681115.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B27C14EB9E6C5BC917D2989F9615FA30B650CE88B91B56DDBC7026B139591DE7)

* 保存所有日志：点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/6rQwhnoXQSKbiTLB5lsSCw/zh-cn_image_0000002791841170.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EAF2DB58F0CBAB4C3C3757DC063E22EB407C6D13D99E1A84EFA2E032CAE9B46)，弹出子选项后进一步点击**导出所有故障日志**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/lwD-utR9TNSazjXmhLce3w/zh-cn_image_0000002791841172.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=898A34CCB995E1D7C137593FAE8B10C2A8FFE33B40BEC48A9702EF77318C7D73)
