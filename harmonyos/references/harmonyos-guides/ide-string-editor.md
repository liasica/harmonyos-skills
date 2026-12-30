---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:36+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:e1434eaaf2bf85529edebcf2595af9042fd5ebe92d6096c210e700c64ae844c9
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/77AnHPqVSOauXHJa4yRlHQ/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C195DA07447B6F431B6E1472630B3292F50563627B3F50152EF67B3B355153)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/M93ztP-FQXmIwoMBz3yeOQ/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BE1298D289459FC6E1497C73320BAA086D6F1B4F66461A09B27D3A0FF593A4A "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/RTgt55vgSnup_9XrDEi_9w/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=F22B2D9A0956EB5858DF9684C7DAB0A18043E3DD1768D86B1CB35D99AD3B7E96) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Q5kSnbM8QNKOkfjs5UuBXg/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=036A7FA3A296EF1E2E64AED29FE7991CDC3604801F1D4BFA3B29D018C7C60F9D)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/0qC_o59dTsaw5tWkgUM5pw/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB4EA78B5B0D2566818B9351D44BFC1C339B95048F2AF273883935FBD55AA1C1)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/I5S8HrxLQwOqGpVR3BLksA/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=A94D906882DF13ED04B2D5087E480B68791664EE7205F26E8406BD39295BF94C)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/oYOizKjgQvqhrJreRZVjjA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EB9FA6CE6DFF2959E79BAFC53AE94C028F19F994DD1915504325927A8AE5F71)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/8_gHfKRsTYWR3DuVXLCCRw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1387EFF06EDFAA8470C742D090606B11E3153F5A5179D94B577639BDDE47EF0)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/vNjcR4JTTXiEfdw7Kxx_8g/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=689EA359B9D732EDC20C3EFAE30083D591690C8F50823A3CA0C0BBC17D263024)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/qMBMQ9ncTVusVDuc9EvYwA/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=58EBB301226CFEB2ACB932BFCE912BA96CEB4B7EA7604FDBD1676997404735BD)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/WoGoaS0vR9eSyg0h5bitSg/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=78CFED7D6812DE8DF8D6FCC861EE723319652420F06682CEF9988D0E616844AA)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/PAe7-KYVRZC_Bb3gXWA3VA/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=80338ED0E4019C0A963338A35EEB5C439AF8BC5FA527F78EE61C3EFFE5941C9B)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/G8EQLI4GR9iYaSswjEnnbA/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E75CE72F8DC0A2B26C1DDE133636F7AD9903D9B35E218FB86F7C76BEF8621B0)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/9c11CJhWSHynEVA1H9Zg5A/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0E031043BB74991B3491BC9AC5CD8231EB0025E33A404DE28B55D657B8A3C11)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/583F6ZrJT82El5AT4ugh4Q/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F5D4B252B09ABC656255AF85FF8F352023F5CBC2EAD10ABE8D3C47B70785DCC)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/---1b44TS-STlgv3UcU4WA/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DA3284345E2697227179C4C44D76F87D298FABA06852135296171D90B4AC01B)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/pKsum1y9S6m8OIwGgzV7oQ/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=64A78AD3989ACBD8A1E00676BAFC49935BBC4E50532537B648A3B80A4EB821E7)
