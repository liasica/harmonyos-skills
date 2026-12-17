---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:cbf397b4ca51f53b79ee232da386af6f63f073fc7d8d5081424e303ff3a4daf2
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/abggQhYBTNi-TNDBOH0few/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B975DA303576864A1B333AED58BD1559463E108BE5149C884CAB158D3E73A8F)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/IkaODw2BQcWfNn5tt08MRg/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58B2808D917F9C702A36DC9CF0BA2C4793B0F55A287C556D62F1301535486A4 "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/sLe97jceQyuqaGHXecBOaA/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=748C1EE47BA7132922C98AE9BD73AAB71AA9EC21B91067D192F5F0E250B85C22) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/UzjJ2IA5Tx2-ymPniuq_7g/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF0CF8D26305F835073BC1EB79F66F3F9FD01588465E9F637BFF4127867CDFCB)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/DUxj1eV4T9WX1D6_RA6FPw/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B11A599BEE9BA1BFF419BF3E8C554F4F29E5BF49DF80C221106BD5E5234BAE3E)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/I12FwY77SNGvd-0SxFUH7Q/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=68CC0159E34AFC1784E1467AE12A7F5768A7CE8B3D139C0BC7E3EA6C58AE01A7)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/vqMpUP9aS-apXu1yaYEBsw/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4DD5D0FF81E7F9770BAE97C99F12FC67555F57885861B7814388300B213A438)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/_O5gW3J0RQG7ppZt-DWw5A/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B3D4176DE87CEDE6E1B176950A9F3544113378EA4D95262495D44FA18A10C0D)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/YJjUgHinTTG_eLTxVXIfOQ/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8AC1405E0A7FC3BB1ED1C3F627195C8948B84EEB7DBBECA43969373FF63F74E)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/cr65jFPlSHe177Cps0ToSg/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=79FFE0E1925B82D4C74EED6648843BF02330B94682B3ED8ADA7FDF89C50BD5B7)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/UGiD9X5eRC6KrXCHsujEVA/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=C856F79D909E3357DA368980150939DB475D38FB32691CC9C38274E7B2B44EF2)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/cDwB-Ez4StqkNZST281D2A/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A23E9B8D70CDC116817F945E84DD9CC8DF5A34C8455C20279F0AF79A7C9FC329)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/C3-UigA1SDC_pMa0nvNaeg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=61997416813B19412E1F7952A3E5F077CFBFCC953379BD633F73D7B25E1727DD)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/5wyMJP0gSsCC3MiLxpaYFw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB8581CED85FC24D737E2E6F08DB32D3DBE8344A5C4ED4721E7DB42A988B4E61)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/TcTKpgSST26YsnsdxwWYFA/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F1801C463AA4A473ED5070E813447372504552D550E0BB09467284359DD408)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/RbYN-iPOQuWR250s1rlgXQ/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AB0887F2FEEE4381B57346012F2895B53499A5806B03401BF2E1AB127B555F9)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/a9AjxlUBQVO0aDbgnNWcIw/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5678E4E1BF7E0F0FB73CBD58462923A4E9D937656D3989137F45DF01A554467)
