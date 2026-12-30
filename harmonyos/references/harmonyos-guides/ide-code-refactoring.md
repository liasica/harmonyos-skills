---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:35+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d2ce33b7411ada4fd36d911201f247dd0e24a8bd5d304eeb99dd704aacb34a50
---

## ArkTS/TS代码重构

### Refactor-Extract代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷的将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**Refactor**，选择需要提取的类型。

**说明** 

Refactor-Extract代码提取为类型别名（Type Alias）能力仅TS语言支持。

方法/函数（Method）支持选中代码块或完整语句进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/NwLfppGhQ4Sh83swjybtYg/zh-cn_image_0000002792864024.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F99D72DC61D35D36E989B81617FD9F438AEDF2C90E93DDD6624B66E7A8C88F8 "单击放大")

在ArkTS语言中，支持将组件调用代码块提取为@Builder装饰器装饰的方法，组件属性调用表达式可提取为@Styles或@Extend装饰器装饰的方法。

**使用方式**：选中需要提取的组件或属性，右键单击**Refactor**，选择**Extract Method...**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Nz-eIwQDQb2oY03PHazHYA/zh-cn_image_0000002821743933.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=A854C67B1EC361BD66371E9F601BF535D2BC691F0EDB5C310DE43C07651871F7 "单击放大")

常量（Constant）支持选中单行表达式进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/eS5PS74nRgmwOfB5_RGsWg/zh-cn_image_0000002821823931.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=163B1CB24D00679A740563FF952773F5A858416D4996BCB143297DDBBF9EE074 "单击放大")

接口（Interface）支持选中对象自变量进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/kp0g8MRFTTqYyfMfJaroTA/zh-cn_image_0000002821743931.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=58AB66AFAB46067FA286FB730D3D8DA2B2E62974205C7580BC11B149D63427C4 "单击放大")

支持选中表达式提取为变量（Variable）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/61RN0ndNQeuaTp5sr6Dq5Q/zh-cn_image_0000002821823927.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=2645A6004D21DE9C19E56231156CAF4D67899C982B86EB78AE84A90887D8267C "单击放大")

### Refactor-Convert代码转换

编辑器内提供Convert重构能力，支持Convert between named imports and namespace imports等高频转换操作，辅助开发者高效重构代码，提升代码质量。

**表1** Refactor-Convert功能支持清单

| 功能 | 说明 | 使用方法 | 支持转换的源码类型 |
| --- | --- | --- | --- |
| Convert to class | 将JS源码中的function转换为符合ES6标准的类 | 点击或选中function名，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。  说明：  若当前工程中已引用该方法，执行Convert to class后，在Find Usages中可查看引用的具体位置，点击**Do Refactor**可忽略冲突并执行转换；也可以逐条修改引用位置的代码后，重新执行上述操作。 | JS |
| Convert to anonymous function | 将箭头函数转换为匿名函数 | 选中箭头函数赋值变量，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS |
| Convert to named function | 将箭头函数转换为普通函数 | 选中箭头函数赋值变量，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert to arrow function | 将匿名函数转换为箭头函数 | 选中匿名函数赋值变量，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert default export to named export | 支持named export和default export相互转换 | 完整选中export default语句，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert named export to default export | 完整选中export语句，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 |
| Convert named imports to namespace import | 支持在命名import和命名空间import形态间转换 | 完整选中import语句，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert namespace import to named imports | 完整选中命名空间import语句，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 |
| Convert to template string | 将字符串转换为模板字面量 | 选中字符串或完整表达式，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert to optional chain expression | 将判空逻辑转换为可选链式调用 | 选中连续判空表达式，右键单击**Refactor** > **Convert**，或使用快捷键**Ctrl+Alt+Shift+R**（macOS为**Option+Shift+Command+R**），在弹窗中选择转换的方式。 | JS/TS/ArkTS |

### Refactor-Rename代码重命名

代码编辑支持Rename功能，可以快速更改变量、方法、对象属性等相关标识符及文件、模块的名称，并同步到整个工程中对其进行引用的位置。

**使用方式**：选中需要重新命名的标识符（变量、类、接口、自定义组件等），右键单击**Refactor**，选择**Rename...**（或使用**快捷键Shift+F6**），在弹框中输入新的标识符名称，并在**Scope**中选择替换的范围，点击**Refactor**完成重新命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/3Fvai9azQq6OqCGW6IHncA/zh-cn_image_0000002821823929.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAAB4553AE8509019663D933CFF3F21AC556930436FE1D36DCF6A57E5C88E9BC)

代码编辑支持筛选并过滤不需要rename的引用位置。在**Rename...**弹窗中点击**Preview**，在弹出预览窗口中，用户选中无需Rename的选项，单击右键菜单**Exclude****/Remove**进行过滤/删除，完成筛选后点击左下角**Refactor**，重新执行Rename操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/H37RZuwOSOGPI7hf_CVylQ/zh-cn_image_0000002821743929.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=09BBF76AF76C4965AB2996EF357A898A61C043FF622B615241F84F96C87AD0AA)

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### Move File

