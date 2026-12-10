---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-linter
title: Code Linter代码检查
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 代码编辑 > 代码检查 > Code Linter代码检查
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:59+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6fa34705161defbbf4b786ee9694686c29e2b794891d2621f53e41b566be5a95
---

Code Linter针对ArkTS/TS代码进行最佳实践、编程规范方面的检查。开发者可根据扫描结果中告警提示手动修复代码缺陷，或者执行一键式自动修复，在代码开发阶段，确保代码质量。

## 配置代码检查规则

在工程根目录下创建code-linter.json5配置文件，可对于代码检查的范围及对应生效的检查规则进行配置。

其中files和ignore配置项共同确定了代码检查范围，ruleSet和rules配置项共同确定了生效的规则范围。具体配置项功能如下：

**files**：配置待检查的文件名单，如未指定目录，将检查当前被选中的文件或文件夹中所有的.ets文件，例如：["\*\*/\*.ets"]。

**ignore**：配置无需检查的文件目录，其指定的目录或文件需使用相对路径格式，相对于code-linter.json5所在工程根目录，例如：build/\*\*/\*。

**ruleSet**：配置检查使用的规则集，规则集支持一次导入多条规则。目前仅支持all和recommended两种规则集，规则详情请参见[Code Linter代码检查规则](ide-hmos-codelinter-rule.md)。目前支持的规则集包括：

* 通用规则@typescript-eslint
* 安全规则@security
* 性能规则@performance
* 预览规则@previewer
* 一次开发多端部署规则@cross-device-app-dev
* ArkTS代码风格规则@hw-stylistic

  **说明** 

  + 以上规则集均分为all和recommended两种规则集。all规则集是规则全集，包含所有规则；recommended规则集是推荐使用的规则集合。all规则集包含recommended规则集。
  + 不在工程根目录新建code-linter.json5文件的情况下，Code Linter默认会检查@performance/recommended和@typescript-eslint/recommended规则集包含的规则。

**rules**：可以基于ruleSet配置的规则集，新增额外规则项，或修改ruleSet中规则默认配置，例如：将规则集中某条规则告警级别由warn改为error。

**overrides**：针对工程根目录下部分特定目录或文件，可配置定制化检查的规则。

```screen
{
  "files":   //用于表示配置适用的文件范围的 glob 模式数组。在没有指定的情况下，应用默认配置
  [
    "**/*.ets",   //字符串类型
    "**/*.js",
    "**/*.ts"
  ],
  "ignore":  //一个表示配置对象不应适用的文件的 glob 模式数组。如果没有指定，配置对象将适用于所有由 files 匹配的文件
  [
    "build/**/*",    //字符串类型
    "node_modules/**/*"
  ],
  "ruleSet":       //设置检查待应用的规则集, 当前仅支持DevEco Studio内置规则集all、recommended
  [
    "plugin:@typescript-eslint/recommended"    //快捷批量引入的规则集, 枚举类型：plugin:@typescript-eslint/all, plugin:@typescript-eslint/recommended
  ],
  "rules":         //可以对ruleSet配置的规则集中特定的某些规则进行修改、去使能, 或者新增规则集以外的规则；ruleSet和rules共同确定了代码检查所应用的规则
  {
    "@typescript-eslint/no-explicit-any":  // ruleId后面跟数组时, 第一个元素为告警级别, 后面的对象元素为规则特定开关配置
    [
      "error",              //告警级别: 枚举类型, 支持配置为error, warn, off
      {
        "ignoreRestArgs": true   //规则特定的开关配置, 为可选项, 不同规则其下层的配置项不同
      }
    ],
    "@typescript-eslint/explicit-function-return-type": 2,   // ruleId后面跟单独一个数字时, 表示仅设置告警级别, 枚举值为: 2(error), 1(warn), 0(off)
    "@typescript-eslint/no-unsafe-return": "warn"            // ruleId后面跟单独一个字符串时, 表示仅设置告警级别, 枚举值为: error, warn, off
  },
  "overrides":      //针对特定的目录或文件采用定制化的规则配置
  [
    {
      "files":   //指定需要定制化配置规则的文件或目录
      [
        "entry/**/*.ts"   //字符串类型
      ],
      "excluded":
      [
        "entry/**/*.test.js" //指定需要排除的目录或文件, 被排除的目录或文件不会被检查; 字符串类型
      ],
      "rules":   //支持对overrides外公共配置的规则进行修改、去使能, 或者新增公共配置以外的规则; 该配置将覆盖公共配置
      {
        "@typescript-eslint/explicit-function-return-type":  // ruleId: 枚举类型
        [
          "warn",     //告警级别: 枚举类型, 支持配置为error, warn, off; 覆盖公共配置, explicit-function-return-type告警级别为warn
          {
             allowExpressions: true    //规则特定的开关配置, 为可选项, 不同规则其下层的配置项不同
          }
        ],
        "@typescript-eslint/no-unsafe-return": "off"   // 覆盖公共配置, 不检查no-unsafe-return规则
      }
    }
  ]
}
```

## 进行代码检查

