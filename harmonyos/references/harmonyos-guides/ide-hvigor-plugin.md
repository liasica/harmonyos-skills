---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-plugin
title: 开发Hvigor插件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 扩展构建能力 > 开发Hvigor插件
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:37+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:d793c024bb07ffa721d443dfdf41056722b85b49a902dcc14933fc5382ce5252
---

## 概述

在进行编译构建的过程中，开发者可以通过定制Hvigor插件，扩展构建逻辑，实现个性化的打包流程。

开发Hvigor插件，通常有以下目的：

* 满足自定义任务需求：

  每个项目可能有独特的构建需求和流程，开发插件可以根据项目的具体要求来扩展Hvigor构建的功能。
* 提升构建任务可维护性：

  插件可以将某些复杂的构建逻辑封装在同一个地方，使得项目的构建配置更加清晰和易于维护；插件还可以自动化执行某些特定任务，减少手动干预，确保构建过程一致可靠。
* 提升团队协作效率：

  在团队开发中，开发插件可以确保所有团队成员使用相同的构建流程和标准，减少因个人配置差异导致的问题，从而提升团队协作的效率。

具体到应用场景上，开发插件可以根据不同的构建需求调整编译产物属性，从而实现灵活的构建管理。

**说明** 

建议使用DevEco Studio内置的Node.js，如需另行安装，推荐使用DevEco Studio配套的Node.js版本，具体配套关系请参考[DevEco Studio兼容性配套关系](../harmonyos-releases/ide-overview-releasenote.md)。

## 实现原理

开发Hvigor插件，就是在编译构建的过程中插入开发者需要的自定义任务，将这些自定义任务抽象后封装成可复用的部分，通过输出插件的形式，实现编译构建个性化逻辑的复用和共享分发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/0Ivc4TqdRs6C3l-oL-0-0Q/zh-cn_image_0000002808269308.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABFF52916DCF3CCB1FE95F2FC3FC6F2456EE688C7972A86CFBDF46C3FE801969 "单击放大")

如上图所示，Hvigor插件的工作原理：

1. 开发者编写自定义插件（plugin），在插件中自定义任务（Task），然后在项目构建脚本中应用插件。
2. hvigor-ohos-plugin将默认构建任务和自定义插件任务都装进Hvigor任务流。
3. Hvigor任务流按序执行的过程中，Hvigor在节点处检查，如果有自定义任务注册，执行相应的自定义任务逻辑。

## 开发Hvigor插件方案对比

Hvigor主要提供两种插件开发方式：

* [基于hvigorfile脚本开发](ide-hvigor-plugin.md#section552855418188)
* [基于typescript项目开发](ide-hvigor-plugin.md#section1825121193616)

两种方式的核心逻辑类似，都是使用TS语言编写Task任务方法，区别主要在共享和应用方式上。二者对比如下：

**表1** 开发Hvigor插件的两种方式对比

|  | 插件项目 | 代码开发 | 共享方式 | 插件使用 | 特点总结 |
| --- | --- | --- | --- | --- | --- |
| **基于hvigorfile脚本** | 不创建项目 | 直接编辑工程/模块中hvigorfile.ts文件 | 不发布，复制代码实现共享 | 代码逻辑直接应用于当前工程/模块 | 开发使用快速；共享复用不方便 |
| **基于typescript项目** | 新建npm项目 | 新建custom-plugin.ts文件 | npm打包发布共享，或离线包共享 | hvigor-config.json5中配置插件依赖，或安装离线包 | 易于分发、共享和维护；发布使用流程相对较多 |

开发Hvigor插件涉及的能力，可查阅[扩展构建API](ide-hvigor-apis.md)。

## 基于hvigorfile脚本开发

基于hvigorfile.ts脚本开发的方式，其优点是可实现快速开发，直接编辑工程或模块下hvigorfile.ts即可编写插件代码，不足之处是在多个项目中，无法方便地进行插件代码的复用和共享分发。

从DevEco Studio 6.0.2 Beta1版本开始，在构建脚本中编写代码时，支持代码补全、代码生成、代码重构等代码编辑能力，具体使用方式请参考[代码阅读](ide-editor-overview.md)、[代码生成/补全](ide-code-completion.md)、[代码重构](ide-code-refactoring.md)。

若开发者需要创建新的构建脚本，推荐将这些脚本统一放在工程或模块的scripts目录下，以便与应用代码进行隔离，示例如下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/jELejP6QRFCMsOP65AWfLQ/zh-cn_image_0000002821822881.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB43882C2ADEBCDFAD82E8FE09A3C0398C5822FB9911A8E521C3A7FC3FCD6F4)

以工程级hvigorfile.ts脚本为例，开发步骤如下。

1. 导入模块依赖，更多接口请参考[扩展构建API](ide-hvigor-apis.md)。

   ```ts
   // 工程级hvigorfile.ts
   import { appTasks } from '@ohos/hvigor-ohos-plugin';
   import { HvigorPlugin, HvigorNode } from '@ohos/hvigor';
   ```
2. 编写插件代码，实现HvigorPlugin接口。

   ```ts
   // 工程级hvigorfile.ts
   function customPlugin(): HvigorPlugin {
     return {
       pluginId: 'customPlugin',
       apply(node: HvigorNode) {
         // 插件主体
         console.log('hello customPlugin!');
       }
     }
   }
   ```
3. 在导出声明中使用插件。

   ```ts
   // 工程级hvigorfile.ts
   export default {
     system: appTasks,
     plugins:[
       customPlugin()  // 应用自定义Plugin
     ]
   }
   ```
4. 执行Hvigor命令。

   执行Hvigor命令时，在Hvigor生命周期配置阶段执行插件中的apply方法。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/NeyMZJVQQceHC0iaPaRZgA/zh-cn_image_0000002821742873.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E7B4BEB950C46F8A509291EF2A8561D6CA5717CB4C583E291E4C195D4BBC3B8)

