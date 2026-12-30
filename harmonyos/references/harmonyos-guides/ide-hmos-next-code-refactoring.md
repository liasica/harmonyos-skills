---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-next-code-refactoring
title: 代码重构
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码重构
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:51+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:038aa5b85b0b4fbc9d33f02e7a756f5fc30f4627925cd147cdaa7014d61dcf10
---

## ArkTS/TS代码重构

### 安全删除

编辑器支持安全删除功能，帮助开发者安全地删除代码中的标识符对象（变量、函数或类等）或删除指定文件。在删除前，编辑器会先在代码中搜索对该对象的引用，如果存在引用，编辑器将提示开发者进行必要的检查和调整。

**使用方式：**在编辑器内选中需要删除的标识符对象，右键单击**重构**，选择**安全删除**，单击**确认**后将自动检查当前对象在代码中被引用的情况，点击**查看引用**可查看具体使用的代码内容，点击**删除**将直接删除该对象的定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/yKqMfWgFTjSz97kuj3XYcA/zh-cn_image_0000002838447083.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=B57566F56339D1EE6DE8D37D091E770ABAB86C367BEC81A2C852A2914C1B80E1)

### 代码重命名

代码编辑支持重命名功能，可以快速更改变量、函数、类、类成员等相关标识符及文件、文件夹的名称，并同步到整个工程中对其进行引用的位置。

**使用方式：**选中需要重新命名的标识符（变量、类、接口、函数等），右键单击**重构 > 重命名**（或快捷键**Shift+F6**），在弹框中输入新的标识符名称，点击**重命名**完成变量重命名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/SYTAkQf_QgWRajrXAN57SQ/zh-cn_image_0000002810167162.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=211D53CFB6F4BE9041219A354791D4084C5802E386F4CEB5F571232BD5B83DBC)

代码重命名支持预览功能。在**重命名**弹窗中点击**预览**，编辑器左侧的预览列表中查看变量被引用的位置。

**说明** 

若ArkTS文件中存在C++接口调用，使用Rename进行重命名时，C++文件中涉及的函数名也会被重命名。

### 代码提取

在编辑器中支持将函数内、类方法内等区域代码块或表达式，提取为新变量（Variable）、方法/函数（Method）、常量（Constant）、接口（Interface）、变量（Variable）或类型别名（Type Alias）。准确便捷地将所选区域代码从当前作用域内进行提取，提升编码效率。选中所需要提取的代码块，右键单击**重构**，选择需要提取的类型。

* 将选中的表达式提取为变量（Variable）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/R01ssudkQ-Gc_qUCx4CkhQ/zh-cn_image_0000002810167160.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEC2F7A4294FE5DBF59621723CDAAB7C636B5B0688C44F55B309E509362F83F)
* 将选中的单行表达式提取为常量（Constant）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/a8TQAY_lRFqjW9CCOaj9Hg/zh-cn_image_0000002810327146.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=5402BEB2B0390A31F51C55840DC468DB68162EDCBAA128C228B1408A9453C291)
* 将选中颜色、字体、间距和图标提取为资源（Resource）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/hS6yHLDzRzCYig6S3Tz4hA/zh-cn_image_0000002810167172.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B52D4C9539B0526BCDB881978F7F38AFD66758A2097E280EC0003B21D1954F5)
* 将选中的代码块或完整语句提取为方法/函数（Method）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/W1222pyjTvS5g-KAOSpgmg/zh-cn_image_0000002810167166.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D3CC9842818D3C70EBD08237A770265FC18CE1599A2E4DC55492BD366277AA5)

  在ArkTS语言中，也支持将组件调用代码块提取为@Builder装饰器装饰方法，组件属性调用表达式则可提取为@Styles或@Extend装饰器装饰方法。选中需要提取的组件或属性，右键单击**重构**，选择**提取函数**，组件私有属性可提取为@Extend装饰的方法，通用属性可提取为@Styles或@Extend装饰的方法。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/o6Gv79BXQaid6LwkTwz06w/zh-cn_image_0000002810327148.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB43DD5A5F87C5F9CE2C9B4CAE3080237B2AD3FCCFEC17655412D3847D54AADE)
