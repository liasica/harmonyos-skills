---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-source-code-debugging
title: 三方库源码调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > 三方库源码调试
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:05f36d8303e85440f805d7e223d0df032b0af3d46ff76abf504cfd34f712c39c
---

三方共享包分为静态共享包HAR和动态共享包HSP，两种共享包的源码调试方式有所区别，具体请查看以下指导。

## 区分字节码HAR和源码HAR

HAR包分为字节码HAR和源码HAR，同时满足以下两个条件的是字节码HAR，否则是源码HAR，更多关于如何构建源码HAR和字节码HAR的指导请查看[构建HAR](ide-hvigor-build-har.md)。

1. 查看HAR包的ets目录下存在.abc文件。
2. 查看HAR包的oh-package.json5文件，存在byteCodeHar字段并且值为true。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/m4LjJ79KRbaNhk8N3UCXnQ/zh-cn_image_0000002821742671.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=24AEDD3074759C285AAC42018E44FCD6FCE0A7723BAEF94129E96EC39F8876A3)

## 字节码HAR调试

### C++代码调试

如果HAP/HSP引用字节码HAR包，同时HAR包中包含C++代码，参考以下步骤对该HAR包进行调试。

1. 点击**Run > Edit Configurations > Debugger** **>** **Symbol Directories**页签，点击**+**，添加带调试信息的so文件，so文件在{ProjectPath}/{ModuleName}/build/{product}/intermediates/libs/default/arm64-v8a路径下。

   **说明** 

   在工程级或模块级build-profile.json5中添加strip字段并设置为false，可以生成带调试信息的so文件，具体请参考[配置CPP](ide-hvigor-cpp.md#section2182144382320)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/uxyw1pcISPOOUw10WknkBg/zh-cn_image_0000002792862764.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=33063D901C950A24E386E84592CF242AAE40977DBA7993CA96E2FBBC86CF38C3)
2. DevEco Studio调试应用时会优先加载配置的so文件，本地so文件包含调试信息时，可以正常调试源码。由于so的源码文件信息为编译时的文件路径，若与本地的源码文件路径不一致时，需要关联源码文件，有两种方式：
   * 方式一：可以在**LLDB Startup Commands**页签中添加命令做映射，示例如下。

     ```bash
     settings set -- target.source-map {old-path} {new-path}
     ```

     + old-path：编译时的文件路径。
     + new-path：本地的源码文件路径。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/80VwPDqoR5WW8sQAluO0Og/zh-cn_image_0000002792862770.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF9A80E8450D9743FCE1988C1EA5CA045E69A1F1C6D3CC6AC9558B89EF17FEA4)
   * 方式二：当Step Into进入汇编代码后，会弹出源码关联的提示，请点击**Select file**，选择本地对应C++源码进行关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/651twpdQQGS0hPtbWyCloQ/zh-cn_image_0000002821822679.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3ACAB646AEB020F42B024614218F178A7AE9856E55AAE49291163AC6D8204B5)

### ArkTS代码调试

假如在工程A（HAR包工程）中以debug模式编译得到字节码HAR包，工程B（主工程）中引用该字节码HAR包，并且本地有HAR包的源码，要调试该字节码HAR，有两种方式：在主工程中调试或在HAR包工程中调试。

**说明** 

release模式编译的字节码HAR不支持调试。

* **方式一：在主工程中调试。**
  1. 在主工程中导入字节码HAR对应的模块，确保模块的层级目录与HAR包工程的保持一致，例如HAR模块都在工程根目录下。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/oUbnFosHTCi5bM7QuDv-mA/zh-cn_image_0000002793022738.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC50D68D9239E57B84FE1C8EE9037A48C57BD2A94303C110ADB4E6450A07AFA5)
  2. 导入成功后，由于debug模式编译的字节码HAR中包含[sourceMap](ide-exception-stack-parsing-principle.md)，调试时默认会关联当前工程的源码，此时可以在HAR模块上直接添加断点。
