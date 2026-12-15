---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:02+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:be4245b610d09dafec358047740ffa9d9b471e359b1a95816520b0cd72087880
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/wbs9MrO9T4WNHMxYEMmBMw/zh-cn_image_0000002827191067.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=82B9CE1ACE2E924023B5A24965336EC0FF2DABA545BFF988E69089E0DDD6242A)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/bCxmr0ykQz6Xg1pigEpfkw/zh-cn_image_0000002798751142.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=B788D49DADCD2E78B25D11069B71E22FDD2F191D22FDDCF7D0CD19800742FD7D)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/sMkJsMcoRleeCLvnZjdoaQ/zh-cn_image_0000002827031119.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B8132ACC119D7C5B0A5197A6C7E731C52D35B7CDF706F110B9C72983DC830CE)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/kRKud1LdSnKi55fJeV9OOQ/zh-cn_image_0000002798751146.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E89BDBB00F98F881D25E0407E4230419DAD88B5BF025E85BB2639145D53F95D)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/xGpoenoYQp6K4iFWLYCZyw/zh-cn_image_0000002798591222.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=12510E23528AAC6E8F95A6FF94FF4D3D329881CC755976E718C7F0284A38A27D "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/RT-IapldTN2j7NEIueRkpw/zh-cn_image_0000002798751144.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA50E7D0B1104D061FEF7A74E9D58130D81BE93E91F240A7AEF56676F130E9C5)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/DM_k0Tu0SkujKX-k1qxqaw/zh-cn_image_0000002827191069.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=408947E2269EAECAFA4D9486858937E2EE45982EBE3505F1BA9575E85E28B0E4)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/PH6EWbIbSYO_uGU5cm1d-w/zh-cn_image_0000002798751140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA41E8A75285158FB51B2961D022B734C0F601A02E864D39455E185D434BF40E)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
