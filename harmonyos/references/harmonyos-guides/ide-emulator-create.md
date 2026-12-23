---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-create
title: 创建模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 创建模拟器
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:8e9123fbe173a554490a4521bc912aab3120fb6bc0fb3823ccb45b54322d158a
---

有网络环境可参考以下步骤创建模拟器，如果是无网络环境，请查看[离线部署模拟器](ide-emulator-no-network.md)。

**说明** 

在macOS中，您可能在活动监视器中发现模拟器进程占用的内存超过设置的内存。实际上，活动监视器中的**Memory**并不代表模拟器进程实际使用的物理内存，更多详情请参考[本地模拟器启动与运行问题排查常见问题](../harmonyos-faqs/app-running-faq-0003.md)。

## 使用预置的模拟器

从DevEco Studio 6.1.0 Beta2版本开始，如果本地没有模拟器，DevEco Studio会预置模拟器，开发者无需创建即可快速使用。

**说明** 

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

1. 选择预置模拟器：在设备选择框中，选择预置的模拟器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/gQyBQrTaRei0byr1421hOQ/zh-cn_image_0000002838589713.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FAA2EDAEA02363BBCFD02F024FFAA5603FFDC3E98E11FA5F7AF044128CC65FA)
2. 下载镜像：首次使用时需要下载模拟器镜像，可通过以下任一方式完成。
   * 方式一：点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/KbhsPEddQc-cmK9wk15Y5A/zh-cn_image_0000002838709639.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=7574C2B817E064F296B9416565261BA187C29B5AF31A2DF60728C6E0852FE027)，根据界面提示下载镜像。
   * 方式二：点击菜单栏**Tools > Device Manager** >![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/0qnv-di0Qtm9l_l6AqnlxQ/zh-cn_image_0000002838709625.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D4EBD6807DD0A7A8B62F645AF52123874A03037543BAA5A941E01DEBD530B7)下载镜像。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/HHuilcUqRBW8gCzwge2RTQ/zh-cn_image_0000002838589653.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=369DF049107113B8B7209F195C732224F526523EE56C29BD5C724199ED86E890 "单击放大")
3. 运行使用：镜像下载完成后，点击运行按钮，即可一键完成启动模拟器、编译构建、推包运行操作。

## 创建新的模拟器

**说明** 

创建模拟器时，如果无法选择模拟器支持的设备类型，请排查当前电脑环境或华为账号是否在模拟器支持的国家/地区内，或DevEco Studio是否升级到对应版本，模拟器支持的国家/地区、设备类型的起始版本号请参考[设备支持类型](ide-emulator-devicetype.md)。

1. 点击菜单栏的**Tools > Device Manager**，点击右下角的**Edit**设置模拟器实例的存储路径**Local Emulator Location**，Mac默认存储在~/.Huawei/Emulator/deployed下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Emulator\deployed下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/arQJxcb7SVqP3PT1k3Rutw/zh-cn_image_0000002838589631.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=A24DCB3F92C4F129B05E8AFC908B495AB2EC058F2891954769B111E359AEE637 "单击放大")
2. 在**Local Emulator**页签中，单击右下角的**New Emulator**按钮，创建一个模拟器。

   在模拟器配置界面，可以选择一个默认的设备模板，首次使用时需点击设备右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/VrJ-D0NMTJeMv4I_kYJt-A/zh-cn_image_0000002838709711.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=301883D43A5D5C697FC2CF0BC9735D2F9E687471336D0D58108F9A843DE5E980)下载模拟器镜像，您也可以在该界面更新或删除不同设备的模拟器镜像。

   单击**Edit**可以设置镜像文件的存储路径。macOS默认存储在~/Library/Huawei/Sdk下，Windows默认存储在C:\Users\xxx\AppData\Local\Huawei\Sdk下。

   **说明** 

   如果配置界面显示异常，例如设备列表为空等，可先关闭DevEco Studio，并进入~/Library/Huawei（Windows路径为C:\Users\xxx\AppData\Local\Huawei）目录，删除DevEcoStudiox.x文件夹（如DevEcoStudio6.0，具体文件夹名称和安装的DevEco Studio版本相关）以清理缓存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/i2mlLkiVRCyqbXD2V3rLHg/zh-cn_image_0000002810589740.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=D844288B6E17A9DF25D6BE8F4F2F9FD8D9E22CBA436B37D1E39BAA431EDC644F)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/DW2iJ3KhRTie9qxWErtNbA/zh-cn_image_0000002838589617.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=865D23BCCD24CAEED88A199EE5C2A101E0B2D91C04B22F1C0236ED94853ECA60)
4. 启动模拟器，有两种方式。
   * 从DevEco Studio 6.1.0 Beta2版本开始，创建后的模拟器会展示在设备列表中（最多10个），选择模拟器后，点击运行按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/tTUzRqWDTdqcnGdGDBXwVQ/zh-cn_image_0000002810589776.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=233FF4A3DE3F8B4F5F5E1B375068975C519F324346F64402E1D92DF48C77A924)，即可一键完成启动模拟器、编译构建、推包运行操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/OWcL2VkvT2uKXmJvsKZnGQ/zh-cn_image_0000002838709693.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=99F29B16AFCB964DC5131A9252EDE8BA69C04AD47F6EC81CD2A59D4FE221BC99)
   * 在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/tjLB4X_2R-6vKIdcE-5EmA/zh-cn_image_0000002810429792.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF445E08DE772BC3ADA129EF9425875D3240CD8B2FC410748668CD9F863CD8F0)启动模拟器。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/nDV3MUH9QueEdREVM2zxSQ/zh-cn_image_0000002838589639.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=F812C5D48FF63412F217DB53EE8BF4421033E07DECC05E7604D1CC0315AFB01E "单击放大")
5. 单击DevEco Studio的**Run > Run '模块名称'**或![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ZiGubhnFTcOXDsNn8GIUlQ/zh-cn_image_0000002810429748.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=3547EBD479E6F97A96EE0A7CF7C01F700108D7DA9F0BA3E69968E7F46634D375)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/VtF1GLRqQ4udeXh3nZJ13A/zh-cn_image_0000002838589671.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D180F3812C24D8EFFA30EA22AC8A3B5C44632CD1203D99A57D77EB78B597995)
6. DevEco Studio会启动应用/元服务的编译构建与推包，完成后应用/元服务即可运行在模拟器上。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/XGCYvFaVTjaMGBPObu_70w/zh-cn_image_0000002838589701.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=474DEEF80BF2630668B20C2148D34C93E2EB545A181FCA83708A09653F3EE4B7)