* **方式二：在HAR包工程中调试，****通过修改前缀配置进行attach调试。**
  1. 在HAR包工程新建一个entry类型的demo主模块，如果主模块已存在则跳过本步骤。
  2. 在demo主模块的oh-package.json5中配置对字节码HAR包的依赖。

     ```json5
     // demo主模块的oh-package.json5
     "dependencies": {
       "@ohos/test_stage_ets_library": "file:./lib/test_stage_ets_library.har",
     }
     ```

     **说明** 

     如果在demo主模块的oh-package.json5中，配置对字节码HAR模块的依赖，如file:../test\_stage\_ets\_library，调试时可能导致断点无效。
  3. 在HAR包工程主模块中调用HAR模块的接口，确保编译后主模块的sourceMap文件中包含HAR模块的相关信息。
  4. 构建HAR包工程，打开主模块的sourceMap，根据HAR的oh-package.json5中的name进行查找，将Index文件的前缀路径记录为localUrl，例如以下的demo|test\_stage\_ets\_library|1.0.0。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/_IcZa5sLQi6ekLEg6gpXyg/zh-cn_image_0000002821822671.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A749FA167380A7209E95A7398BC7D94BD5151E6144205C3CA78932320A623F1)
  5. 主工程应用在设备上运行起来后，在HAR包工程中通过attach方式对该应用进行调试，在Debug窗口获取程序加载时的前缀，记录为remoteUrl，例如以下的entry|@ohos/test\_stage\_ets\_library|1.0.0。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/mOdVOkNeT5KA3Kx1K0X7SQ/zh-cn_image_0000002821742677.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F8DD13C483321FA64F1A9F848C8635B592ECB39136BC27B5944DB77F95A72B0)
  6. 点击**Run > Edit Configurations > Debugger** **> ArkTS Source Pairs**，点击**+**，填写前两个步骤获取到的**remoteUrl**和**localUrl**。
     + remoteUrl：应用程序加载HAR包的前缀路径。
     + localUrl：本地生成sourceMap中HAR的前缀路径。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/QplgcbPkTG2AQXgSfgPo5w/zh-cn_image_0000002821822667.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=79461AD8357DFA61B99FE8099988F24302EEEC91E0887F1058BD30AAECF91BCC)
  7. 在HAR包工程中重新通过attach方式对主工程应用进行调试，此时可以在HAR模块上添加断点进行调试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/mGjCYp6hTKmC21BGRs_ZkQ/zh-cn_image_0000002821742675.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDEF36E16B8E493D0E6384BB56F42A4FA5109FB691A23D762468F24C54AD524A)

  **说明** 

  如果在HAR包工程中同时配置[Symbol Directories](ide-source-code-debugging.md#section177418333199)和ArkTS Source Pairs，可同时attach调试ArkTS和C++断点。

## 源码HAR调试

### C++代码调试

如果HAP/HSP引用源码HAR包，同时HAR包中包含C++代码，可参考[字节码HAR](ide-source-code-debugging.md#section177418333199)进行调试。

### ArkTS代码调试

工程中引用源码HAR包，对该HAR包进行调试，根据本地是否有源码，调试方式分别如下：

* 如果HAR包在本地没有对应源码，此时应用构建打包时引用的源码来源是工程级oh\_modules目录下的源码，只能针对oh\_modules下的源码进行调试。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/QQS9cdsWTgmFRNSFZphzTg/zh-cn_image_0000002821822675.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F8EBA9A69972673CBC8F1ED77357274E9F38D8D36763C98CD7293A19C542D33)
* 如果HAR包在本地有对应源码，调试时可关联本地源码以实现对源码的调试，有两种方式。
  + 方式一：参考[字节码HAR调试](ide-source-code-debugging.md#section1035165781918)。
  + 方式二：当Step Into进入oh\_modules中的ets代码后，会弹出源码关联的提示时，请点击**Choose Sources**，选择本地对应ets源码进行关联。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Fue7cMz0RaGbgn7-sGsWOQ/zh-cn_image_0000002793022734.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=18B637452F102DA839FF8FA1FD711F6CA93AA111E7AC56A7833D29BBFEFE88AE)

## HSP源码调试

如果要调试HSP源码，需要将源码置于本地工程模块下，参考[字节码HAR的方式一](ide-source-code-debugging.md#li17359570194)进行调试。
