---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:31263bfec16c74256fd8d2930887a86f4836939202d877ae42a11f26aabc2b86
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

自动补全功能默认按最短路径进行排序，如仅需按照最近使用过的类、方法、字段和关键字等名称提供补全内容排序，可以在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Editor > General > Code Completion** 中勾选“Sort suggestions by recently used”。

**说明** 

若已勾选代码补全按最近使用排序但未生效，请检查**Code Completion**页面，确保“Sort suggestions alphabetically”已取消勾选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/JpO6-Pq_TW2bA-rQENR0HA/zh-cn_image_0000002793023770.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=36050130B8F8CA4A50DC910EE870EBDB50605F50726E506C244EEA8DB365DB28)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/D8kNrW0ETu-yveqZQJ3jmQ/zh-cn_image_0000002821823721.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B569AD96116E52BBF4B2876D3B70B7762AEACDFFB3D265E288B5467A2B36485)

## 快速覆写父类

DevEco Studio提供Override Methods，辅助开发者根据父类模板快速生成子类中的方法，提升开发效率。将光标放于子类定义位置，使用**快捷键Ctrl+O**（macOS为**Control+O**），或右键单击**Generate**...，选择**Override Methods**，指定需要覆写的对象（方法、变量等），点击**OK**将自动生成该对象的覆写代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/wRS7Die6QbG8-gWpXQDUng/zh-cn_image_0000002793023766.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E2A6A78118C7CCF1B03004351324244A5E9E27FF4DADEAB918F4987B0AEF2E)

## 快速生成构造器

编辑器支持为类快速生成一个对应的构造函数。

在类中使用**快捷键Alt+Insert**（macOS为**Command+N**），或单击鼠标右键选择**Generate**...，在弹窗中选择**Constructor**，选择一个或多个需要生成构造函数的参数，点击**OK**。若选择**Select None**，则生成不带参数的构造器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/LpMzGbBbRLClVmfwT8Cn9A/zh-cn_image_0000002821823717.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D4822792AEC8538B12D307C8FB1538439546DBFC02ED78A201899DBF5841FA)

## 快速生成get和set方法

编辑器支持为类成员变量或对象属性快速生成get和set方法。

将光标放置在当前类中，单击右键选择**Generate...>Getter and Setter**，或者使用快捷键**Alt+Insert**（macOS为**Command+N**），在菜单中选择**Getter and Setter**，快速生成get()和set()方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ILy3bZ6UTIaYeUjHr2Py6A/zh-cn_image_0000002793023768.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2E3CD568050299DDD863B44B80254B8D208702DC3EBA118AAF5812EF708487D)

## 快速生成声明信息到Index文件

编辑器支持将HSP和HAR模块中变量、方法、接口、类等需要对外暴露的信息，通过**Generate...>Declarations**功能，批量在Index.ets文件中进行声明，便于其他模块调用。

在HSP或HAR模块内的文件编辑界面，单击右键选择**Generate...>****Declarations**，或者使用快捷键**Alt+Insert**（macOS为****Command+N****），在菜单中选择**Declarations**，按住快捷键Ctrl并选择需要声明的变量名、方法名、接口名、类名等，即可在模块的Index.ets文件中批量生成相应的声明信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/R-5t6LgITXin0M9P6-dvUA/zh-cn_image_0000002821823719.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=A707F6BBC0453F8A2D8070C638C26BFF19B034E9BA12B912578DE822A76E2BED)
