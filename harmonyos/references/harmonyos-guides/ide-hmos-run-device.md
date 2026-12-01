---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:35+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:bc23cbf03888dabdc9d4b0fc9fea7b09a53301856d6c443d0e45e7a8c9ed0083
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/r9gYVecoQz2PusW93Q7g_w/zh-cn_image_0000002820681163.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=C02646A532D8E8A1741DCA5241FC05EA2AED071048B92E864C91ADC280AC3BE2)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/2mYIpJD1TcOROIZqRxehTQ/zh-cn_image_0000002820681161.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF2F7649E86C8711A4AD172410EBF63295B7F18A3F24B81F9FFFC8665509451B)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/9gZmUktsSi20Ve5dyLrh3Q/zh-cn_image_0000002791841226.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC91AA14D4D6519182B911DD72F83C05029DE115F4397B8B4E128420AE29F716)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/P5U3pIGESQGs9P-OPPmkqg/zh-cn_image_0000002820721161.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE87915F5DB2FADDEF64544CE43787C54E47D7952DF92F0987859DB0A9BEA6A9)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/D42cG1UbTVKIGCTrS687Gg/zh-cn_image_0000002791841228.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C1ACDF3D154459E0DA896616C10A3FE95CD5359FB7584CAC7DCC7C665548CF3 "点击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/w1dv21RbSjOTwDapzuKIxQ/zh-cn_image_0000002792001202.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F2C22E569B7C349734E345611446A25388C014E2D90DB6E0B3CD0792A6B4520)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/6806FmnTSUC0qZyjGsgNoQ/zh-cn_image_0000002791841224.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ACCD847129A9F7AEAA884AF7AD131ACF6F7F76E595CE25E1CCC915B3B2CE8E9)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/FNvtciZ3TgO8ry1ujSQb_A/zh-cn_image_0000002820681159.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=B97CDDE786235C42B0180677408296AB0D90EF37239DEC813206B69397587D6A)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
