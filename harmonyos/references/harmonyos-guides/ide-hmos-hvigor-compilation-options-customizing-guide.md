---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-compilation-options-customizing-guide
title: 能力说明
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 定制构建 > 灵活定制编译选项 > 能力说明
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:05+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:776bd5ef596feae29bc1285494907f373a096f4926afbfd6bb09665e0de0b164
---

Hvigor支持灵活定制构建模式，当您创建新工程时，鸿蒙电脑DevEco Studio会自动创建debug、release和test构建模式。test模式虽然没有出现在工程级build-profile.json5配置文件中，但是用测试框架开启测试时，会自动使用test构建模式。

## 指定构建模式

### 界面设置

DevEco Studio支持界面配置构建模式，点击界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/zGBX9jcYTqO9sQLzrToQAQ/zh-cn_image_0000002827191031.png?HW-CC-KV=V1&HW-CC-Date=20261210T084805Z&HW-CC-Expire=31536000000&HW-CC-Sign=046197AC25A2015E8EB951E6FA150F1E5099AD92EC107A20FEEDAE0390A58455)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/fdomV0uDRom7WyXG-71fuA/zh-cn_image_0000002827031077.png?HW-CC-KV=V1&HW-CC-Date=20261210T084805Z&HW-CC-Expire=31536000000&HW-CC-Sign=E189335A28412B4A0ACE4634510532B78EBEBA542E682257ED2F6FF0B7E2D6DD)，选择**Product配置**：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/0ChW9QwoQHqb0SlKIUfR5w/zh-cn_image_0000002798591188.png?HW-CC-KV=V1&HW-CC-Date=20261210T084805Z&HW-CC-Expire=31536000000&HW-CC-Sign=28D588E3F58C0E82DE564135E26BF9A11D71A04DAD4F5D8809EF5FC7A4294869)

内置两个选项：debug和release。

如果开发者在build-profile.json5文件中，自定义了其他构建模式，构建模式配置界面会提供对应选项。

* **debug**：构建APP/HAP/HSP/HAR包，均使用debug构建模式，buildOption中的debuggable默认为true。此时的构建产物默认包含大量的调试信息，例如变量名、函数名、行号等，可以直接进行调试。这些调试信息会增加程序的体积，可能导致程序的运行速度降低。
* **release**：构建APP/HAP/HSP/HAR包，均使用release构建模式，buildOption中的debuggable默认为false。此时的构建产物会去掉大量的调试信息，只包含应用程序必要的代码和数据，以减小程序的体积，并且会对编译的字节码进行优化，提高程序的运行速度。

**说明** 

