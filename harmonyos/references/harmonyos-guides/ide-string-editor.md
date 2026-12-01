---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:db82446b7f1ab873500b0a0a108244b6ca6740cf3b861f62de60f98bcae7ae2f
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/KKivL-mcQXm3trdQkzP-4Q/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=938A555335EB192E008B2B24B58A1267B7D4045DE611AE96188EDBE86FAA6973)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/E1E1S4zxRh-odiDH32alqg/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C220A3174F4DB1659C9EEBDDD39AD76B017549A6C8A6FBDEAF9DDC8DC55642E "点击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/rDlj_dgGQe-ix9si3NNcgQ/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8C4475C5CA01E936D25A93D5461DB113513C80E4A08C59406423435C762EF38) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/sGZ1As4hRsuiu0-OSAEPxg/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C06A654E088F4F690F8EA5AA20FECE45C8ABEDF81351FBF881B619ABDED5199)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/MfNgP5iWT8uR-dSB6hkBEw/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=23E9C5F1DF765218100A9DB945D20E40CEC1D78763156E34D7888838540661CC)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/IayZ5Q4VQ_-ofdpje__iyQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE0A0E5F055C10564FBC4F154121A65E57838AA2F3EE6087EB7689037F4FAA9F)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/B7sInVn5Q46UNzH-1_bFYA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=00A92A9828665D177BF22C70E8D427F37A2818365BEEB883C11E4D1444678D1F)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/INIkLigXRoqa0hIbwmbSWw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CBA93571841659FBB24705DBAE7AB6353AC8A3357A10708E794D5BC1261FF9C)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/8C4ZuqvVTlidSzsw9fX3Ig/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A832F05DB850A36F717EF28F10658F1F40E755D608CAAB7B817E62EC8797FA1)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ie7MGNAmTT6x1o__C2X8oA/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=19543B409FADC6E5B39B03BE2FE6617811A43B498CC2DE39244EBA9C11553D32)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/gSrEPjZeS6Kq6MOdvImoyg/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC57AB6C8AFA97D313ECA10973B4EF2303F2B0EC66C15B395DE3066BC085BE4)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/-hq8eyVoRIS00ldtE6noTw/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=35D849D7BF076AE3EE94E6B5DA375E48D169D63A8F6AC102535DB6444A0C1C38)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/z28XUmhjSluR_w-K7cUTDQ/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=87FDFE4476410B6E7C19EA5A97C6E0E3D3D4876E72F648F39205E0D45EBB51AD)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/rzSM0bGVSSG6tjq4QTrjdQ/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0A8025B1DA0A1AEA5C91CBBECAC383A99A77E558444CBAC755C5D2BA9B26A96)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/Nzduh2L0Sv2Q0SZtBD4TYQ/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=262BD014F21901D5B9493D86DA969EA2C6A36A8679D9B856637193A52A40290A)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/GXVGKIIwQFGLkRP-yYUEIw/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7AC1F7FF587F15CAFD22FC0CD6BF597498B730B640BD5C0BA23EDC0151C6716)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/3-YT89vZSqi0m_sqP2f-FA/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=8218E12147815434AF922582313B168E0C07D103AD61A54929820BE0ABD0F371)
