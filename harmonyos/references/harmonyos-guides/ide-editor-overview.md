---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-editor-overview
title: 代码阅读
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码阅读
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:29+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:7e1814a5eadef5bba3eba5959ae830ddf457c7459f3469620aba0fdae99e921c
---

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings**（macOS为**DevEco Studio > Preferences/Settings**）面板，在**Editor > Color Scheme**自定义各字段的高亮显示颜色**。**默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消“Inherit values from”选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/BOkfKl9PQJ-m84sP5kXmpQ/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0BC73988F6D47742307C3941567CC8E7BBDBBC9B5EC8C0612EFC53711554B51)

## 代码跳转

在编辑器中，可以按住**Ctrl**键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/gP10uwEHT2-Kikiqahcj-g/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=69B0FE097125B2E85A3B4ECE4BA663FA5FB2834D1C8BD3D53E829FBF72F910CF)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)**（或使用快捷键**Ctrl+Alt+B**，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/e78w_ygxTtaHvhxHbM5RAg/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=07754E91C1B7AA3645CFBC95527A513F688F0C33E433D6CFF0D557721D02BCA9)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style**（macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/6-lWP9k0TC26OrkURtfSsQ/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97D37137F6E67AEDB3CC6F78FEC7D3759647CDF49EC488A2E5AD3586642288D)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L**（macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style**（macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**），单击“Formatter”，勾选“Turn formatter on/off with markers in code comments”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/14bmPmwKTcK8kf952TzIqw/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C714485F0038250DDE5C2A97927B8337576AC5788E970C615207B14C7B2A50)
2. 在不需要进行格式化操作的代码块前增加“//@formatter:off”，并在该代码块的最后增加“//@formatter:on”，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/8jdbQ0ykTBOyNj7-51aOdQ/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D9A6B4CB4BF17AEDA753F80C7A47D15BAE6A96333ED84A6E01EA3B36E03AA1)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules**，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](ide-code-linter.md#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/CGWXqdcgS9m-gNxNpNJ2xA/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=EED66022A2E3BDE83671920A59BB73ED8550DD1061AA6FE431B8D25716C64047)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/hjwEvBQnTleh7bfJ2c3k4w/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=88C63FE35B41F6F1ADC6327E9A7B402212A3977BBA83DAF8210D2F6EF3AE5DA6)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/**（macOS为**Command+/**）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/**（macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/97nGoMnvSWm4vHleUR1oUA/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=B780B719E28D0A85A36A86367B85BEA684685FBCEA17A57479321BEC877877C1)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12**（macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/xJ1atep9ThekzBm5utXQJQ/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=54EF32E67CA6229A25BE8234C136714D407DDAEA37F3432E4440116F0C74113B)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages**或使用快捷键**Alt +F7**（macOS为**Option +** **F7**）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/N41l8ecBSBmH0pkRMmkccg/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D57B12514CF16532A051FE17D3973FBB8BDF39E65D835F92DF693D3874C6B0C)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ynUtrdRYTp-ah6PmThmnHA/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D521715BA72E6D585E12D1469B2875FF366B8A30AC2CE513E3771F05D43B854)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/6UsVc9aUTxWscbTFOOeUhQ/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=00B5E505A50B6AC6ECFC5E01897876618DF02F3B337CD23662D866038FC2C532)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**“/\*\*”+回车键**，快速生成注释信息。

**说明** 

C++文件同时支持使用**“//!”+回车****键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/Fk8mhK8gTXO6YY3tlqFFsA/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=165887F9FA1E467B76A818C687F1DC0C5E23226CDAA9F3A997DE0C849815712E)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次****Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/zoR8ID6KS4K8cjSWN6DQAw/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A1009A73B5DB05DB1CEB0D616B8269F17969137CFB532B943AB2879FDBA4217)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference**；或选中接口或组件，右键点击**Show in API Reference**（或使用快捷键**Alt+A**，macOS为**Option+A**），可以快速查阅更详细的API文档。

**说明** 

DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](../harmonyos-references/development-intro-api.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/54HHiaIEQjmhyvb-jUN_JA/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=C12AA2B61D5F8D9076454A51743D9A51D6BF094EAD9DFA1B48DB2B6A9FA677A7 "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated**标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/GKf-aa27QWeREv_CX0tUlw/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3826CB0A6AA3055316AAF280E66A3BDA2A8F739661D5A4D8EA671BD522CA8F)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O**（macOS为**Control+Option+O**），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/x5NyyXFFTQCyT5Z7-F_uCQ/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C277EB04FF59A2B30DE4F502B09DE3F12A736FFFAF23ACFF003777BF089E5D2)

如需修改优化配置，进入**File > Settings**（macOS为****DevEco Studio > Preferences/Settings****） **> Editor > Code Style**，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Bj3EzrlMRSGmbd5GKaBbrg/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B5594B936E924800751840359F31AE4C8DA809AC3E96A2BFB7286CD0AB9BF63)

## API变更查询

