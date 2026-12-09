---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-editer-overview
title: 代码阅读
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码阅读
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:30+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:553ae35862a2947d55e5963b1a2c9e1393700e9696681c9dd365943679c1cd63
---

鸿蒙电脑DevEco Studio支持使用多种语言进行应用/元服务的开发，包括ArkTS、JS和C/C++。在编写应用/元服务阶段，可以通过掌握代码编写的各种常用技巧，来提升编码效率。

## 代码高亮

支持对代码的关键字、运算符、字符串、类、标识符、注释等进行高亮显示。通过切换主题，代码高亮的颜色也会随之变化。开发者可以在**文件** **> 设置** **>** **应用程序 > 外观**中切换**主题**，当前支持**深色模式**和**浅色模式**两种，选择主题之后，代码会有不同的高亮显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/w0zEx-GdT0KYnTh7TFaFtA/zh-cn_image_0000002827031233.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DED4C77613BD27294938E618E206BFEC8ECE9BCC00FB545C0BC9600963193D)

## 代码跳转

支持对代码中引用的类、方法、参数、变量等名称跳转到定义处、实现处以及引用位置。

### 跳转到定义位置

在编辑器中，可以按住**Ctrl**键，鼠标单击代码中引用的类、方法、参数、变量等名称，会自动跳转到定义位置；也可以在名称处点击鼠标右键，在弹框中选择**转到** > **转到定义**（或单击快捷键**Ctrl+B**），跳转到定义位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/5b08fq0cR_CLIm8PIpd0DQ/zh-cn_image_0000002827191187.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=F40A64C6159AB3CA8DEC125C000619141A470B3105661CD1230FF3B9ECB34F4A "单击放大")

### 跳转到实现位置

在编辑器中，选中引用的类、方法、参数、变量等名称后单击鼠标右键，在弹窗中选择**转到 > 转到实现**（或使用快捷键**Ctrl+Alt+B**）跳转到实现位置 。若变量名有多个实现，在弹窗中可选择想要查看的实现位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/6yb7SCMWRaCmPgQOjshacQ/zh-cn_image_0000002798591340.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04992462014630633B732AC8EAEDD372028A799E3C44DBD40E2BAAEB587B3E8)

### 跳转到引用位置

在编辑器中，选中引用的类、方法、参数、变量等名称后单击鼠标右键，在弹框中选择**转到 >转到引用**（或使用快捷键**Ctrl+Shift+B**），可以跳转到变量被引用位置。若有多处引用，在弹窗中可选择想要查看的引用位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/FhCEQP-PRQC74fpOB8sZ4g/zh-cn_image_0000002798591326.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=324DD6CC640566A22D35074CA73DA06C76EE61CB7BD26D04269D2671B47E5E19 "单击放大")

## 跨语言跳转

支持在声明或引用了Native接口的文件中（如d.ts）跨语言跳转至其对应的C++函数，从而提升混合语言开发的开发效率。开发者可以选中接口名称单击右键，在弹出的菜单中选择**转到 >转到实现**（或使用快捷键**Ctrl+Alt+B**）实现跨语言跳转。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/LRcf4Pw7RTO1nR6BRta7SA/zh-cn_image_0000002798591336.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=341CDC3150448F37E54BDF7E4FCD39CAFB94F26BDB89D997339EF19A4241E0F2 "单击放大")

## 代码格式化

代码格式化功能可以帮助开发者快速地调整和规范代码格式，提升代码的美观度和可读性。默认情况下，DevEco Studio已预置了代码格式化的规范，也可以个性化设置各个文件的格式化规范，设置方式如下：在**文件 >** **设置** **> 扩展**下，选择**ArkTS**/**JavaScript**/**Type****Script**，然后自定义格式化规范即可。

若想要快速对整个文件的代码进行格式化，可以点击鼠标右键，在弹框中选择**格式化文档**（或使用快捷键**Ctrl+Shift+L**） ；若想要对选定范围的代码进行格式化，可以选中代码并点击鼠标右键，在弹窗中选择**格式化选中内容**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/nERTXhbvQGSt3FCCZasWvQ/zh-cn_image_0000002798591332.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=37CDCB01AA68BAA59288184F8F95A2B520C2147C8353CEA5F0D1C6C0D138DD59 "单击放大")

## 代码折叠

单击编辑器左侧边栏的折叠和展开按钮对代码块进行快速折叠和展开操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/LpP1LkvESsuWp94JRCzATA/zh-cn_image_0000002827031221.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=D30FCC80379F1A66B3D1A940C3C7138346D2055B4068D9F9CE37AEF299864905 "单击放大")

## 代码快速注释

