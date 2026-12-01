---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/integrate-third-party-dlls
title: 三方动态链接库集成
breadcrumb: 指南 > NDK开发 > 构建NDK工程 > 三方动态链接库集成
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:59+08:00
doc_updated_at: 2026-09-14
content_hash: sha256:b32f391f6449167cfe565a88faea572bff5cc9337abe948acd39084afe08e9e5
---

## 概述

在实际项目中，业务功能可能由不同“团队/组织”提供，如：团队A开发功能编译生成so库，团队B引用so库进行后续开发。so库可以将项目的不同功能模块化，提升代码的复用性和工程的可维护性。团队开发过程中引用三方so库的场景可分为两种：

1. 在Native侧引用三方so库。
2. 在ArkTS侧引用三方so库。

下面针对这两种场景给出具体的实现方案。

## 在Native侧引用三方so库

按照实际开发场景可分为两部分：编译生成so库和在Native侧引用so库。

第一部分：开发功能函数，编译生成so库。具体操作可参考：[使用命令行CMake构建NDK工程](build-with-ndk-cmake.md)。

第二部分：在Native侧引用so库调用功能函数。可以采用如下两种方案：

* 方案一：通过编译动态链接库的方式引用。
* 方案二：通过调用dlopen的方式引用。

### 通过编译动态链接库的方式引用

**实现原理**

将so库加入到工程中，在Native侧使用CMake编译动态链接库，通过include引用头文件调用功能函数。

**开发步骤**

以引用一个加法计算so库为例，具体实现步骤如下：

1. 将第一部分生成的so库文件置于entry/libs对应的架构目录下，将其对应的头文件置于src/main/cpp目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/MHFckwpiRmOmAOvX94lO-w/zh-cn_image_0000002826513149.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A62E32AF77DA3EA47AA298B6C58247677B5DE18DA48EC62ADB1B4B97F4D61D6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/vBipEfZeRz-z61Qo1pWvOA/zh-cn_image_0000002798153148.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA9EE2C36D03EB46EEBCA4AC13D96C65420D38B63183FA7495F8CFC6F1BB4C1)
2. 修改src/main/cpp目录下CMakeLists.txt文件配置，使用target\_link\_libraries命令将需要预加载的加法so库链接到项目中。

   ```txt
   # Compile and link third-party SO libraries
   target_link_libraries(entry PUBLIC ${NATIVERENDER_ROOT_PATH}/../../../libs/${OHOS_ARCH}/libnativeAdd.so)
   ```
3. 在Native侧通过头文件引用加法so库。

   ```
   static napi_value NAPI_Global_nativeAdd(napi_env env, napi_callback_info info) {
       size_t argc = 2;
       napi_value args[2] = {nullptr};

       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);

       napi_valuetype valuetype0;
       napi_typeof(env, args[0], &valuetype0);

       napi_valuetype valuetype1;
       napi_typeof(env, args[1], &valuetype1);

       double value0;
       napi_get_value_double(env, args[0], &value0);

       double value1;
       napi_get_value_double(env, args[1], &value1);

       napi_value ret;
       napi_create_double(env, add(value0, value1), &ret);

       return ret;
   }

   // ...

   EXTERN_C_START
   static napi_value Init(napi_env env, napi_value exports) {
       napi_property_descriptor desc[] = {
           {"nativeAdd", nullptr, NAPI_Global_nativeAdd, nullptr, nullptr, nullptr, napi_default, nullptr},
           // ...
       napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
       return exports;
   }
   EXTERN_C_END
   ```
4. 在index.d.ts文件中导出Native侧提供的接口，在ArkTS侧进行结果验证。

   ```ts
   // Export the addition calculation APIs provided on the Native side
   export const nativeAdd: (a: number, b: number) => number;
   ```

   在ArkTS侧调用Native侧提供的接口进行加法计算。

   ```ts
   // Integrate the SO library on the Native side directly to complete the addition operation
   let result = testNapi.nativeAdd(Number(this.paramX), Number(this.paramY));
   ```

**图 1** 在Native侧通过编译动态链接库的方式引用so库完成加法运算效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/lmEwC6RxS0iNiXuz3XjTSw/zh-cn_image_0000002797993220.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD63FEA5C92257907389078EF1436FCBD8F87DA18DFDB9CE972005FCE8B6A713)

### 通过调用dlopen的方式引用

**实现原理**

