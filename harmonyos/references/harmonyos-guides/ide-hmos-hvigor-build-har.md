---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-har
title: 构建HAR
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 配置构建流程 > 构建HAR
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:58+08:00
doc_updated_at: 2026-12-22
content_hash: sha256:5e8a63b588a13563ce0e383333cb5cec7f942f6c3d1a143261de6c93fc21b01d
---

构建模式：鸿蒙电脑DevEco Studio默认提供debug和release两种构建模式，同时支持开发者自定义构建模式。

产物格式：构建出的HAR包产物分为包含源码的HAR、包含js中间码的HAR以及包含字节码的HAR三种产物格式。

DevEco Studio默认构建字节码HAR，用于提升发布产物的安全性。

## 约束与限制

HAR自身的构建不建议引用本地模块，可能导致其他模块依赖该HAR包时安装失败，如果安装失败，需要在工程级oh-package.json5中配置[overrides](ide-hmos-oh-package-json5.md#section112461629142313)。

## 创建模块

1. 新建工程，工程创建完成后，新建“Static Library”模块。模块创建方法可参考[添加模块](ide-hmos-add-new-module.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/-UwQH4fSQbGLIIByAdtEYw/zh-cn_image_0000002810327012.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=3550D659CB23B25396E9A7EE97D0896B1E618EF33B9C89137552BB8625A6C67B "单击放大")
2. 编写代码。

   ```txt
     library  // HAR根目录
     ├─libs  // 存放用户自定义引用的Native库，一般为.so文件
     └─src
     │   └─main
     │     ├─cpp
     │     │  ├─types  // 定义Native API对外暴露的接口  
     │     │  │  └─liblibrary  
     │     │  │      ├─index.d.ts
     │     │  │      └─oh-package.json5 
     │     │  ├─CMakeLists.txt  // CMake配置文件  
     │     │  └─napi_init.cpp  // C++源码文件
     │     └─ets  // ArkTS源码目录
     │     │  └─components
     │     │     └─MainPage.ets
     │     ├─resources  // 资源目录，用于存放资源文件，如图片、多媒体、字符串等  
     │     └─module.json5  // 模块配置文件，包含当前HAR的配置信息  
     ├─build-profile.json5  // Hvigor编译构建所需的配置文件，包含编译选项
     ├─hvigorfile.ts  // Hvigor构建脚本文件，包含构建当前模块的插件、自定义任务等
     ├─Index.ets  // HAR的入口文件，一般作为出口定义HAR对外提供的函数、组件等   
     └─oh-package.json5  // HAR的描述文件，定义HAR的基本信息、依赖项等
   ```
3. 在oh-package.json5中“main”字段定义导出文件入口。若不设置“main”字段，默认以当前目录下Index.ets为入口文件，依据.ets>.ts>.js的顺序依次检索。以将ets/components/MainPage.ets文件设置为入口文件为例：

   ```ts
   {
     "main": "./src/main/ets/components/MainPage.ets",
   }
   ```

## 字节码HAR

默认产物是包含字节码的HAR包，其中包含abc字节码、资源文件、配置文件、readme、changelog声明文件、license证书文件，提升发布到ohpm中心仓产物的安全性。

字节码HAR包中包含的是编译后的abc字节码，当字节码HAR被其他应用模块(HAP/HSP)依赖时，执行应用模块的编译构建，不需要再对依赖的HAR进行语法检查和编译等操作，相比源码HAR，可以有效提升应用模块的编译构建效率，提高安全性，降低代码泄露的风险。

**说明** 

由于构建字节码HAR需要生成二进制的格式，所以单独构建字节码HAR会比构建非字节码HAR耗时更多。

### 收益

* 字节码HAR可以降低代码泄露的风险，增加反编译获取代码逻辑的难度。

* 采用ArkTS/TS语言开发的字节码HAR，被HAP/HSP集成时，可以减少语法检查、转换的耗时，提高构建性能。
* 字节码HAR可以减少编译时node的进程占用，有效降低内存占用。
* 通过其他代码生成工具生成的js语言HAR包，编译构建成字节码HAR后，被HAP/HSP集成时，可以减少编译阶段处理的文件和代码数量，降低内存，提高构建性能。

### 使用场景

从功能上来说所有的源码HAR包都可以按照任意顺序切换成字节码HAR。但是由于字节码HAR编译和集成的特点，按照推荐场景或顺序来逐步切换字节码HAR可能会获得比较好的性能、内存收益。以下场景中推荐切换使用字节码HAR：

* 适用于SDK厂商对外提供SDK，以及高安全的场景，字节码HAR可以降低源码泄露的风险。
* 采用multi-repo的开发模式，在被主工程合并集成时，所有依赖的HAR均可以发布成字节码HAR，从而提高主HAP的构建效率。
* 采用mono-repo的开发模式，工程中含有单个代码文件较大，或通过代码生成工具生成的代码量较大的ArkTS/TS/JS 的二方、三方SDK(HAR包)时，可考虑将这些HAR包构建成字节码HAR。
* 对内存要求较高的场景，可以通过切换字节码HAR，降低内存的占用。
* 通过ArkTS/TS/JS编写的HAR，且在依赖链条中处于较为底层的叶子节点，含有较少的源码依赖时，切换为字节码HAR会有较好的收益。

### 约束与限制

* 字节码HAR使用的依赖需要配置在本模块的oh-package.json5的dependencies或dynamicDependencies中，如果不配置，后续字节码HAR被集成时可能会出现运行时异常。如果出现异常，部分场景可通过在hvigor-config.json5中配置ohos.byteCodeHar.integratedOptimization后重新编译，具体请参考[编译行为差异说明](ide-hmos-hvigor-dependencies.md#section957371853712)。
* 字节码HAR的oh-package.json5中配置的依赖名和依赖包的包名（即包内oh-package.json5中的name）需要保持一致。
* 依赖字节码HAR包时，该工程的build-profile.json5中的[useNormalizedOHMUrl](ide-hmos-hvigor-build-profile-app.md#section13181758123312)必须设置为true。
* HAP/HSP/HAR依赖字节码HAR包时，HAP/HSP/HAR的oh-package.json5中配置的依赖名和字节码HAR包的oh-package.json5中的name需要保持一致。
* HAP/HSP/HAR代码中import使用字节码HAR包时，`import xxx from 'yyy'`的依赖名yyy要和本模块oh-package.json5中配置的依赖名保持一致（包括大小写）。
* 依赖字节码HAR包时，字节码HAR的compatibleSdkVersion不能大于工程的compatibleSdkVersion。

### 操作步骤

1. 将工程级build-profile.json5的useNormalizedOHMUrl设置为true。

   **说明** 

   工程级build-profile.json5中useNormalizedOHMUrl字段默认为true，byteCodeHar缺省值为true。

   ```json5
   {
     "app": {
       "products": [
         {
            "buildOption": {
              "strictMode": {
                "useNormalizedOHMUrl": true
              }
            }
         }
       ]
     }
   }
   ```
2. 在HAR模块的build-profile.json5中，将byteCodeHar设置为true。

   ```json5
   {
     "buildOption": {
       "arkOptions": {
         "byteCodeHar": true
       }
     }
   }
   ```
3. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/t7b-L5jfQjGn0gwRO9Oqcg/zh-cn_image_0000002838366953.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE4C1B352F60BE588B4C3FE610B0C7B37CA84A526A4651D7B1A7962CB1FBB244)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/-mq3r5voRk-B_vxGtF6UjA/zh-cn_image_0000002838446959.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6EA768CAA95D5C1C72BF3DA6674C77A3C90BDD86CB192E4C0F8B76F5891CC6E)，选择**Product配置** **> 构建模式**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/gsRWGfQUTn6bjSFqPBUULw/zh-cn_image_0000002838366947.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=A41301829483E98713C5F5EE14006FA506777CADE250C388F4A0AA5CEFE7468B)
4. （可选）在构建模式为release时，为保护代码资产，建议开启混淆，在模块级build-profile.json5文件的release的buildOptionSet配置中，将obfuscation/ruleOptions下的enable字段设置为true。混淆相关能力和具体规则请参考[混淆加固](ide-hmos-build-obfuscation.md)。

   ```json5
   {
     "apiType": "stageMode",
     "buildOption": {
     },
     "buildOptionSet": [
       {
         "name": "release",
         "arkOptions": {
           // 混淆相关参数
           "obfuscation": {
             "ruleOptions": {
               // true表示进行混淆，false表示不进行混淆。
               "enable": true,
               // 混淆规则文件
               "files": [
                 "./obfuscation-rules.txt"
               ]
             },
             // consumerFiles中指定的混淆配置文件会在构建依赖这个library的工程或library时被应用
             "consumerFiles": [
               "./consumer-rules.txt"
             ]
           }
         },
       },
     ],
     "targets": [
       {
         "name": "default"
       }
     ]
   }
   ```
