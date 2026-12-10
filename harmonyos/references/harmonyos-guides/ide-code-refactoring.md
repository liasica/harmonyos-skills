---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5c06652637619aac1549a7dac15672e0bb68bd5792975d07c5af610995f4b4fd
---

## ArkTS/TS代码重构

### Refactor-Extract代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷的将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**Refactor**，选择需要提取的类型。

**说明** 

Refactor-Extract代码提取为类型别名（Type Alias）能力仅TS语言支持。

方法/函数（Method）支持选中代码块或完整语句进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/Jx0OWqf8Q3-YGZz-0tIJnA/zh-cn_image_0000002792864024.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5AF4E49CBFC02F2AD33309A336C05D939FBC628F4EBAC879DA9F26C315D6716 "单击放大")

在ArkTS语言中，支持将组件调用代码块提取为@Builder装饰器装饰的方法，组件属性调用表达式可提取为@Styles或@Extend装饰器装饰的方法。

**使用方式**：选中需要提取的组件或属性，右键单击**Refactor**，选择**Extract Method...**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Qi1psMaCTXq2Tpls2360yg/zh-cn_image_0000002821743933.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=397AF006A70FE74F3FA06BFBFE0B7D88F79640D17C4B9C28BE2874ACDAAD4989 "单击放大")

常量（Constant）支持选中单行表达式进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/anj94km1R-KgANM2d5tFcg/zh-cn_image_0000002821823931.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2078AE6343AFCC1DA9D3829A871DE041D778F34B5297F57093B7CB94295EA78 "单击放大")

接口（Interface）支持选中对象自变量进行提取：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/A-pBbcUYR-2q5ZlHV0lEPw/zh-cn_image_0000002821743931.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E3AD28D32976E249073626A7A653F8CF42DB9CBE55103049E5CB372C4FE4DD "单击放大")

支持选中表达式提取为变量（Variable）：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/DSjnRD-8SGG2s3uzQ6N3zQ/zh-cn_image_0000002821823927.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA689F2274C181A8D60440D5F1994B048AF6B93B926761332974CE20FCA7238A "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/VU9k_45fSg2lqGICMxdykA/zh-cn_image_0000002821823929.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D586A72FBD5AD1E0163C987E313D8C4878DC17D52F66DF70A8E9FA25E40E5617)

代码编辑支持筛选并过滤不需要rename的引用位置。在**Rename...**弹窗中点击**Preview**，在弹出预览窗口中，用户选中无需Rename的选项，单击右键菜单**Exclude****/Remove**进行过滤/删除，完成筛选后点击左下角**Refactor**，重新执行Rename操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/KqJ5-42WRPKO24qqi32BzA/zh-cn_image_0000002821743929.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=A919914355371844D05BCD96B6F2BFAAD7E05CB72516DD5B57C2C96E600AA68F)

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### Move File

在文件中单击右键，选择**Refactor > Move File...**，在弹窗中输入或点击**...**选择指定的目录，点击**Refactor**，可将当前文件移动至该目录下。勾选**Search for references**，可查找并更新工程中对该文件的引用；勾选**Open in editor**，可在编辑器中查看移动的文件。

从26.0.0版本开始，针对跨模块移动文件场景优化了移动符号的导入方式，移入、移出模块时Index.ets会适配改动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/DUZDUtYASoGGkDiaJXgjLA/zh-cn_image_0000002793023988.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F172D4739E9B902723D05AB5535374C5B7BBF1D6145E0F388CD0FE65E9061361)

### Safe Delete

编辑器支持Safe Delete功能，帮助您安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器将先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示您进行必要的检查和调整。

**使用方式**：在编辑器内选中需要删除的标识符对象或在工程目录选择待删除的文件，右键单击**Refactor**，选择**Safe Delete**，单击**OK**将自动检查当前对象在代码中被引用的情况，点击**Open in Find Window**可查看具体使用的代码内容，点击**Refactor** **Anyway**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/c5rxcvf-RfW19lPkh4ZyHw/zh-cn_image_0000002793023986.png?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D187476733347B1667C5F92103299390425AE04D2FF1F3B754D1705270FDA04A)