## 基于typescript项目开发

基于typescript项目开发的方式，能够较好地弥补上一小节中使用hvigorfile脚本编写插件代码不易复用和共享分发的问题。因此通常情况下推荐此方式开发。

### 初始化typescript项目

1. 创建一个空目录。

   在命令行工具中使用cd命令进入空目录下。
2. 安装typescript模块。

   ```bash
   // 全局安装TypeScript
   npm install typescript -g
   ```
3. 初始化npm项目。

   执行如下命令，根据命令行指示配置项目。初始化完成后会生成package.json文件。

   ```bash
   // 初始化一个npm项目
   npm init
   ```
4. 生成typescript配置文件。

   执行如下命令生成tsconfig.json文件。

   ```bash
   // 初始化typeScript配置文件
   tsc --init
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/vk3iUUHCRV6GDVwq4_xrVg/zh-cn_image_0000002792862968.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BACA35DABB6AE8E8C59F4257944052A8F585FD46424B917034F5EB87EF5CB4F)
5. 删除verbatimModuleSyntax字段。

   检查tsconfig.json文件是否存在verbatimModuleSyntax字段，如果存在且配置为true，会导致无法使用ESM语法，编译时会报错，因此需要删除该字段。

### 开发插件

1. 配置npm镜像仓库地址，用于安装@ohos/hvigor插件。

   在工程目录下创建.npmrc文件，配置如下信息：

   ```txt
   registry=https://repo.huaweicloud.com/repository/npm/
   @ohos:registry=https://repo.harmonyos.com/npm/
   ```
2. 添加依赖声明。

   打开package.json添加devDependencies配置。

   ```json
   "devDependencies": {
       "@ohos/hvigor": "6.26.2"  // 可从扩展构建API中查看对应的版本号
   }
   ```

   **说明** 

   如果依赖配置在dependencies中，会导致使用插件时编译报错。
3. 安装依赖。

   执行如下命令安装依赖。

   ```bash
   npm install
   ```
4. 编写插件代码。

   在src/plugin目录下创建custom-plugin.ts文件，编写插件代码，更多接口请参考[扩展构建API](ide-hvigor-apis.md)。

   ```screen
   import type { HvigorNode, HvigorPlugin } from '@ohos/hvigor';

   export function customPlugin(): HvigorPlugin {
     return {
       pluginId: 'customPlugin',
       apply(node: HvigorNode) {
         console.log('hello customPlugin!');
       }
     }
   }
   ```
5. 导出插件。

   创建index.ts文件，并在该文件中声明插件方法的导出。由于.ts最终会编译成.js文件，因此需要导出.js文件。

   ```ts
   export { customPlugin } from './src/plugin/custom-plugin.js';
   ```

### 发布插件

typescript项目本质上是一种npm项目，插件发布流程遵循npm发布规范。详情请查询npm官方资料。

发布npm包流程：

1. 配置registry。

   打开工程目录下的.npmrc文件，配置您需要发布的镜像仓库。

   ```txt
   registry=[npm镜像仓库地址]
   ```
2. 生成AccessToken。

   执行如下命令，注册并登录npm仓库，在工程目录下.npmrc文件中自动生成token信息。

   ```bash
   npm login
   ```
3. 编译npm包。

   ```bash
   tsc
   ```

   如果编译时报以下错误，请检查初始化项目时是否[删除了verbatimModuleSyntax](ide-hvigor-plugin.md#li88369101451)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/BTGE8pKnS8WwIDwxydItIA/zh-cn_image_0000002821742869.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE713058BE61E3F48A680E38218465FC9468E910A6DC9698B08DD0FAB822549)
4. 发布npm包。

   执行如下命令，将npm项目打包并发布至镜像仓库。

   ```bash
   npm publish
   ```

### 使用插件

1. 添加依赖。

   在工程下hvigor/hvigor-config.json5中添加自定义插件依赖，依赖项支持离线插件配置。

   ```json5
   "dependencies": {
     "custom-plugin": "1.0.0"   // 添加自定义插件依赖
   }
   ```
2. 安装依赖。
   * 方式1：执行编辑区右上角**Sync** **Now**或执行菜单**File -> Sync and Refresh Project**进行工程Sync后，DevEco Studio将会根据hvigor-config.json5中的依赖配置自动安装。
   * 方式2：使用hvigorw命令行工具执行任一命令，命令行工具会自动执行安装构建依赖。

     ```bash
     hvigorw --sync
     ```
3. 导入插件。

   根据插件编写时基于的node节点，确定导入的节点所在的hvigorfile.ts文件，在hvigorfile.ts中导入插件。

   ```ts
   import { customPlugin } from 'custom-plugin';
   ```
4. 使用插件。

   将自定义插件添加到export default的plugins中。

   ```ts
   export default {
     system: appTasks,  // 以工程级hvigorfile.ts为例
     plugins:[
       customPlugin()  // 应用自定义插件
     ]
   }
   ```