5. （可选）如果开发者希望自定义打包到HAR产物中的文件，可在HAR模块的build-profile.json5文件中，配置include或exclude字段，支持glob语法。

   ```json5
   "buildOption": {
     "packingOptions": {
       "asset": {
         "include": ["./src/router.json5","router.json5"],    // 配置打包到HAR产物中的文件
         "exclude": ["./config/*"]     // 配置不打包到HAR产物中的文件
       }
     }
   }
   ```

   **说明** 

   * 配置include字段时，以下目录不生效，即不会被打包到产物中：node\_modules、oh\_modules、.preview、build、.cxx、.test。
   * 配置exclude字段时，以下文件不生效，默认会打包：oh-package.json5。
6. 选中HAR模块的根目录，点击鼠标右键 **> 构建模块**启动构建。

   **说明** 

   若修改了HAR模块级oh-package.json5文件的version字段，请先执行**构建 > 清理项目**操作，再重新进行构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/l_cyim2cRlyADtCSutB4Vw/zh-cn_image_0000002838446967.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=964BD90A92BF0181AC1703A5E3D2E0D2081C2DE2CBC4E7C45BD2755A58BE3F21)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/W-pLnIErTfOCx_54arrYTg/zh-cn_image_0000002838366935.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=291D7231BFB1A4509033C4EAB524D1AAB2FD01A8CE0EA8F956EB599A653AA202)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/tY0Tn1AZSku7NvzhViDUvg/zh-cn_image_0000002810167032.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DD1856FA76619149D943236707F8667D60B370A8DADE9A0B6A72C8312D2BAAA)

