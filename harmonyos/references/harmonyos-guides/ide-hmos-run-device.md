---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:46+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:91d7506b331836750ea000dbf2ea4e2b3781cea42ffe1e553d7167ea5eeaf2e3
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/W0sEq-vbSH2iBEC8T7ZZyg/zh-cn_image_0000002838366973.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=E06D753F8791450096EC7B6961036D1CFCB72BBD34D1A62F27AE4E263E3CA0AE)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/jzj718cwR2mp-fChrFHqwg/zh-cn_image_0000002810167052.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA4DAEC73D90284BDF28FC2F53AB2776C235BAC37C95114F4C2A451DB940A96)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LY5K6tl4Qzu_K2mvj0074g/zh-cn_image_0000002810327042.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA0C7FFC11EF03E65EE6A8442CBC901E0F3051984EA264062301835EAD0B0D6D)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Az6sdxfbSE6T_Q-S4_9hmQ/zh-cn_image_0000002838366975.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C3D3F5CA8A8307B025F7443F009A6D9D17CE5EB2FB5E07C4A160D0F26E6A36A)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/P-eqDDG1SBWf39PkzKT_Gg/zh-cn_image_0000002838366971.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC1E1987B057BF314B381BF4A142AFA182E5F223A7E64EE5367C4930E36F9045 "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Dz3_yZcjQciLhPxf6Rnr2g/zh-cn_image_0000002810167056.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41F300C67C96E875C23D50833BD49FEC30074551E2F60C9F5DAA8C7C2DF6CB3)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/cOCGakIrRJOF2dn6h24zXw/zh-cn_image_0000002810327040.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55B8C9AF55DC9451BDD70EFA32264CBCF241EA634EBF0670BB84B5E9A533292)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/-tnQsQR6SCOKelwFzw6fKA/zh-cn_image_0000002838446985.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0518A4F428FF12A9A5A2E4B675F59CE2C3153C08EC8D969DDE750B14B14F5B65)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