在文件中单击右键，选择**Refactor > Move File...**，在弹窗中输入或点击**...**选择指定的目录，点击**Refactor**，可将当前文件移动至该目录下。勾选**Search for references**，可查找并更新工程中对该文件的引用；勾选**Open in editor**，可在编辑器中查看移动的文件。

从26.0.0版本开始，针对跨模块移动文件场景优化了移动符号的导入方式，移入、移出模块时Index.ets会适配改动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/y1vNvmcXRq-m-SFeMcPK_Q/zh-cn_image_0000002793023988.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA57B56449739C2FF57B724EAD437BFB15F9174E6497ADCECB8F07F2C560BA66)

### Safe Delete

编辑器支持Safe Delete功能，帮助您安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器将先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示您进行必要的检查和调整。

**使用方式**：在编辑器内选中需要删除的标识符对象或在工程目录选择待删除的文件，右键单击**Refactor**，选择**Safe Delete**，单击**OK**将自动检查当前对象在代码中被引用的情况，点击**Open in Find Window**可查看具体使用的代码内容，点击**Refactor** **Anyway**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/L28oMajiS2i3nPcWbixnWw/zh-cn_image_0000002793023986.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A247C4203940915C9D5A570BEEEB2939C73D306BC5D9F0B51F754017C33AE72)

## C++代码重构

编辑器提供C++代码重构能力，当前支持展开宏、交换if分支、移动函数体到声明处等使用场景下的重构能力，提升开发效率。

### 展开宏

支持在当前宏引用处展开宏。将光标移动至需要展开的宏，右键单击**Refactor**，选择**Inline**，展开此处引用的宏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/vtwhVbglQW2b50FUudLyQQ/zh-cn_image_0000002793023982.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BA7C626CFE3669918B2BFFD075C1F6C53B4CF6D24A9D315423992B8160F7A4B)

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**约束与限制**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**Refactor**，选择**Swap If Branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/rxy_e4C9QRK8dhLD0BoKeA/zh-cn_image_0000002792864026.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=04FAD347A334FA225AE36A085AF62B784B8DF52DA8BC03255A7DE63E527E71DC "单击放大")

### 移动函数体到声明处

编辑器支持将函数体从源文件移动到头文件中，提高代码可读性。编辑器内选中函数名，右键单击**Refactor**，选择**Move to Declaration**，源文件中的函数实现将移动至头文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/BywaB4LNQrm3nGDdysm2LQ/zh-cn_image_0000002821743927.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA0B34DC3E5A2F0A527A967960F1D134108DAD1FFA192FA9BEF330E0688E2FFA)

### 移动函数体到实现处

在编辑器内将光标放在或选中函数名，右键单击**Refactor**，选择**Move to Implementation**，选择移动到的文件，将函数定义移动到该文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/7vAXBuQuSF2cOD-RI3hH6A/zh-cn_image_0000002821823935.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=519E2E6B377FFD7FA3CCF79FBCE6FA473A6E2B2F3BDC3A653F6733EF161AEFB5)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**Refactor**，选择**Convert To Raw String**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/4_CU7sMNT8KS03p61LKW9A/zh-cn_image_0000002792864028.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=22072322AF82F65824937CDB50380FA54EBDC908A50D1B01B7D342F12DA20B6B "单击放大")

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类的定义的类名处，右键单击**Generate****...**，选择**Constructor**，在弹框中点击**Define**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/-FjhfqCiSIOx5MO9hyC9bA/zh-cn_image_0000002792864022.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=F179BB8C7BA7B59C844516C900571328A7807F535198ECDFF62784F419B5DB93)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**Refactor**，选择**Extract Variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/QBVR_M4eTSee6cKMzYrInw/zh-cn_image_0000002792864020.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D1070C22B45BF148B0690E431D9F5743E2A3BF52D4FC5CC28AEA63983C6993F "单击放大")

### 移除namespace

光标停留在需要移除的namespace处，右键单击**Refactor**，选择**Remove Using Namespace**进行移除，可以避免命名冲突，提高代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/BeIE2dRSR0eJRQyF59Xoew/zh-cn_image_0000002793023984.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=57EDE67CB4488FE9B03A01D13489D1767DFA42E63D0D6F33DEED24240E4BD19B)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**Refactor**，选择**Add Using**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/2ctLZuhEQ3moO-iEOegUlQ/zh-cn_image_0000002821823933.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FEAF35C3C130BCB6CECCFC46EA0A260669F492D7CC7994D07341C460CE9762D)

### auto自动展开

在auto关键字处右键单击**Refactor**，选择**Expand Auto Type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/gPFHkXcoSx-fjs6rq5Dirw/zh-cn_image_0000002821743925.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44A967CD1B25C5E8A4C2681EC7F0F3581DA2B0E74E1C3F7F2DBBA03623D2FE7)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**Generate**..., 选择**Copy/Move Members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/NgJWwIZiQriTmSF17qJgTQ/zh-cn_image_0000002793023990.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=61A84A8E85FAB81DADA39DC5468FB941365ABC541F4BC0A47C372189F9665924)
