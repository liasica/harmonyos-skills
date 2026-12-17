---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-faqs
title: 编译构建常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 构建报错排查 > 编译构建常见问题
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:37+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ed3c106b908b385d8ffd8995ca43d0f3a29ac0742944a19f96f95e2b7e9b68cd
---

## 如何解决编译过程内存过高

**问题现象**

编译构建时，内存或CPU占用过高，导致出现DevEco Studio运行卡顿、延迟等现象。

**解决措施**

* 在执行hvigor构建的过程中，通过减少内存中的缓存数据、减少线程数量，可以减少编译过程中的内存占用。

  可以在hvigor-config.json5中添加配置。

  ```json5
  "properties": {
    // 配置为0，表示不启用内存缓存配置，默认为4，数值越低，内存中缓存数据越少
    "hvigor.pool.cache.capacity": 0,
    // 默认配置为cpu核数-1， 包含ohos.arkCompile.maxSize，值越小，占用内存越少
    "hvigor.pool.maxSize" : 5,
    // 默认配置值为5, 值越小，占用内存越少
    "ohos.arkCompile.maxSize": 3,
    // 默认配置值为true, 表示开启内存缓存，占用内存较多，配置为false，关闭内存缓存，占用内存较少
    "hvigor.enableMemoryCache": false
  },
  ```

  **说明** 

  当配置项"hvigor.pool.maxSize"和"ohos.arkCompile.maxSize"的值改小，"hvigor.enableMemoryCache"改为false后，可能会导致编译时长增加，请耐心等待。

* 如果以上修改没有取得明显的效果，可以使用非并行的模式来执行编译。
  + 在菜单栏点击“File > Settings（macOS为DevEco Studio > Preferences/Settings） > Build, Execution, Deployment > Build Tools > Hvigor”，取消勾选“Execute tasks in parallel mode (may require larger heap size)”。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/TwUZst8lTcS96vMvMci-3w/zh-cn_image_0000002821823605.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB141B6EF0C56DC0D6936BCC74EEE6A748E32D4B9830ADA0B4F49384C6FFF572)
  + 流水线场景中，在命令行最后增加 --no-parallel，示例：

    ```bash
    hvigorw assembleHap --no-parallel
    ```

  **说明** 

  使用非并行模式编译，内存占用会减少，但可能会导致编译时长增加，请耐心等待。

## 构建报错“Cannot read properties of undefined(reading 'XXX')”

请先根据XXX的值从以下场景排查，没解决问题再参考最终方案。

* **场景一：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'setEnabled')”。

  **问题确认**

  hvigorfile.ts里有如下代码：

  ```ts
  import { hvigor, getHvigorNode } from "@ohos/hvigor"
  import { hapTasks} from '@ohos/hvigor-ohos-plugin';
  // 问题代码
  getHvigorNode(__filename).getTaskByName('XXX').setEnabled(false);
  export default {
      system: hapTasks, /* Built-in plugin of Hvigor. It cannot be modified. */
      plugins: []         /* Custom plugin to extend the functionality of Hvigor. */
  }
  ```

  **处理措施**

  1. 确保XXX是当前的HvigorNode里存在的任务。

     假设是entry模块的hvigorfile.ts中的代码导致的问题，XXX的有效值就是下图中的“default@SignHap”、“default@CollectDebugSymbol”、“assembleHap”等值。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/-rdQLKSGTfu9EkwSLOOAjQ/zh-cn_image_0000002793023654.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F5D6CF58DDF815173CE77982328F3CF0F41D2953E43AD21C5999998CDF56A5)
  2. 确保getTaskByName的使用位置是在[Hvigor的配置阶段](ide-hvigor-life-cycle.md#section746253616316)及之后的生命周期里，包括beforeNodeEvaluate、afterNodeEvaluate、nodesEvaluated、taskGraphResolved、buildFinished。
* **场景二：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'isSO')”。

  **处理措施**

  升级到DevEco Studio 5.1.0.840及以上的版本。
* **场景三：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'getPluginId')”**。**

  **处理措施**

  确保hvigorfile.ts里export default的对象中的字段system的值是appTasks/hapTasks/hspTasks/harTasks之一。

  ```ts
  import { appTasks } from '@ohos/hvigor-ohos-plugin';

  export default {
      system: appTasks,  /* Built-in plugin of Hvigor. It cannot be modified. */
      plugins:[]         /* Custom plugin to extend the functionality of Hvigor. */
  }
  ```
* **场景四：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'getNeedExecTargetServiceList')”**。**

  **处理措施**

  确保模块下的module.json5的type字段的值和hvigorfile.ts中export default的对象的system字段符合以下对应关系：

  **表1**

  | module.json5的type字段 | hvigorfile.ts中export default的对象的system字段 |
  | --- | --- |
  | entry | hapTasks |
  | feature | hapTasks |
  | shared | hspTasks |
  | har | harTasks |
* **场景五：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'app')”。

  **处理措施**

  确保工程目录下AppScope/app.json5文件存在。
* **场景六：**

  **问题现象**

  Linux环境下，执行单元测试，出现报错“Cannot read properties of undefined(reading 'toString')”。

  **处理措施**

  Linux环境暂不支持单元测试。
* **场景七：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'kind')”。

  **处理措施**

  检查ArkTS代码是否有如下写法：

  ```ts
  // 错误写法：空数组
  class w {
    public a: [][] = []
    test() {
      console.log("1", this.a[0])
    }
  }
  // 正确写法
  class w {
    public a: string[][] = []
    test() {
      console.log("1", this.a[0])
    }
  }
  ```
