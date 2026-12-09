---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:35+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:6066ea4ac6d44e2e5e40fb9d217a06c31fd0b86b5f6551c7566a122b1f6b9f93
---

鸿蒙电脑DevEco Studio允许开发者连接本地真机运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 在真机设备上查看**设置** **> 系统**中**开发者选项**是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件****版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 2in1设备需要确保关闭反向超级快充模式，在该模式下不支持通过USB调试设备。在2in1设备的通知中心查看提示并关闭。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/xnZhz43fTuGct59MwfuXwA/zh-cn_image_0000002827191067.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=121F12CDC6ED194E53812C5F4C45552C203FA0C856F00C3BF9AD86EC35634982)
* 在设备运行应用/元服务需要根据[配置调试签名](ide-hmos-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与2in1设备进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/RW9Sz_FDSR-yuesYfjkZIA/zh-cn_image_0000002798751142.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB1EF56FE9EA16256A76D8D804D467C5CDABAEBF93B55273C8E03739320A500F)
4. 在界面上方选择模块后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/UfC0j2M3Q4ahQ9qOkMudVA/zh-cn_image_0000002827031119.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=70A28F0CEB6E217E5EB4EA30312356B1FC8E862A40567C705AE59DA75098517B)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/vE6DXfHlSj-JNy1WkL1O2w/zh-cn_image_0000002798751146.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B3E71EAC47D67AAA4D5444AEFEA312C53B01C26C8AE192770E29E22ED1B4782)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

**说明** 

如果DevEco Studio无法识别到已连接的设备，可参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/a_3wdon1SsShjzx9okAwjQ/zh-cn_image_0000002798591222.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=B118756481295008D5A55226EEAA03FCAD8E5776C5A2B2562332C6A7BB0FA3DC "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。

     在设备下拉列表单击**无线连接**，按照IP:port格式输入设备的IP地址和端口号，单击**连接**按钮连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

     开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

     如需退出屏幕常亮，有以下方式：

     + 方式一：在无线连接面板中单击**停止屏幕常亮**。
     + 方式二：断开设备连接。

     退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/fO-XA0BrSk63a7pMXA5IZg/zh-cn_image_0000002798751144.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AF724380BE5F479284B364AAB5D49FE72E09A765CE5D7BD1E354C5F2C1E5626)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在界面上方选择模块后，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Iin1T8vzQpK3_Hua52WdYw/zh-cn_image_0000002827191069.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=A85E8C903E65D545F2CE88066FEF6E21062A32C96B7B316C6FD2519C12CEE653)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/33QSrey3TaGsdy-lA4tS-g/zh-cn_image_0000002798751140.png?HW-CC-KV=V1&HW-CC-Date=20261209T043934Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2FA7B8A7A3368B6F569C2419E2837D4E69CD6840173B4205144D4770762397)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。
