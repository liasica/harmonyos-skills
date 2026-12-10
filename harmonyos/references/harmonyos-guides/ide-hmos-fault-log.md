---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-fault-log
title: FaultLog
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > FaultLog
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:49c29811affee245465b720e1a1f1fa165aa305b03fb3213b0b6e4bc57cdf134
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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/EcEd05y6RjqO8Jh6_OtLlw/zh-cn_image_0000002827031117.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B58402210E6EE45D6A918DC86C5CF4F832EDCD6F2FEE315E84DAA2FF40BB1F0 "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/YzXTUAE-TVe8ORxg2XUKow/zh-cn_image_0000002798751154.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CD23404C0562D74C135E751D54161C6C190A1EFC0C639D21F38003CC874A105)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/e1Vfzmc6SLy4tnQbpJXD5Q/zh-cn_image_0000002827191073.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=69CC808EBB42398C64F1B29F70B6359A2DE310111CDCCB647D75A74702F155E3)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/jWYJ3zSUQ3Oy5wj90uNuuw/zh-cn_image_0000002827031121.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=65C05207CE6A71092F7B3090BA1B3515E819E6BA101B61390DDE69A55CC691C7)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LUV9_mGoQ66Wp40r0VQbfA/zh-cn_image_0000002827191081.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=55902B1ACD3A12361CD72598B3FBC9B0EC5FA0F805915BAEAD10A8E23081D64D)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/w2bus7YKRSu5bI7SAglVFw/zh-cn_image_0000002798591238.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC226FFB4EA6016DD4D9EA8BF7B838919BE4A88FF4C16BB298B05F5D63F17B8E)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  + 在当前选中节点右键点击**导出故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/VIcBJhGmRu675nGUXNwgiw/zh-cn_image_0000002798751152.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=242ECBB53125AFA14B20F51D57F6D59853EA2ECBB1099DC66B33C9309FC38AEA)
  + 点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/uNPbt3nhQOaV2QLH03PCpg/zh-cn_image_0000002798591234.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=390A87269CE4498912DEB84F6B3F59753CDCDAB9D6B5CAC30A57594D51D40386)，弹出子选项后进一步点击**导出选中的故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/zIgQwlQWQReeVV1ChHUCtg/zh-cn_image_0000002827191077.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C8F784A9BE4C895C7D0B2386A56774D162F3FDEADED02E2914116829F7654AC)

* 保存所有日志：点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/JMkPbH2uT7eGm8Yr4k8G9w/zh-cn_image_0000002798591232.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=665AB7BCE85A28A2D16EF28CAFA4E9CC88F4183D9DB3A7497BD40BEE2E3FBD35)，弹出子选项后进一步点击**导出所有故障日志**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/tnVXXQyXTteV_6xRKfO-_g/zh-cn_image_0000002827031125.png?HW-CC-KV=V1&HW-CC-Date=20261210T084804Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC390CB8429A8F55437DED7B284C8344C7E75B72128E7C687F3222F767708455)