## 源码HAR

### 以debug模式构建

产物是包含源码的HAR包，其中包含源码、资源文件以及配置文件等，方便开发者进行本地调测，不包含build、node\_modules、oh\_modules、.cxx、.preview、.hvigor、.gitignore、.ohpmignore、.gitignore/.ohpmignore中配置的文件、cpp工程的CMakeLists.txt。

**说明** 

* 源码HAR包中包含源代码，请谨慎分发，避免造成源代码泄露。

1. 在HAR模块的build-profile.json5中，将byteCodeHar设置为false。

   ```json5
   {
     "buildOption": {
       "arkOptions": {
         "byteCodeHar": false
       }
     }
   }
   ```
2. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/ZvgLKmpPR0CO9J6sU46Qcw/zh-cn_image_0000002838366945.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACB2F08802DD90CE6A9F91246ECA1CEEC66FC5F4B9A0D9C56464B33BBFC4D39B)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/o5AR2KjeQBWtuAAA2yXZ6g/zh-cn_image_0000002810327022.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=942A78664BF9EF6B9A7C9BC678B9B5A72CFAFC6456F5B13EE032CF251D6111D9)，选择**Product配置**，**构建模式**选择**debug**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/67hiX926SkqXyqS0PXg-Xw/zh-cn_image_0000002838446965.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B039F5F54C69AF8149F548E9AD5B74C0B481073CD0194B0ADDDDBF108861F1A)
3. （可选）若部分工程源文件无需构建到HAR包中，可在模块目录下新建.ohpmignore文件，或者在模块目录下的.gitignore文件中，配置打包时要忽略的文件，.ohpmignore文件中支持正则表达式写法，.gitignore文件中支持glob语法。DevEco Studio构建时将过滤掉.ohpmignore或.gitignore文件中所包含的文件/文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/aiefABDwTkixDiOFDMSmjg/zh-cn_image_0000002810327014.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC6B6533E599D670AAA5872E2D8989715DDB28F769460A5A55B7E1CA26149D06)
4. （可选）如果开发者希望自定义打包到HAR产物中的文件，可在HAR模块的build-profile.json5文件中，配置include或exclude字段，支持glob语法。配置include或exclude字段后，.gitignore和.ohpmignore文件将不再生效。

   ```json5
   "buildOption": {
     "packingOptions": {
       "asset": {
         "include": ["./src/router.json5","router.json5"],    // 配置打包到HAR产物中的文件
         "exclude": ["./config/*"]     // 配置不打包到HAR产物中的文件
       }
     }
   }
   ```

   **说明** 

   * 配置include字段时，以下目录不生效，即不会被打包到产物中：node\_modules、oh\_modules、.preview、build、.cxx、.test。
   * 配置exclude字段时，以下文件不生效，默认会打包：oh-package.json5。
