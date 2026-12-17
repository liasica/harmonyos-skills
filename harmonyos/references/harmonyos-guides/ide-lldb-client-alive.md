---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-lldb-client-alive
title: Native调试启动加速
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > Native调试启动加速
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ace2092fc34f9a840856f568eaebb7f0d6aa02dcc369874d3bc1b55ef1889d53
---

在大型工程中，Native调试的启动耗时较长。为提升开发调试效率，从26.0.0版本开始，新增Native调试启动加速功能。开启该功能后，首次调试完成时，调试服务器会保持活跃状态，后续再次启动调试时，可以大幅减少调试连接的耗时。

## 使用约束

* 该配置是工程级配置，每个工程需要单独开启。
* 同一个工程中，同时创建多个Native调试会话，该加速功能只对第一个调试会话有效。

## 操作步骤

在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Build, Execution, Deployment > Debugger > C++ Debugger**中，勾选**Keep LLDB client alive**开启Native调试启动加速功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/M-ATQZItS9GCYs1yf35Ung/zh-cn_image_0000002793215788.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4F2626440878291FD95ED92ED89BE4189F1E407C9CD503CE0F22A54068F6B17)

也可以通过调试窗口控制台的超链接跳转到设置中开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/sGs8UscjQwW64dSL7ftiPQ/zh-cn_image_0000002793023190.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=41C51E9474E9BF186E2304BDD3F7DD295AA2BF550AC9B0BAC7CBF6378E7E2066)

开启开关并启动调试后，DevEco Studio底部会有调试服务器图标，调试过程中不能关闭服务器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/g_7LKao6TbC90T_sLhZ9Mg/zh-cn_image_0000002793023192.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FEC103CFC05E1E81DE50B4EF3D7FA674C4A6064FB75F8B81C4B38B661CAF367)

同时，开启开关后会占用内存和磁盘空间，在不调试时，可手动释放资源。

* 释放内存：点击DevEco Studio底部的调试服务器图标，关闭调试服务器释放内存。
* 释放磁盘空间：点击**File >** **Invalidate Caches**，勾选**Clear LLDB caches**，点击**Invalidate and Restart**重启DevEco Studio以清理缓存数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/sG0Sq3r-Qkuj86EO4EFdhA/zh-cn_image_0000002793023194.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D08DCF79739B6DABD2F841AD42EC44ACE935AD9EBBDE39733E13BF6D0AE5280)
