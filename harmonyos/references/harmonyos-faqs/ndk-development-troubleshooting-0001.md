---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ndk-development-troubleshooting-0001
title: NDK与Native开发问题排查与解决
breadcrumb: FAQ > 应用框架开发 > NDK开发 > NDK开发 > 故障排查 > NDK与Native开发问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-26T07:53:31+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:fe87707c3497d6409090470d95f0af0868089897556a8ae194bbcd75a825d6b4
---

## NDK调用Native方法异常闪退

### 问题现象

NDK工程中，调用Native方法报异常。

* 报错信息为符号找不到：

  ```txt
  Symbol not found: xxx, version: nul
  ```
* 报错信息为方法所属的对象未定义：

  ```txt
  TypeError: Cannot read property add of undefined
  ```

  报错信息为系统侧的符号找不到：

  ```txt
  xxx.so: __fd_chk: symbol not found
  ```

  或者：

  ```txt
  xxx: Symbol not found
  ```

  同时应用闪退。

### 定位过程

* 根据缺失的符号，查看对应的SO是否被打包到HAP中正确的路径下，并且该符号在SO中对外可见。
* 查看对应的SO是否存在其他依赖库，依赖库是否正确引入。
* 使用到的SO文件是否是通过HarmonyOS工具链编译的。
* 跨语言调用接口和声明文件是否正确编写。
* 参照版本变更说明，查看SO对应的源码中，有没有版本新增禁止的行为，如申请匿名内存或修改匿名内存。
* 排查SDK版本与工程机版本是否匹配。

### 分析结论

可能导致问题的原因为：

* SO名称或版本不匹配，不是使用HarmonyOS工具链编译的或未打包到正确的lib目录下。
* SO依赖其他SO，依赖的SO没有同步引入。
* 缺少了跨语言调用接口模块和声明文件，接口调用路径不同。
* 使用了被禁止的方法，如申请或修改匿名内存。
* SDK版本与工程版本不匹配。

### 修改建议

* 修改代码，确保未使用被禁止的方法。
* 使用HarmonyOS工具链编译库及其依赖的库，确认需要调用的接口对外可见。
* 将编译的SO放在NDK工程指定路径，参照指导编写跨语言接口模块并在ArkTS侧导入和正确调用。
* 为解决不同版本工程机与SDK之间的兼容性问题，建议工程机版本与IDE/SDK版本配套使用，见[配套关系](../harmonyos-releases/overview-allversion.md)。

## 开启HWAsan监测后应用崩溃如何解决

### 问题现象

未开启HWAsan监测时，应用正常运行，开启HWAsan监测后，应用崩溃闪退。

### 定位过程

1. 查看asan日志。

   ```txt
   Device info:HUAWEI Mate 60 Pro
   Build info:ALN-AL00 5.0.0.150(SP8C00E150R4P30log)
   Fingerprint:xxx
   Module name:com.xxx
   Version:1.0.0
   Pid:33555
   Uid:20020131
   Reason:heap-buffer-overflow
   ==appspawn==33555==ERROR: HWAddressSanitizer: tag-mismatch on address 0x000200eb5c20 at pc 0x005af67eda80
   WRITE of size 8 at 0x000200eb5c20 tags: 5a/ba (ptr/mem) in thread T0
       #0 0x5af67eda80  (/data/storage/el1/bundle/libs/arm64/libxxx.so+0x2da80) (BuildId: f8bf8a86************************697ffb3)
       #1 0x5af67dd2f0  (/data/storage/el1/bundle/libs/arm64/libxxx.so+0x1d2f0) (BuildId: f8bf8a86************************697ffb3)
       #2 0x5ad8dfe9e4  (/system/lib64/platformsdk/libace_napi.z.so+0x3e9e4) (BuildId: 85e70f1f************************2f4922c)

   [0x000200eb5c00,0x000200eb5c40) is a small allocated heap chunk; size: 64 offset: 32

   Cause: heap-buffer-overflow
   0x000200eb5c20 is located 32 bytes to the left of 40-byte region [0x000200eb5c40,0x000200eb5c68)
   allocated here:
       #0 0x5ad41e2614  (/system/lib64/libclang_rt.hwasan.so+0x22614) (BuildId: 92356864************************d1ed78d7)
       #1 0x5af67dcdd4  (/data/storage/el1/bundle/libs/arm64/libxxx.so+0x1cdd4) (BuildId: f8bf8a86************************697ffb3)
       #2 0x5ad8dfe9e4  (/system/lib64/platformsdk/libace_napi.z.so+0x3e9e4) (BuildId: 85e70f1f************************2f4922c)
       #3 0x5af0104b2c  (/system/lib64/module/arkcompiler/stub.an+0x404b2c)
       #4 0x5aefd0bbf4  (/system/lib64/module/arkcompiler/stub.an+0xbbf4)
       #5 0x26bfd64954  ([anon:ArkTS Heapnon movable space]+0x64954)
   ```