* **场景八：**

  **问题现象**

  编译构建时，出现报错“Cannot read properties of undefined(reading 'clear')”。

  **问题确认**

  在工程根目录hvigor/hvigor-config.json5文件中配置如下内容打开堆栈。

  ```json5
  "debugging": {
    "stacktrace": true                /* Disable stacktrace compilation. Value: [ true | false ]. Default: false */
  },
  ```

  确认堆栈内容是否如下。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/L6MTfex4Tk-QV2cRNcoeZA/zh-cn_image_0000002821743559.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=461A43B84A9F3D2657FC3815A86179B69B53E0AFD377C54E21935DF8E92AC50E)

  **处理措施**

  确认DevEco Studio是否有使用安全加固等三方插件。如果有，可以先禁用三方插件，看是否会复现问题，还能复现就参考下面的最终方案。
* **最终方案：**

  如果以上场景都不符合，打开堆栈后，根据堆栈信息排查代码。

  堆栈打开方法：工程根目录hvigor/hvigor-config.json5文件中配置如下内容。

  ```json5
  "debugging": {
    "stacktrace": true                /* Disable stacktrace compilation. Value: [ true | false ]. Default: false */
  },
  ```

  优先排查hvigorconfig.ts文件和hvigorfile.ts文件，其他代码次之。

  如果上述文件中并未排查出问题，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 构建报错“Duplicated files found in module xxx. This may cause unexpected errors at runtime”

**问题现象**

编译构建时，出现报错“Duplicated files found in module xxx. This may cause unexpected errors at runtime”。

问题原因是构建时存在不同版本的同名so文件。比如将har模块产物里的so文件拷贝到entry模块的libs目录下，这时har模块里有一个libhar.so，entry模块里也有一个libhar.so，再配置entry依赖har，构建entry就会出现报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/lOtiioNzRqyNDXsj4ylWmQ/zh-cn_image_0000002793023650.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=531B8E77B32FD7975CB088ED89E69B542A55835E736632BBF4FB06FB839040DE)

**解决措施**

使用select、pickFirsts、pickLasts等配置选中要使用的so文件，select提供native产物的精准选择能力，优先级高于excludes、pickFirsts等配置项。pickFirsts、pickLasts按照.so文件的优先级顺序，打包最高优先级的.so文件，优先级顺序是指依赖收集的顺序，越晚被收集优先级越高。

具体可参考：[配置CPP](ide-hvigor-cpp.md)。

基于上面的例子，可以在entry的build-profile.json5中添加配置select选中har模块中的so文件，package选中包名为“har”的模块, include选中“libhar.so”文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/tPzn1Wv0TLGoMIUqqfBCJw/zh-cn_image_0000002821823555.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=762CA2A8EDCA829E4578F8245436231D9584127CD2E505CD548E1B57C914C6C8)

## Linux环境下编译报错“JS heap out of memory”

**问题现象**

在Linux环境下，系统内存有64G，Hvigorw脚本中配置--max-old-space-size=40960，在编译构建时，实际在使用内存未达到配置的内存（例如使用到20G左右）就出现报错“JS heap out of memory”。

```txt
FATAL ERROR: NewSpace::Rebalance Allocation failed - JavaScript heap out of memory
Writing Node.js report to file: report.20200512.172528.47517.24.011.json
Node.js report completed
1: 0xa295e0 node::Abort() [node]
2: 0x9782df node::FatalError(char const*, char const*) [node]
3: 0xb99c2e v8::Utils::ReportOOMFailure(v8::internal::Isolate*, char const*, bool) [node]
4: 0xb99fa7 v8::internal::V8::FatalProcessOutOfMemory(v8::internal::Isolate*, char const*, bool) [node]
5: 0xd3a3b5 [node]
6: 0xd74f27 [node]
7: 0xd84707 v8::internal::MarkCompactCollector::CollectGarbage() [node]
8: 0xd481b9 v8::internal::Heap::MarkCompact() [node]
9: 0xd48f0b v8::internal::Heap::PerformGarbageCollection(v8::internal::GarbageCollector, v8::GCCallbackFlags) [node]
10: 0xd499a5 v8::internal::Heap::CollectGarbage(v8::internal::AllocationSpace, v8::internal::GarbageCollectionReason, v8::GCCallbackFlags) [node]
11: 0xd4aebf v8::internal::Heap::HandleGCRequest() [node]
12: 0xcf5f97 v8::internal::StackGuard::HandleInterrupts() [node]
13: 0x104b803 v8::internal::Runtime_StackGuard(int, unsigned long*, v8::internal::Isolate*) [node]
14: 0x13a5a99 [node]
Aborted (core dumped)
```

**问题原因**

vm.max\_map\_count是一个与内核虚拟内存子系统相关的参数，用于控制进程可以拥有的内存映射区域的最大数量。它通常用于限制一个进程可以打开的文件数量，特别是在使用大量内存映射文件的情况下。

在Linux系统上，vm.max\_map\_count参数的默认值通常是较小的数值，例如65530。然而，对于一些需要大量内存映射的应用程序或者特定的使用场景，可能需要增加该参数的值，以便支持更多的内存映射区域。

**解决措施**

修改vm.max\_map\_count的值：

* 临时修改：

  ```bash
  sysctl -w vm.max_map_count=新值
  ```
* 永久修改：如果希望永久修改参数的值，可以编辑/etc/sysctl.conf文件，并添加或修改以下行：

  ```bash
  vm.max_map_count=新值
  ```

  保存文件后，使用以下命令使更改生效：

  ```bash
  sysctl -p
  ```

## 编译报错“Cannot find module XXX or its corresponding type declarations”

