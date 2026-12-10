---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:803870ebc164d7bfe1d8b2afd584c3177cec939a15ecd105b7d6c19d143ceea9
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

自动补全功能默认按最短路径进行排序，如仅需按照最近使用过的类、方法、字段和关键字等名称提供补全内容排序，可以在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Editor > General > Code Completion** 中勾选“Sort suggestions by recently used”。

**说明** 

若已勾选代码补全按最近使用排序但未生效，请检查**Code Completion**页面，确保“Sort suggestions alphabetically”已取消勾选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mrbKyE5PQh6bwTNgAhGJhg/zh-cn_image_0000002793023770.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1C7EE0CD9A95AF04DF66FAECC8D2AFBAD290FE9725984401D62C1EC6325C76A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/jWA8zrKoTeuWMtNfJZ4vvg/zh-cn_image_0000002821823721.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=496A016370632097853BC5FD4FAED097456DA6F24A7BFE1E7E24A5316D86A394)

## 快速覆写父类

DevEco Studio提供Override Methods，辅助开发者根据父类模板快速生成子类中的方法，提升开发效率。将光标放于子类定义位置，使用**快捷键Ctrl+O**（macOS为**Control+O**），或右键单击**Generate**...，选择**Override Methods**，指定需要覆写的对象（方法、变量等），点击**OK**将自动生成该对象的覆写代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/g0XpEMkoTeS5BA6QtlXroA/zh-cn_image_0000002793023766.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F6DCAAA3D9692B74611D110694D2B5627C7F23EF0B81FBCC8B89E99F2A655EA)

## 快速生成构造器

编辑器支持为类快速生成一个对应的构造函数。

在类中使用**快捷键Alt+Insert**（macOS为**Command+N**），或单击鼠标右键选择**Generate**...，在弹窗中选择**Constructor**，选择一个或多个需要生成构造函数的参数，点击**OK**。若选择**Select None**，则生成不带参数的构造器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/kTJpXPg9Qk-KaG0YY6Wakg/zh-cn_image_0000002821823717.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8F7150A43996AF91A667D19E40307C90A7CB3D46CA3124D8B00F2043FF55AB)

## 快速生成get和set方法

编辑器支持为类成员变量或对象属性快速生成get和set方法。

将光标放置在当前类中，单击右键选择**Generate...>Getter and Setter**，或者使用快捷键**Alt+Insert**（macOS为**Command+N**），在菜单中选择**Getter and Setter**，快速生成get()和set()方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/XmARu1MCRvezSfSMzqe-jg/zh-cn_image_0000002793023768.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B4C4CE7BFA1EC7D7AB4D86151C691D44A383AF2829381B1734F14DC22186381)

## 快速生成声明信息到Index文件

编辑器支持将HSP和HAR模块中变量、方法、接口、类等需要对外暴露的信息，通过**Generate...>Declarations**功能，批量在Index.ets文件中进行声明，便于其他模块调用。

在HSP或HAR模块内的文件编辑界面，单击右键选择**Generate...>****Declarations**，或者使用快捷键**Alt+Insert**（macOS为****Command+N****），在菜单中选择**Declarations**，按住快捷键Ctrl并选择需要声明的变量名、方法名、接口名、类名等，即可在模块的Index.ets文件中批量生成相应的声明信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/jRidXhq8S7SJ7toOdoQhYw/zh-cn_image_0000002821823719.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=E415437FCFBFC564B14DB7B8025EE052D05F680CEC5AD8DFEC10C356522F892F)
