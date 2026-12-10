---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:03+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:8545c26eadc5dc82c97a77011ed46815ed8fb1d85f1a904c7e60bd7551fead5d
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/u2pWzLfwQUG-YfjYKq0i_A/zh-cn_image_0000002827191067.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A3A694431792D0D68A3901B0061962943E78A6A1EDBA8F95C7D9A06558E0DC3)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/SaWBprnaQ3aGhfWAmsV1Hw/zh-cn_image_0000002798751142.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CB65C0C8C9674373B460ABACD79C8F912384994CCC6A88C1E3B90F364382C8)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/VoB_1CpFRT-Zre0WwdOf6Q/zh-cn_image_0000002827031119.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=70A766778CB5067D931A9BFFE425671E7F3EC4F74E24DB2561058A0C313D2206)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/38wPog3KReaYn9_uU1fQRQ/zh-cn_image_0000002798751146.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=82855D082C02A0496786E22C5C394848FDA45A06CB0A44498889488CB9A4C7BF)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/UdkNHXGASaSHjXcqAQputw/zh-cn_image_0000002798591222.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1905DF35B0E6BD2BB0486D42BA9248AAB7F735E40BB31A97546281AA8A036CB1 "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/uU0Zcsp7R-CXCRthlfPZjA/zh-cn_image_0000002798751144.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED0FC5ABCD2DFCAFF930E79A13809CE56284D95A69C669B7AE83DF98474988AA)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/SysSHqaRQVOhKAJlMuc-EA/zh-cn_image_0000002827191069.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=690757CA6D2FA4BB603E2B5CCBDC70C95376AF84A2A96BD72E869EDDA1F25AE4)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/iCisJwqdRiSV-UYvQNB3sQ/zh-cn_image_0000002798751140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D5631CD0ED9A00F9269409B4BAD99910788A4FBB28105CCC2A0C2864B37DB06)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
