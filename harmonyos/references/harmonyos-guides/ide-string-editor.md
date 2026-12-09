---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5a1b03a875fc74c9eea1327c3406724945f7dad00d7b1170f0a734f771308aa6
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/HPP62-YGQwebehF8dD-2gQ/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=36BBCDBD20C8AB58BF58969A5496FC81631E18114F55AB0728B5E0BB1C49931C)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/tvZd-fd1TKOfQb1tXyGSTw/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D80335D978F42128E8902A81E5B2D2EC47C52162761210D41D5CE16BBDB9B82 "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/sfhvuPfKRqGZl4VOPkQ1hg/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=11B5DCCDEF964E4B3B5D215D59424971736C4C71637A6CC88C14FEABEF82FEE1) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/liLU4Nt2THaSec-NoEnLxw/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=542AE18D67E81CEDC1700ECD0AC01FD79A00DAE54B00E15F6FB67FA52B0B3D10)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/Nx76-TvQTpy4qwE2QPmpsA/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=17FDB145D0D113D4F1B2868C0FF52F6F56141917C324E3D5F30189E892785907)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/i3XRqDv_Tk6oFondvtzeQQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD5A6C7ABF513F8A0694C433CFAFC24B3C8F35F92A958563E15E27B63EB4926C)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/g5DMO9kTQg-dLJxRP4nBMA/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=618953BAB2964DDED5DFDF767B4F455D7D381BF77BA531C81C252C088AD35163)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/107MYAvzSG-_a8Ik-TZ3oA/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=95B23C08A8E66C12E3DA1E6F25CF92AA9D37DCAEF37EC7EC23B1B0E31C6D137B)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/LCBBIHHDT5acSBZ7WxMpTg/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC73FFB3AB42BAF61AF49DA1842193937B3ACE6D3118E6401CFCD795CB02DF13)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/H8X0r6LdSNKiEp9msKQHVg/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B70A72FCD76BF11BF2C9353717FA5B9BE02125C90DF850C818E6597FDF70362)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/ZmS_AG5pQsKL1clbDdhCdQ/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D902FCF58C560BED2D167EDFF12622D16A0B18279785A7571C325E8C3E93273)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/YU0tPTv-TP-SebiHfnQg3Q/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=51ABB7BF0CAC195FE9FA463643E5E2B20EFA4EE09C4301A7DC631C2604DBC57B)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/CyJk-53vRKKFKvu0lIU4Sg/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=543344C96A519C26A848670C11036D7959DC42775DAB33DD884DE6874A16485B)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/zatI4kW4Ru6basdm1eKTfQ/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D0248DA3CAF99217E6A613D29BB9DAA931464CFBD51829C975C0F09B8880D5A)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/JhNO7pcZQr2EYyC3zDKB0A/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F6766461EDD231A8EC4672BB9E1B7E69172BA7A96AB2913CBF6D88EBC7837CC)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/kQi26V_GRxmK3qSFuufAzg/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2A155C2675A898C20F873976683DB637AD7D81EC83BC7FD9B61F40AEFBA07A)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/5UqlnYcaRkizxoZrzp27mA/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E99588098027D9B26D1BEFBA86AD7FA5F55B018FB5D0801F40E1B92B3D8DCEF)
