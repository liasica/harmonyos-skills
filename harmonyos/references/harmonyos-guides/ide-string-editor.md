---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-string-editor
title: string资源可视化编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > string资源可视化编辑
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:56075c39f81c8fe2e33e935e616504976cfbfc7b5dc8431c81ac5e98993d925d
---

## 功能介绍

在应用开发中，string资源分散于多个目录（如 resources/base/element/string.json、resources/zh\_CN/element/string.json、resources/en\_US/element/string.json 等），手动切换文件查看和编辑资源效率较低。

string资源可视化是以表格形式统一展示所有string资源的名称和值、所在资源目录等，提升可读性。同时，支持在可视化界面新建资源，在可视化表格编辑资源值、复制/粘贴资源、删除资源等，提升开发效率。该功能适用于多语言/多设备、跨工程/跨模块共享string资源、资源定位相关场景。

## 操作步骤

1. 双击资源文件中的string.json文件后，点击编辑界面的**Open editor**，即可进入string资源可视化编辑页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/YDYckS9sQQaBC4mZFFwF8Q/zh-cn_image_0000002810591952.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=829AF83FC5F802EDC7FD20E38845777EDC2959F76CFECEE95F3D4CCCB5299237)
2. string资源可视化表格的示例如下，其中Name列为资源名称，Resource Folder列为资源目录，base列为默认资源目录的资源值，base后的列（如aa\_ET-wearable列）为限定词目录的资源值。

   **说明** 

   限定词目录以字母顺序依次排列在base列之后的各列中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/IgrG_wZwQK26MKsz3_QVdA/zh-cn_image_0000002838591859.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=90781C88D7B5491E44D8A7DDFC6A5B2E58BBB33F041A275BAAD522C5630603CB "单击放大")
