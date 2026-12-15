---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-editor-overview
title: 代码阅读
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码阅读
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:29b9507f0658f239b2116d4c0c24372efb1cf057f94a1f94484c4ed521048c88
---

DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码关键字、运算符、字符串、类、标识符、注释等进行高亮显示，您可以打开**File >** **Settings**（macOS为**DevEco Studio > Preferences/Settings**）面板，在**Editor > Color Scheme**自定义各字段的高亮显示颜色**。**默认情况下，您可以在**Language Defaults**中设置源代码中的各种高亮显示方案，该设置将对所有语言生效；如果您需要针对具体语言的源码高亮显示方案进行定制，可以在左侧边栏选择对应的语言，然后取消“Inherit values from”选项后设置对应的颜色即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/Fekj2FtHSSu8ch3fBekUwA/zh-cn_image_0000002821823777.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1BB8950159A539562F6412CCE889B458898CD24BF1F81F66B8BEB8278CC0B58)

## 代码跳转

在编辑器中，可以按住**Ctrl**键（macOS为**Command**键），鼠标单击代码中引用的类、方法、参数、变量等名称，自动跳转到定义处。若单击定义处的类、变量等名称，当仅有一处引用时，可直接跳转到引用位置；若有多处引用，在弹窗中可以选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/roToIcuYTtyEk8xw_Re5Zg/zh-cn_image_0000002792863874.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=731EC5A8763F2BD2D6A730F16DDC830EB652A29CE9EB389659A8EC5756101215)

## 跨语言跳转

DevEco Studio支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转其对应的C/C++函数，从而提升混合语言开发时的开发效率。您可以选中接口名称单击右键，在弹出的菜单中选择**Go To > Implementation(s)**（或使用快捷键**Ctrl+Alt+B**，macOS为****Command**+Option+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/c7nB13G-QQyj06e0yLe03w/zh-cn_image_0000002821743771.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=237504380772565E71A23F21CE7795C639F7BC07FBB970173075E019803FCEF8)

## 代码格式化

代码格式化功能可以帮助您快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，您也可以个性化的设置各个文件的格式化规范，设置方式如下：在**File > Settings > Editor > Code Style**（macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**）下，选择需要定制的文件类型，如ArkTS，然后自定义格式化规范即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/ZQMuNJFvSpC0N3R5qoH2gg/zh-cn_image_0000002792863880.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0DB915264FD03F9298CA9FE64C07A9D1D56FAF518C97205C50E0CC64A64425E)

在使用代码格式化功能时，您可以使用快捷键**Ctrl + Alt + L**（macOS为**Option+Command +L**） 快速对选定范围的代码进行格式化。

如果部分代码片段不需要进行自动的格式化处理，可以通过如下方式进行设置：

1. 在**File > Settings >Editor > Code Style**（macOS为**DevEco Studio > Preferences/Settings > Editor > Code Style**），单击“Formatter”，勾选“Turn formatter on/off with markers in code comments”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/4Z1nnSFPQBGtoGDgi0yKOA/zh-cn_image_0000002793023804.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E617D9CD8CD2D3A2BF2182E9BDE7846096D75D1D8A29C03116F0E1925B3918EB)
2. 在不需要进行格式化操作的代码块前增加“//@formatter:off”，并在该代码块的最后增加“//@formatter:on”，即表示对该范围的代码块不需要进行格式化操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/DdydTsHiSiqn-bPHKIq-1g/zh-cn_image_0000002821743751.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B00FBDF1DFFB3230240F13487C82EF8535466A2947AB49491C49D9F524562AB)

