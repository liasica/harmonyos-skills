---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-asan-detection
title: 使用ASan检测内存错误
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 地址越界类问题检测 > 使用ASan检测内存错误
category: best-practices
scraped_at: 2026-12-29T10:56:56+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:10ad7b451d82c52fd475eec75eec4b75554145e95a0e47fd545af8da8b93be2a
---

ASan的能力概述和检测原理可参看[地址越界检测能力概述](../doccenter-app-quality/bpta-stability-address-sanitizer-overview.md)以及[ASan检测原理](../doccenter-app-quality/bpta-stability-address-sanitizer-principle.md#section159561141247)，适用于开发态调试压测场景。

## 使用约束

* 如果应用内的任一模块使能ASan，那么entry模块需同时使能ASan。如果entry模块未使能ASan，该应用在启动时将闪退，出现CPP Crash报错。
* ASan和其他内存检测工具能力互斥，不能同时开启，ASan、TSan、UBSan、HWASan、GWP-ASan五个只能开启其中一个。

## 配置参数

ASAN\_OPTIONS：在运行时配置ASan的行为，包括设置检测级别、输出格式、内存错误报告的详细程度等。常用参数请查看表1。

ASAN\_OPTIONS支持在app.json5中配置，也支持在Run/Debug Configurations中配置。app.json5的优先级较高，即两种方式都配置后，以app.json5中的配置为准。

### 在app.json5中配置环境变量

打开AppScope > app.json5文件，添加配置示例如下。

```json5
{
  "app": {
    "appEnvironments": [
      {
        "name": "ASAN_OPTIONS",
        "value": "log_exe_name=true abort_on_error=0 print_cmdline=true" // The example is for reference only; the actual content shall prevail
      },
    ],
    ...
  }
}
```

配置ASan参数时，建议带上以下各项，并设置成默认值，然后按需进行修改。

```xml
allow_user_segv_handler=1
detect_odr_violation=0
alloc_dealloc_mismatch=0
allocator_may_return_null=1
detect_container_overflow=0
abort_on_error=0
halt_on_error=0
report_globals=0
handle_abort=0
allow_user_poisoning=1
log_exe_name=true
handle_segv=0
detect_stack_use_after_return=0
print_module_map=2
handle_sigbus=0
```

### 在Run/Debug Configurations中配置环境变量

具体请查看[配置环境变量](../harmonyos-guides/ide-run-debug-configurations.md#section9413113717532)。

表1 常用参数

| 参数 | 默认值 | 是否必填 | 说明 |
| --- | --- | --- | --- |
| log\_exe\_name | true | 是 | 不可修改。指定内存错误日志中是否包含执行文件的名称。 |
| log\_path | /dev/hwasan/hwasan.log | 否 | ROM版本小于NEXT.0.0.68时必填，值不可修改；NEXT.0.0.68及以上版本不再需要该参数。 |
| abort\_on\_error | 0 | 是 | 指定在打印错误报告后调用abort()或\_exit()。  - false(0)：打印错误报告后使用\_exit()结束进程。  - true(1)：打印错误报告后使用abort()结束进程，同时会生成cppcrash日志。 |
| strip\_path\_prefix | - | 否 | 内存错误日志的文件路径中去除所配置的前缀。  如：/data/storage/el1。 |
| detect\_stack\_use\_after\_return | 0 | 否 | 指定是否检查访问指向已被释放的栈空间。  - false(0)：不检查。  - true(1)：检查。 |
| halt\_on\_error | 0 | 否 | 检测内存错误后是否继续运行。  - 0表示继续运行。  - 1表示结束运行。 |
| malloc\_context\_size | - | 否 | 内存错误发生时，显示的调用栈层数。 |
| suppressions | "" | 否 | 屏蔽文件名。 |
| handle\_segv | - | 否 | 检查段错误。 |
| handle\_sigill | - | 否 | 检查SIGILL信号。 |
| quarantine\_size\_mb | 256 | 否 | 指定检测访问指向已被释放的栈空间错误的隔离区大小。 |

更多可配置参数请参见[asan\_flags](https://gitcode.com/openharmony/third_party_llvm-project/blob/master/compiler-rt/lib/asan/asan_flags.inc)。

## ASan使能

可通过以下两种方式使能ASan。每种方式分为DevEco Studio场景和流水线场景。

### 方式一 调试窗口快速使能

**DevEco Studio场景**

1. 在运行调试窗口，点击**Diagnostics**，勾选**Address Sanitizer**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/2RzwmlS1TY6s4zFUvcItbA/en-us_image_0000003600142161.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA48E398ECAD66E43A6A4F01C572039170692CB8D7E69FA927A862842E9BD125)
2. 如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/SNALKMAmSAmd7E8I0TsLnA/en-us_image_0000003600201703.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3BE723FD0684F16E842A2629981E57D807D76AC7CF712E882F7041984EC6688)

**流水线场景**

在hvigorw命令后加上**ohos-debug-asan=true**的选项，执行hvigorw命令，更多options参考[命令行构建工具（hvigorw）](../harmonyos-guides/ide-hvigor-commandline.md)。

```screen
hvigorw [taskNames...] ohos-debug-asan=true  <options>
```

同上，如果有引用本地library，需在library模块的build-profile.json5文件中，配置arguments字段值为“-DOHOS\_ENABLE\_ASAN=ON”，表示以ASan模式编译so文件。

### 方式二 配置文件方式使能

**DevEco Studio场景**

1. 修改工程目录下AppScope/app.json5，添加ASan配置开关。

   ```screen
    "asanEnabled": true
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/OgiIP-9fQmq2U4VINdm2nA/en-us_image_0000003600082215.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F58EC9386642D6638854ABD71F1C3B4B2715ABD7A886CBE7755AE84988A949D)
2. 设置模块级构建ASan插桩。

   在需要使能ASan的模块中，通过添加构建参数开启ASan检测插桩，在对应模块的模块级build-profile.json5中添加命令参数：

   ```screen
    "arguments": "-DOHOS_ENABLE_ASAN=ON"
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/0YVZDEbQRSi4WrG7Vgvx8Q/en-us_image_0000003600142162.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=38700B550AFAFFC7F51DB236B4AEF615F5DC557258005E826A7ECDB9B086E3E7)

