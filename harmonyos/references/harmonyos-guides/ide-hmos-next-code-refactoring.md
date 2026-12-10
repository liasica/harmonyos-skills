---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-next-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:52732c2830d86bbfec35188a4e93f7a95a1ed4da5414d3a70189b43e213895d0
---

## ArkTS/TS代码重构

### 安全删除

编辑器支持安全删除功能，帮助开发者安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器会先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示开发者进行必要的检查和调整。

**使用方式：**在编辑器内选中需要删除的标识符对象，右键单击**重构**，选择**安全删除**，单击**确认**后将自动检查当前对象在代码中被引用的情况，点击**查看引用**可查看具体使用的代码内容，点击**删除**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Z99eFlvpQk2WerBZObqIuA/zh-cn_image_0000002798591280.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB4ED7AAD1522AFDFF0106E39FD96A177AE8587BC104386C46920DA05C86D5E)

### 代码重命名

代码编辑支持重命名功能，可以快速更改变量、函数、类、类成员等相关标识符及文件、文件夹的名称，并同步到整个工程中对其进行引用的位置。

**使用方式：**选中需要重新命名的标识符（变量、类、接口、函数等），右键单击**重构 > 重命名**（或快捷键**Shift+F6**），在弹框中输入新的标识符名称，点击**重命名**完成变量重命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/9UPN_fi5T-yExEl9L0xo9g/zh-cn_image_0000002827191127.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D70789BB184F7F7A52B6A2CCE2298E5B1AB4484210A88FF44AA87E429A6A006C)

代码重命名支持预览功能。在**重命名**弹窗中点击**预览**，编辑器左侧的预览列表中查看变量被引用的位置。

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### 代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新变量（Variable）、方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷地将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**重构**，选择需要提取的类型。

* 将选中的表达式提取为变量（Variable）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/NlduyGZSR5K5uX6TLnohOA/zh-cn_image_0000002798591288.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=89EC82756BBCB8F5AA27DDA12660795A58510F694835E2640B2F05B14C1EC630)
* 将选中的单行表达式提取为常量（Constant）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/UwnbsVU4R-KV5NDrrzPHmQ/zh-cn_image_0000002827031169.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4C0C8FEC5138C99533F01E184CDCC156483B73D9A15AAC670D43FBF42F4BAEC)
* 将选中颜色、字体、间距和图标提取为资源（Resource）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/vWn_OxIUQIy0DJc6zliJvQ/zh-cn_image_0000002827031171.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B527CCABFFF1BFDA9AD3271251C73E44A291AB4CCFB29323747A5A86F2FE5ABA)
* 将选中的代码块或完整语句提取为方法/函数（Method）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/09_5MDkFS9-qvLpWHrVYaA/zh-cn_image_0000002798591286.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=320ACE68D6864DDC6DFD1777055E58685CB63EDCE8E07A8F8A65C307575C79DD)

  在ArkTS语言中，也支持将组件调用代码块提取为@Builder装饰器装饰方法，组件属性调用表达式则可提取为@Styles或@Extend装饰器装饰方法。选中需要提取的组件或属性，右键单击**重构**，选择**提取函数**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/leR9-idtTYqaFnfDofwZMg/zh-cn_image_0000002798591282.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=628F5FBF2B834C38EF710EA0D2333765B786768F9ECAC7CFFDF9F0D8E4310E5E)
* 将选中的对象自变量提取为接口（Interface）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/zJ_dKJiLTuKumb7BWLdSng/zh-cn_image_0000002798591284.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=7159B8C73EA56C085EBA9065545F11EB795C75A0090DE4C081B9EC174FE7F7CA)

### 代码转换

编辑器内提供Convert重构能力，支持Convert between named imports and namespace imports等高频转换操作，辅助开发者高效重构代码，提升代码质量。

**表1** Refactor-Convert功能支持清单