* **场景一：**

  **问题现象**

  Stage模板工程编译引用native文件（.so）提示“Cannot find module XXX or its corresponding type declarations.”。

  **处理措施**

  当前Stage工程在编译构建阶段新增对native文件（.so）导出符号的语法校验，如果引用了没有对应声明文件（.d.ts）的native文件（.so）的现有工程在编译构建阶段，语法校验工具便会报错提示找不到对应的声明文件。

  如果出现类似问题，可尝试通过如下方式进行解决：

  1. 在对应cpp目录下新建types/libxxx目录，并在该目录下新增index.d.ts用于声明native的类型符号；新增oh-package.json5配置文件用于校验工具的模块查询。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/ImotDkj8SDmcFXUWEcf7eg/zh-cn_image_0000002821823595.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4995381C38F37E7403651D8C9E8A17EBC55174B61882C91D2977F659C5BB1377)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/cK7tJDU8Tzm_k0Qrx8A5uw/zh-cn_image_0000002821743557.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B462DA3932C3F5D89281C093B56F95AC75793023DF64C6A66AF08432A1B4A0AC)
  2. 在native引用的模块内的oh-package.json5中添加native模块的本地依赖，并根据提示点击**Sync Now**同步工程，下图以entry模块引用native模块为例。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/_Tt1U4T-S46eoB_o4EyypA/zh-cn_image_0000002792863688.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9E8463685159B1799008917318DBA35DEE1F26C4D9B5D563C7C6A9607148DB)

* 场景二：

  **问题现象**

  引用三方包，构建失败，提示“Cannot find module 'xxx' or its corresponding type declarations”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/17yIpfjTQIedPnBVevTqxw/zh-cn_image_0000002792863664.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB294F3C75F09674418BF921C4CF534ED51D111CBC50448D38D7C9FC62B48512)

  **处理措施**

  进入对应模块级oh-package.json5文件或工程级oh-package.json5文件中查看三方包是否已安装，若未安装，需执行ohpm install安装；若已安装，需查看“main”字段是否配置正确，若未配置或配置错误，需配置为正确的入口文件。
* 场景三：

  **问题现象**

  引用的包路径被混淆，代码中又是在引用包后面拼接了路径，导致模块引用不到而报错。

  例如：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/OwMdUxcIQGGlpiiCOGrv1g/zh-cn_image_0000002792863654.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE5E31CE18645C25966121BC2BE1DFE8DAFF90F0799C84011E45C70E0FA65231)

  代码中这样引用会找不到模块，导致报错。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/8bqK45siTbWdEwqQjTG6ew/zh-cn_image_0000002793023640.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DCB9C9A1E7311CB8C09FC5327C2DE78556EFF574482DAD1FD291E436AC75C56)

  **处理措施**

  修改引用方式，改为推荐的引用方式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/KuI-S6YmQUyQs34ea1xPjQ/zh-cn_image_0000002792863680.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0FB3A59D4A8F0376A788098AB8F8472B3DD3749C52AE689B82D727C5115BEDC)
* 场景四：

  **问题现象**

  被引用模块oh\_package.json5配置有误，执行了ohpm install 并且成功地安装了依赖，但是还报错模块找不到。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/QVDLRImqSO-HKpYrmnV0nw/zh-cn_image_0000002821823611.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C2AB200482DAD289FCA6B970F6E56C68A1D2D69E607D1909C2E69F383CE3169)

  被引用模块的oh\_package.json5中配置了错误的types字段。

  该字段优先于main字段。如果types字段配置的不存在，就会报错模块找不到。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/6OZt3EfwRVmD6NULWDt6og/zh-cn_image_0000002792863656.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=46D7889F185C03A7D7D2BF3FE6A3A6F4ECBD6E4422D2BC7380E963A686D45C22)

  **处理措施**

  如果该包中没有d.ets声明，则这个字段可以删除。配置不存在或者错误，会导致报错。
* 场景五：

  **问题现象**

  oh\_package.json5中dependencies中引入模块的名称和实际使用时import的不一致。

  例如在oh\_package.json5中这样引入：

  ```json5
  "dependencies": {   "har": "file:../har" }
  ```

  但是实际上在代码中import的时候是大写HAR或者其他，而不是dependencies里面配置的‘har’的值，要注意保持完全一致。

  **处理措施**

  引入和使用改成一致。
* 场景六：

  **问题现象**

  引用模块的oh\_package.json5中main字段值和实际的文件名称大小写不一致。

  **处理措施**

  将main字段和实际文件名称的大小写改为一致。