2. 点击asan日志中的链接即可跳转至引起内存错误的代码处。

   ```cpp
   static napi_value TcpInitCmdSocket(napi_env env, napi_callback_info info) 
   {
       logi(TAG, "%s:", __func__ );
       TcpCmdContext *context = (TcpCmdContext *)malloc(sizeof(TcpCmdContext));
       memset(context, 0, sizeof(TcpCmdContext));
       context->env = env;

       napi_value value;
       int64_t addr = (int64_t)context;
       napi_create_int64(env, addr, &value);
       return value;
   }

   void tcp_cmd_create(TcpCmdContext *ctx, char *ip, int port) 
   {
       logi(TAG, "%s", __func__);
       tcp_cmd_t *client = (tcp_cmd_t*)calloc(1, sizeof(tcp_cmd_t));
       ctx->client = client; // HWAsan检测跳转代码行
       client->port = port;

       return ;  
   }
   ```

定位到ctx->client = client，排查上下文代码发现调用了napi\_create\_int64，在HWAsan的运行环境中，napi\_create\_int64创建指针给JS调用，后续使用ctx的地址发生偏移导致运行崩溃。

### 分析结论

* ArkTS的Number类型基于IEEE 754双精度浮点数标准，仅能精确表示53位二进制整数。
* 未开启HWAsan时：系统仅使用40位地址空间，此时地址值在Number的安全范围内（240≈1.1×1012<<2^53），转换后不会丢失高位。
* 开启HWAsan后：地址扩展为完整64位，若高11位（64-53）非零，超出Number的53位精度范围，导致转换时高11位被截断。

### 修改建议

将代码段中的napi\_create\_int64改成napi\_create\_bigint\_int64。JavaScript的BigInt支持任意位数的整数表示，通过napi\_create\_bigint\_int64接口可直接将64位地址转换为BigInt，避免精度丢失。

## ArkTS向C++传递数据异常

### 问题现象

在ArkTS与Native C++通过Node-API接口进行数据传递时，经常会遇到一些数据传递前后不一致甚至报错的问题，如：

ArkTS向C++传递数据问题：

通过napi\_get\_value\_string\_utf8传递长string时，C++获取不到字符串内容。

### 定位过程

C++侧获取不到ArkTS传入的string，可能导致的原因有两种：

* 参数传入的string的内容是否为空；
* string的长度特别长；

可以通过ArkTS侧的源码排查，属于上述哪种情形。

### 分析结论

ArkTS传入的字符串长度超过限制，无法通过napi\_get\_value\_string\_utf8传递，该接口获取字符大小由底层内存决定，Node-API无法设置和更改。

### 修改建议

传输长string时，建议以Buffer传递，通过napi\_get\_buffer\_info来获取从TS层传来的Buffer，再转成string。

## C++向ArkTS传递数据异常

### 问题现象

在ArkTS与Native C++通过Node-API接口进行数据传递时，经常会遇到一些数据传递前后不一致甚至报错的问题，如：

C++向ArkTS传递数据问题：

* 通过napi\_create\_external\_arraybuffer异步传递Buffer，在ArkTS侧获取不到内容。
* 通过napi\_create\_buffer\_copy创建并复制数据到Buffer对象时报错：

  ```txt
  Create failed, current size: 2.969184 MiB, limit size: 2.000000 MiB
  ```
