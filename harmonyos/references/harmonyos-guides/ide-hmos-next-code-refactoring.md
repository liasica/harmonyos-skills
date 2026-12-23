---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-next-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:56+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:babd0f98c112be1e5db0ca15a1033d18b47b6eb87b4e513bdae713b93ddc816f
---

## ArkTS/TS代码重构

### 安全删除

编辑器支持安全删除功能，帮助开发者安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器会先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示开发者进行必要的检查和调整。

**使用方式：**在编辑器内选中需要删除的标识符对象，右键单击**重构**，选择**安全删除**，单击**确认**后将自动检查当前对象在代码中被引用的情况，点击**查看引用**可查看具体使用的代码内容，点击**删除**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Id8Aa-jHS4qirkba2kEI-Q/zh-cn_image_0000002838447083.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=E92A903AFB0A48256AC42E59FAC2177F2BCD6AC3DD5AA8A92FA56093DD37F79A)

### 代码重命名

代码编辑支持重命名功能，可以快速更改变量、函数、类、类成员等相关标识符及文件、文件夹的名称，并同步到整个工程中对其进行引用的位置。

**使用方式：**选中需要重新命名的标识符（变量、类、接口、函数等），右键单击**重构 > 重命名**（或快捷键**Shift+F6**），在弹框中输入新的标识符名称，点击**重命名**完成变量重命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OgC29vw1S3aJf-p48APGGA/zh-cn_image_0000002810167162.png?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24EED811595F927D945C630443CDE620875CB54AB81E63E243F644DFFFB3BBE)

代码重命名支持预览功能。在**重命名**弹窗中点击**预览**，编辑器左侧的预览列表中查看变量被引用的位置。

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### 代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新变量（Variable）、方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷地将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**重构**，选择需要提取的类型。

* 将选中的表达式提取为变量（Variable）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/kHF9U0jtSBeKaivC5epQEg/zh-cn_image_0000002810167160.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D017C35642EA573951288DE0D23CB37C827233776DEAD234360E4F112CA058B)
* 将选中的单行表达式提取为常量（Constant）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/d-vQKC0WSLCV3f9mpWCRtA/zh-cn_image_0000002810327146.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=368ADBC15BCC62B726BC3E96B38C21B8DB692357B45923ECBFD2A3F1FE1F3689)
* 将选中颜色、字体、间距和图标提取为资源（Resource）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/z_5o0imeQlm9UYJDcD9_Zg/zh-cn_image_0000002810167172.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7E1FE22A40FA7B16BD4C39FAB4A899060D2CD486FA14DF81DF81BC5DB01D8FD)
* 将选中的代码块或完整语句提取为方法/函数（Method）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/8jnBRpzhR8C3GWT2Lll91A/zh-cn_image_0000002810167166.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=A26BF734772BB2A5AAF3AE7BA197F4EC4D918C72BE47FADD1572A18C27AF7F76)

  在ArkTS语言中，也支持将组件调用代码块提取为@Builder装饰器装饰方法，组件属性调用表达式则可提取为@Styles或@Extend装饰器装饰方法。选中需要提取的组件或属性，右键单击**重构**，选择**提取函数**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/wOk20wQ-Sj-Q1zDkXDHJXg/zh-cn_image_0000002810327148.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F093F7E316E9E2F67A6E3003B046321337B9F50A3BA99DCFE66FE9EF9EC79C8F)
* 将选中的对象自变量提取为接口（Interface）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/7axw2cZNQU-nw98-LqICfw/zh-cn_image_0000002810327154.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=959730C0D5F976D1E802F6D8519466CC004E3399F98336C1470935CAB36500A9)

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

**约束与限制**

* 需要重构的代码块必须为完整的if-else代码结构，{}不能省略；
* if-else中的statement包含嵌套if-else语句时，只反转最外层的if-else语句。对于if() -else if()-else() 结构，仅支持对最后一层if-else结构进行交换；
* 不支持赋值语句的判断条件取反。

**使用方式**

编辑器内选择需要转换的代码区域，右键单击**重构** > **代码操作**，选择**Swap if branches**，对原有if条件取反，并交换if-else原代码块顺序。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/TBQtUNjBRa6z0xxzSv8_BA/zh-cn_image_0000002838447081.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F793AB8E53663B00BD75637587942C58DEE848E9FD3C401CDD6E15785BD6044D)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**重构 > 代码操作**，选择**Convert to raw string**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/FWbuxQVoS5-py7MSN6PFgg/zh-cn_image_0000002838447095.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2CB42797915664CDB32EC00192D245C3374F6ABFFF5C65043F23300A34B9256)

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类定义的类名处，右键单击**重构** > **代码操作**，选择**Define constructor**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/_MAvWEX_RoG1uzxG70tdOw/zh-cn_image_0000002838367083.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC0D6519BB6F9EAD8D09B46824C9CE479B7CB9B3FE5F1CAD514C79493543CFB7)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**重构 > 代码操作**，选择**Extract subexpression to variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/FyEzQA0uTfOMMhjvp0R-eA/zh-cn_image_0000002810327144.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F9D74B931BC7D8C5EFFDD7216CD006AA54A0D77F5D63E40E254C9ABF2D22836)

### 移除namespace

光标停留在需要移除的namespace处，右键单击**重构 > 代码操作**，选择**Remove using namespace, re-qualify names instead**进行移除，可以避免命名冲突，提高代码可读性。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/XUa8DuO8TtKpjnAdKUcd_Q/zh-cn_image_0000002810167158.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=14ED634F67B0233AF64F60E3E3894642FDBF86E31D5DF3C65B8C96605754D6B0)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**重构 > 代码操作**，选择**Add using-declaration for ff and remove qualifier**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/YUd5GCMATkyde5DDGvfPOQ/zh-cn_image_0000002810327142.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=A818F7494637080D709A8B3EED73AF4F4041A86FC10A0E014696466E55819E90)

### auto自动展开

在auto关键字处右键单击**重构 > 代码操作**，选择**Replace with deduced type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/ntFSecjATj2Z2YXem4nsZg/zh-cn_image_0000002838367073.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=72146C6056AB46B054D7F045A41A5F23D4D8298E023EA4DA0487747B0C42AD16)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**重构 > 代码操作**, 选择**Declare implicit copy/move members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/n6sxkOQsQXOTR0z_ilJ2rA/zh-cn_image_0000002838367089.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001556Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9CC31AD1DDFF0CE3643C3CA8DF0E62C22B2B35A18D1A5E8A3D045A9DFB497FE)