5. 选中HAR模块的根目录，点击**鼠标右键 > 构建模块**启动构建。

   **说明** 

   若修改了HAR模块级oh-package.json5文件的version字段，请先执行**构建 > 清理项目**操作，再重新进行构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/hcMXKTFZQmuPiWqyQHRhRQ/zh-cn_image_0000002810327004.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB2040350DD33E9C78FE61519FDC91E1664E98A7EA4F81F023A1109956EDE513)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/hSMPdUuhSlWdANsKe36Jpw/zh-cn_image_0000002810327010.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAF73E99CF61AA839649EFDE6E9E25685F4C3FD453CD66F5CC615B91AA63BBD3)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/hIHDU9bGQTaMVXnyIqSSdQ/zh-cn_image_0000002810167034.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=416FC0536DFFC6102D8FFC7D3D75A6B0D76B3434B1CBA2F493DE406862C85C8C)

### 以release模式构建

DevEco Studio默认不开启混淆，以release模式构建时，构建产物和debug模式相同，请参考[以debug模式构建](ide-hmos-hvigor-build-har.md#section197792874110)。

为保护代码资产，建议开启混淆，开启后，构建产物是包含js中间码的HAR包，其中包含源码混淆后生成的js中间码文件、资源文件、配置文件、readme、changelog声明文件、license证书文件，用于发布到ohpm中心仓。

1. 在HAR模块的build-profile.json5中，将byteCodeHar设置为false。

   ```json5
   {
     "buildOption": {
       "arkOptions": {
         "byteCodeHar": false
       }
     }
   }
   ```
2. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/fVMbX99JT0K6H8IB0D9Pkw/zh-cn_image_0000002838366933.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=C537052320CEBC21DABC8A0B03FF7CAF2034C9A3C368E2EF2617B5928A80A394)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/BoP3L6KTQtK7jjGlxcMqLQ/zh-cn_image_0000002810327008.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=607457D8911FA13AEB509CE2EC73F07F2230560689B3859CB927AA24CA3BDD69)，选择**Product配置**，**构建模式**选择**release**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/3ELjWuu4SbK9WniNuQ1hWQ/zh-cn_image_0000002838446947.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA21B97DBE164986A41C25377A01B7C7F2AFB1954A2BC79365672E1BF7CCA29)
3. 在构建模式为release时，为保护代码资产，建议开启混淆，在模块级build-profile.json5文件的release的buildOptionSet配置中，将obfuscation/ruleOptions下的enable字段设置为true。混淆相关能力和具体规则请参考[混淆加固](ide-hmos-build-obfuscation.md)。

   ```json5
   {
     "apiType": "stageMode",
     "buildOption": {
     },
     "buildOptionSet": [
       {
         "name": "release",
         "arkOptions": {
           // 混淆相关参数
           "obfuscation": {
             "ruleOptions": {
               // true表示进行混淆，false表示不进行混淆。
               "enable": true,
               // 混淆规则文件
               "files": [
                 "./obfuscation-rules.txt"
               ]
             },
             // consumerFiles中指定的混淆配置文件会在构建依赖这个library的工程或library时被应用
             "consumerFiles": [
               "./consumer-rules.txt"
             ]
           }
         },
       },
     ],
     "targets": [
       {
         "name": "default"
       }
     ]
   }
   ```
