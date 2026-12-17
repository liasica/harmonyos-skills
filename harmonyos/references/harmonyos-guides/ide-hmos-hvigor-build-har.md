---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-har
title: 构建HAR
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 配置构建流程 > 构建HAR
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:48+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:db5f2ecd4645c2032b251cceb8ae91ae571e2e1913737650a55af6fe339071be
---

构建模式：鸿蒙电脑DevEco Studio默认提供debug和release两种构建模式，同时支持开发者自定义构建模式。

产物格式：构建出的HAR包产物分为包含源码的HAR、包含js中间码的HAR以及包含字节码的HAR三种产物格式。

DevEco Studio默认构建字节码HAR，用于提升发布产物的安全性。

## 约束与限制

HAR自身的构建不建议引用本地模块，可能导致其他模块依赖该HAR包时安装失败，如果安装失败，需要在工程级oh-package.json5中配置[overrides](ide-hmos-oh-package-json5.md#section112461629142313)。

## 创建模块

1. 新建工程，工程创建完成后，新建“Static Library”模块。模块创建方法可参考[添加模块](ide-hmos-add-new-module.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Dd15xraQQhqxjwCC3PWCXQ/zh-cn_image_0000002810327012.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D85FF341275111C73AFD12A853F649CD6FB40A527A504FE9F025FDDCB3ED134 "单击放大")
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
3. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/6R-5D92XR2aa31s8eaoj-A/zh-cn_image_0000002838366953.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A3C2EDC77EABE624D486DCD0C0D13FDDBCB1D6DBDFF1C484DF9ACE17BDDAFB)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/dSPzfNxIQAmmPwFOS8Bxmw/zh-cn_image_0000002838446959.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9024624F4F1F933FA9C1919B9B3152750D8EB78ECD5E5634DA9EE8BC5D0482D3)，选择**Product配置** **> 构建模式**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wArpOenoSdOc6nc4D13Rgw/zh-cn_image_0000002838366947.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AE34D9266CF9B85281B937BF479620FA84DF3437813341E1C2F9B9FFC31CBE4)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/MR3knrqMTaOGCgrrnYXvEQ/zh-cn_image_0000002838446967.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8871E0E2DC2F35B455FA7F43892832E80B0D09D3B57294ECE7EC36C796756EE4)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/D1E7I_RBRlu3xt9o54m4kw/zh-cn_image_0000002838366935.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=09173C739572648FDDA4D44892A0A0D2EE4125B0F48FE3E7D7C9260F25F4EB5C)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/tFoHxJ46Tl-aQ3D7Yt90UA/zh-cn_image_0000002810167032.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=243E43E2C29217DA7EFC5AB670ABB6EC08ABEA8BEB44472B3BD6A81197946A65)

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
2. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/HtlnLUzvS_OlX5JaNCHAjA/zh-cn_image_0000002838366945.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5C3860271E82C92DA7A53002AEE74FC6B1F8F0E4EA7C9D196A963515D9CE6AB)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/qZKTFn7NT5-4t5A8csK-yA/zh-cn_image_0000002810327022.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B90E63BB1B8C06304B1B94E71D739DD17AD16DA37E691B7EAF48D441410771)，选择**Product配置**，**构建模式**选择**debug**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/uwxVpCQDQr6i2TRrHkrdhQ/zh-cn_image_0000002838446965.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DCE6BA80070AEA143A33DD38D5575A2949E13A82F42C0798A4BDFF10410DDC)
3. （可选）若部分工程源文件无需构建到HAR包中，可在模块目录下新建.ohpmignore文件，或者在模块目录下的.gitignore文件中，配置打包时要忽略的文件，.ohpmignore文件中支持正则表达式写法，.gitignore文件中支持glob语法。DevEco Studio构建时将过滤掉.ohpmignore或.gitignore文件中所包含的文件/文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OFoA9Me7S46ut0Et5B8QJA/zh-cn_image_0000002810327014.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E65EDE79EDFAB81562778EECB88F665FF07B73B649FFBF43CE8D089B05708214)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/mVEPk9z3Rke_ZRmcSGlGqA/zh-cn_image_0000002810327004.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE74CBD1BBA89A6C98E1A522B4C348A50E0EE80C3685C0DEF6187BCC26826293)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/RDUs09bQSfKJfyjRBsVM4A/zh-cn_image_0000002810327010.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C665CAC5761DEC9CA6EC82F9CBAC6735CA9349EAABC36CE274E72CB57E05461)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/2HyOcOx_Sbq-CBeZWtmWkA/zh-cn_image_0000002810167034.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7836935FF88E2E18D4F1D515852015F57F9BCC8C165FFDAE1708B189427EAB97)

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
2. 点击DevEco Studio界面上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/vTqqe3ObTvCyJoLa6iPbBA/zh-cn_image_0000002838366933.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=E14D3D4C57612E7FAFFFC69A86CD7CABDD5EA6F4AD19AEF7B4A90DAE4C31C33A)右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/CbCBGNPiRmie3f7rK4HIxA/zh-cn_image_0000002810327008.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58376016B52B5D82E880C76FD4717E88F8D09DF9FEE6BE812D70343A8CE1151)，选择**Product配置**，**构建模式**选择**release**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/2f6VKpl3QKSZ09-NR4BLmA/zh-cn_image_0000002838446947.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED4C7F1F4B3B0794BE3E48E69D606CFEB986375F405B28C7FE448F36A051CC52)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/NYMoBz__QgO2ca6WW5rIcg/zh-cn_image_0000002810167018.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BCD441B6484482F6F88FCC8422E12AD1FDB060615A69BE7A2C4B30480D9EDEB)

   构建完成后，build目录下生成HAR包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/1JMs10J7SPStz5XeErXytg/zh-cn_image_0000002810167026.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=730F89A122B20B84E5B76D999C29E5A8067139CA9914A03283A05E29C7914C5C)

   HAR包产物解压后，结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/7WVBSZ8rSc-jcN0yFdROLQ/zh-cn_image_0000002838446945.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AF80D9E998210AC821B1083959BEF116294BCF0EF361E9852C3180718FC8F4B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/7zAJGiJuTzWGYPYkkwb2aA/zh-cn_image_0000002838366943.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1134763A1B4A9D45AC999F0D39CBFACD4294F47B27390D85020E34EA3483D96)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/HvuVkaqHSCypYST87aXGmA/zh-cn_image_0000002838446961.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=215123C559919C571FEC4E47C15B629A62CB983E1961136A7DCC96CC13CD8034)