DevEco Studio界面设置或命令行中指定的构建模式，只代表当前选择的buildMode的名称，最终编译产物是否是Debug应用取决于buildOption配置中的debuggable字段，构建模式使用的具体buildOption配置信息，请参见[模块级buildOption](ide-hmos-hvigor-build-profile.md#section1010733210421)。

### 命令行设置

* 使用命令行参数-p buildMode指定构建模式，比如指定release模式，构建entry模块的HAP包：

  ```bash
  hvigorw --mode module -p product=default -p module=entry@default -p buildMode=release assembleHap
  ```
* 使用命令行参数-p debuggable=true指定debug构建模式，-p debuggable=false指定release构建模式，比如指定release模式，构建entry模块的HAP包：

  ```bash
  hvigorw --mode module -p product=default -p module=entry@default -p debuggable=false assembleHap
  ```

当未指定构建模式时，构建APP包，默认release模式；构建HAP/HSP/HAR包时，默认debug模式。

## 定制构建模式

Hvigor支持定制构建模式，采用buildOption字段声明编译选项，并通过buildModeBinder来绑定target、 buildOption以及buildMode三者之间的组合关系。

### 定义编译选项

**工程级build-profile.json5文件：**

| 字段 | | 类型 | 是否必填 | 说明 |
| --- | --- | --- | --- | --- |
| buildModeSet | | 对象数组 | 否 | 构建模式合集，可配置多个。 |
|  | name | 字符串 | 是 | 构建模式名称。  内置三种类型，此三项无需用户显性配置：   * debug：开发、调试推荐选项 * release：打包、发布推荐选项 * test：运行ohosTest测试套件推荐选项 说明：  1. 项目中全局唯一，不区分大小写  2. 仅允许在工程级build-profile.json5中声明、定义  3. 相同的buildMode会被覆盖，按照配置顺序，后者覆盖前者  4. 三种模式均支持开发者自定义 |
| buildOption | 对象 | 否 | 构建模式使用的具体配置信息，详情请参见[工程级buildOption](ide-hmos-hvigor-build-profile-app.md#section14222051575)。 |
| products | | 对象数组 | 否 | 产品品类，可配置多个。如需配置多个，相关说明请参见[配置多目标产物](ide-hmos-customized-multi-targets-and-products.md)章节。 |
|  | buildOption | 对象 | 否 | 产品的编译构建配置，详情请参见[工程级buildOption](ide-hmos-hvigor-build-profile-app.md#section14222051575)。  说明：  product的buildOption会对buildMode的buildOption继承覆写，即相同配置项product的优先级更高。 |

**模块级build-profile.json5文件：**

| 字段 | | | 类型 | 是否必填 | 说明 |
| --- | --- | --- | --- | --- | --- |
| buildOption | | | 对象 | 否 | 构建模式使用的具体配置信息，详情请参见[模块级buildOption](ide-hmos-hvigor-build-profile.md#section1010733210421)，其中不支持配置name、debuggable和copyFrom字段。 |
| buildOptionSet | | | 对象数组 | 否 | buildOption的集合，定义可用的底层配置选项集。 |
|  | name | | 字符串 | 是 | buildOption的名称。  当前模块级build-profile.json5中已有顶层独立的buildOption配置，buildOptionSet优先级比buildOption更高。  说明：  1. 同模块中唯一，不区分大小写。 2. 相同的名称会被覆盖，按照配置顺序，后者覆盖前者。 3. 内置三种：default、debug、release。 |
| copyFrom | | 字符串 | 否 | 配置已定义的buildOption的name，表示从本模块已有的buildOption复制配置，然后再覆写。  说明：  1. 仅限在同一模块的build-profile.json5中复制。 2. 目标buildOption不存在时，构建告警，回落为从内置的default选项中复制。 |
| buildModeBinder | | | 对象数组 | 否 | 为某一buildMode建立target与buildOption之间的映射关系。 |
|  | buildModeName | | 字符串 | 是 | 指定待建立映射的buildMode。  说明：  1. 模块级中无法定义buildMode，此处名称须在工程级的buildModeSet中选取。 2. 对于系统内置的三种buildMode（debug / release / test）, Hvigor会分配默认绑定：    * debug mode：优先分配debug buildOption，测试包（ohosTest）分配default buildOption。    * release mode：优先分配release buildOption，测试包（ohosTest）分配 default buildOption。    * test mode：【测试套使用】测试包（ohosTest）分配default buildOption，主包分配debug buildOption。 |
| mappings | | 对象数组 | 否 | 绑定target使用的buildOption。 |
|  | targetName | 字符串 | 是 | 指定待绑定的target。  说明：  仅在本模块选择。 |
| buildOptionName | 字符串 | 是 | 指定待绑定的buildOption。  说明：  仅在本模块选择。 |
| targets | config | buildOption | 对象 | 否 | 构建模式使用的具体配置信息，详情请参见[模块级buildOption](ide-hmos-hvigor-build-profile.md#section1010733210421)，其中不支持配置name、debuggable和copyFrom字段，优先级比buildOptionSet更高。 |

### 合并编译选项规则

1. 工程级默认有三种buildMode：debug，release，test。
2. 模块级默认有三种buildOption：default，debug，release。
3. 当buildModeBinder未定义target与buildOption的匹配关系时：
   * release构建模式：为target匹配release option，但ohosTest分配default option；
   * debug构建模式：为target匹配debug option，但ohosTest分配default option；
   * test构建模式：为target匹配debug option，ohosTest分配default option；
   * 自定义构建模式：所有target均匹配default option。
4. 工程级build-profile.json5中product的buildOption会对buildMode的buildOption继承覆写，即相同配置项product的优先级更高。
5. 模块级别的buildOption作为一个公共配置会被继承到buildOptionSet中的每一个buildOption中，如有copyFrom字段，也是先继承再进行复制，即buildOptionSet优先级比buildOption更高。
6. 根据模块级中的buildModeBinder字段可以找到target对应的唯一buildOption；target中的buildOption优先级更高，采用继承覆盖策略与对应buildOption进行合并。
7. 命令行选项为最高优先级，在已整合的配置项基础上，采用覆写的方式，定点修订。

### 编译选项继承覆写关系示意图

优先级：命令行配置>targets配置>buildOptionSet配置>buildOption配置>products配置>buildModeSet配置

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/lPfoyJwaTuWACv0sKqnFQQ/zh-cn_image_0000002798751104.png?HW-CC-KV=V1&HW-CC-Date=20261210T084805Z&HW-CC-Expire=31536000000&HW-CC-Sign=83D2F45AC7261D6879178B58815FDBBCEF283FC992E82BC30DCE733722AAF1F1)