在已打开的代码编辑器窗口单击右键选择**代码静态检查**，或在工程管理窗口中鼠标选中单个或多个工程文件/目录，右键选择**代码静态检查** **> 全量检查**执行代码全量检查。如只需对Git工程中增量文件（包含新增/修改/重命名）进行检查，右键选择**代码静态检查** **>** **增量检查**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/iSv4yoeBSMmy5_CZWpZvfQ/zh-cn_image_0000002798591102.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E86C72D64AC2F70FA9D0F78D4E5EE1204AEBBB7EE0038EDD513490DAE9F1E2E "单击放大")

**说明** 

* 若未配置代码检查规则文件，直接执行代码静态检查，将按照默认的编程规范规则对.ets文件进行检查。
* 代码静态检查不对如下文件及目录进行检查：
  + src/ohosTest文件夹
  + /src/test文件夹
  + node\_modules文件夹
  + oh\_modules文件夹
  + build文件夹
  + hvigorfile.ts文件
  + BuildProfile.ets文件

## 查看/处理代码检查结果

**查看检查结果：**

扫描完成后，在底部工具面板查看检查结果，具体包括：

* 单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/tAb1wYfHSz26IUKfFNnNRw/zh-cn_image_0000002798751024.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDD102625633A5C8D90EF8E68AFD4F95750E2D3453555B65682A50F5AE97E2AE "单击放大")图标，查看可修复的代码；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/iXJxu9-8T3OEqNdgBCv1qg/zh-cn_image_0000002798751020.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=25AB6696D94E5F75599D4AA49B5F776AABC6A165091FCFAF4F9CC31D710AD8FF "单击放大")图标，可以一键式批量修复，并刷新检查结果；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/AxlAjHfnTgKmFmovB8_uFw/zh-cn_image_0000002827190949.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=F43C5D1359083E69642492796E53E4D6478DA01FB87BF93B41CF2DE282C88D31 "单击放大")图标，可以重新进行检查；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/a346z3SAQDCU-qGW-Yj-1g/zh-cn_image_0000002798591104.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=02C5C417C96DD33C39460DB5A21540C95F1DDFE1D8F9698001CE5A2C25EEF7DB "单击放大")图标，可以收起或者展开检查结果。
* 点击不同告警等级，可分别查看对应告警级别的信息，其中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ZzjzoZKSTCKjBUs0l-0brA/zh-cn_image_0000002827030995.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=23461044866B8CD75D7C63CE5C077770518B878C8870E16999E3C48A878BF795 "单击放大")表示错误、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/y_RmHhBJTNWpTtAFKSsUIQ/zh-cn_image_0000002798591106.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=04E5774CC857A3A11F917DE3DBBE59AE7067A933352278F26C79BA15A58F5D51 "单击放大")表示警告、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/e6cwsst_Tz6dlqRmloLcMw/zh-cn_image_0000002827030993.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=52394EF4CB116108B250971EC1176A451E8559B172E1B7BA747CE28BA60E8CC4 "单击放大")表示建议。
* 点击**按场景筛选**下拉菜单，可以筛选不同规则的检查结果。
* 选中某条告警结果，可以在右侧**缺陷详情**查看告警对应的规则详细说明，其中包含正向和反向示例，并根据其中的建议修改代码。
* 双击某条告警结果，可以跳转到对应代码缺陷位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/LPJNpWYVQjWfgHjWQA5Jgg/zh-cn_image_0000002827030991.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF020BF4513997E665C72366995BB3B96E80984D078B33BD8BBD78AD1ABF3C0 "单击放大")

**屏蔽告警信息：**

* 在某些特殊场景下，若扫描结果中出现误报，鼠标悬浮在该条告警结果后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/-kvLPU2yTYCHj8_aR-e5bQ/zh-cn_image_0000002827190951.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=254C79224392691E8AA1D43C5A343B909963DBB1EB3D82FAD742A8C3150B21AC "单击放大")图标，可以忽略对告警所在行的code linter检查；或勾选多条待屏蔽的告警，点击工具面板![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/sQcasS7dTlWGowM30PzD4g/zh-cn_image_0000002798751022.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=55541EEE99688DE8BC2688B2A7C6A30951B689077CDBDE379936F31EBE645F1B "单击放大")图标批量执行。
* 在文件顶部添加注释/\* eslint-disable \*/可以屏蔽整个文件执行code linter检查，在eslint-disable 后加入一个或多个以逗号分隔的规则Id，可以屏蔽具体检查规则。
* 在需要忽略检查的代码块前后分别添加/\* eslint-disable \*/和/\* eslint-enable \*/添加注释信息，再执行Code Linter，将不再显示该代码块扫描结果；在待屏蔽的代码行前一行添加/\* eslint-disable-next-line \*/，也可屏蔽对该代码行的codelinter检查。

**导出检查结果：**点击工具面板![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/9c0UdaFuS3-6wcgOljPfUA/zh-cn_image_0000002827190947.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=95C6E8CD44E4AE40022C1381ABF476CEE4C37BC8E9DEC6A6528F2993C88721F8 "单击放大")图标，即可导出检查结果到csv文件，包含告警所在行，告警明细，告警级别等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/TNrzfkOARF-VlLFtkpeO6Q/zh-cn_image_0000002798591100.png?HW-CC-KV=V1&HW-CC-Date=20261210T084758Z&HW-CC-Expire=31536000000&HW-CC-Sign=6577F72B97DE522A032D63B893309B9B20E56CB33EC57CD929811F2AB5281FAB "单击放大")