4. （可选）如果开发者希望自定义打包到HAR产物中的文件，可在HAR模块的build-profile.json5文件中，配置include或exclude字段，支持glob语法。

   ```json5
   "buildOption": {
     "packingOptions": {
       "asset": {
         "include": ["./src/router.json5","router.json5"],    // 配置打包到HAR产物中的文件
         "exclude": ["./config/*"]     // 配置不打包到HAR产物中的文件
       }
     }
   }
   ```

   **说明** 

   * 配置include字段时，以下目录不生效，即不会被打包到产物中：node\_modules、oh\_modules、.preview、build、.cxx、.test。
   * 配置exclude字段时，以下文件不生效，默认会打包：oh-package.json5。
5. 选中HAR模块的根目录，点击鼠标右键 **> 构建模块**启动构建。

   **说明** 

   若修改了HAR模块级oh-package.json5文件的version字段，请先执行**构建 > 清理项目**操作，再重新进行构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UfbwB-O1T9qOPBctdYUlZg/zh-cn_image_0000002810167018.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF51078DE6DCF78ADD414708754265B8C9AA1FDCC26A47C5332E912DCF47E6A3)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_NnjVdJXT8SIUWo7V6rY0Q/zh-cn_image_0000002810167026.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=B619AF1F8F46AC15829586D7C1EED6A423177EED6A78EBBCEDED826512DD6D72)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/bTz-xCMkTESnHYKwYUYQMA/zh-cn_image_0000002838446945.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EB2EBE7465CC334B3D95837E33A458CBCC61CC07FEB324A0EFDB0E37698EF3B)

## 多HAR合并打包

SDK厂商在对外发布SDK（HAR包）时，有时需要隐藏内部实现细节及依赖，仅暴露必要的接口。Hvigor支持将字节码HAR及其所有依赖合并打包，生成一个无外部依赖、可直接使用的独立HAR包。

### 配置方法

