---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-next-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-11-23
content_hash: sha256:e2497169a8d51131ce048041d1202ae2454b220da3499d5d40f886639f7f1fa8
---

## ArkTS/TS代码重构

### 安全删除

编辑器支持安全删除功能，帮助开发者安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器会先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示开发者进行必要的检查和调整。

**使用方式：**在编辑器内选中需要删除的标识符对象，右键单击**重构**，选择**安全删除**，单击**确认**后将自动检查当前对象在代码中被引用的情况，点击**查看引用**可查看具体使用的代码内容，点击**删除**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/morv4chRQgmUF3Akfv_1Pg/zh-cn_image_0000002798591280.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=1617D894194796E7A73925220647B26A4F21CBEC94A7700087D1A536FCABA2EB)

### 代码重命名

代码编辑支持重命名功能，可以快速更改变量、函数、类、类成员等相关标识符及文件、文件夹的名称，并同步到整个工程中对其进行引用的位置。

**使用方式：**选中需要重新命名的标识符（变量、类、接口、函数等），右键单击**重构 > 重命名**（或快捷键**Shift+F6**），在弹框中输入新的标识符名称，点击**重命名**完成变量重命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/e1IDZlHyT_mfTFZi63ADmg/zh-cn_image_0000002827191127.png?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F97AD2F07EACD9FB71D4B41F3BBCA06060590C8A5D21BCDB4E5E68E1C2459E)

代码重命名支持预览功能。在**重命名**弹窗中点击**预览**，编辑器左侧的预览列表中查看变量被引用的位置。

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### 代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新变量（Variable）、方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷地将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**重构**，选择需要提取的类型。

* 将选中的表达式提取为变量（Variable）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/HWgRq8AARrqMDadiSVUHzw/zh-cn_image_0000002798591288.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB96F4A904BB79217C586450FFB639EC79E01F73BE3E218BDD6D79FE8371FAA3)
* 将选中的单行表达式提取为常量（Constant）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/thKrPueZStaQPbOhFaAxCg/zh-cn_image_0000002827031169.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C979F5F03770299544CC3E5CAF6C57D521A90E689FDF1ACF6311F1C194E5104)
* 将选中颜色、字体、间距和图标提取为资源（Resource）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/Jb6zWFZtTieBfxkxT5Vh9A/zh-cn_image_0000002827031171.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA141420583A882E6FB976C39C7BF18BE2058496E25F84468FCD52A70C8C9CE)
* 将选中的代码块或完整语句提取为方法/函数（Method）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/RqxFgvQwQXW2mwzlLjoEJQ/zh-cn_image_0000002798591286.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=88F76D52C08C825CD7196A2F1A59F17852CAED1BE0862B4559053F5D1B775186)

  在ArkTS语言中，也支持将组件调用代码块提取为@Builder装饰器装饰方法，组件属性调用表达式则可提取为@Styles或@Extend装饰器装饰方法。选中需要提取的组件或属性，右键单击**重构**，选择**提取函数**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Ux5TYEIqRCqYQsTQ2KGtoA/zh-cn_image_0000002798591282.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F38225034E94AA08916AF0BFFF6F4F93C12C04FA43A7B63CAA9B7E0D035C10F)
* 将选中的对象自变量提取为接口（Interface）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/pTb0dqmzSq-hyyHTyIut8A/zh-cn_image_0000002798591284.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D549E4380B0CFA239B9A2157FB9A19BC70D0162E833B2A78D4A88E8688AA31E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZYjUD_dyTaGbe33r75sf7g/zh-cn_image_0000002827031177.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A468014BD9C02050C59825C0F7D80CDBE86A7D561A4C91A3BA83F56CD3FCAD7)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**重构 > 代码操作**，选择**Convert to raw string**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/eKxxvX_qTACVp8O31GjZbA/zh-cn_image_0000002798751202.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF5A5AF73AC7FE1724FF518A0D90EDF2426E492ED67FCAA3460543BF1A3FDA0)

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类的定义的类名处，右键单击**重构** > **代码操作**，选择**Define constructor**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/OsNzDCwiR0-7b1BOx8Tfew/zh-cn_image_0000002827191131.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=06BE57967FF451791095CBB6FB4B85BC2A617D2F00AC723E3E9F53CD234C5766)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**重构 > 代码操作**，选择**Extract subexpression to variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/e2vpqrw6Q4-w39wr-VcS7Q/zh-cn_image_0000002827191129.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5E4ECE1F2C46D22407A01B55081F4D00663B011F1E70D9701E07205BD8C6B53)

### 移除namespace

光标停留在需要移除的namespace处，右键单击**重构 > 代码操作**，选择**Remove using namespace, re-qualify names instead**进行移除，可以避免命名冲突，提高代码可读性。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/L0fudi7YRRSW0ylmdt_dRQ/zh-cn_image_0000002827031175.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0E54A80BE4F5902D11EAEBCD678D390F289E074D2B841A7C159DF3810733BBD)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**重构 > 代码操作**，选择**Add using-declaration for ff and remove qualifier**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/SW2TEyE8S5C_vf_iLc36VQ/zh-cn_image_0000002798751204.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=92F88955BE890C70120BBB686B29CD4452888D1B9C62ECD2A479101E7A626CFF)

### auto自动展开

在auto关键字处右键单击**重构 > 代码操作**，选择**Replace with deduced type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/k81doH5eQsCNAPabAwxkxQ/zh-cn_image_0000002798751206.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=979A97A74DFD8C00D8A49F85CDB35AF363AD03ACFA564C6CE7BEBC3A2EE06D77)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**重构 > 代码操作**, 选择**Declare implicit copy/move members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/h72kg9c9R7qRskCmMr0e-g/zh-cn_image_0000002827031173.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145902Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C462739E664DC68B03513FB6A2AF3FE0DDFECA6F0503B0DA1E38F4F47C1F0F)
