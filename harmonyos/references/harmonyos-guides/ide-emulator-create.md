---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-create
title: 创建模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 创建模拟器
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4160334c33f677d8b419d338dc8dba5aac47954596083f9d564a854c9731d757
---

有网络环境可参考以下步骤创建模拟器，如果是无网络环境，请查看[离线部署模拟器](ide-emulator-no-network.md)。

**说明** 

在macOS中，您可能在活动监视器中发现模拟器进程占用的内存超过设置的内存。实际上，活动监视器中的**Memory**并不代表模拟器进程实际使用的物理内存，更多详情请参考[本地模拟器启动与运行问题排查常见问题](../harmonyos-faqs/app-running-faq-0003.md)。

## 使用预置的模拟器

从DevEco Studio 6.1.0 Beta2版本开始，如果本地没有模拟器，DevEco Studio会预置模拟器，开发者无需创建即可快速使用。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/y5e4mX5XTEKQSbfNvWfM7g/zh-cn_image_0000002821822081.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=7421A7CB44EC9F3F97EBDFC2620FB6DD8ED73515036FC51DE0A58F09B6E9BC87)
2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Tf26o0TGR163KWGULwrWpQ/zh-cn_image_0000002792862202.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=694A156E21B42468892273FDDC1F89B10998F896BF0A342FCE0C56C9F35D6EB8)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Z5WjG_WhQgmm9nDmMboS-A/zh-cn_image_0000002821742089.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF1A1A2332C5117E0CF4BD6F25EA51709BCC0DA75F975CC662113CCB18C2A066)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/vMSgUZm9R6-RD2NncH-29g/zh-cn_image_0000002821742125.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=E084FE0DB63D08DE8A2983F4393200468C8C57D4A3DFE1C62D610C018DE74739 "点击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

**说明** 

创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](ide-emulator-devicetype.md)。

1. 点击菜单栏的**Tools > Device Manager**，点击右下角的**Edit**设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/xRTL4WlLRXanHJCzMUCy2g/zh-cn_image_0000002792862124.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6B32152E5E8B6A2281E86ED2CB9F561B6C9D8A88F2ACBEFF28D522FFAB5DD9 "点击放大")
2. 在**Local Emulator**页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/KIWxSb2nQza4ebL-S_6neg/zh-cn_image_0000002821742061.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D332C80084CD1E4F86B01836A8FC4EDAAB5C58E916089628B26FD33E1565602)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。

   **说明** 

   如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/MkA5mmmzTiyUbA6J3f_Ofw/zh-cn_image_0000002793022168.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B06580D6E4BDF0B40A5ADDFC3BB9E2B333876E8F055E5ECA417C30062A1F1FE)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/CKLIyz9QSdGYm1cbizXPLA/zh-cn_image_0000002821742101.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F75C62DCD908BDDFCB379C0F957991B7138719254D4E9D67F1E2E2C8BBFE48A3)
4. 启动模拟器，有两种方式。
   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/WNPahk0BS8CfVDgUr4FjlQ/zh-cn_image_0000002792862214.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AF095BE365F3BE3C4FF4A58EC390919B00B9CBB3E762F56570E3FAA11B09FC1)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/7Uq50beNQqSfxOGbfqJqgg/zh-cn_image_0000002821822069.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F44D5D5266AE23503262668913C4E70E600A25C65F10F452D6A8A9D3A3A4964E)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/rB85xWjCTmeId9fhVAAlog/zh-cn_image_0000002792862092.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1DA6AFFF7BE504E40D2EBA3047CFE395721509F5F415D15B99CA1E421AA8C8E)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/yIh6wDDZS-ixjeuaeXMaLA/zh-cn_image_0000002793022156.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BCC47F295EC0A352EBF9AD41B728B45F54A60BCDCC56A41C063D8F8FB0234F7 "点击放大")
5. 单击DevEco Studio的**Run > Run '模块名称'**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/k2uROlqBQ-mg-phSorfbQw/zh-cn_image_0000002821742015.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9292770002EA82F9719615FBCDB748CDDCA65AB55F993D57B1F45443AFB25A4)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UvhNn_uqT_-lwIEK2-koTQ/zh-cn_image_0000002793022096.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C488B3B0D6976EC03072418E895B62C48EB7A034564F7E17129E383AA9FC35C)
6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Ek1PP_cIRXC66esTOAKCfQ/zh-cn_image_0000002793022060.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C59F48B26BAE574FBEDE1F01456FE79254AC2099798D3C6E9EDFB3A0F0E2F3A)