## C++代码重构

编辑器提供C++代码重构能力，当前支持展开宏、交换if分支、移动函数体到声明处等使用场景下的重构能力，提升开发效率。

### 展开宏

支持在当前宏引用处展开宏。将光标移动至需要展开的宏，右键单击**Refactor**，选择**Inline**，展开此处引用的宏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/yDDYs8sYQUaFEEnupHzfyA/zh-cn_image_0000002793023982.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=644656B058BD18432766178B57197E5C478A914CFCBDB49B21523BDD9612F996)

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**约束与限制**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**Refactor**，选择**Swap If Branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/5RmQRxCgRUiGvFumXj0nxg/zh-cn_image_0000002792864026.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=4079341236F8617D273E22F2061284128D143626F1D811F55D9BB39073EB0599 "单击放大")

### 移动函数体到声明处

编辑器支持将函数体从源文件移动到头文件中，提高代码可读性。编辑器内选中函数名，右键单击**Refactor**，选择**Move to Declaration**，源文件中的函数实现将移动至头文件中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/JYRQj8n-TUyNC3RhVAJaNw/zh-cn_image_0000002821743927.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=55E412816C79DB642DC7E0B402EC65A0DD58C11283C0BB9C5F322887E7880F9F)

### 移动函数体到实现处

在编辑器内将光标放在或选中函数名，右键单击**Refactor**，选择**Move to Implementation**，选择移动到的文件，将函数定义移动到该文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/P55bqO6JTBmMut9l29jhXg/zh-cn_image_0000002821823935.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FCEEA827C39451A4A39C711141C0BCC61CA4919A09849A6CE9A593E59731719)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**Refactor**，选择**Convert To Raw String**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/-b22Vv2sR9y5FTWvDvd9WA/zh-cn_image_0000002792864028.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A3D2B19BD227D9948B3D4ABE2D7ABC491CBCC301953A7937D1AFED1427CE5F "单击放大")

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类的定义的类名处，右键单击**Generate****...**，选择**Constructor**，在弹框中点击**Define**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/Lot1dCsNQcW6yRW64ioIfw/zh-cn_image_0000002792864022.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A298C85B2A3720EC3C26E193D2A9AE70EBCC1E691647D0383BF67077839D5EF)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**Refactor**，选择**Extract Variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Wb3EdSWPRum8GlWFkHcYtA/zh-cn_image_0000002792864020.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=E763BB41B250350B3369FD753EB4A91307B82ABAB2FBE90CBA3DBF2E671BEE0D "单击放大")

### 移除namespace

光标停留在需要移除的namespace处，右键单击**Refactor**，选择**Remove Using Namespace**进行移除，可以避免命名冲突，提高代码可读性。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/GRZktgqyT02Pi6NNfFvdTw/zh-cn_image_0000002793023984.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=7861FA914F01A82C465ECB1C24ECA7E3CC9128542A494FA16C82AA6B9AF06B2B)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**Refactor**，选择**Add Using**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/e6WxtuNcT0SKplmTaHx1fA/zh-cn_image_0000002821823933.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4BB751768C57634905B8F9AF213D5372E5F7046A112054A2F3AE75D1E592D5D)

### auto自动展开

在auto关键字处右键单击**Refactor**，选择**Expand Auto Type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/4aI3FgyWQzObAxpFFGnI7g/zh-cn_image_0000002821743925.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=256FAAA41DC159CC408234ADB18FA9372315B81C84274959D3FEACA66DED14C1)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**Generate**..., 选择**Copy/Move Members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/OHlkW-8ASnSFr3per5NRzg/zh-cn_image_0000002793023990.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084745Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BB95B7F4778D073963502DE23E290764034E1967E85ADE6B452696E82B4B951)
