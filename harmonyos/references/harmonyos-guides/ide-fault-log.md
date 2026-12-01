---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-fault-log
title: FaultLog
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > FaultLog
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:18+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:0947e119388d15a49291673453dc9e415ac2e00d5f45cd963dfa8bbd71fcaa54
---

当应用运行发生错误导致应用进程终止时，应用将会抛出错误日志以通知应用崩溃的原因，开发者可通过查看错误日志分析应用崩溃的原因及引起崩溃的代码位置。

FaultLog由系统自动从设备进行收集，包括如下几类故障信息：

* [AppFreeze](ide-faultlog-appfreeze.md)
* CPP Crash
* JS Crash
* System Freeze
* [ASan](ide-asan.md)
* [HWASan](ide-hwasan.md)
* [TSan](ide-tsan.md)
* [UBSan](ide-ubsan.md)

**说明** 

调试模式（debug和attach）下，DevEco Studio会屏蔽当前工程的App Freeze和System Freeze等超时检测，避免调试过程出现超时检测影响开发者调试。

当前支持屏蔽的App Freeze故障类型：

* THREAD\_BLOCK\_3S/THREAD\_BLOCK\_6S：应用主线程卡死检测，卡住3秒/6秒。
* APP\_INPUT\_BLOCK：输入响应超时。

当前支持屏蔽的System Freeze故障类型：

* LIFECYCLE\_TIMEOUT：app、ability生命周期切换超时。

## 查看FaultLog日志

### 查看设备历史抛出的FaultLog日志

打开FaultLog窗口，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Xm4GvEnSS-qhjUFRtjbZHg/zh-cn_image_0000002792863822.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A742B6A638FB47CC4F8B3B46847DA973939B5555478FC159CDC47F8D26E7A43)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/ChjnfppXT_CXF105SI4jqQ/zh-cn_image_0000002821743729.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B7C7C633B1103C31D18A79AAABD180942914DBE61C2712E30DEBC13AFEB310A)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/3xjIUuKJSVy0aec46VAKmg/zh-cn_image_0000002792863824.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=3326ED2945897B1D541F5AC74B745513E4CDB66D8F21FC3E8CBE90CF0D87FC3E)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  + 在当前选中节点右键点击**Export FaultLog**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/YqKS1X_-TDqzPm6-6XAmog/zh-cn_image_0000002821743733.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=8284B79E42FCA68F1591144F3DF662A3A45C0CF2A2C18420E3A12225EBA0B689)
  + 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/0R5t90zFRw-CFRN6f3wXrg/zh-cn_image_0000002793023786.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9689188583CF0968F592D337B9B1FA1468CAA11EAFC20FB7CD5F3CC4C08216F)，弹出子选项后进一步点击**Export Selected FaultLog**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/O5wKGBvmSzaJ6wxUDXocLQ/zh-cn_image_0000002821823735.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC6DF29B7298126FD6E13B459AA38DD6EE774EF73DE3E3EC35CB745BDB523B83)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/l3gA4AWkTHmIV300MH2Ihg/zh-cn_image_0000002821743727.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD4259CBF63896FCCB887B83B98446FBBC1F3345987A71DFDF326ED9AC7291B)，弹出子选项后进一步点击**Export All FaultLog**。