支持对选择的代码块进行快速注释，使用快捷键**Ctrl+/**进行快速注释，对于已注释的代码块，再次使用快捷键**Ctrl+/**取消注释。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/HH_kWVXUS-emGpnUaHRGVw/zh-cn_image_0000002798751258.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93997C3D25EABE5478291524203781724C772CB5526C0B7AADE29456BCCCB3D "单击放大")

## 代码查找

### 在文件中查找

支持开发者在当前文件中快速查找目标代码，操作步骤如下：

1. 打开目标文件，使用快捷键**Ctrl+F**打开查找界面。
2. 输入需要查找的代码字符串，支持通过大小写匹配、全字符匹配或正则匹配缩小搜索范围。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/8PNervj2Rgmz3ABKmKoZ9w/zh-cn_image_0000002798591346.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=A33EC75543A6D9D0A156552393B7E403EBCD124E01F54CDAA8726889AEE5C2A7)

**说明** 

点击搜索框左侧箭头（或使用快捷键Ctrl+R）展开查找界面，在上面输入框和下面输入框分别输入代码字符串和替换的字符串，点击替换逐个替换文件中字符串，点击替换全部替换文件中所有字符串。

### 在项目中查找

支持在整个项目中查找特定的文本或代码片段，操作步骤如下：

1. 在左侧菜单栏中点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/n6-ba5vAR0C-ae24UAJyQw/zh-cn_image_0000002798591330.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BC485658E8EE0C5411C78E048957020AF33E1525F82676A1C4A58ED007F9E7A "单击放大")打开查找界面，在搜索框中输入查找内容后，编辑器会在项目中匹配并显示所有搜索结果，点击查找界面右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Mo3ZFZjyQ56cmmnldU93LQ/zh-cn_image_0000002798751264.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCA1A6BB5241D0A7AACD3D733915BBE212B174D153D1D73CE7622F2BCAFF3C66 "单击放大")收起搜索结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/tl2xjRfUQe-RQwxaCRRRtA/zh-cn_image_0000002798591334.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FF430B0991E9BE64008B0247433BED655A77118546BFD518C00E3713B9DF5BD)
2. 支持通过文件类型和搜索范围过滤搜索结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/qves22eGQeqZ_2R96c1MyQ/zh-cn_image_0000002827031225.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8956CD11C83D9928BA70D0CA3E046B541D389DEC01382910DC7ECB679C3FF96)
3. 点击搜索框右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/mWracC_IQ_O9v39Nnsymvw/zh-cn_image_0000002827031219.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=201CEE036ECE4E1E889FD6C7E9D79FAE087C0851BA03BB39523FAEA91604426F)支持替换操作，选择**替换全部**替换所有匹配内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/zr-_ygseR6e9YQJ1pkN5Zg/zh-cn_image_0000002798591328.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E2AB2D17C961321A0FB8DFBABE306F426C1863453874526A7D0559E7CCDE5DD)

### 全局查找

支持文件名、符号、命令及文本的全局查找。通过连续点击**两次****Shift**快捷键，打开代码查找界面，在搜索框中输入需要查找内容，下方窗口实时展示搜索结果。单击查找的结果可以快速打开所在文件的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/7ZXy3zXrRcSb7Ct4r-PY3w/zh-cn_image_0000002827031239.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=0341503768ADB13BC96CF73889954F17E246409F071A8FA2B5F96DDD8875341F)

## 函数注释生成

DevEco Studio支持在函数定义处，快速生成对应的注释。在函数定义的代码块前，输入**"****/\*\*****"+回车键**，快速生成注释信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/J93WaB5FS9qj53h4eaVx3A/zh-cn_image_0000002827191181.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=B404C7829F70E8B326603BAC82DB6A1D934008F04DD3F06994BA38951A1B9EA4)

## 文件引用查找

DevEco Studio提供对文件或文件夹的查找引用，可以帮助开发者快速查看某个文件或文件夹被引用的位置，便于后续进行代码重构。

选中文件或文件夹，单击鼠标右键选择**查找用法**。在左侧搜索窗口查看文件被引用的位置，点击引用位置自动跳转到对应文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/SKh0ptQfSyCZeN_u9Nz6EA/zh-cn_image_0000002827031223.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9E374F3EA24B68C768ACCE36531274713E82215C4D4FA7F5E90B41F1FF75822)

## 字体设置

编辑器支持开发者设置字体，选择**文件** **> 设置**(或使用快捷键Ctrl+Alt+S打开)，在设置界面点击**编辑器 > 字体**，设置字体大小、字体样式和制表符大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Wcw-jsfrTbCdCcQVl1K-Xw/zh-cn_image_0000002827031217.png?HW-CC-KV=V1&HW-CC-Date=20261209T043930Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0ECB2F71CB537A8843801C562125EE1573F45503C6F518748C2B0D85BB2CB42)
