---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device
title: 使用本地真机运行应用
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用本地真机运行应用
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:590377ed332742bc49fa141fe410c13d3c7e7172c86bc7335635883fed9d8a50
---

在本地真机中运行HarmonyOS应用/元服务，可以采用USB连接方式或者无线连接方式。

**说明** 

Wearable设备仅支持无线连接方式（Lite Wearable设备不支持）。

## 前提条件

* 确保设备系统版本升级到[HarmonyOS NEXT Developer Beta1](../harmonyos-releases/overview-500.md#section849861583816)或以上。
* 在真机设备上查看**设置 > 系统**中开发者选项是否存在，如果不存在，可在**设置 > *具体的设备名称***中，连续七次单击**软件版本**，直到提示“开启开发者选项”，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在设备运行应用/元服务需要根据[配置调试签名](ide-signing.md)章节，提前对应用/元服务进行签名。

## 使用USB连接方式

1. 使用USB方式，将真机设备与PC端进行连接。
2. 在**设置 > 系统 > 开发者选项**中，打开**USB调试**开关（确保设备已连接USB）。
3. 在真机设备中会弹出“允许USB调试”的弹框，单击**允许**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/nRC29RwARgq39CuQLJe0xQ/zh-cn_image_0000002792864006.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=073B6E956D3D80ABD884E853A3A35040AB91801C29FBBEA8CF8DCA40E5BE1919)
4. 在菜单栏中，单击**Run>Run '模块名称'**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/PFEHQxsET5KMZeE-hEMzWw/zh-cn_image_0000002793023966.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7342E8F7C623234D5F08F6223B193DCBEAD611E924DAD9509DC14C5C4DB15CB)，或使用默认快捷键**Shift+F10**（macOS为**Control+R**）运行应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/eHPTnM_kSkC4SKyaHnVsHQ/zh-cn_image_0000002821823917.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=7560894751B36EB1D8455784DE7E71EEC7955F27979E831B1EC32D799AF272BF)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

### 使用设备连接助手排查问题

从DevEco Studio 5.1.1 Beta1版本开始，设备连接后，如果DevEco Studio无法识别到设备，显示**No Devices**或**No Available Devices**，可使用设备连接助手来排查问题。

**DevEco Studio 6.1.1 Release及以上版本**

单击运行或调试按钮可直接打开设备连接助手，也可以单击设备下拉框，并单击**Troubleshoot Device Connections**打开该功能。

开发者可以查看到设备的状态，根据界面提示初步排查问题，也可以尝试单击**Restart hdc**重启hdc服务，重新识别设备。

如果重启后仍识别不到设备，请参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/NJdNdFP0SSypEFdkjjZYgg/zh-cn_image_0000002793023970.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=E196624D9E88A7369F18886494F703A6364B89F20570B93DAEDDEF1A32D84EF7)

**DevEco Studio 6.1.1 Release****以下版本**

单击设备下拉框，并单击**Troubleshoot Device Connections**打开该功能，分为三个步骤，每个步骤排查完后单击**Next**排查下一个。

1. **通过USB连接设备：**根据界面提示，使用USB连接设备后，点击**Rescan Devices**按钮，扫描已连接的设备，确保扫描结果中包含待调试的设备。
2. **启用USB调试：**根据界面提示，确保设备系统版本正确，并且启用开发者选项和USB调试。
3. **重启hdc服务：**如果DevEco Studio仍然无法识别设备，单击**Restart hdc Service**按钮重启hdc服务，重启后hdc会重新识别设备。如果重启后仍识别不到设备，请参考[真机设备识别常见问题](../harmonyos-faqs/app-debugging-faq-0012.md)。

## 使用无线连接方式

1. 将真机设备和PC连接到同一WLAN网络。
2. 在**设置 > 系统 >** **开发者选项**中，打开**无线调试**或**通过WLAN调试**（Wearable设备）开关，并获取设备端的IP地址和端口号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/GkjY1LhZTtCCYGE-jJm47w/zh-cn_image_0000002821823915.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=61C2CC8D52F7C6C143C3E041DE451D418C3E8E249DAC79936F7AF9E65F308815 "单击放大")
3. 连接设备，有两种方式。
   * 通过DevEco Studio连接。
     + **6.1.1 Release及以上版本：**单击菜单栏**Tools > IP Connection**，或者在设备下拉列表单击**IP Connection**，按照IP:port格式输入设备的IP地址和端口号，单击**Connect**连接设备，连接成功后会显示在列表中，默认开启屏幕常亮。

       开启屏幕常亮后，DevEco Studio会持续向设备发送亮屏指令，使设备屏幕常亮。即使手动将设备锁屏，屏幕也会自动亮起，这是DevEco Studio为保持屏幕常亮而发送亮屏指令的正常行为。

       如需退出屏幕常亮，有以下方式：

       - 方式一：在IP Connection面板中单击**Disable Screen Always-On**。
       - 方式二：断开设备连接。

       退出后，DevEco Studio将停止发送亮屏指令，设备可正常进入休眠。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/32_y37-MTqOXFhg9o6r5wA/zh-cn_image_0000002821743915.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CC0ECC20FFE893452A5B53F08C258C893ECFFE5E7D29794685EC9AA49B6197E)
     + **6.1.1 Release以下版本：**单击菜单栏**Tools > IP Connection**，输入连接设备的IP地址和端口号，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/CkEr0ozsR8CndTGz-phJzw/zh-cn_image_0000002821743911.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=80FA9EA87CF3679B46847943073303343926652B00D0D41365FB4ACF890E78CB)，连接正常后，设备状态为**online**。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/EQOkmSelQheRJTK2sErtZw/zh-cn_image_0000002821823913.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=20BAD241C3D4A35777A0E8CBCF4A1ED00E069B603475FC049E773C7358823F7B)
   * 通过hdc连接，关于hdc工具的使用指导请参考[hdc](hdc.md)。

     ```bash
     hdc tconn 设备IP地址:端口号
     ```
4. 在菜单栏中，单击**Run>Run'模块名称'**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/Ns2SoXTPSSyDP4VCGDEdyQ/zh-cn_image_0000002821743913.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=C601FFD1A6537A7367AFD5BE57982B293A8D3A3B03CD14B4369E543179DB72B6)，或使用默认快捷键**Shift+F10**（macOS为**Control+R**）运行应用/元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/EkBNadhBTLSKIylN_46yfA/zh-cn_image_0000002793023968.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFBA93825194A20A07A72BCC2ECAA61D9A85249E6C9B172951CD601CBAD31419)
5. DevEco Studio启动HAP的编译构建和安装。安装成功后，设备会自动运行安装的HarmonyOS应用/元服务。

### 使用Wearable设备运行Lite Wearable应用

从26.0.1版本开始，DevEco Studio支持将Lite Wearable应用推包到支持双模式（全能模式和省电模式，在**设置 > 双模式管理**中查看）的Wearable设备上运行，但不支持调试。

在Wearable设备上运行时，仅支持手动签名。在获取签名需要的调试Profile时，可通过命令hdc shell hidumper -s 4606 -a "-b hybrid mcuUdid"获取设备的UDID。