在HAR模块的build-profile.json5文件中，配置bundle字段可以实现多HAR合并打包的能力。bundle下包含bundledDeclare和bundledAllDependencies两个字段，是[bundledDependencies](ide-hmos-hvigor-build-profile.md#section8368152412552)的增强版。使用时，不能同时配置bundle和bundledDependencies。

```json5
// HAR模块build-profile.json5
"buildOption": {
  "arkOptions": {
    "bundle": {
      "bundledDeclare": true,
      "bundledAllDependencies": true
    }
  }
}
```

**表1** bundle字段说明

| 字段名称 | 类型 | 可选/必选 | 含义 |
| --- | --- | --- | --- |
| bundledDeclare | 布尔值 | 可选 | 构建字节码HAR或HSP时，是否生成bundle化的声明文件。   * true：生成。 * false（默认值）：不生成。   说明：  bundledDeclare开启后，产物HAR中，默认只会生成oh-package.json5中main字段和oh-exports字段所指向源码文件的声明文件。如未配置oh-exports字段，则只生成main字段源码的声明文件。 |
| bundledAllDependencies | 布尔值 | 可选 | 构建字节码HAR时，是否将所有依赖打包到产物中。   * true：打包。 * false（默认值）：不打包。 |

**说明** 

* bundledAllDependencies会将dependencies和dynamicDependencies所有依赖都打包，而bundledDependencies只会将dependencies和dynamicDependencies依赖的源码HAR打包。
* bundledAllDependencies为true，devDependencies中配置的HAR包的资源/so不会打包。
* bundledAllDependencies为true，bundledDeclare也必须配置为true。
* bundledAllDependencies为true，且hvigor-config.json5的ohos.byteCodeHar.integratedOptimization为true时，工程级oh-package.json5中的本地模块依赖的资源/so不会打包。
* bundledAllDependencies为true，依赖中不支持配置HSP类型的依赖。
* bundledAllDependencies为true，若依赖没有被调用，则最终会被裁剪，不会打包到最终的HAR中。

### 使用效果说明

关于bundledDeclare字段的使用效果，示例代码如下：

```json5
// oh-package.json5
"dependencies": {
  "shop": "1.0.0"
}
```

```ets
// Index.ets
export { live } from './src/main/ets/components/Live';
export { shop } from 'shop';
```

* bundledDeclare不配置，或配置为false时，编译的字节码HAR或者编译HSP生成的HAR中的声明文件如下：

  ```ets
  // Index.d.ets
  export { live } from './src/main/ets/components/Live';
  export { shop } from 'shop';
  ```
* 配置bundledDeclare为true后编译：

  ```ets
  // Index.d.ets
  export declare function live(game: string): void;
  export declare function shop(product: string): void;
  ```

关于bundledAllDependencies字段的使用效果，示例代码如下，以live模块为例：

```json5
// oh-package.json5
"dependencies": {
  "shop": "1.0.0"
}
```

```ets
// Index.ets
export { live } from './src/main/ets/components/Live';
export { shop } from 'shop';
```

将bundledAllDependencies配置为true（此时bundledDeclare也必须配置为true）编译，除了Index.d.ets会被bundle合并外，依赖的shop源代码文件也会被合并到live的modules.abc中，资源文件/so文件也会合并打包到live包中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/ct4rQVYjSd60UPGJGexFdQ/zh-cn_image_0000002838366943.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=6925E44C89822C23F54775215E08FC75FF90485071F71A73AF112466345C822E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/veReF9JwRGyovSMqY2Ic9Q/zh-cn_image_0000002838446961.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=66B17D63485B5AB45AA45C1396BAC61B2ABD75CAC1AA7B823687264F6C0FB8B7)

配置bundledAllDependencies为true后，HAR包的oh-package.json5中的dependencies也会被消除：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/LMTr0do-RWmE7nNMlbAFjg/zh-cn_image_0000002838366941.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A69D82CAD71C8B4914A4FFA5586625E3A8B5E941F98A51EB5864A38CEE68B5)

## 字节码HAR定制修改部分源码的实践

SDK使用方在使用SDK时，有时希望对SDK进行定制化开发，以满足自身业务诉求。针对该场景，DevEco Studio提供替换abc中部分文件的能力。SDK提供方提供SDK（字节码HAR包）和部分源码文件，SDK使用方修改源码文件后，编译时Hvigor会替换掉SDK中的同名文件。

### 约束与限制

SDK使用方修改源码文件时，需要遵循以下约束条件。

**修改范围约束：**

* 从提供方拷贝过来的文件名、资源名、方法名：支持新增，不支持修改、删除。
* 不支持C++源码的修改替换。
* 仅支持HAR的源码修改，不支持HAP和HSP的源码修改替换。

**工程配置约束：**