从DevEco Studio 5.1.0 Release版本开始，DevEco Studio中支持查询、对比从某个选定的SDK版本开始，当前工程中使用到的ArkTS API是否存在行为变更，并提供相应适配指导链接，帮助开发者完成工程代码适配修改。

从DevEco Studio 5.1.1 Release版本开始，支持对C API的变更情况进行查询，提供跨版本查询能力。

从DevEco Studio 6.0.2 Beta1版本开始，新增扫描进度提示功能，以及变更接口在代码文件中具体位置需在Code Location中查看。

从26.0.1版本开始，支持扫描工程依赖的三方库的源码使用到的ArkTS API是否存在行为变更。

### 约束与限制

* 仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* API废弃情况不在API变更查询的扫描范围。

* ArkTS API函数调用过程中，当开发者使用的API存在泛型参数和包含extends或keyof关键字时，不支持变更查询。示例如下：

  ```screen
  // API定义
  interface ProgressInterface {
    <Type extends keyof ProgressStyleMap>(options: ProgressOptions<Type>): ProgressAttribute<Type>;   //包含extends或keyof关键字不支持变更查询
  }
  // API调用
  Progress({ value: 10, type: ProgressType.Capsule })
  .style({content:'Install'})
  ```

* 使用C++语法实现的API函数变更，不支持查询。示例如下：

  ```screen
  template <class _Rep, class _Period>
  cv_status condition_variable::wait_for(unique_lock<mutex>& __lk,const chrono::duration<_Rep, _Period>& __d)  //C++语法实现的API函数不支持查询
  ```

* C API扫描过程中，若存在与变更接口同名的函数，扫描结果可能会出现误报。
* 特殊调用方式下，不支持API变更查询。示例如下：

  ```screen
  // 反例：函数指针方式
  int (*sigptr)(int, const struct sigaction *__restrict, struct sigaction *__restrict) = &sigaction;
  sigptr(NULL,NULL);
  // 反例：回调方式
  callback(sigaction);
  // 反例：自定义宏
  #define MySig sigaction
  MySig(NULL,NULL);
  ```

### 操作步骤

**使用DevEco Studio 6.0.0 Release及以上版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant**，编辑区下方的API Change Assistant页签中，支持按模块和依赖的三方库查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。同时，有进度条提示扫描进度。

   从26.0.1版本开始，点击**Module Select**后的下拉框可以选择All或oh\_modules，All下包含工程中定义的不同模块，oh\_modules下包含工程依赖的三方库。若工程未添加三方库依赖或添加依赖失败，oh\_modules后会提示“未检测到oh-modules目录”或“oh-modules 目录为空”。

   **说明** 

   API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/IabuDMqLQyeteGq61k5HUA/zh-cn_image_0000002810421232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=F73DFDC0FAECB3478D00CD133E5EE4544E9E3F4CDAC95662B1AC4229B7F0DE47 "单击放大")
2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Z52uL1RCRuKZbm6vA63Hqg/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E29312D82F4186AA143C50417D4294B0E2CDFDCA1EDBB187CD15071C0F41D16)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。
   * **Search**：支持在Search框中输入API名称或文件路径，对扫描结果搜索。
   * **API Version**：通过选择API版本，对扫描结果筛选。
   * **Language**：通过ArkTS或C语言，对扫描结果筛选。
   * **API ID**：通过行为变更的API接口，对扫描结果筛选。
   * **API Change Type**：API变更类型，取值包括All、UX visual Layout Change（UX视觉布局变更）、UX Interaction Behavior Change（UX交互行为变更）、API Behavior Change（接口行为变更）、API Change Deprecation（接口废弃变更）、API Definition Change（接口定义变更）。
   * **Fix Status**：API变更扫描结果的修复情况，All表示所有，Fixed表示已修复，Unfixed表示未修复。通过修复情况，对扫描结果筛选。
   * **Scan Again**：重新扫描。
   * **Export**：将API变更扫描结果数据导出到本地。
   * **Settings**：设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB。当工程代码量较大导致扫描缓慢时，可以调整该参数。
   * **Code Location**：变更接口在代码文件中的具体位置，点击可跳转至接口所在的代码行。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/eeMfIvzETfeWFtgs_nsA9g/zh-cn_image_0000002810656056.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=34DE4D3E616F4B6DBD8D2ECF3EDAE4DFD72224FF9F9DDF5116609CE2BADA541C "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant**，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   **说明** 

   API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TqnQWZlZQZiZXgpQkz5VOg/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D0D1E515A77ADE5123B437F92D606969B701E6B9C98CA4C8245ED90F3712945)
2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pMGYq3rvRiycNDwvfkzADA/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=628FB4E17D6B46EFB099664FBE47CF90EECB16F4E816FD37746B9212DB90BD9D)
3. 点击**Export**，选择API变更的存放位置后导出变更数据；点击**Scan Again**可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/RQdGgyb4R6mgMORfonDgeg/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8D7076EB5B1D34CC487DCC8257CADB756AB9AEE9539BE4BE5D12BEA33C593F)

### 常见问题

**DevEco Studio 26.0.1及以上版本中API变更助手不展示AI分析入口**

