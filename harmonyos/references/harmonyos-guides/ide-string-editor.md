---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:81b850b9f84b1d8efe60fde24f9abce4d9bce7ecfbf72e92204f3d3b54f8c3c6
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/VrahZvpMQzyn3MWBcGHUrg/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=83282ED1379D3E4E7CF6C419E9B15AF7AF12D6F810FFBF8A0D6A1A623C78792F)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/_g61d07OTjmdu8iYvSaxEw/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=2683084B1C2DC4E145612986B081BBF5F7DE3A2471BDBA774F5EBACB22C3CBBF "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/LOH5-HRqQV2uoSeKpgU_xw/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0910018669537DC4DCD1F68DC2DD25B19DA36A91D45DD29A20B0E6BEFF2B87C) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/_EDq02WcTjqF-3Unk_pNOA/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6548F006A07681E813FC97232606528EF5AF287ADC52B5B55F35220DC08CCF18)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/pZmxKVagTjS-9o0cMkti9g/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B3B47DA7CC9BD9DE88CC949E4C4AA793C87243EC520491EBD101C940A07F15E)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/K4tPJbH1TzmPJYPwECJUGQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AAF696F658D2AA63A1FA07A6E7993CE4BEB15EAFB7E0819EB565912F6E49CA4)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wq9pZ_e9QfeJU_ni7UjPRA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEADD0F490BC034C5A0A19BD2B14676253631C07D94C64CF1F041BC896F586D9)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/myFkPx9BRcSWMt9wZN7iHw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=400CB5BD17618587BB79C120EB35A98E8A6A95F687FB2D6DD4A3952F89E437BD)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/FT-SBoUlQlCZBrimKggLtw/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F29C037029BCA71429E1B8753CA59BC2A55ED01AEF7214496B1A51B0F5703BB4)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/cYHc18lWQWGlExLwkz6OQw/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6377D9E106765602A9F5307EF00846A7179D7372DC7055453437BE4F5057E9AD)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/HemYrjv9SlOj3slEGq5IZg/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=87D10AA2ED5ABA64A3194C8C4745FA128F93611182F390DBE9CFC691FAB587A3)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/3fX_HxYXTNa9eZYEoxLkow/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=66C63AD395C90F4EB65B3BC4175AD70BCBA8BE3C52158B2DBE9F78D1D3AA0D47)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/8UsJJ-O5RxqrShylVqGEBg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD16E5B826231D75D13FC88FE611A76E48F37C68E8B5C0D0D1CAD00D44C9FB85)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/C4KHLBGdRLqp8giD3s4hXw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C54AAF3AB88992C9F468E540E0438987CDA43939EF99918F0E90660D58FEAD)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/NEqZCcRqRCiLUiWiPV5bFg/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=20C4B4F211A0BBE460B7ABF1880C99C0F081BC73D05CF9F8E4E3F8D5901787CC)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/emtvMgNZRrKgfyRIoTJH4A/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6BE417036DF9E34516D07D48DB95C069869F54D268032031B61BDD761CC614)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/uNwh01TrSnSjj-LCwGJ5sA/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=34BA5BD3D89CDB786791EFD9D22C032FB96E3715743F9A992C025D991C39527D)