* 通过napi\_create\_typedarray创建并赋值Unicode字符串数据时报错：

  ```txt
  C03F00/ArkCompiler com.examp...lication E RangeError: The newByteLength is out of range.
  ```

### 定位过程

* 异步回调ArkTS收不到数据，通过代码排查是否使用了**external\_arraybuffer**，在External Buffer释放的地方加上日志，通过日志的时间戳检查C++侧数据是否在被取出时已经被释放；
* C++创建和复制数据到Buffer时出错报错，通过检索日志中包含**limit size: 2.000000 MiB**错误信息，判断拷贝的数据超过了2M的限制，在源码中找到Buffer拷贝的数据，确认其大小；
* 通过typedarray传递ArrayBuffer时，检索日志包含**is out of range**，则是数组越界导致，通过代码排查计算**类型大小×length**判断是否超出了数组的大小。

### 分析结论

* external\_arraybuffer不会拷贝内存，而是复用Node-API模块内存块，通过异步回调方式传递数据时，若C++侧数据释放了，ArkTS将获取不到数据；
* napi\_create\_buffer\_copy最大支持2M数据（2097152字节），超出报错；
* Unicode字符占用2字节，napi\_create\_typedarray以类型napi\_int16\_array传递Unicode字符时，2\*length超过数据长度时，出错。

### 修改建议

* 使用External ArrayBuffer复用Node-API内存时，确保在结果回调前内存不释放，或者使用线程安全函数。
* 传递Buffer数据控制数据在2M内，超出时，推荐使用napi\_create\_arraybuffer接口创建的ArrayBuffer对象，该接口没有数据大小限制。
* 创建ArrayBuffer对象时，计算检查数据类型长度，避免数据内存越界。

## NDK工程so库符号找不到排查

### 问题现象

NDK工程使用CMake编译时，报告链接错误，找不到符号，报错信息如下：

```txt
ld.lld: error: undefined symbol:XXX
```

so库编译安装成功，运行时调用NAPI导出方法报符号未找到。项目通过HAR包引入自定义NDK编译的so库，编译无报错，应用可以正常安装。运行调用NAPI导出方法时抛出符号未找到异常。确认so已打包进HAP包，CMake配置也添加了链接依赖。

### 定位过程

**场景一：**

可能的原因是编译时只依赖了对应的头文件，没有将对应的实现编译进so导致，可按如下步骤排查：

1. 在IDE工程里通过'Find in Files'（默认快捷键CTRL+SHIFT+F）查找工程是否包含了该符号对应的C/CPP文件。
2. 在工程编译的CMakeLists.txt里查看，编译时依赖的源码文件是否加入了该文件。
3. 可能是编译缓存或者构建文件损坏导致的。

**场景二**：

未找到的符号是预构建库中的符号。

按以下步骤排查：

1. 参考引入预构建库的指导文档，检查预构建so是否正确引入工程并在NDK的CMakeLists.txt中被依赖。
2. 通过file命令查看预构建库的ABI信息，是否为软链接文件，是否为HarmonyOS工程支持的arm64版本。

   ```shell
   arm64-v8a/lib# file libxxx.so
   libxxx.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[sha1]=xxxxxxxxx, not stripped
   ```
3. 对预构建的so，使用nm命令查看未找到的符号，是否包含在so导出的符号中（strip的库无法查看符号）。

   ```shell
   # nm libxxx.so
   0000000000000270 r abitag
   000000000000aa78 t add_format_xxx
   000000000000ab98 t add_sheet_xxx
   000000000000ab1c t add_xf_xxx
   ```
4. 通过objdump或者readelf命令，查看预构建so是否还依赖了其他so库。

   ```shell
   # objdump -x libxxx.so | grep NEEDED
   NEEDED               libc.so
   ```

   ```shell
   # readelf -d libxxx.so
   Dynamic section at offset 0x15b48 contains 24 entries:
   Tag        Type                         Name/Value
   0x0000000000000001 (NEEDED)             Shared library: [libc.so]
   ```
5. 通过源码或者so符号表查看该符号是否是C语言符号，在引入C++工程时，有没有使用extern C声明。

**场景三**：