**说明** 

该参数未配置不会报错，但是除包含malloc和free函数等少数内存错误外，出现其他需要插桩检测的内存错误时，ASan无法检测到错误。

**流水线场景**

在AppScope/app.json5和模块build-profile.json5配置对应asan项后，可直接执行hvigorw命令，更多options参考[命令行构建工具（hvigorw）](../harmonyos-guides/ide-hvigor-commandline.md)。

```screen
hvigorw [taskNames...] ohos-debug-asan=true  <options>
```

**说明** 

当通过Diagnostics勾选启用ASan后，即便app.json5中asanEnabled设为false仍会生效。

## ASan插桩验证

当应用依赖未经过ASan插桩的第三方或第四方库时，ASAN无法检测这些库中可能存在的越界错误。因此，对于应用所引用的第三方或第四方动态库，必须单独进行ASan插桩适配处理，以确保内存错误能够被完整捕获。 动态库插桩状态检查方法，可使用llvm-readelf工具检查目标动态库是否已完成ASan插桩，当前默认以动态库的方式链接，查询是否插桩成功命令如下：

```screen
llvm-readelf -d libthird_party.so | grep 'libclang_rt.asan.so'
```

若是静态链接，可使用如下命令查询：

```screen
llvm-readelf -s libthird_party.so | grep '__asan_init'
```

**说明** 

llvm-readelf工具路径为：${DevEco Studio安装目录}/sdk/default/openharmony/native/llvm/bin或者${command-line-tools安装目录}/sdk/default/openharmony/native/llvm/bin/llvm-readelf。