| 功能 | 说明 | 使用方法 | 支持转换的源码类型 |
| --- | --- | --- | --- |
| Convert to class | 将JS源码中的function转换为符合ES6标准的类 | 点击或选中function名，右键单击**重构> 转换**，在弹窗中选择转换的方式。 | JS |
| Convert to anonymous function | 将箭头函数转换为匿名函数 | 选中箭头函数赋值变量，右键单击**重构> 转换**，在弹窗中选择转换的方式。 | JS/TS |
| Convert to named function | 将箭头函数转换为普通函数 | 选中箭头函数赋值变量，右键单击**重构> 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert to arrow function | 将匿名函数转换为箭头函数 | 选中匿名函数赋值变量，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert default export to named export | 支持named export和default export相互转换 | 完整选中export default语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert named export to default export | 完整选中export语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 |
| Convert named imports to namespace import | 支持在命名import和命名空间import形态间转换 | 完整选中import语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert namespace import to named imports | 完整选中命名空间import语句，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 |
| Convert to template string | 将字符串转换为模板字面量 | 选中字符串或完整表达式，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |
| Convert to optional chain expression | 将判空逻辑转换为可选链式调用 | 选中连续判空表达式，右键单击**重构 > 转换**，在弹窗中选择转换的方式。 | JS/TS/ArkTS |

## C++代码重构

编辑器提供C++代码重构能力，当前支持交换if分支、添加using声明等使用场景下的重构能力，提升开发效率。

### 交换if分支

编辑器支持在选中if-else完整代码块的情况下，实现对if-else代码块的位置交换，并对条件取反。

**使用约束**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**重构** > **代码操作**，选择**Swap if branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/p8FJVp3xR1e8bloJUuQMoA/zh-cn_image_0000002827031177.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE58B8980C6EBA5398622124132582B502E5B0518668D1C332B71ECA25300986)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**重构 > 代码操作**，选择**Convert to raw string**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/kOPAUDqdTbG5e8iAX4Tlyw/zh-cn_image_0000002798751202.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C988F6CEE9134C075D9F1F38D10764C399ADC67D23AE224229765137FF13DE44)

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类的定义的类名处，右键单击**重构** > **代码操作**，选择**Define constructor**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/JaW78mVOSmOTjk7lb47C7A/zh-cn_image_0000002827191131.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B8B40D7A5BD8EF0773ED6B8C5B246BD32872E866B11EC235E8FF082E4BBF85)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**重构 > 代码操作**，选择**Extract subexpression to variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/5HAZWCWyT5KBm-gqsEpFuw/zh-cn_image_0000002827191129.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F70035DBD9A3E699989F77DD11901DAE30A27A1D8E77F00F2AAA1B106C3BC791)

### 移除namespace

光标停留在需要移除的namespace处，右键单击**重构 > 代码操作**，选择**Remove using namespace, re-qualify names instead**进行移除，可以避免命名冲突，提高代码可读性。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/fXGEI2AaQfaPmKECeDcZqw/zh-cn_image_0000002827031175.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEB533F5DEAB1621D4A43E184AEF62E0D87B851A2EF5DE4F2A9F9C4A60E98F75)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**重构 > 代码操作**，选择**Add using-declaration for ff and remove qualifier**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/aPBdujHlS7KW63r0l_8veQ/zh-cn_image_0000002798751204.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB09B5CDC3356A6E2D36954C1533A5FE8377D032470A370728E70FDB56120049)

### auto自动展开

在auto关键字处右键单击**重构 > 代码操作**，选择**Replace with deduced type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/egl0ePd3RbOQDyYSwPw9Ig/zh-cn_image_0000002798751206.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE5C8839DBFCAAF63CDC0960399D77279046E24842030A830232EA0831CF3A24)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**重构 > 代码操作**, 选择**Declare implicit copy/move members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/34LiFggTTSWrY__pBlUF4w/zh-cn_image_0000002827031173.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=84FDE1C5BE781DC23725D8717F6448B4DDD750309F75F1A10B4649A385490AFC)
