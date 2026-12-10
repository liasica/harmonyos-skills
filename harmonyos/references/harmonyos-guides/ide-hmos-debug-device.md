---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-device
title: 调试概述
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 调试概述
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:663781611e492b70d064291ebb76328fd27676898ff4cfee8d555b32a4349297
---

鸿蒙电脑DevEco Studio提供了丰富的HarmonyOS应用/元服务调试能力，支持JS、ArkTS、C/C++调试，帮助开发者更方便、高效地调试应用/元服务。

HarmonyOS应用/元服务调试支持使用本机、真机设备、多设备预览器调试。接下来以使用真机设备为例进行说明，详细的调试流程如下图所示。关于本机和多设备预览器的调试请参考[使用本地真机运行应用](ide-hmos-run-device.md)和[使用多设备预览器运行应用](ide-hmos-run-previewer.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/MqIZaMX9QhCMcOofZrXGag/zh-cn_image_0000002827191079.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C17B6B98893056EF05A1B723618B3BBC122BB77D96E2725677D1CACA53B0C7F)

1. [配置签名信息](ide-hmos-signing.md)：使用真机设备进行调试前需要对HAP进行签名。
2. [设置调试代码类型](ide-hmos-run-debug-configurations.md#section1170735241213)：调试类型默认为Detect Automatically**。**
3. [设置HAP安装方式](ide-hmos-run-debug-configurations.md#section531811771410)：选择先卸载应用/元服务后再重新安装或覆盖安装。
4. [启动调试](ide-hmos-debug-arkts-debug.md)：启动debug调试或attach调试。