若工程已配置code-linter.json5文件，选中code-linter.json5文件右键选择**Apply CodeLinter Style Rules**，代码格式化规则将与已配置的code-linter.json5文件中相关规则保持一致。code-linter.json5文件配置请参考[配置代码检查规则](ide-code-linter.md#section19310459444)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/_vLeEdTFQOu2EvmJxD0l6Q/zh-cn_image_0000002821823741.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=05390C0055F2F5827CD38FBBDF93332D30B7B3A1E422BF318A2E470EC298E94E)

## 代码折叠

支持对代码块的快速折叠和展开，既可以单击编辑器左侧边栏的折叠和展开按钮对代码块进行折叠和展开操作，还可以对选中的代码块单击鼠标右键选择折叠方式，包括折叠、递归折叠、全部折叠等操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/A4-tnAzGSAi5t7qWhdt4lw/zh-cn_image_0000002793023784.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=50C9FF98ED7FCBE058E30C7F0CF3BFB96508C2F68C331639C5BA61BB866D1948)

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/**（macOS为**Command+/**）进行快速注释。对于已注释的代码块，再次使用快捷键**Ctrl+/**（macOS为**Command+/**）取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/v-_aKsz0RO-IdM_Q31SNig/zh-cn_image_0000002821743783.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=50149146C919F30A113F7C913BF338B90400991C676676448DDB2530207B3F9A)

## 代码结构树

使用快捷键**Alt + 7 / Ctrl + F12**（macOS为**Command+7**）打开代码结构树，快速查看文件代码的结构树，包括全局变量和函数，类成员变量和方法等，并可以跳转到对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/W66x2oMSTSKMLi-PRnNM_Q/zh-cn_image_0000002821743777.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2AD15218588C76A0EA58F4A3D9368061B19AAB5BE3F130F910BCCC0474402E5)

## 代码引用查找

提供Find Usages代码引用查找功能，帮助开发者快速查看某个对象（变量、函数或者类等）被引用的地方，用于后续的代码重构，可以极大地提升开发者的开发效率。

使用方法：在要查找的对象上，单击鼠标**右键 > Find Usages**或使用快捷键**Alt +F7**（macOS为**Option +** **F7**）。可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Is7TpJVGQKajG2MKP6wntA/zh-cn_image_0000002792863850.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=047B61627AC531AA2ADCDFE44086378F1FDE4B958AB17ECFB5B1209E230F3D91)图标查看变量赋值位置，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1VYUhXmaTpqjhMx0-v6fpQ/zh-cn_image_0000002821823731.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6948833F5A30A615EC67D9584349421EA946CF6685A7417B43E7E27875B7AF1)图标查看变量引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/3G_ITmlhRcuySqehA_iYJA/zh-cn_image_0000002793023782.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=00356A9280E673494B64FCCD309EBDE97FFEF41E09DB3E10F8F3B972FEE8644B)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**“/\*\*”+回车键**，快速生成注释信息。

**说明** 

C++文件同时支持使用**“//!”+回车****键**快速生成注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/FV2f2v0uRDC2MPiviOOCJQ/zh-cn_image_0000002821743739.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=65F9CE9A50B45722275B5D5B0D4253929F449991838DB5C499F64A18750A1F25)

## 代码查找

通过对符号、类或文件的即时导航来查找代码。检查调用或类型层次结构，轻松地搜索工程里的所有内容。通过连续点击**两次****Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/_i8f-Cn1Tay39WpW7Z_cUw/zh-cn_image_0000002821823769.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F31A7A484B4B5E0D599D83419611FCA4834A441C3B85CFB1027F2C19CD7B818)

## 快速查阅API接口及组件参考文档

从DevEco Studio 6.0.2 Beta1开始，Show in API Reference新增快捷键功能。

在编辑器中调用ArkTS/JS API或组件时，支持在编辑器中快速、精准调取出对应的参考文档。

可在编辑器中，鼠标悬停在需要查阅的接口或组件，弹窗将显示当前接口/组件在不同API版本下的参数等信息，单击弹窗右下角**Show in API Reference**；或选中接口或组件，右键点击**Show in API Reference**（或使用快捷键**Alt+A**，macOS为**Option+A**），可以快速查阅更详细的API文档。

**说明** 

DevEco Studio集成了离线版API参考类文档，最新版本请参考官网[HarmonyOS API参考](../harmonyos-references/development-intro-api.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/19I61HtsSAqpKbxkuMu-EQ/zh-cn_image_0000002821823745.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B66C01FE1F11AA34CB9E17D573B3C35F2F8B48E356B8DEFCDF6E355A023D9224 "单击放大")

在弹窗中可以查看：

1. 使用的API是否涉及权限申请或仅支持在测试框架下使用。
2. 使用的接口状态。**deprecated**标签表示即将废弃的API接口，可使用**useinstead**标记的API进行替代，请开发时关注。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/3H3_L4VGSpqdKPFk4RTdYg/zh-cn_image_0000002792863882.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=21277AB94E4D2D4F0B487E7DA0239123F2AC7C4497EA097B19BC6056823A4D86)

## Optimize Imports功能

使用编辑器提供的Optimize Imports，可以快速清除未使用的import，并根据设置的规则对import进行合并或排序。选择文件或目录，使用快捷键**Ctrl+Alt+O**（macOS为**Control+Option+O**），或单击菜单栏**Code > Optimize Imports**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/ZMm8azoZRTOT0iPVu93v8w/zh-cn_image_0000002821823733.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=93817FDA67CCF68A12A72DB78449B4BDA3560DC0B7FC4D76FEE60B414DE2AF25)

如需修改优化配置，进入**File > Settings**（macOS为****DevEco Studio > Preferences/Settings****） **> Editor > Code Style**，选择开发语言（当前以ArkTS为例），在**Imports**标签页中，可选择在优化时是否需合并来自同一模块的import，是否需要对同一条import语句导入的元素进行排序，或对多条import语句按模块排序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/bVa7E8T-RR6PBscmhevJug/zh-cn_image_0000002793023828.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B46CCFC5FD5C6EFB7526AA1D108520B19A55B61AF93F5A04C29BBDCFCC9FE60B)

## API变更查询

从DevEco Studio 5.1.0 Release版本开始，DevEco Studio中支持查询、对比从某个选定的SDK版本开始，当前工程中使用到的ArkTS API是否存在行为变更，并提供相应适配指导链接，帮助开发者完成工程代码适配修改。

从DevEco Studio 5.1.1 Release版本开始，支持对C API的变更情况进行查询，提供跨版本查询能力。

从DevEco Studio 6.0.2 Beta1版本开始，新增扫描进度提示功能，以及变更接口在代码文件中具体位置需在Code Location中查看。

从DevEco Studio 6.1.0 Beta2版本开始，API变更查询接入CodeGenie快速问答功能，CodeGenie提供根据代码文件和变更文档输出非兼容API的修改建议，以及新增筛选API变更类型功能。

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

1. 在菜单栏点击**Tools > API Change Assistant**，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。同时，有进度条提示扫描进度。

   **说明** 

   API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/JBdr86cdT4Wp6dRjcnkz9g/zh-cn_image_0000002793023826.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=85932452D763767974356CE104B87702F6B2F497B150EE12C5EB81C8777A662B "单击放大")
2. 点击扫描结果中的代码地址，跳转到相应的代码编写位置；点击蓝色高亮的变更描述，跳转至版本说明文档中查看详情；修改完后可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/tYE0Oq7ETkSXxjmrERtl-g/zh-cn_image_0000002821823771.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=999FC342374A9D712B78DD87F5DE03E9CFF763B0DE527BB45CB9062964C6A8D5)图标，标注已修改。同时，可通过如下入口搜索或筛选API变更扫描结果、导出扫描结果数据等。
   * **Search**：支持在Search框中输入API名称或文件路径，对扫描结果搜索。
   * **API Version**：通过选择API版本，对扫描结果筛选。
   * **Language**：通过ArkTS或C语言，对扫描结果筛选。
   * **API ID**：通过行为变更的API接口，对扫描结果筛选。
   * **API Change Type**：API变更类型，取值包括All、UX visual Layout Change（UX视觉布局变更）、UX Interaction Behavior Change（UX交互行为变更）、API Behavior Change（接口行为变更）、API Change Deprecation（接口废弃变更）、API Definition Change（接口定义变更）。
   * **Fix Status**：API变更扫描结果的修复情况，All表示所有，Fixed表示已修复，Unfixed表示未修复。通过修复情况，对扫描结果筛选。
   * **Scan Again**：重新扫描。
   * **Export**：将API变更扫描结果数据导出到本地。
   * **Settings**：设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB。当工程代码量较大导致扫描缓慢时，可以调整该参数。
   * **Code Location**：变更接口在代码文件中的具体位置，点击可跳转至接口所在的代码行。点击位置右侧的**Quick Ask**可打开CodeGenie，在CodeGenie对话框点击发送，会根据代码文件和变更文档输出不兼容API修改建议；若文件中存在多处变更，CodeGenie根据文件中所有变更点输出不兼容API修改建议。

   **说明** 

   通过Quick Ask打开CodeGenie后，仅支持使用HarmonyOS Ask智能体进行快速问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/iQb6yXiEQ866d8MlsCV-Zw/zh-cn_image_0000002821823761.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=17021D1A1D56266D0E9CEC4783ED2BCBE3E2056FF0ADE666956ECF1ED1D2C971 "单击放大")

**使用DevEco Studio 6.0.0 Release以下版本，按以下步骤操作：**

1. 在菜单栏点击**Tools > API Change Assistant**，编辑区下方的API Change Assistant页签中，支持按模块查看API变更情况，选择需要对比的SDK版本号范围，点击**Start Scan**开始扫描。

   **说明** 

   API变更查询以选择的起始版本为基线，查询当前工程中所使用的API是否存在行为变更。如选择的SDK版本为5.0.0(12) Release 到 6.0.0(20) Release，查询的是5.0.1(13) Beta3到6.0.0(20) Release版本相比5.0.0(12) Release的API变更。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/HRHNHeutR2658qvSlVwWkQ/zh-cn_image_0000002793023818.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF2AF2889ED2C737D9206AD1FBE13D7EE418ACDAC3EFCAED59D4069A6410B774)
2. 点击Code Location中的代码地址，跳转到相应的代码编写位置；如需更多指导，可点击Guidance link中的链接，跳转至版本说明文档中查看详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/TZrgyY86TXi_YtVgISYbjA/zh-cn_image_0000002821743743.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=A19FD74A059CB21BA636108BFEA046AE3BCAE8C1BA13C5E6C9169BBFFF75656B)
3. 点击**Export**，选择API变更的存放位置后导出变更数据；点击**Scan Again**可重新进行扫描。通过右侧**Settings**按钮，可以设置在扫描API时，可使用的最大堆内存的大小，默认值为3072MB，当工程代码量较大导致扫描缓慢时，可以调整该参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/LzRQDR5IQ2iTD9HGUI26rA/zh-cn_image_0000002793023824.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=978205BE72B8A0499D893C8CC9822CB5BC78DCB5FA2D5937A9343E789D08A7F0)

## 父/子类快速跳转

编辑器支持快速跳转至当前接口、类、方法、属性的子类/父类。点击代码编辑区域左侧的Gutter Icons（装订线图标）可以跳转到对应的父/子接口或类。如有多个继承关系，在弹窗的文件列表中选择需要查看的接口/类即可。

* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ggvDX-z3TTCc338ulUrrGw/zh-cn_image_0000002821743745.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=F204BBBA5F81F8F53D83224B385DBA4BAE98F13B36DA31987779AA666F048A83)Implemented：支持跳转到对应的实现类或子接口及其对应的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/OZuisE_7RtObktEfN3O_uQ/zh-cn_image_0000002793023820.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=2479C5D97927FDD18E8115C1F419114EAA819362B26708EC225654AABE08EE14)Implementing：支持跳转到对应的父接口或父接口的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/N7bFKtTPQ8mupmOFpXbOsw/zh-cn_image_0000002821823765.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54F6DBB6B3CB95DA31DC242C0B50876D0CA5828208192D32910488C677F5B56)Overridden：支持跳转到对应的子类或子类的属性/方法。
* ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/vbLasDomT9qpm6e4pJ7skA/zh-cn_image_0000002792863828.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E996BDA4DE6BA5D8CA2242FEC41CFCABEA1965D87E9A1ECBB85F6D0C7AC09BEA)Overriding：支持跳转到对应的父类或父类的属性/方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/6VmDI2h2QcaOs-FjIXHjkA/zh-cn_image_0000002792863838.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A711E1FD5C1EA28A791FBF416ED2B521C244D73757DF602B1F7FD1506EFE7C "单击放大")

本功能默认开启，可以通过菜单栏进入**File > Settings**（macOS为****DevEco Studio > Preferences/Settings****） **> Editor > General > Gutter Icons**，通过勾选或取消勾选Implemented、Implementing、Overridden、Overriding四项可以开启或关闭该功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/a7owr25NR6ScBjBX45rjAw/zh-cn_image_0000002821823775.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C7A39015FEE056478FE6CAB024E71B99EA6C03BCE40395DED46ADFCCFF4CFC)

## 查看接口/类的层次结构

编辑器支持查看当前接口/类父类或子类的层次结构。选中或将光标放置于类/接口名称处，使用**快捷键Ctrl+H**（macOS为**Control+H**），或在菜单栏**Navigate**页签下选择**Type Hierarchy**，在弹出的Hierarchy窗口中查看接口/类的继承关系结构。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/be7IKV3uTLeN60x1_xifJw/zh-cn_image_0000002792863878.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=5523DF606E06F8AD934EEC6B8D2264740E69BFF9617307C44465669A78D5C1E5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZpvHbK1STpSkxKNB5xSHgQ/zh-cn_image_0000002793023788.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=05E4944E1BDFEBAFEBF93B7D6893739578AA13261374D9333D189BDD263148A2)

State Variables窗口按钮功能：

| 图标 | 功能 |
| --- | --- |
|  | 更新所有的状态变量关系。 |
|  | 移动到上一个节点。 |
|  | 移动到下一个节点。 |
|  | 展开/折叠状态变量关系。 |

## 添加嵌入提示

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑时启用Inlay Hints嵌入提示功能，可以提供有关参数名称、类型等代码说明信息，提升代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ObSaxRcMTCWS75bJnRUL8w/zh-cn_image_0000002821823757.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DF5082F605EB6CE201CA2440199FC781B93D01F477AA6D39F52CEC019BD6308)

进入**File > Settings**（macOS为**DevEco Studio > Preferences****/Settings**） **> Editor >** **Inlay Hints**，配置勾选希望展示的变量名称、属性、参数、返回值类型，点击**OK**后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/rVCj1zrxSQ2IGHaQcZLiJA/zh-cn_image_0000002792863844.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=04C745D434BE7ABF157764733C5F7A55E018622403DA95B1425678D2927992DD)

## Copy Reference

从DevEco Studio 6.0.0 Beta2 版本开始，在编辑页面选中代码行或类、方法、参数、变量等名称，右键选择**Copy / Paste Special > Copy Reference**，将自动复制定义处的地址。复制成功的地址可以在双击**Shift**弹出的搜索框中进行搜索，帮助开发者快速找到该接口的定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/7U7_po4LQyaIoFXZTRFLxg/zh-cn_image_0000002821743779.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7D1547D308B811656D689E2C988FD21FF2F7D4A83A2783114FD559F1CE2DEB3)