**问题现象**

在DevEco Studio 26.0.1及以上版本中执行API变更扫描后，扫描结果中不再展示Quick Ask入口。

**可能原因**

因CodeGenie能力下线，新版本已屏蔽API变更扫描快捷调用CodeGenie的分析入口。该入口无法恢复，重新安装、清理缓存或重启DevEco Studio均无效。

**解决措施**

如需继续使用AI辅助适配，可导出CSV报告后，将相关API变更信息复制到DevEco Code对话窗口，请其协助生成适配代码或解释变更。

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/8qGv-jzIQS2pZklD4A1GYQ/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F09A1BD0B7013EEE13E474F33F1F93E3D0CA1ED615CAFADF027F54BB2951CB0)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/GoFEco3PRKq-Bbnd7E5tkw/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=5255514A1D78CA482956C13FC1EA34A4564F890120E5D8D6782E38FBBAA1935F)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Lyy7bqrqTdORwPUr9yoFLg/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE31E7FA6212850A2DF8C78A585EF886FC54D91B93D28EA6DB8950824FBE2E66)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/rUFqNfZfSu-32y_FWHpDJQ/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AC891A9006F941FFBCD37EAEB7BB66F77E3549D5A116684A2D53BAD9467C54C)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/5N9W9z2nTmSTvN9wGpY1Uw/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3B9EC581AD5AE03A753F5C5AEEC3D4770C234EDBDB22DE177884D9348D8413B "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings**（macOS为****DevEco Studio > Preferences/Settings****） **> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/dtBuUDIWSBiTAehdIJrrBw/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EA87D482D5A40B0D10D21CB7713FFA944081CBB75F2B3D1C434EB880B0DABEE)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H**（macOS为**Control+H**），或在菜单栏**Navigate**页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/m61DvSCNR8amB-eWmA1eLw/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9E77820A1E10A4372AAAFFAF1A0EE43DCE2BCB6D50F18B9691B8F41B2FBE421)

Hierarchy窗口按钮功能：

| 图标 | 功能 |
| --- | --- |
|  | 显示所选类的父类和子类。  该功能不支持查看接口的继承关系。 |
|  | 显示当前类/接口的父类。 |
|  | 显示当前类/接口的子类。 |
|  | 按字母顺序对继承关系结构树中的所有同级元素进行排序。 |
|  | 更新所有的类/接口的继承关系结构。 |
|  | 默认双击结构树中类/接口名称时，编辑窗口将跳转至所选类/接口所在的代码位置。勾选该选项后，单击结构树中类/接口名称，即可跳转访问。 |
|  | 展开/折叠继承关系结构。 |
|  | 锁定当前Hierarchy窗口显示于编辑窗口上。 |
|  | 将类/接口的继承关系结构导出到文本文件中。 |
|  | 关闭工具窗口。 |

## 查看ArkUI组件状态变量绑定关系

从26.0.0版本开始，编辑器支持查看状态变量绑定关系。选中或将光标放置于装饰器/变量属性定义处，点击右键选择**Show State Variable Binding Relationship**，在State Variables弹窗中查看ArkUI组件状态变量绑定关系。

当前支持查看以下状态变量绑定关系：

* @Provide和@Consume的绑定关系。
* LocalStorage、@LocalStorageProp、@LocalStorageLink三者间或任意两者间的绑定关系。
* AppStorage、@StorageProp、@StorageLink三者间或任意两者间的绑定关系。
* PersistentStorage、@StorageProp、@StorageLink三者间或任意两者间的绑定关系。
* @State、@Prop、@Link三者间或任意两者间的绑定关系。
* @Local和@Param的绑定关系。
* AppStorageV2全局UI的状态变量绑定关系。
* PersistenceV2持久化的状态变量绑定关系。
* V1的状态变量传递给V2的自定义组件状态变量时的绑定关系。
* V2的状态变量传递给V1的自定义组件状态变量时的绑定关系。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/FuJnRHBGTwW2sAjrlq-VXQ/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=35FA041D5C823042EE4A18FE3EC1B8137B31FAC1D7C807FACC32FC058B2B49FC)

State Variables窗口按钮功能：

| 图标 | 功能 |
| --- | --- |
|  | 更新所有的状态变量关系。 |
|  | 移动到上一个节点。 |
|  | 移动到下一个节点。 |
|  | 展开/折叠状态变量关系。 |

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/_TRnbfewSS6JVP3CIfEDSw/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF90E2ED3EEFE66790ACE5639B5E5B63CDE098F397D3F1F6C0FD8918E7BBE03)

进入**File > Settings**（macOS为**DevEco Studio > Preferences****/Settings**） **> Editor >** **Inlay Hints**，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/6Qw8JJ6YTpSAMm6CA2B3qw/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3DF2D53EE7D25EB26C7FA4542F24B6CF40A058CC506246CCB81E65AB1D9EDE9)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference**，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/pPWxgm17QVKn2SAIseOHnw/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=60278F2783D288C56FAE8447BBD753E28A8874D5862B38BCDAF29A101834C86D)
