---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-create
title: 创建模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 创建模拟器
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:da68bb0534ce0a1a85f2851b10ac46922ad40df8b99904a5fba8ea7d551d49e7
---

有网络环境可参考以下步骤创建模拟器，如果是无网络环境，请查看[离线部署模拟器](ide-emulator-no-network.md)。

**说明** 

在macOS中，您可能在活动监视器中发现模拟器进程占用的内存超过设置的内存。实际上，活动监视器中的**Memory**并不代表模拟器进程实际使用的物理内存，更多详情请参考[本地模拟器启动与运行问题排查常见问题](../harmonyos-faqs/app-running-faq-0003.md)。

## 使用预置的模拟器

从DevEco Studio 6.1.0 Beta2版本开始，如果本地没有模拟器，DevEco Studio会预置模拟器，开发者无需创建即可快速使用。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/AeZmVK7oT7qhaCDTOYkjiw/zh-cn_image_0000002821822081.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EC465C6AB1E7FECE966117300E74B6AC79E2C07F318826704E7C041EF1F353)
2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/bxK3Qos1QbiQ_ctZKcb4bg/zh-cn_image_0000002792862202.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF235F6C6F8D5D4D38F526F8B857006E69043D21C539E7AAAA980E6B84FAE02)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/JoHRz-GJR_OZxf6wRezKfQ/zh-cn_image_0000002821742089.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=198E574E3BCE948FD373FCBF0630AE125A69AC37B09CD59F2C46FA1B72B8F654)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/42gUMhLUQO6DueDWPGtDXQ/zh-cn_image_0000002821742125.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=4382E95E7EC3D8FF72FC043247B69224C301C8F0D195A19D273EED309777617B "单击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

**说明** 

创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](ide-emulator-devicetype.md)。

1. 点击菜单栏的**Tools > Device Manager**，点击右下角的**Edit**设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/k-J1TiblTFKUvczYeWi9Lg/zh-cn_image_0000002792862124.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D0F13C28169BCF06076F7F0652F37661F6AA64760403B609C474D9CCEB5A43 "单击放大")
2. 在**Local Emulator**页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/x0GWXKOgRHSpiCLmwhgbVQ/zh-cn_image_0000002821742061.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB7EEF460DB40B3A7C8A1DFE7989D750835009314C33DDC1D8D75EF1737E90F)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。

   **说明** 

   如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/_qw6j73qShW_Pe3-mq6Iag/zh-cn_image_0000002793022168.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=779C836A3F8F34B3D0C422AF875E55FC6C345C43F1BBF668F1AD21130F396A04)
3. 单击**Next**，设置设备相关的参数。
   * **Name**：设置模拟器的名称。
   * **Screen Profile**：从DevEco Studio 6.0.0 Beta1版本开始，部分设备支持选择预置的机型配置或自定义屏幕配置，具体支持的设备请参考[自定义屏幕配置](ide-emulator-customize-screen-configuration.md)。可点击下拉框选择预置的机型配置，也可点击**Customize**自定义配置，在自定义配置的情况下可以对屏幕尺寸、分辨率和DPI进行修改，取值范围参考界面提示。

     如果是Car设备，还支持新增或删除屏幕，关于多屏能力的介绍请参考[Car设备多屏能力](ide-emulator-more-features.md#section5710121118389)。

     + **Screen size：**屏幕的对角线长度，单位为inch。
     + **Resolution**：分辨率，包括宽度和高度，单位为px。
     + **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。
   * **Boot options**：模拟器启动方式。从DevEco Studio 6.1.0 Beta1版本开始支持。
     + **Cold boot**：冷启动，以开机启动的方式重新启动。
     + **Quick boot**：热启动，启动时加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。
   * **Memory**：设置模拟器的内存。
   * **Storage**：设置模拟器的存储空间。

   确认所有参数后，点击**Finish**创建模拟器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/aVGfKx27Q7SBSQewOJAcFg/zh-cn_image_0000002821742101.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEF74DE676254BD36DB7BC964C7BBD02CF97B4A874EEEFADF50E96AC300BB47D)
4. 启动模拟器，有两种方式。
   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/rQzLv5zvTna8GG5WeDPfnw/zh-cn_image_0000002792862214.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F606F0C63699DEC6008E994AC41F70E5145ACE6C36333DBEA90A42070349D672)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/E9kJj3pITmaGX07QT472TA/zh-cn_image_0000002821822069.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B5739AE0A7AEFE3B3D609E163B17A5C7D663DFBD2CE0FE6AE5C765695EE00ED)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/WCVTO_DkR52dxnApyw8bcA/zh-cn_image_0000002792862092.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2501A378228C9584A0FEC31F46734A31C1BF9EF00EAD900EAE672028AF4A205)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/2vrMq5rAQAuQNbcCnfILFA/zh-cn_image_0000002793022156.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=95DBE75678A42474CB613D93899105B1B028F519A09930394D352B25F9641B36 "单击放大")
5. 单击DevEco Studio的**Run > Run '模块名称'**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/bGrIsOTaR_iyx5jd9Faw8w/zh-cn_image_0000002821742015.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8346D12E7EAAFE02E1124E5EC0B7024E15A92285DC4624A53DA7D9BC6FA11E0)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/olF6O0m2RLGD4kgCg-sIKw/zh-cn_image_0000002793022096.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD1B9E367BF44E6B040C86ADB6D618E03685B7411F66C01260F2D00D304FDD08)
6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/nfRA6zdrRwarbNdkscC1Sg/zh-cn_image_0000002793022060.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=5567D7967BF71E2A82638A1F8B43401C3A512CE4A9985092C72C42E96D2FE6B0)
