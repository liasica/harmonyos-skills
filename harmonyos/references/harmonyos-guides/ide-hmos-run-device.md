---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:56+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:b9a4cc6ffc0985d6ba3807f50e32885501c4f8c4ffb9fbdc617f53561f54c765
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/NXipiLuYQs6v-VCD3nN7lA/zh-cn_image_0000002838366973.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=1896E711AE766BF72D67DD36BA6E29BBA22758C7474E1C6B9403072B3D06B465)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/72-I1jQOSUiG2D8VkVo3Gw/zh-cn_image_0000002810167052.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=99667BD6FB265CCC52C41D0A499436174A433BED94F9BC7D2037F299D394E607)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/D_SilRJlRBukFhftkHsohg/zh-cn_image_0000002810327042.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E93BA5A69BD7CA3B64F9D37ABC009D65BE3B0606550DE95C893C64028992897)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/2Iz7tZ-5SweZ-mdM10V3wA/zh-cn_image_0000002838366975.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=74566CA70AC0F115B3A551946E7879A7BAF6B1B6E9D7C1AD4A6E22A7E7B1CC7E)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/TrvaPEOhSl6TTIfsNUgPOA/zh-cn_image_0000002838366971.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=113560E073E9A7316B61E9356FCD69795F8BA8C7D07B80C770616BE0D266E767 "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/4mUJ02RgR6Cu3Fu-xc7dhA/zh-cn_image_0000002810167056.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC8E9B86C33BF8B21288BCE40D3E85C703C79E79AA6AA73B74E4FC5C0A6A9DF3)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/kzxva6H-QZ6EpFPGoWSFig/zh-cn_image_0000002810327040.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA63AED171425F772AA3A3CEC01BC29F8853E0112E224EDB7BE22DE38D7861F9)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/L79JFxs3ROGs70FO94CrZg/zh-cn_image_0000002838446985.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C16B7C4C1AAABEFC9494B713B93ABD29BA54C8B517FA1E4B8F43BA46FFE50B1)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
