---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-lldb-client-alive
title: Native调试启动加速
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > Native调试启动加速
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:acb061b26d5a375f51dc4478c787c91abbac1fad5162ce0e154ce43529e6b69f
---

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Build, Execution, Deployment > Debugger > C++ Debugger**中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/9hml8WPTTx--RVkuTPHZIQ/zh-cn_image_0000002793215788.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=A649BD2574E9323F2883F699C4A1337A687944C891E122C7F4F4363CFDF648BF)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/bfpKYc3ETbGnA2uVkugrLQ/zh-cn_image_0000002793023190.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3C80E6DAF3D7A117D588433FE5BC359B9E5083D97B3B83D5B3303D1A793500A)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/2Vyoqsy7SIqGDpOMCPZdEw/zh-cn_image_0000002793023192.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=16515CF225C0B61DBFABA2D2169DBDB1F6ADA71B674AA2A8086A357E9E03BED3)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches**，勾选**Clear LLDB caches**，点击**Invalidate and Restart**重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/nBFufcEBReOcjQsJN-3dvg/zh-cn_image_0000002793023194.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=41BC40779360E76B00475DE63E68656BA1EE509B1426ECF6BF889D82D40D4BA8)
