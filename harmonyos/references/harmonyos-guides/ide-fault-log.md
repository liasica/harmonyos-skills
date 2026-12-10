---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-fault-log
title: FaultLog
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > FaultLog
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:642ca57c566722e86c5d791f51a1c95ff1adbcfc04574cdb20444fba30f0bbc9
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xb_zyX0cQi6Zge66CacZxg/zh-cn_image_0000002792863822.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9FA92D2044948871865AE3DF9714933B71C13B06746C24B6998FF9D0EA9A30E)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/UTODYaRCSByxsmkylSl4gQ/zh-cn_image_0000002821743729.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=015840154D4BDC56CAB55092DBDF3844B9DA55F3B94AFCA0FD8D78A1E63287EC)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/dNu71iMhQm24x0wTdWXQFw/zh-cn_image_0000002792863824.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=A006CE7BF310C430990F53BBA3977B90E5F8432341241D39D3DF8E774F28A675)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  + 在当前选中节点右键点击**Export FaultLog**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/VjA3Eb-1Tfie8Yh_YCcsZg/zh-cn_image_0000002821743733.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=87DC22229B05FC474D710BA5DDE6DD248F349019235B2EF96A57371BE8C3850D)
  + 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/CYSOsH1RRVi5pOgNEQtYXw/zh-cn_image_0000002793023786.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D4CF8CD62ECD53410C00D1521E6B6F68EB452A57A4C89BB2E93911087D8E139)，弹出子选项后进一步点击**Export Selected FaultLog**。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/JK6XXhPiTmqprBDQCoT-vg/zh-cn_image_0000002821823735.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=46F8EB9DD72C5F509D708FFE00A55A740F7509C7FA763EFD3307ECBBE25BC89E)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/A1MHUNs2TOGCmtGoh5-lZQ/zh-cn_image_0000002821743727.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E56ADE62CBB543CE34F25FB2D946BBAAB1702972E88980B333F52290A909C122)，弹出子选项后进一步点击**Export All FaultLog**。
