---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-fault-log
title: FaultLog
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > FaultLog
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c35fc49e8bb6a0cd2a2e7458715b4b964c5c28e996b383d8206d16763a4bfbd4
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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/aUmPnyqMTsOJ_zU3AhpcHg/zh-cn_image_0000002810167140.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D09CC86F6AE519E5990049CFB802158747E037393D56DA862D384869C05F617 "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YmNRKpnRTOafSSxqIv11XQ/zh-cn_image_0000002838447069.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9CF4FABE2D1657F56F6EAB74BFD678987666BFDC9421CCD434F008F271D4A0)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/h0gKaO_3R0mFeYXXtBJrSQ/zh-cn_image_0000002810167138.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=89126FE0B79026ADC77165A707B8510390375D051B25253D8A54FD57833298AC)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/Hcc7IMlfRVG6-jkTjc-9dw/zh-cn_image_0000002810327124.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=776983FF517F90BF77F0B5AF46366D8A9F1B49D535D94515BBAF10B7ED5B9CC4)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Uk-BT0iCR2ObuzHMdDwUAw/zh-cn_image_0000002838447063.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E0705C3AA2D010709B91014CB5ED6C1002463719A987F037688DCBA6A52DEDF)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/w9vdJEmfSbC18cQNGNukYA/zh-cn_image_0000002838447065.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=181F59FD69C810F70F63617C7A3E9B7E12AFEAC8FA55754BEB2B650A71AC95E4)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  + 在当前选中节点右键点击**导出故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/qWIJhR7TSgavNmwLjGkfQw/zh-cn_image_0000002838367057.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=95BF067C978685CDC4E072FF0A0A5E2718DA1EB8B48BBAF1866A39C0BABF5593)
  + 点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/wul0NRDYQHKIJDaGdZfdmA/zh-cn_image_0000002810327122.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4113B32152D52ADCAA462019480B6B9E9E286EB38DC42129C197D42EFB874F65)，弹出子选项后进一步点击**导出选中的故障日志**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/goBxZWjtSEqcJiScdJRjjA/zh-cn_image_0000002838367053.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCB19298214D22A2EF479750E647A85398F9CA11EB19FEAA33B7CBE8F79506F5)

* 保存所有日志：点击**导出**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/2E6b30s_QIahL46A0HqpfA/zh-cn_image_0000002838367055.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C626988A8CDE964B1181F66A9590E94D605B18BA0ABCD21C6C5AD3E9B52EDBD)，弹出子选项后进一步点击**导出所有故障日志**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/8C0B2NwVTZqJCNBcGNJQoA/zh-cn_image_0000002838447067.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A71C2F64D13AE1EDE538DAC33AD1E454AC1188955F93703E58A80D4700148D46)