将so库加入到工程中，在ArkTS侧将so库的沙箱路径传递至Native侧，在Native侧使用dlopen解析so库调用功能函数。但是需要注意，该方案只能引用C语言编译模式生成的so库，因此用于生成so库的.h头文件需要用extern "C" {}包裹。

**开发步骤**

以引用一个减法计算so库为例，具体实现步骤如下：

1. 将第一部分生成的so库文件置于entry/libs对应的架构目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/ws12r7apSVGpPcgT6qYzdg/zh-cn_image_0000002826633091.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=E33EA0EEA510F06A9ED12515B1E54005E4E7935BF0C5985D60E2129EC78A06AA)
2. 在ArkTS侧将so库的[应用沙箱目录](app-sandbox-directory.md)传递至Native侧。

   **说明** 

   此处需要使用so库的沙箱路径，而不是其真实路径。

   为保障用户隐私安全，dlopen具有命名空间隔离能力，应用可以加载的动态库受到命名空间的限制。一般应用只能够加载应用安装包目录/data/storage/el1/bundle下的动态库，以及系统内置对外开放的动态库，若加载自定义路径动态库会报错：MUSL-LDSO bundlename E Open absolute\_path library: check ns accessible failed, pathname libxxx.so namespace moduleNs\_default。

   ```ts
   let projectPath = this.getUIContext().getHostContext()!.bundleCodeDir; // Get the project path
   let abiPath = deviceInfo.abiList === 'x86_64' ? 'x86_64' : 'arm64';
   let soLibPath = `${projectPath}/libs/${abiPath}/libnativeSub.so`;
   ```
3. 在Native侧引入dlfcn.h，通过调用dlopen解析so库实现减法计算。

   ```
   typedef double (*Sub)(double, double);
   static napi_value NAPI_Global_nativeSub(napi_env env, napi_callback_info info) {
       size_t argc = 3;
       napi_value args[3] = {nullptr};
       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
       double value0;
       napi_get_value_double(env, args[0], &value0);
       double value1;
       napi_get_value_double(env, args[1], &value1);
       size_t length = 0;
       napi_status status = napi_get_value_string_utf8(env, args[2], nullptr, 0, &length);
       if (status != napi_ok) {
           return nullptr;
       }
       char *path = new char[length + 1];
       std::memset(path, 0, length + 1);
       napi_get_value_string_utf8(env, args[2], path, length + 1, &length); // Get the SO library path information
       void *handle = dlopen(path, RTLD_LAZY);                              // Open a SO library and get the path
       napi_value result = nullptr;
       Sub sub_func = (Sub)dlsym(handle, "sub"); // Get the function named sub
       status = napi_create_double(env, sub_func(value0, value1), &result);
       delete[] path;
       dlclose(handle); // Remember to close the SO library
       if (status != napi_ok) {
           return nullptr;
       }
       return result;
   }

   EXTERN_C_START
   static napi_value Init(napi_env env, napi_value exports) {
       napi_property_descriptor desc[] = {
           // ...
           {"nativeSub", nullptr, NAPI_Global_nativeSub, nullptr, nullptr, nullptr, napi_default, nullptr}};
       napi_define_properties(env, exports, sizeof(desc) / sizeof(desc[0]), desc);
       return exports;
   }
   EXTERN_C_END
   ```
4. 在index.d.ts文件中导出Native侧提供的接口，在ArkTS侧进行结果验证。

   ```ts
   // Export the subtraction calculation interface provided by the Native side
   export const nativeSub: (a: number, b: number, path: string) => number;
   ```

   在ArkTS侧调用Native侧提供的接口进行减法计算。

   ```ts
   // Integrate the SO library on the Native side by dlopen to complete the subtraction operation
   let result = testNapi.nativeSub(Number(this.paramX), Number(this.paramY), soLibPath);
   ```

**图 2** 在Native侧通过调用dlopen引用三方so库完成减法运算效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/aG_I1n4eQTWHv02iwOBJvA/zh-cn_image_0000002826513151.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=14140160B7963B296C4F2682BC1AAEC4A7B03D97C9CB3CE95F751D6C1D2C060E)

## 在ArkTS侧引用三方so库

按照实际开发场景可分为两部分：生成适配Native的so库和在ArkTS侧引用so库。

第一部分：开发功能函数，编译生成so库并适配Native。具体操作可参考：[使用命令行CMake构建NDK工程](build-with-ndk-cmake.md)。

第二部分：在ArkTS侧通过配置模块动态依赖的方式引用so库。