* hvigor-config.json5文件的properties下不能将ohos.compile.lib.entryfile配置为true。
* 如果工程中存在其他模块引用了提供方SDK，则需要在工程级oh-package.json5文件中配置[overrides字段](ide-oh-package-json5.md#section13977152601510)，改成本地依赖方式。
* 不允许额外修改HAR模块的配置文件，包括oh-package.json5和module.json5。

**其他：**

* 使用该功能后，会遍历源码目录，将.d.ets和.d.ts文件打包到HAR产物中，请不要将重要信息存放在.d.ets和.d.ts文件中。

### 操作步骤

**SDK提供方：**提供SDK（即字节码HAR包），并提供待修改部分的源码文件。

**SDK使用方：**

新增HAR模块A，要求模块A的packageName（oh-package.json5的name字段）和moduleName（module.json5的name字段）与提供方的SDK相同，将模块A中的MainPage.ets源码文件删除，并拷贝提供方SDK中所有的声明文件、需要修改的源码文件、abc文件、和资源相关文件到模块A中，具体如下。

1. 源码：
   1. 声明文件：将src/main/ets目录拷贝到模块A中，保持原目录结构不变。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/1i1FETHCREuHzWjZi_hqTQ/zh-cn_image_0000002838366949.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6BDF7AFF8D852E49097CB67392D851046DA3B12BC20BD947219E5F87005F90F "单击放大")
   2. 需要修改的源码：按照提供方SDK中的目录层级增加需要修改的源码文件，保持和提供方目录结构一致。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ERKeV-kzTC-fgUvKgLjfBg/zh-cn_image_0000002838446951.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF917D84C3B2180BD8B43EAF6F19700CA2117AD4A9CE3BEB37E3839C06A801D "单击放大")
2. 资源文件：

   使用提供方SDK中的resources目录覆盖模块A中的resources目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/SkpbwFSvR6m3I1CvkS_haA/zh-cn_image_0000002810327020.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=6819A69453F9303A6052449D5510A5C37A151E1E4790305DA57C2D86FA4E1B33 "单击放大")
3. 配置文件：
   1. 将提供方SDK的依赖配置（oh-package.json5中的dependencies字段）拷贝到模块A的依赖配置中。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/fgUufcjOS9mCCoupxDK9cA/zh-cn_image_0000002838366951.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE2DABD457E45D4C70AC8C949925780B7A5C2BC3431BFB164F550756A345D8A1 "单击放大")
   2. 如果需要修改ability的srcEntry文件，就需要将提供方SDK中module.json对应的ability字段拷贝到模块A的module.json5的abilities中，再对ability的srcEntry文件进行修改。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/VT1XEG5fTh66AawL0FVdXA/zh-cn_image_0000002838366955.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=042480472631B8ED4D8770693058C9E48525B7457FB8D3DD54E9A4F5789300A6 "单击放大")
4. abc文件：

   将提供方SDK中的modules.abc文件拷贝到模块A目录下，并在模块A的build-profile.json5文件中新增customizedOptions > basePackage字段，指定abc文件的相对路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/YCEdJJFFSp6vCpDK2YAduw/zh-cn_image_0000002838366937.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=015B11E5E1A87D9D8C8B629F2325096495A04B34428D0C9AE66642367A6664E8 "单击放大")

   ```json5
   "buildOption": {
       "packingOptions": {
         "customizedOptions": {
           "basePackage": "./basePackage/modules.abc"   // 相对路径
         }
       }
     },
   ```
5. 混淆规则：

   模块A的混淆规则需要继承提供方SDK中的混淆规则。建议提供方SDK关闭混淆，如开启，模块A需要配置以下保留选项。

   1. 将MainPage和需要修改的文件名配置保留选项。
   2. 中间自动生成的文件moduleInfo.ts及其父目录均需要配置保留选项。
6. 修改代码后，选中模块A，点击**鼠标右键** **> 构建模块**，编译出修改后的字节码HAR。