* 将选中的对象自变量提取为接口（Interface）。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/9TsdxVACTb-gH2sdu2-ZbA/zh-cn_image_0000002810327154.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=57B04B4E8175C8D1095F61ADB6C17DBF7E848F060FF8D7F023CA96C3A496E8AA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/_56HEgamQWyt5jNPCTTStA/zh-cn_image_0000002838447081.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0D2D7E934D0ADF66CD219190612CC4B948C2E5290F81995AA68F51C835A75A)

### 将语句转为原始字符串

编辑器提供重构能力，支持将带有 \n, \t, \", \\, \'五类转义字符的字符串转换为原始字符串。当前仅支持标准字符串，不支持 u8""等其他字符串。

在编辑器内选择字符串代码区域，右键单击**重构 > 代码操作**，选择**Convert to raw string**，将语句转换为原始字符串。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/eY-a5bbvRU6uCAXl9qe1Pw/zh-cn_image_0000002838447095.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E3ADA338D858A9AD30917D4B7081271FD5C96E68CA5B7886B832534CC70244)

### 定义构造函数

编辑器提供重构能力，支持为类的成员变量生成默认的构造函数。

**规格限制**

1. 不支持未初始化成员变量的类
2. 不支持在（class标识符，类名，大括号）以外的位置触发
3. 不支持类已存在有入参的构造函数

**使用方法：**在类定义的类名处，右键单击**重构** > **代码操作**，选择**Define constructor**，为成员变量定义一个构造函数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/R1kgsIHhSUqJzWzfyd2oCQ/zh-cn_image_0000002838367083.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE28633003F8084B9E824554B3F1410B023636F4B0C18EE84C0D5AD5D22ECFA1)

### 提取表达式到变量

在编辑器内，选中需要提取的表达式范围，右键单击**重构 > 代码操作**，选择**Extract subexpression to variable**，支持提取表达式到变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/zsaSQS3WSs-lbGRmo8iVtg/zh-cn_image_0000002810327144.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3B3146445C15C034F87F72060E535F4DA2081E5D62AEE2E0B297C88880D1DDE)

### 移除namespace

光标停留在需要移除的namespace处，右键单击**重构 > 代码操作**，选择**Remove using namespace, re-qualify names instead**进行移除，可以避免命名冲突，提高代码可读性。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Rm8EkgBkRh6eHVJWpC53OA/zh-cn_image_0000002810167158.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=84E499C38DF4D766C40491D8A79EF0D9BA265877015AAD44E7521BB53DFA73B5)

### 添加using声明

编辑器内，光标停留在需要添加using声明处，右键单击**重构 > 代码操作**，选择**Add using-declaration for ff and remove qualifier**完成使用using定义类型别名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/RlCp4YqPStaVNGgov7ZO2A/zh-cn_image_0000002810327142.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A0AAC1854A4550CD00E3F416E9078711F5C3D6478CA8F96CAFB8C0BCBE1EC7)

### auto自动展开

在auto关键字处右键单击**重构 > 代码操作**，选择**Replace with deduced type**，可以使用推断类型替换auto类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/AQzEeTY1SMmNWN0_ZWt-Dw/zh-cn_image_0000002838367073.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE89875466DCD551E4953802F007DC40304273E7EFDAF6AA8EE08D0072A2D216)

### 声明隐式成员

编辑器支持在类中声明隐式复制/移动成员。光标停留在需要生成的类处，右键单击**重构 > 代码操作**, 选择**Declare implicit copy/move members**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/IPqDkGdQQXKW_aKfyVolmw/zh-cn_image_0000002838367089.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=41A9AC2E9C8DCEDC9FCDFA9295FC0856CE4A4ECF10498F6FE5CDC14B1AD821A3)