### 通过配置模块动态依赖引用

**实现原理**

将so库和对应的Native侧接口文件加入到工程中，在工程中配置so库对应的模块动态依赖，在ArkTS侧通过import引入依赖接口调用so库。但是需要注意该方案只能引用适配Native的so库，因此在编译生成so库时需要实现功能函数并[向Napi注册其Native侧接口](use-napi-process.md#native侧方法的实现)，提供对应的Native侧接口文件index.d.ts和配置文件oh-package.json5。

**开发步骤**

以引用一个乘法计算so库为例，具体实现步骤如下：

1. 将第一部分生成的so库文件置于entry/libs对应的架构目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/SAKZaJYFStW_NxBRl1flTQ/zh-cn_image_0000002798153150.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=147A91B5A4215F60BE83514625292FF0622AE1E3F3B518A0E7A2BBFC9AD07ED9)
2. 在src/main/cpp/types下新建目录并将so库模块src/main/cpp/types目录下的index.d.ts、oh-package.json5移动到该目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/Z74q8zbhRzi2uHkcQu-ukQ/zh-cn_image_0000002797993222.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=C87D6210DB49DAF0FDD2310FEAA61AC5A89DA2741FA64383F3BA8CDC8970258B)
3. 在模块级oh-package.json5中声明乘法so库根目录路径。

   ```json5
   {
     // ...
     "dependencies": {
       // ...
       // The declared dependency name should match the name of the referenced SO library
       "libmultiply.so": "file:./src/main/cpp/types/libmultiply"
     }
   }
   ```
4. 在ArkTS侧使用import引用oh-package.json5中声明的依赖并进行结果验证。

   ```ts
   // Integrate the SO library that has been adapted to Native On the ArkTS side to complete the multiplication operation
   let result = multiplyNapi.multiply(Number(this.paramX), Number(this.paramY));
   ```

**图 3** 在ArkTS侧引用已经适配Native的三方so库完成乘法运算效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/6pEABa_bSaScWzgpfKDQeA/zh-cn_image_0000002826633093.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=791A3F32CCEEE18BCE9FAC31021CC77A35C93DA6CC720DFDE47FADA498E76690)

## 常见问题

### 如何在同一个工程中实现三方so库的编译和引用

可以在工程中创建两个Module，通过其中一个Module编译生成加法、减法和乘法运算so库，通过另外一个Module引用三方so库，进行结果验证。

**参考链接**

* [使用命令行CMake构建NDK工程](build-with-ndk-cmake.md)
* [在NDK工程中使用预构建库](build-with-ndk-prebuilts.md)

### 在集成三方so库时，.so库文件和.h头文件一定要置于上述方法的路径下吗

不一定。原则上.so库文件和.h头文件可以置于需要引用so库的工程目录的任意位置，但是需要在工程的CMakeLists.txt文件中修改文件配置。如：将add.h头文件和libnativeAdd.so库文件放置在entry的根目录下，需要在CMakeLists.txt文件中通过include\_directories命令添加entry的根目录作为头文件路径，并修改target\_link\_libraries命令中需要预加载的加法so库的路径，才能保证so库链接成功。

**代码示例**

```text
# src/main/cpp/CMakeLists.txt
include_directories(${NATIVERENDER_ROOT_PATH}/../../..)
target_link_libraries(entry PUBLIC ${NATIVERENDER_ROOT_PATH}/../../../libnativeAdd.so)
```

### 在纯ArkTS工程中如何引用三方so库

纯ArkTS工程可以通过配置模块动态依赖的方式引用so库。但是需要注意，在引用过程中除了将已经适配Native的xxx.so库文件置于entry/libs对应的架构目录下外，还需要将编译三方so库时配套产生的libc++\_xxx.so库文件置于该目录下。

**示例如下**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/R0f6Km8XSEmuBO9Gr2O2Bg/zh-cn_image_0000002826513153.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A3D979B6A06B936E816A1991351378D6CF3239D81A311A7CE9FE2AAE9912351)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/IpR0dO6VSx-TVK2KsJ3_6g/zh-cn_image_0000002798153152.png?HW-CC-KV=V1&HW-CC-Date=20261201T092059Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB09643D4A35B1C672B0BAEF1FF4C56A6D182A8E7E5D89500C5B0CE83722CEFF)

## 示例代码

* [实现动态链接库（.so）的引用](https://gitcode.com/harmonyos_samples/NativeSoIntegration)
