---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-completion
title: 代码生成/补全
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码生成/补全
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:28+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:2080b28e6518d660595c79dbd73b7e518fc16b5e4b664182322947b7e9c29674
---

## 代码自动补全

提供代码的自动补全能力，编辑器工具会分析上下文，并根据输入的内容，提示可补全的类、方法、字段和关键字的名称等，支持模糊匹配。

自动补全功能默认按最短路径进行排序，如仅需按照最近使用过的类、方法、字段和关键字等名称提供补全内容排序，可以在**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Editor > General > Code Completion** 中勾选“Sort suggestions by recently used”。

**说明** 

若已勾选代码补全按最近使用排序但未生效，请检查**Code Completion**页面，确保“Sort suggestions alphabetically”已取消勾选。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/V9bIH_tRQ3KnYUkgtUDdvg/zh-cn_image_0000002793023770.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=273CB23F49287A48D111AD94F625DD7E5D5BD22FF9375EE0280F8F7533EA10AE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/pGD9r_hXRT6nL2rOoNqknw/zh-cn_image_0000002821823721.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=C923590017DA105606EB71D923B2DAE32D45BF9CEE9E798B691F5104E8CAB223)

## 快速覆写父类

DevEco Studio提供Override Methods，辅助开发者根据父类模板快速生成子类中的方法，提升开发效率。将光标放于子类定义位置，使用**快捷键Ctrl+O**（macOS为**Control+O**），或右键单击**Generate**...，选择**Override Methods**，指定需要覆写的对象（方法、变量等），点击**OK**将自动生成该对象的覆写代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/GklCK-6YTyaNiT9945o2ow/zh-cn_image_0000002793023766.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=06A49661A5DE8CCDCEB2271C85B7136F1FFFBF00CBB505F194A03B37FB24C660)

## 快速生成构造器

编辑器支持为类快速生成一个对应的构造函数。

在类中使用**快捷键Alt+Insert**（macOS为**Command+N**），或单击鼠标右键选择**Generate**...，在弹窗中选择**Constructor**，选择一个或多个需要生成构造函数的参数，点击**OK**。若选择**Select None**，则生成不带参数的构造器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/GgeAFPosRdmS251ifqdw2g/zh-cn_image_0000002821823717.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F2A2A0A138BD66AFCFCD4B02521B88670D4AD6E2BC502EF028387CE512DB23B)

## 快速生成get和set方法

编辑器支持为类成员变量或对象属性快速生成get和set方法。

将光标放置在当前类中，单击右键选择**Generate...>Getter and Setter**，或者使用快捷键**Alt+Insert**（macOS为**Command+N**），在菜单中选择**Getter and Setter**，快速生成get()和set()方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/1M76iHK0QAWhNFYeWtmKIw/zh-cn_image_0000002793023768.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=852D124880C60E70069A91ADD5B5834692FCF823F0F4198347EBEA4CE3F4EAE5)

## 快速生成声明信息到Index文件

编辑器支持将HSP和HAR模块中变量、方法、接口、类等需要对外暴露的信息，通过**Generate...>Declarations**功能，批量在Index.ets文件中进行声明，便于其他模块调用。

在HSP或HAR模块内的文件编辑界面，单击右键选择**Generate...>****Declarations**，或者使用快捷键**Alt+Insert**（macOS为****Command+N****），在菜单中选择**Declarations**，按住快捷键Ctrl并选择需要声明的变量名、方法名、接口名、类名等，即可在模块的Index.ets文件中批量生成相应的声明信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/Y198Z7KURNW1NEnvPFkDBg/zh-cn_image_0000002821823719.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4072094F876A8879D739D54DDF7AC4C83ACDEF49B5D890B0E42C66558359EFC)