* 场景七：

  **问题现象**

  Stage模板工程编译构建失败，提示“Cannot find module '@bundle:rollup\_plugin\_ignore\_empty\_module\_placeholder' or its corresponding type declarations”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/xqiolCfWTqSl03vwpqcpnw/zh-cn_image_0000002821823609.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C98F76D2D1588E8010009D5279E0A09B547DAB6F5AA9E69F28996A1C8AD3E0E)

  **解决措施**

  该问题是由于工程引用了无对应实现文件的.d.ts声明文件：

  1. 通过在build目录中搜索'rollup\_plugin\_ignore\_empty\_module\_placeholder'，找到报错的中间文件，并根据中间文件找到对应工程文件。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/c95stTk5SDC5l7_IN-I46Q/zh-cn_image_0000002793023636.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B38D81BAB6B8F659934E366FADBDB5C4F7228147135BD3A0CAE5B50A7C082E)

     在输入栏中输入rollup\_plugin\_ignore\_empty\_module\_placeholder，找到问题模块的中间文件。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/Cl7bR6f9Th2e6pKzlymihg/zh-cn_image_0000002821823587.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DAA190AA22C175AF7A178A68CA2C0E6C9CE4F1910303462BB73908B34DC6DB1)
  2. 在引用类型文件中通过添加type显式声明符号类型引用：

     ```ts
     export type {T} from './type';
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/K1T0LoRuSEmLT21pX0jnTQ/zh-cn_image_0000002793023662.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4BB426CEB28BD9CC90F9027BC053524EE960E74AB9E67ED5489317365ADC0CB)
  3. 同时排查是否从d.ts/d.ets中引用值类型符号，禁止在声明文件中声明值变量。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/7TeHikfySL6e6euErlQY3g/zh-cn_image_0000002821823597.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0FED787229074CB33D1CAA582A469F9EE0D8A86BB005BE305390D6189923E68)

## 编译报错“Failed to get a resolved OhmUrl by filepath xx”

* **场景一：**

  **问题现象**

  三方包在配置依赖时，配置到devDependencies，源码中又有引用依赖中的API时，编译失败。如以下示例：三方包@hms-security/ucs-appauth将依赖@network/gr配置在devDependencies中，源码中使用了@network/grs的API时，编译失败，提示“ERROR: ArkTS:ERROR Failed to get a resolved OhmUrl by filepath xxx”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/QFZDBQyJQRG27Sab8driyg/zh-cn_image_0000002793023668.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3B04AF9899915A6A8CA87E08C6AEB2C1C7FBDEA224067C67F18101BEC28170C)

  **问题确认**
  1. 进入上面报黄色的源码文件中，可以看到依赖有红色告警信息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/NAbsQ4-SRpO6REfugU_wgA/zh-cn_image_0000002821823601.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D4AE9133BAE67FB9E93D21476F1F5A04038BF0E3A74B7203699A64DEE3C2AA8 "单击放大")
  2. 进入包下的oh-package.json5文件，查看依赖配置为devDependencies。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/YoUuRpkrRNiHEaKFAW_8xQ/zh-cn_image_0000002821823591.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE6A358CD03BAC9C80E651EFF3E05EA8E72418360C040102EB4370FE3A85B5E2)

  **处理措施**
  + 向此包开发团队提改进建议：运行时的依赖，不能配置在devDependencies中。
  + 可在依赖上层引入对应devDependencies中的三方包规避此问题。

* **场景二：**

  **问题现象**

  DevEco Studio编译失败，提示“ERROR: ArkTS:ERROR Failed to get a resolved OhmUrl by filepath xxx”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/TQU5CLpiSp-M3ULhwnQuKQ/zh-cn_image_0000002821743573.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=48609EAFE869331F1CB3AE8BC01CFC2AE8317D2B5C1DF4D3AEC1ECC6FFE40058)

  **问题确认**

  查看工程目录下的build-profile.json5文件中modules字段配置的srcPath路径是否与真实路径不相同，是否存在大小写不一致问题。

  **处理措施**

  将工程目录下的build-profile.json5文件中modules字段配置的srcPath路径与真实路径保持一致。
* **场景三：**

  **问题现象**

  工程A以相对路径引用了工程B的模块，这种引用会导致报错。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/yxzH5IT3THua7P9N3tD7Zw/zh-cn_image_0000002821743569.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=99316975DF303C826AC464A704A6F40F87556C333115F830992FCE5175DB8355)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/3pkJ6eSRSh-Zhp4zGCuYDQ/zh-cn_image_0000002821823583.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F91C707E4ED6A60268B1261AE54F33986B4980F6EBC9D1BC4EF206E456A53AF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/5oI8-zppTQqmg5a-xHFV4w/zh-cn_image_0000002793023634.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF2B9B114DD76B142039718F4B3963EF9E457E1094A378AE7D3F06EBACBDA36E)**处理措施**

  + 把工程B这种的har转至工程A里，作为A的一个模块引用。
  + 把工程B的har提前打包，在A中以.har的方式引用。
  + 上传到仓库，以版本号的方式引用。
* **场景四：**

  **问题现象**

  DevEco Studio编译失败，提示“Error Message: Failed to get a resolved OhmUrl for 'hvigor\_ignore\_xxxxx' imported by xxx”。

  **处理措施**

  如果hvigor\_ignore\_xxxxx所在的模块是har模块，需排查oh\_package.json5中是否存在"packageType": "InterfaceHar"，若存在则删除。
* **场景五：**

  **问题现象**

  DevEco Studio编译失败，提示“Failed to get a resolved OhmUrl for 'xxx' imported by 'yyy'”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/vSlgbwqbTViN8UNXFb9MmA/zh-cn_image_0000002793023658.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=57E6FD04246CAD851811A7E91B8B8C8BDBC892FB8ACA8402430F713194D8CE0A "单击放大")

  **问题确认**

  1. 排查yyy所在模块是否为[字节码har](ide-hvigor-build-har.md#section16598338112415)，查看工程级build-profile.json5的useNormalizedOHMUrl是否为true（缺省默认值为false），如果为true则默认构建字节码har。
  2. 如果yyy所在模块是字节码har，请排查xxx依赖是否被配置在工程级oh\_package.json5的dependencies，但没有配置在yyy模块级oh\_package.json5的dependencies中。

  **处理措施**

  + 将xxx依赖配置到yyy模块oh\_package.json5的dependencies中。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/JC_MkbvZQwmxiTcoZP_rQw/zh-cn_image_0000002821743599.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=05251F05B2C497F33F4D8D4BCCEB431D833E7DDC3E7CD11A7144EE86830FCD3C "单击放大")
  + 将yyy模块改为非字节码har，在模块级build-profile.json5文件中添加byteCodeHar字段并设置为false。

    ```json5
    "buildOption": { 
      "arkOptions": { 
        "byteCodeHar": false
      }
    }
    ```
* **场景六：**

  请确认当前使用的DevEco Studio和SDK版本是配套的，点击菜单栏**Help > About DevEco Studio**，**Help > About HarmonyOS SDK**分别查看配套的DevEco Studio和SDK版本。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/vtrMoXs0Reezj4C8WiXYpA/zh-cn_image_0000002821823615.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=745D6F3CF592E1C6D600844063EC57F3F78BB8C3F5C1896FA80ABB0C8FCCD5F9)

## 编译报错“Property xxx does not exist on type 'typeof BuildProfile'.”

**问题现象****1**

使用了自定义参数BuildProfile，编译态无异常但编译构建失败，提示“Property xxx does not exist on type 'typeof BuildProfile'.”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/2Usnp690TdO8K8Z1iOHkkQ/zh-cn_image_0000002821743589.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=08F2D92BA194F0C514DACBF9DC01A5153F5F9303AE328608D9E3F9A817D03058)

**处理措施**

检查在当前模块下build-profile.json5中的targets > buildProfileFields配置的自定义参数中key值是否相同，如果不同请将targets内所有buildProfileFields中的key值保持相同。

以下为导致编译报错的**错误**配置示例：

```json5
"targets": [
  {
    "name": "default",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName": "default"
          }
        }
      }
    }
  },
  {
    "name": "default1",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName1": "default1"
          }
        }
      }
    }
  },
]
```

请将targets内所有buildProfileFields中的key值修改一致，如以下示例：

```json5
"targets": [
  {
    "name": "default",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName": "default"
          }
        }
      }
    }
  },
  {
    "name": "default1",
    "config": {
      "buildOption": {
        "arkOptions": {
          "buildProfileFields": {
            "targetName": "default1"
          }
        }
      }
    }
  },
]
```

**问题现象2**

使用了自定义参数BuildProfile并且编译器标红且构建失败，提示“Property xxx does not exist on type 'typeof BuildProfile'.”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/9fsAbZfsTYqqKFKEHKauAw/zh-cn_image_0000002821743563.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6092407EBC40FE3542178818BABFF1ACBABDD6847219F968DD2B4AD0800ACE0E)

**处理措施**

请检查当前模块下build-profile.json5中buildProfileFields内是否添加了所使用的自定义参数，请确保该自定义参数已配置在buildProfileFields内。

## CPP编译报错“A 'undefined symbol' error has occurred”

**问题现象**

在编译HarmonyOS C++项目时，报错提示“A 'undefined symbol' error has occurred”。

**解决措施**

“undefined symbol”错误通常表示链接器找不到特定符号的定义。这通常是因为源文件没有正确编译或链接，或者因为缺少必要的库文件。以下是如何定位和解决这个问题的步骤：

1. 确保所有源文件都已包含在CMake构建中。

   首先，检查您的CMakeLists.txt文件，确保所有相关的源文件都已包含在项目中。

   **示例CMakeLists.txt**

   ```txt
   cmake_minimum_required(VERSION 3.10) 
   project(MyProject)  
   set(CMAKE_CXX_STANDARD 17)  
   include_directories(${CMAKE_CURRENT_SOURCE_DIR}                    
                       ${CMAKE_CURRENT_SOURCE_DIR}/include)  
   # 添加所有源文件
   add_library(myProgram SHARED main.cpp myLibrary.cpp)
   ```
2. 确认源文件的符号定义。

   确保在所有相关的源文件中正确定义了符号。例如，检查myLibrary.cpp是否包含myFunction的定义：

   **myLibrary.cpp**

   ```cpp
   #include "myLibrary.h" 
   void myFunction() {     
   // Function implementation
   }
   ```

   **myLibrary.h**

   ```cpp
   #ifndef MY_LIBRARY_H
   #define MY_LIBRARY_H 
   void myFunction();  
   #endif
   ```
3. 检查编译和链接顺序。

   确保所有源文件和库文件按照正确的顺序进行编译和链接。CMake和Ninja通常会处理这个问题，但在手动编译时可能会出现问题。
4. 清理和重新生成构建文件。

   有时，构建文件可能会损坏或丢失符号定义。尝试清理构建目录并重新生成构建文件：

   ```bash
   hvigorw clean 1
   ```

   或手动删除模块下.cxx目录。
5. 检查库路径和链接器标志。

   如果使用三方库，确保CMakeLists.txt中正确配置了库路径和链接器标志。例如：

   ```txt
   cmake_minimum_required(VERSION 3.10) 
   project(MyProject)  
   set(CMAKE_CXX_STANDARD 17)  
   # 确保添加三方库的头文件
   include_directories(${PATH_TO_EXTERNAL_LIBRARY}
                       ${PATH_TO_EXTERNAL_LIBRARY}/include)  
   # 添加源文件
   add_library(myProgram SHARED main.cpp myLibrary.cpp)  
   # 链接三方库
   target_link_libraries(myProgram PUBLIC /path/to/external/library)
   ```
6. 启用详细编译和链接输出。

   为了解详细的编译和链接过程，可以启用更详细的输出。在CMakeLists.txt中添加以下内容：

   ```txt
   set(CMAKE_VERBOSE_MAKEFILE ON)
   ```
7. 检查Ninja输出日志。

   Ninja默认生成.ninja\_log文件，其中包含构建过程的详细信息。您可以检查这个日志文件以了解构建过程中的问题。

   ```bash
   cat {module}/.cxx/default/default/arm64-v8a/.ninja_log
   ```

   检查编译日志中是否存在符号所在的源文件或头文件。
8. 使用nm工具检查符号。

   使用nm工具检查目标文件和库文件中的符号，确保符号定义存在。

   可使用sdk中内置的nm工具：sdk/default/openharmony/native/llvm/bin/llvm-nm。

   **检查目标文件**

   ```bash
   nm myLibrary.o | grep myFunction
   ```

   **检查三方库文件**

   ```bash
   nm /path/to/external/library | grep myFunction
   ```

**结论**

通过上述步骤，您可以定位和解决error: undefined symbol问题。在使用CMake、Ninja和LLVM编译C++项目时，确保所有源文件和库文件正确包含在项目中，并正确配置编译和链接选项是关键。如果问题依旧存在，详细的编译和链接输出日志通常能提供更多线索，帮助您找到具体的原因。

## CPP编译报错“A 'unknown type name' error has occurred”

**问题现象**

在编译HarmonyOS C++项目时，报错提示“A 'unknown type name' error has occurred”。

**解决措施**

在编译HarmonyOS C++项目时，遇到“unknown type name”错误通常表示编译器无法识别某个类型。这可能是因为类型未定义、未包含相关的头文件，或者包含的头文件路径不正确。以下是定位和解决这个问题的步骤：

1. 检查是否包含头文件。

   确保所有必要的头文件都已正确包含在源文件中。例如，如果您正在使用某个自定义类型或库提供的类型，请确保在使用该类型的文件中包含了相关的头文件。

   **示例：**

   ```cpp
   // main.cpp
   #include "myLibrary.h" 
   int main() {
        MyType obj;
        // 使用自定义类型
        return 0;
   }

   // myLibrary.h
   #ifndef MY_LIBRARY_H
   #define MY_LIBRARY_H
   class MyType {
   public:
        MyType() {}
        void doSomething();
   };
   #endif
   ```
2. 检查头文件路径。

   确保CMakeLists.txt中正确设置了头文件的搜索路径。可以通过include\_directories添加头文件目录。

   **示例CMakeLists.txt：**

   ```txt
   cmake_minimum_required(VERSION 3.10) 
   project(MyProject)  
   set(CMAKE_CXX_STANDARD 17)  
   # 添加头文件目录
   include_directories(${CMAKE_SOURCE_DIR}/include)  
   # 添加源文件
   add_library(myProgram SHARED src/main.cpp src/myLibrary.cpp)
   ```
3. 清理和重新生成构建文件。

   有时，构建文件可能会损坏或丢失符号定义。尝试清理构建目录并重新生成构建文件：

   ```bash
   hvigorw clean
   ```

   或手动删除模块下.cxx目录。
4. 启用详细编译输出。

   为了解详细的编译过程，可以启用更详细的输出。在CMakeLists.txt中添加以下内容：

   ```txt
   set(CMAKE_VERBOSE_MAKEFILE ON)
   ```
5. 检查编译输出日志。

   Ninja默认生成.ninja\_log文件，其中包含构建过程的详细信息。你可以检查这个日志文件以了解构建过程中的问题。

   ```bash
   cat .cxx/default/default/arm64-v8a/.ninja_log
   ```
6. 使用CMake的message函数调试。

   可以在CMakeLists.txt文件中添加message函数来打印一些调试信息，以确保路径和变量正确设置。

   **示例：**

   ```txt
   message(STATUS "Source directory: ${CMAKE_SOURCE_DIR}") 
   message(STATUS "Include directories: ${CMAKE_INCLUDE_PATH}")
   ```
7. 如果报错接口是系统API，请查阅对应API参考的起始版本，确认接口在当前版本是否可用。

**结论**

通过上述步骤，您可以定位和解决unknown type name问题。在使用CMake、Ninja和LLVM编译C++项目时，确保所有头文件正确包含并设置正确的头文件路径是关键。如果问题依旧存在，详细的编译输出日志通常能提供更多线索，帮助您找到具体的原因。

## 编译报错“Init keystore failed: parseAlgParameters failed: ObjectIdentifier()”

**问题现象**

编译构建时，出现错误：Init keystore failed: parseAlgParameters failed: ObjectIdentifier()。

```txt
hap-sign-tool: error: ACCESS_ERROR, code: 109. Details:   Init keystore failed: parseAlgParameters failed: ObjectIdentifier() -- data isn't an object ID (tag = 48)   Detail: Please check the message from tools
```

**错误原因**

使用高版本JDK生成密钥对（p12），再使用低版本的JDK执行签名命令时，会因为不兼容导致解析p12失败，从而签名失败。

**场景**

1. 使用DevEco Studio生成密钥对时，DevEco Studio默认会调用软件内预置的JDK，而用户使用本地的低版本JDK进行签名时则会报错。
2. 用户本地使用高版本JDK生成密钥对时，又通过DevEco Studio进行签名，DevEco Studio中预置的JDK版本低于用户的JDK，导致报错。

**解决方案**

请检查当前使用的JDK版本和生成密钥对使用的JDK版本，使用版本匹配的JDK执行签名命令。

## 编译报错“generate SignerBlock failed”

**问题现象**

编译构建时，出现错误：message:generate SignerBlock failed。

```txt
hap-sign-tool: error: {errorcode:0,message:generate SignerBlock failed}
```

**错误原因**

签名用的公私钥对不匹配，使用私钥签名后，用公钥验签失败。需保证私钥（keyalias）和公钥（appCertPath）配对使用。

**场景**

1. 本地生产签名材料时，未导出正确的keyalias对应的csr（证书请求文件），导致生成证书时，公钥与keyalias对应的私钥不匹配。
2. 签名过程参数填写错误，使用了错误的keyalias或者appCertPath文件。

**解决方案**

请选择正确、配对的keyalias和appCertPath文件。

## 编译报错“java.io.IOException: DerValue.getOID, not an OID 49”

**问题现象**

编译构建时，出现错误：java.io.IOException: DerValue.getOID, not an OID 49。

```txt
hap-sign-tool: error: ACCESS_ERROR, code: 109. Details: java.io.IOException: DerValue.getOID, not an OID 49 Detail: Please check the message from tools
```

**报错原因**

证书文件解析失败，找不到证书的OID。

**场景**

1. 证书被篡改。
2. appCertPath参数中传入了非证书文件。

**解决方案**

请检查证书文件是否正确。

## 构建报错“input module releaseType is different”

**问题现象**

打包APP时，提示“input module releaseType is different”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/nV28L_ztSD2mAeUHYriKRQ/zh-cn_image_0000002821743593.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9966D4E4B983FB01DCD34272E7F6296BA85BA234AF127157CA75904BEDBAFE5)

**解决措施**

根据报错日志的Warning信息所提示的模块名称，检查模块间的apiReleaseType字段是否一致。

该apiReleaseType字段由编译构建工具自动生成，保存在HAP/HSP包的module.json文件中。如下图所示，首先确认各模块间该字段是否一致，如果存在不一致的情况，需要将应用的各个模块，使用相同版本的SDK重新打包，然后打包APP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/LqTW_WvmQnOCLhvA7bK60A/zh-cn_image_0000002792863666.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DDAB26B0ACCB664543EA0C1DB8B119E3EAFE88B0E3B107FF6A9377018F92E1D)

## 构建报错“debug is different”

**问题现象**

打包APP时，提示“debug is different”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/ijAZhpOsTT2LUNiuU-Q_UQ/zh-cn_image_0000002792863684.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DB63D429A05EAA6FEBDE44AE85AEA3E9AE11ECD13BA68A08BF45F426F9ECF06)

**解决措施**

根据报错日志的Warning信息所提示的模块名称，检查模块间的debug字段是否一致，尤其需要关注本地模块和外部引用模块之间是否一致。

1. 该debug字段由编译构建工具自动生成，保存在HAP/HSP包的module.json文件中，如下图所示，首先确认各模块间该字段是否一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/_SDID2WDRQycHDuMIozmAA/zh-cn_image_0000002792863692.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6017D690E676AB550067D651E8D76FCA3F8F9660BE7A23219E899A76DBD162C4)
2. 编译工具根据设置的Build Mode选项生成debug标识，如图所示，可以通过此处进行设置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/2fIPjrpeRGGvyV6ie_wZmg/zh-cn_image_0000002792863646.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=C54AD0CDB538BAB78875CE5360E53A67A0A126ED0F815EEE0D4692AB622B9E2C)

## 编译报错“Unknown resource name”

* 场景一

**问题现象**

工程中模块A引用了模块B，编译模块A时出现错误，提示“Unknown resource name 'xxxx'”，找不到模块B的资源。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/JHi2K2GsQQuJyI3hlyl60A/zh-cn_image_0000002793023664.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA9125D6604BE2103119C56051667B15A376EB3D1906517AFFBCB9792CE33717 "单击放大")

**解决措施**

请确保符合以下条件：

1. 资源需放置在目录resource/base路径下。
2. 模块B已安装。
3. 模块A中不能使用相对路径引用模块B的资源，应直接通过定义的模块名称来引用。

* 场景二

**问题现象**

引用模块的方式不对，如果引用的是一个其他模块的代码，也会报资源找不到。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/hjluJ4WSR8itLP9Giuu5BQ/zh-cn_image_0000002821743615.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=464F9CE8692DE23E75BFF6540062473DA1D06639D2002F969D82F1BF5C007C18)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/EGGMLq6vQsqJjyUP0TJFWA/zh-cn_image_0000002793023646.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F32AA759EC2F98F4DF2258C3BE3B3FB70D8C5E5DA41D4C36A50F0CE12B6B4D5)

**解决措施**

在oh\_package.json5中引入该模块。通过定义的模块名称来引用。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/8QWzUL3nTrKagAnQ5-5BeQ/zh-cn_image_0000002793023614.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C30D3D914B4514BD56882132D7A8A3711F7DD66889817B7C5E9A2505209A37)

* 场景三

**问题现象**

HSP A申请了某个权限，这个权限进行了资源的引用，在所有依赖A的组件进行构建时，报错A引用的资源找不到。

**解决措施**

手动在引用方配置对应资源可以解决此问题。

## 如何解决编译报错“Error: cJSON\_Parse failed, please check the JSON file.”的问题

**问题现象**

编译报错“Error: cJSON\_Parse failed, please check the JSON file”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/wS40QcS2QCue76xwXxwN7w/zh-cn_image_0000002793023642.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=49E19C099A492C11C00C81B735F09B6BF8C55C619828DD83070F815185142925 "单击放大")

**报错原因**

module.json文件格式不正确。

**常见场景**

1. json文件末尾有多余的逗号。
2. 根标签不是大括号{}。

**解决措施**

检查报错指向的json文件格式，比如末尾是否有多余的逗号，根标签是否为大括号{}。

## 编译报错“The useNormalizedOHMUrl settings of packages xxx and the project useNormalizedOHMUrl: xxx do not match”

**问题现象**

编译报错“The useNormalizedOHMUrl settings of packages xxx and the project useNormalizedOHMUrl: xxx do not match”。

**解决措施**

[useNormalizedOHMUrl](ide-hvigor-build-profile-app.md#section13181758123312)为true的时候ohmurl使用的是新的拼接和解析方式，不能和旧的ohmurl混用，会导致运行时无法识别。

可采用以下两种方式解决该问题：

* 将报错的依赖包的工程级build-profile.json5中的useNormalizedOHMUrl修改为与当前工程一致，重新生成依赖包并替换（useNormalizedOHMUrl缺省默认值为false）。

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
* 如果与工程不一致的依赖包较多，建议修改工程的工程级build-profile.json5中的useNormalizedOHMUrl值以及替换其它的不一致的依赖包。

如果修改了useNormalizedOHMUrl仍无法解决，表明当前hsp包是本地包，需要以本地hsp包的形式引入，请在工程下的build-profile.json5中的modules中添加报错hsp模块，示例如下：

```json5
"modules": [
  {
    name: "hsp",   // 引用的hsp包依赖
    srcPath: "../MyApplication_stageB/hsp",   // 引用的hsp包的路径（绝对和相对都可以）
  }
]
```

## 如何解决编译报错“Could not resolve 'xxx' from”，但'xxx'目录存在的问题

**问题现象**

编译报错：“Could not resolve 'xxx' from”，但'xxx'目录存在，目录下存在Index文件。

**问题原因**

在引用目录时，编译时自动拼接小写的index文件，但目录中是大写的Index文件，在编译大小写敏感时，因找不到index文件而报错。

**解决措施**

在引用'xxx'目录时，明确写明引用到'xxx/Index'文件。

## 用户目录下没有npmrc文件

**问题现象**

新建项目报错Error: The hvigor depends on the npmrc file. Configure the npmrc file first。

**问题原因**

在用户目录下没有.npmrc文件。

**解决措施**

在用户目录下创建.npmrc文件，配置如下信息：

```txt
registry=https://repo.huaweicloud.com/repository/npm/
@ohos:registry=https://repo.harmonyos.com/npm/
```

## 如何解决编译报错“Error: the name 'XXX' can only contain [a-zA-Z0-9\_].”的问题

**问题现象**

编译报错“Error: the name 'XXX' can only contain [a-zA-Z0-9\_]”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/pt7l1w0KTcWclUoXJlhOFQ/zh-cn_image_0000002821823581.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=19DB702689CDB2C49918D2759DB4C1C1C11090E9F5CCE9699408DC98537C2EB4)

**解决措施**

检查文件名是否合法，文件名只能包含大小写字母、数字、下划线。

## 如何解决编译报错“Cannot add xxxx items to index”的问题

**问题现象**

编译报错“Cannot add xxxx items to index”。

**问题原因**

被编译文件中某函数内部有大量object literal、array literal和string，导致item的数量超过了上限（65536）。

**解决措施**

排查相关文件，将存在上述原因的函数进行拆分。

## 如何解决编译卡死，提示“The modules directory at "xxx/workspace/node\_modules" will be removed and reinstalled from scratch. Proceed? (Y/n) > true”的问题

**问题现象**

编译卡死，提示“The modules directory at "xxx/workspace/node\_modules" will be removed and reinstalled from scratch. Proceed? (Y/n) > true”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/rORk1mUwQJCbEoNVH_ArcQ/zh-cn_image_0000002821743595.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE125F9F1337A5437E3917061695696CC5284987462BB0A3520D6FEDDAC34A00)

**问题原因**

安装构建插件使用的pnpm版本和当前DevEco Studio使用的pnpm版本不一致。

**解决措施**

1. 使用DevEco Studio 26.0.0及以上版本。
2. 如果还是使用当前DevEco Studio版本，删除报错中的路径（例如以上是删除“C:\Users\xxxx\.hvigor\project\_caches\8e4ab2ae81c130fec666aeb0b81bd299”目录）和“C:\Users\xxxx\.hvigor\wrapper”目录。

## 如何解决编译报错“Indexed access is not supported for fields(arkts-no-props-by-index)”的问题

**问题现象**

动态调用类或接口的字段会导致编译报错：Indexed access is not supported for fields (arkts-no-props-by-index)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/fcKPeufnTvupXo4oi9N_jw/zh-cn_image_0000002821823569.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=1723F7AF2C565ABB7252D59BC25D9E522BD6FDBBFBBDE621195619863C6919B1 "单击放大")

**解决措施**

修改代码：

```screen
getValue(breakpoint: string): T {
  return Reflect.get(this.options, breakpoint) as T;
}
```

## 如何解决编译报错“Declaration merging is not supported(arkts-no-decl-merging)” 或 “Cannot redeclare block-scoped variable 'xxx'”的问题

**问题现象**

在不同的文件中声明相同变量、interface、enum等类型，DevEco Studio不报错，但编译时会报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/GYB1tEy7TMm5pz6kC-tjWA/zh-cn_image_0000002821743575.png?HW-CC-KV=V1&HW-CC-Date=20261217T232736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B97C33CE8EAC542749B1CCA3F0EEC545DB5516DA8337DCBCEF4915217086920 "单击放大")

**解决措施**

如果文件中不包含export关键字，该文件将视作全局命名空间的一部分，相当于两个文件实质为同一个文件。

请添加export关键字使其成为独立命名空间，或者将声明的内容添加到自定义的命名空间中。

## 如何解决编译报错“ERROR: ArkTS Compiler Error ERROR: /bin/sh: "xxxx/es2abc": Operation not permitted”的问题

**问题现象**

编译报错“ERROR: ArkTS Compiler Error ERROR: /bin/sh: "xxxx/es2abc": Operation not permitted”。

**问题原因**

获取SDK后，Mac的安全设置会为可执行文件添加“来源于网络”的标识（com.apple.quarantine），导致文件无法执行。

**解决方案**

删除可执行文件的com.apple.quarantine标识。

```screen
xattr -d com.apple.quarantine /path/to/es2abc
```