## 运行ASan

1. 运行或调试当前应用。
2. 当程序出现内存错误时，弹出ASan log信息，点击信息中的链接即可跳转至引起内存错误的代码处（非release版本）。release版本本地无工程代码，可以使用[堆栈轨迹分析](../harmonyos-guides/ide-release-app-stack-analysis.md)，提供要解析堆栈的so，解析结果为源码地址。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/P63KjC6MTp6SHIWX0zQk6g/en-us_image_0000003600201704.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=91CEF8C7A8E2CFB55C231A6E35C635038BD3A187248A425166AF3EDF419F59A4)

## ASan异常检测类型

当前提供案例在[debug版本应用](../harmonyos-guides/performance-analysis-kit-terminology.md#debug版本应用)中可产生ASan，[release版本应用](../harmonyos-guides/performance-analysis-kit-terminology.md#release版本应用)因为在编译构建期间会进行代码优化，不一定会产生异常。

**说明** 

对于[release版本应用](../harmonyos-guides/performance-analysis-kit-terminology.md#release版本应用)，本地无工程代码，可以使用AnalyzeStackTrace功能，提供要解析堆栈的so，解析结果为源码地址。

| 常见ASan检测异常码 | 说明 | 可能的Crash信号 |
| --- | --- | --- |
| heap-buffer-overflow | 超出堆上分配的缓冲区范围。 | SIGSEGV（段错误）、SIGABRT（异常终止）、SIGILL（非法指令）、SIGFPE（浮点异常）、SIGTRAP（陷阱）。 |
| stack-buffer-overflow/underflow | 超出栈上分配的缓冲区范围。 | SIGSEGV（段错误）、SIGABRT（异常终止）、SIGILL（非法指令）、SIGFPE（浮点异常）、SIGTRAP（陷阱）。 |
| heap-use-after-free | 使用了释放后的堆内存。 | SIGSEGV（段错误）、SIGABRT（异常终止）。 |
| stack-use-after-scope | 栈变量在作用域外被使用。 | SIGSEGV（段错误）、SIGABRT（异常终止）。 |
| attempt-free-nonallocated-memory | 尝试释放了非堆对象（non-heap object）或未分配内存。 | SIGSEGV（段错误）、SIGABRT（异常终止）。 |
| double-free | 重复释放内存。 | SIGSEGV（段错误）、SIGABRT（异常终止）。 |

### heap-buffer-overflow

**背景**

访问堆内存越界（上下界）。

**代码实例**

```cpp
int HeapBufferOverflow()
{
    char* buffer;
    buffer = (char *)malloc(100);
    *(buffer + 101) = 'n';
    *(buffer + 102) = 'n';
    free(buffer);
    printf("address: %p", buffer);
    return buffer[1];
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：AddressSanitizer: heap-buffer-overflow。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/er1ME_Z9T46MSfnpz9gEkQ/en-us_image_0000003600082216.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AA1A83E55D92FF930A90D3A889E3E9CC0EB3A4793252916A311BD4034D3252E)

**修改方法**

注意数组的长度，不要访问越界。

**推荐建议**

已知大小的数组注意访问不要越界，访问已知大小数组前先判断访问位置是否落在边界外。

### stack-buffer-overflow

**背景**

访问越栈内存上界。

**代码实例**

```cpp
int StackBufferOverflow() {
    int subscript = 43;
    char buffer[42];
    buffer[subscript] = 42;
    printf("address: %p", buffer);
    return 0;
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：AddressSanitizer: stack-buffer-overflow。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/SswwWReiT4aoTAmmUeQXnQ/en-us_image_0000003600142163.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=49CEDB4E7B9B89AB4499ED4E77B99E52987E60A4B5F096181DD1D45A6039943E)

**优化建议**

访问索引不应大于上界。

### stack-buffer-underflow

**背景**

访问越栈内存下界。

**代码实例**

```cpp
int StackBufferUnderflow() {
    int subscript = -1;
    char buffer[42];
    buffer[subscript] = 42;
    printf("address: %p", buffer);
    return 0;
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：AddressSanitizer: stack-buffer-underflow。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/0n_A1G_rSs6Rmh1rm5ehhw/en-us_image_0000003600201705.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4A32E61B6FE6F12632657F0565DC4FA68B4CE31CEE43E9B3FA1BD8014B2388E)

**优化建议**

访问索引不应小于下界。

### heap-use-after-free

**背景**

当指针指向的内存被释放后，仍然通过该指针访问已经被释放的内存，就会触发heap-use-after-free。

**代码实例**

```cpp
int HeapUseAfterFree()
{
    int *array = new int[100];
    delete[] array;
    return array[5];
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，显示reason为AddressSanitizer: heap-use-after-free。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/IrKFCwJ_TLqWBTubVsC7Kw/en-us_image_0000003600082217.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4DB2B3CC51B12D2B3E090B14195D4BDD0F49E85E54417CF3B5334EDE6A79402)

**修改方法**

已经释放的指针不要再使用，将指针设置为NULL/nullptr。

**推荐建议**

使用智能指针，或实现一个free()函数的替代版本或者delete析构器来保证指针的重置。

### stack-use-after-scope

**背景**

栈变量在作用域之外被使用。

**代码实例**

```cpp
int *gp;
bool b = true;
int StackUseAfterScope() {
    if (b) {
        int x[5];
        gp = x + 1;
        printf("address: %p", gp);
    }
    return *gp;
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：AddressSanitizer: stack-use-after-scope。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/6S4GqKVwRcSnakwbtybS0Q/en-us_image_0000003600142164.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B37AC2ED672D335CE20005E9C35D217786835472A34CB15DCF217322B4BD9427)

**优化建议**

在作用域内使用该变量。

### attempt-free-nonallocated-memory

**背景**

尝试释放了非堆对象（non-heap object）或未分配内存。

**代码实例**

```cpp
int AttempFreeNonAllocatedMem() {
    int value = 42;
    printf("address: %p", &value);
    free(&value);
    return 0;
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：

AddressSanitizer: attempting free on address which was not malloc()-ed。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/BdcUuQ5ZTj64G_9m5ixiYQ/en-us_image_0000003600201706.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=43DC5437AA7B1681EA104B5C2E547F2D92FB3CD3353D2BC1BABE82F6AC1B372D)

**优化建议**

不要对非堆对象或未分配的内存使用free()函数。

### double-free

**背景**

重复释放内存。

**代码实例**

```cpp
int DoubleFree() {
    int *x = new int[42];
    printf("address: %p", &x);
    delete [] x;
    delete [] x;
    return 0;
}
```

**影响**

导致程序存在安全漏洞，并有崩溃风险。

开启ASan检测后，触发demo中的函数，应用闪退报ASan，包含字段：AddressSanitizer: attempting double-free。

**定位思路**

如果有工程代码，直接开启ASan检测，debug模式运行后复现该错误，可以触发ASan，直接点击堆栈中的超链接定位到代码行，能看到错误代码的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/hMIbHsCSQJub-c-_n-O5TA/en-us_image_0000003600082218.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=E78E0AAEBD1CC518386C30B53C9D8293390FCE3FE5BF0ACE03D84BBE09B75035)

**修改方法**

已经释放一次的指针，不要再重复释放。

**推荐建议**

变量定义声明时初始化为NULL，释放内存后也应立即将变量重置为NULL，这样每次释放之前都可以通过判断变量是否为NULL来判断是否可以释放。

### Other-categories

未知的错误类型，持续更新中。

## 日志规格和日志获取方式

请参看[日志获取方式](../harmonyos-guides/address-sanitizer-guidelines.md#日志获取方式)和[ASan日志规格](../harmonyos-guides/address-sanitizer-guidelines.md#asan日志规格)。