配置bundledAllDependencies为true后，HAR包的oh-package.json5中的dependencies也会被消除：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/NuNzK_FYTcaaoOvZG6wyvw/zh-cn_image_0000002838366941.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=418EB70C443DE3099DA6976B4E277185C7600529C95F3467549516B524E377BA)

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
* 如果工程中存在其他模块引用了提供方SDK，则需要在工程级oh-package.json5文件中配置[overrides字段](ide-hmos-oh-package-json5.md#zh-cn_topic_0000001792256137_overrides)，改成本地依赖方式。
* 不允许额外修改HAR模块的配置文件，包括oh-package.json5和module.json5。

**其他：**

* 使用该功能后，会遍历源码目录，将.d.ets和.d.ts文件打包到HAR产物中，请不要将重要信息存放在.d.ets和.d.ts文件中。

### 操作步骤

**SDK提供方：**提供SDK（即字节码HAR包），并提供待修改部分的源码文件。

**SDK使用方：**

新增HAR模块A，要求模块A的packageName（oh-package.json5的name字段）和moduleName（module.json5的name字段）与提供方的SDK相同，将模块A中的MainPage.ets源码文件删除，并拷贝提供方SDK中所有的声明文件、需要修改的源码文件、abc文件、和资源相关文件到模块A中，具体如下。

1. 源码：
   1. 声明文件：将src/main/ets目录拷贝到模块A中，保持原目录结构不变。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/WXGXt6LwS0OhEICziPGMUQ/zh-cn_image_0000002838366949.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FFD9E4BB1B67F3F19E6454613DB19879F3372BDC7B3E02AD808D63BF3EEE534 "单击放大")
   2. 需要修改的源码：按照提供方SDK中的目录层级增加需要修改的源码文件，保持和提供方目录结构一致。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/H-34AVlsTJGWC9dn17hRqA/zh-cn_image_0000002838446951.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9581D2A239F549144CB7425D7CE144E13C341EF85900140FCD22B72E73379E91 "单击放大")
2. 资源文件：

   使用提供方SDK中的resources目录覆盖模块A中的resources目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/EQbWGWtiTkmRvy_W_UpSMg/zh-cn_image_0000002810327020.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=34784989BE97A1B81EF8943913DBBB97C096A47AF4AC15BAD2968ACC752F4569 "单击放大")
3. 配置文件：
   1. 将提供方SDK的依赖配置（oh-package.json5中的dependencies字段）拷贝到模块A的依赖配置中。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/OpCCkFqjRdGV7s9bocIoAQ/zh-cn_image_0000002838366951.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D59573AE1BAF0B81FC67AE535060C6010B42722FAD9DD0BCB7C265D1C8728A7 "单击放大")
   2. 如果需要修改ability的srcEntry文件，就需要将提供方SDK中module.json对应的ability字段拷贝到模块A的module.json5的abilities中，再对ability的srcEntry文件进行修改。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/7ijr5scpQz6uvIdZLnuhAA/zh-cn_image_0000002838366955.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CF85C4D33E4A9E94792AA803BD59EBA1BF1755F0B59836A1C4504EE43C1642D "单击放大")
4. abc文件：

   将提供方SDK中的modules.abc文件拷贝到模块A目录下，并在模块A的build-profile.json5文件中新增customizedOptions > basePackage字段，指定abc文件的相对路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/H732w8FbRKelpUffA9Eqyw/zh-cn_image_0000002838366937.png?HW-CC-KV=V1&HW-CC-Date=20261217T232747Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C16473A1EFE2312DF0F74EF901F8B380DC49841D13E237CDEA6AA5B03BF6B32 "单击放大")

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
