---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:45+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:3acf2a034c00aa9a2ae965699af241bc0eee4244f83322d43c611b7c9de9ed82
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/_l46Xl3pTnG-oO-zpdG5LA/zh-cn_image_0000002821823237.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA9BBE0898F43A4E2676080146515A8C702B15EBEA845AEB589FAB8466C0A1F2)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/PpEtpa2aTkO99erLRdMH3w/zh-cn_image_0000002821743233.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC252DF7F9748589859FF5DC1B86B43B53AB821E2BF0D1AC0E1185BE1F0F3B1F "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/DMadPmyCSyOW4Sl_7O_wlA/zh-cn_image_0000002793023296.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2061E43B99BCF5144EEF233E84F7CFE3D0FD92A1DD14C02B22A9F19F5B2635B) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/3ibIUObqTemysUElReNWsw/zh-cn_image_0000002792863330.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=1135C4C086602F52EE4DA6991C1836D1323098C70FEB19242CE379C223EF2458)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/RnJrzecxQvCQ1_Mpn-sr0Q/zh-cn_image_0000002793023298.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=68676573B98ECFE6B7E199625CE43416DD9C2D236CD455A155B35E87C8A787AA)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/-67hTIUfQteRdNvJe69GyQ/zh-cn_image_0000002821743249.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5866070D0DF3CCD5F3F3D3CC9CB019D3C81C4ABBB0D74A1C033E2AF8D71836A)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/EwHbnmNJR1CBccYkuA1YoQ/zh-cn_image_0000002821823243.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D68974799E9630C923029691AD6308FB2774257A4DFF6898FDE55C76B0F287)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/q0oWI92-Rp69eoTj0G2pVw/zh-cn_image_0000002792863334.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B00380B2F1838F5F759346907E8E222EA37AE10F6EE611C9915D67045A63E23)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/uHYOktjTSMS0bpiU3r6opg/zh-cn_image_0000002793023302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EDBC37EB25C3ADB4B384CB96B919C89F5DA29BBB7AFC22CCC572018DCC333FF)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Y_kl64MjQfWc5IpnbHWffA/zh-cn_image_0000002821743251.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB7772BCA14D75E22F5479C5F923C320C10FCECAFEEFF34EC53FF650637112B3)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/37IDwPVrS_mhGfSdhWtHwA/zh-cn_image_0000002821823235.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6EC47D254286990F26643294A06BB1B5A2800AAC578CCB3F30BF85749A597E)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/dhhwT6o9S5uCXT3nWUmRXg/zh-cn_image_0000002821823247.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=162ABE731B0B8BDA0DBBAAD868A0D097DAC2ECA1C89A72754871340817D2F6B2)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/FHnR2p6VQTisHTaY14YLNw/zh-cn_image_0000002821823245.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=102FCF352E1D2A8C618089DF9CFD21AE568F9C6C0BC5E4840115E2EFF2FA8015)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/PLCa1uZ6TmaqPXHr7kf7Gw/zh-cn_image_0000002792863340.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=435745A2997A8556CB0C3B793E2959B6D21C208E6F1A145800BE34DCE3205252)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/qJARShu9SBamY20EyCnMTw/zh-cn_image_0000002792863338.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=09971D5D275D7E3D8EF44BD6DD8C838D184FD38801FC6757A737C6FD893DCF67)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Hh2c0X5nQwCztpiaTcqPmw/zh-cn_image_0000002792863342.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C849D568DC1434C904A624F902A6F35350FCD9F5C6CF17BEFCC814D239B2A11)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Hf1tjT02QJSbE7WOpckULw/zh-cn_image_0000002821743247.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0D87B67D36F224B50C7E53206304374899D76E50D742D796D883EF76244857)