运行时报符号未找到。

这是运行时动态链接失败，通常不是NAPI声明或HAP安装问题。按以下步骤排查：

1. 用llvm-readelf -Ws确认缺失符号在调用方so中为UND（未定义）状态，用llvm-nm -D确认依赖方so是否真正导出该符号；
2. 用llvm-readelf -d检查调用方的NEEDED和依赖库的SONAME，CMake写了依赖不代表最终ELF一定记录成功；
3. 若是C++符号，检查命名空间、参数、const、ABI及extern "C"、visibility("default")是否正确，可用llvm-cxxfilt解码符号；
4. 解压HAP，确认所有间接依赖均在同一libs/下，并排查同名旧版so被优先加载；
5. 若缺少napi\_\*符号，确认实际NAPI目标链接了libace\_napi.z.so，同时检查接口起始API是否高于设备系统版本；
6. HAR与主工程统一SDK/NDK、ABI及libc++\_shared.so版本，不同版本可能出现symbol not found。

### 分析结论

**场景一**：

* 使用HarmonyOS工具链构建so时，由于参数配置的原因，导致符号对应的文件没有编译或者导出，在so中找不到符号；
* 编译缓存没有更新，或者构建文件损坏；

**场景二**：

* 依赖预构建库so，只引入了头文件，没有引入so及其依赖的so，或者so依赖路径不对，导致链接时找不到函数的实现；
* 预构建so不是使用HarmonyOS工具链编译的，或者不是arm64版本的，在NDK工程不可用，无法解析其中的符号；
* 对预构建的C语言so，在C++工程里引用头文件时，没有使用extern C声明，C++函数编译生成的符号和C不同，因此在对应的so中无法找到对应的实现；
* 引入的头文件版本和预构建so的源码版本不一致，函数的实现和头文件不一致（如参数个数、类型等），导致从头文件中引用的符号找不到；

**场景三**：

* 运行时动态链接失败，缺失符号在依赖方so中未真正导出；
* 调用方NEEDED与依赖库SONAME不匹配，CMake配置了依赖但最终ELF未正确记录；
* C++符号因命名空间、参数、const、ABI或缺少extern "C"和visibility("default")声明导致符号名不匹配；
* 间接依赖未全部放在同一libs/目录下，或同名旧版so被优先加载；
* napi\_\*符号缺失，NAPI目标未链接libace\_napi.z.so，或接口起始API高于设备系统版本；
* HAR与主工程使用的SDK/NDK、ABI或libc++\_shared.so版本不一致。

### 修改建议

**场景一**：

* 使用NDK构建工程时，参考官方示例和CMake语法手册，添加函数的实现文件到库编译脚本中：
* 通过IDE工具栏Build > Clean Project后，再次编译工程。

**场景二**：

* 使用预构建库，库以及其依赖的库，都需要使用HarmonyOS工具链构建arm64版本，编译参数可参考应用在其他平台使用的构建参数，并参考预构建库文档将so引入工程并添加依赖。使用系统C API时，也需要将对应的so添加到依赖中。需要注意的是，构建的三方so，其.so文件可能只是个软链接，需要将其链接的bin文件一并导入工程。
* C++文件引用C语言的头文件时，需要用extern C声明包裹。

**场景三**：

* 使用llvm-readelf和llvm-nm工具确认缺失符号的导出状态，确保依赖方so真正导出了该符号。
* 用llvm-readelf -d检查NEEDED和SONAME是否匹配，确保CMake配置的依赖在最终ELF中正确记录。
* 对于C++符号，确认extern "C"声明和visibility("default")属性正确设置，可用llvm-cxxfilt解码符号名辅助排查。
* 解压HAP包，确保所有间接依赖so均放在同一libs/目录下，移除同名旧版so避免被优先加载。
* 若缺少napi\_\*符号，确保NAPI目标链接了libace\_napi.z.so，并检查接口起始API不高于设备系统版本。
* HAR与主工程统一SDK/NDK、ABI及libc++\_shared.so版本，避免因版本不一致导致symbol not found。
* 在CMake中增加-Wl,--no-undefined编译选项，将未解析符号提前到链接阶段暴露。