3. 在可视化界面可以执行新建string资源、新建限定词目录（Qualifier）、筛选限定词目录、编辑表格内容等。
   * **新建base目录资源**

     点击顶部 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/7EcF2I5eS-CsSnjd0AM0Nw/zh-cn_image_0000002810431958.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=53BD12B37F4D920B7193936B6E5E4436AF65C92519909EEC3A6A0127941ADEE7) 按钮，打开新建string资源向导，填写**Name**（资源名称）和**Value**（资源值），选择**Resource folder**（资源目录），点击**OK**。新建完成后，资源会写入相应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/_Q3xc_g0QMehxcxdIsImtQ/zh-cn_image_0000002838591861.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BD6537312A1D34378A7C5FCE36A423FF74C2751D0FC0F31BEF30A114F224292)
   * **新建****限定词目录****资源**

     点击顶部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Mt8HxMvnTnS0dHTKyECB4Q/zh-cn_image_0000002838711879.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=79324773161DFF08C487136D0AF2AB3B4ABD2853D9C3429548A3D319FBF298A1)按钮，打开新建Qualifier向导，选择**Source set**（资源目录路径），在**Available qualifiers**下选择[限定词](../doccenter-getting-started/resource-categories-and-access.md#限定词目录)，点击**OK**。新建完成后，限定词资源会在工程目录和表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/mFP4CUUzSHK3m4iDs9tetw/zh-cn_image_0000002810591946.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=59E5DAD482BD05ACD1AE08B1972FB32765C5154529D9BB8C3C76849987FF6709)
   * **筛选限定词资源****目录**

     顶部筛选框支持过滤限定词目录，默认为Show All Qualifiers。选择某个Qualifier后，表格会展示Name列、Resource Folder列、base列和筛选的Qualifier列。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/nrIIYKPVQXOAOwRuXviodQ/zh-cn_image_0000002810591948.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAB7190E839410155841914E8F61DF70AD76ADD31018271DE2A8DFCE20EF075F)
   * **编辑资源值**

     选中base列或限定词目录列中的单元格后，顶部输入框会显示当前值并支持编辑，或双击资源值单元格直接进入编辑模式，编辑后鼠标离开失焦或点击回车进行保存，资源值会写入对应的string.json文件以及在可视化表格中同步展示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/2h9XkCI-S-WXpkKmPEaV9g/zh-cn_image_0000002810431944.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B0E2CA5455EA5F07F14386869C98EE39716859B7B2A86ABECEFC0378364C96A)
   * **选择多个资源**

     从26.0.1版本开始支持。通过如下键鼠组合可同时选中表格多行，选中多行后可执行批量复制和粘贴、批量删除等操作。

     + Ctrl+单击（macOS中为Command+单击）：选中某行或取消选中某行，实现切换该行选中状态。
     + Ctrl+Shift+单击（macOS中为Command+Shift+单击）：从当前点击行至目标行连续选中。
     + 单击：取消多行选择，切换为单选单元格模式。

       **说明** 

       点击刷新![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/7AEA89QTToGxa4cbxSThsg/zh-cn_image_0000002810431946.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=D600C7C8D34A7422A94A127CC8C95C8D351AAA7E7A61210C3D0178E65BA334D6)按钮，会取消多行选择。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Ba3nEFX5S4i8I7Hb7k4DNw/zh-cn_image_0000002838591875.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=058501BD80878BFC2A67040DB5BBD277933E439209F56C7417DE89F316E626B2)
   * **复制资源**

     从26.0.1版本开始支持。选中表格单元格或行后右键，点击**Copy Line**会将选中的数据序列化为JSON格式并写入系统剪贴板，支持单行复制和多行复制。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/6PMcAa9qRs--qd1cBw9c8Q/zh-cn_image_0000002810591954.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6C2B379EB5820A6E6C05E3AB0A786C6002B8C7026EACA94FDED7712D6E3BE9)
   * **粘贴资源**

     从26.0.1版本开始支持。在目标模块或工程的可视化表格中右键，选择**Create & Paste Line**，即可粘贴已复制的资源内容。粘贴时，资源仅会添加到目标模块或工程中已有的限定词目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/iA2OojcWTuWrsq75djhs4g/zh-cn_image_0000002838711885.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=C46F8B2AF972D84FE620215B10F5501DE10854183FD3D2BD5D764EF0B6840DC8)

     当粘贴数据中存在与当前表格同名资源时，会有弹窗提示：

     + Cancel：取消粘贴。
     + Ignore：只创建无冲突项，跳过同名资源。
     + Overwrite：用新值覆盖同名资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/5tsAGXcDTrmN6eZhk3QeCg/zh-cn_image_0000002838591873.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FD9295F3E15C70C9BD457E0FFD52C989364F04071A6085682CDA5D8E8C60813)
   * **跳转至****string.json源文件****和资源声明位置**

     选择非空单元格后右键，点击**Go to Declaration**，可打开对应的string.json源文件并定位到string声明的位置。

     其中，选择Name列、Resource Folder列和base列单元格，会跳转至base目录下的string.json文件中；限定词目录列（如aa）会跳转至限定词目录下的string.json文件中。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/dV5hAle3RoGcuXKluHrGWg/zh-cn_image_0000002838711883.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCB5DEA9D915309E3374923FBC67C1BAD49A4DCA7D09A540582957C8555FF1C6)
   * **删除****资源值**

     选中base目录或限定词下的资源值后右键，点击**Delete string**，即可删除选中的资源值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/HXeO_2azTfqnSLR0CTXdIA/zh-cn_image_0000002810431960.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=71701955FC13CD96D6C5C691E2D273A1C0903001C94672615AEDD2D4E707FB07)
   * **删除资源**

     选中Name列或Resource Folder列某个单元格后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Ioxdg0GtSfCJwXPgkrux_A/zh-cn_image_0000002838711881.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC9D6FEC390126909345AAE32443F83D027F887A9DEEC081A2BE2C9B2730D0C)

     从26.0.1版本开始支持。选中可视化表格多行后右键，点击**Delete key**，在弹出的确认对话框中点击**OK**，即可批量删除base目录和限定词目录下的对应资源。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/cpyFRqAsSFaW2t0bBjkgSg/zh-cn_image_0000002810591950.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B6DA63EDB44E416AAC6EFF42FC903AA64888A04F7B7971C6840E2477B3D9DC3)
