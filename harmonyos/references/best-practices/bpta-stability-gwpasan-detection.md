---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-gwpasan-detection
title: 使用GWP-ASan检测内存错误
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 地址越界类问题检测 > 使用GWP-ASan检测内存错误
category: best-practices
scraped_at: 2026-12-29T10:56:56+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:c5151165b04f37971e4520b3ed4673dbe648cde11a8b189418aa102a4eeb25bf
---

GWP-ASan的能力概述和检测原理可参看[地址越界检测能力概述](../doccenter-app-quality/bpta-stability-address-sanitizer-overview.md)以及[GWP-ASan检测原理](../doccenter-app-quality/bpta-stability-address-sanitizer-principle.md#section555616291854)，适用于运行态商用场景。

## 使用约束

ASan、TSan、UBSan、HWASan、GWP-ASan不能同时开启，五个只能开启其中一个。

## GWP-ASan使能

可通过以下两种方式使能GWP-ASan。

### 方式一修改app配置文件

在app.json5中添加"GWPAsanEnabled": true配置，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/5Z0kYwcBQQWQYHhYON4jcQ/en-us_image_0000003600201709.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=8719E79BE376F67335B2C0BBF2D60938521A1DE4F1F83FBEDAFD9F3E9117AA8D)

开启GWP-ASan检测后，如果应用发生地址越界问题，且GWP-ASan正好采样监控到该问题，GWP-ASan会记录地址越界事件并且使进程崩溃。开发者可以订阅地址越界事件来获取相关信息。具体请参见[地址越界事件介绍](../harmonyos-guides/hiappevent-watcher-address-sanitizer-events.md)。

### 方式二调用hidebug接口

从API version 20开始，GWP-ASan支持通过hidebug接口配置参数，可配置项详见[GwpAsanOptions](../doccenter-references/api/js-apis-hidebug.md#gwpasanoptions20)。

从API version 24开始新增isRecover参数，用于控制应用在100%开启GWP-ASan时是否以可恢复模式运行。接口的具体使用方法请参见[hidebug.enableGwpAsanGrayscale](../harmonyos-references/js-apis-hidebug.md#hidebugenablegwpasangrayscale20)。

## GWP-ASan异常检测类型

GWP-ASan异常检测类型、代码实例及分析定位思路如下。

GWP-ASan会按配置比例采样malloc()和new等堆分配操作，并使用GWP-ASan的分配器。发生异常时，程序会访问这些Guard Page，从而触发检测。

IsInGwpAsanGuard()用于检测给定的ptr指针是否位于GWP-ASan的Guard Page中。调用后可明确知道此次异常由GWP-ASan捕获，并非使用系统原生分配器，从而保证调试时能够稳定复现GWP-ASan异常。详细代码如下：

```cpp
template<typename T>
static bool IsInGwpAsanGuard(T* ptr)
{
    constexpr size_t lineSize = 512;
    const char* mapsPath = "/proc/self/maps";
    const char* guardTag = "[anon:GWP-ASan Guard Page]";
    struct Range { uintptr_t start, end; };
    static std::vector<Range> ranges;
    static bool initialized = false;

    if (!initialized) {
        FILE* fp = fopen(mapsPath, "r");
        if (!fp) {
            return false;
        }
        char line[lineSize];
        while (fgets(line, sizeof(line), fp)) {
            uintptr_t lineStart;
            uintptr_t lineEnd;
            char dash = '\0';
            if (!strstr(line, guardTag)) {
                continue;
            }
            std::stringstream ss(line);
            if (!(ss >> std::hex >> lineStart >> dash >> lineEnd)) {
                continue;
            }
            if (dash != '-') {
                continue;
            }
            ranges.push_back({lineStart, lineEnd});
        }
        fclose(fp);
        initialized = true;
    }

    // Check whether ptr is within the Guard Page range.
    uintptr_t addr = reinterpret_cast<uintptr_t>(ptr);
    for (const auto& r : ranges) {
        if (addr >= r.start && addr < r.end) {
            return true;
        }
    }
    return false;
}
```

### use after free

**背景**

use after free（释放后使用）类型指的是程序释放堆内存后，仍通过旧指针继续访问该内存。释放一块已分配的内存时，slot会变成不可访问状态。再次使用该内存时，程序会触发并上报use after free异常。

**代码实例**

```cpp
static napi_value UseAfterFree([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int size = 1024;
    for (int i = 0; i < count; i++) {
        int* p = static_cast<int*>(malloc(size));
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(p)) {
            continue;
        }
        p[0] = 1;
        free(p);
        p[0] = 0;
    }
    return {};
}
```

**影响**

指针指向的内存释放后，仍通过该指针访问该内存，将导致程序存在安全漏洞和崩溃风险。

**定位思路**

use after free问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/dm1BaPlsQCCbcmVTr9va0g/en-us_image_0000003600082221.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E690FB67A98C973F5C25640FA8D9171EE52A169204E290AEEC6E126931E6383)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现use after free异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/bVjYjykIT2-vN8ikQ_uk0g/en-us_image_0000003600142168.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=743A74E236FCAB1C7FE1E3A7932606257B314D0EB65F9BE79C9822204E25D19B)

**修改方法**

1. 确保在最后一次使用完成后再释放堆内存。
2. 释放后清空所有悬空引用，不再通过原指针或其他别名指针访问该内存。
3. 使用智能指针自动管理生命周期。

**推荐建议**

1. 优先使用智能指针管理C++对象的生命周期。
2. 释放内存后及时将指针置为nullptr，降低使用悬空指针的风险。
3. 明确临时变量的作用域和生命周期，避免将局部对象地址、临时对象指针或已释放堆对象指针传递到作用域外继续使用。
4. 避免在异步回调、线程任务、缓存列表中保存裸指针，如必须保存需明确对象生命周期。

### double free

**背景**

double free指同一块堆内存释放两次。第一次释放后该指针已失效，若程序再次调用free()/delete，会破坏堆数据结构导致异常。释放时，GWP-ASan会检查meta中的数据。若该地址此前已标记为释放，则主动触发异常信号，上报double free问题。

**代码实例**

```cpp
static napi_value DoubleFree([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int size = 64;
    for (int i = 0; i < count; i++) {
        char* p = static_cast<char*>(malloc(size));
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(p)) {
            continue;
        }
        free(p);
        free(p);
    }
    return {};
}
```

**影响**

重复释放同一块内存，导致程序存在安全漏洞和崩溃风险。

**定位思路**

double free问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Ql1mzIYnT6GPtVX0gFgowQ/en-us_image_0000003600201710.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F2499337F6D22F96FA4EEF45CE1EBA4DEC42CA535911F785A1505A333E69638)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现double free异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/TK93_ve1R1G9_hB-1R-0Pg/en-us_image_0000003600082222.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBDC58CF125E35FE2AE746A4F3A878553A4D0BCCB46B3C97DF1E75A56452EE8D)

**修改方法**

确认同一块内存的两次释放调用栈，明确唯一释放者，删除重复释放逻辑，或在释放后置空。

**推荐建议**

1. 优先使用智能指针管理C++对象的生命周期。
2. 避免多个裸指针释放同一块内存。
3. 在接口、多线程和异步场景中明确指针所有权。

### invalid free left

**背景**

invalid free left通常表示程序调用free()/delete时传入的指针并非某个合法堆块的起始地址，而是小于该内存块起始地址的位置。调用free(ptr)时，GWP-ASan会检查ptr的地址。如果ptr落在左侧Guard Page的范围内，会识别非法释放，并报告invalid free left。

**代码实例**

```cpp
static napi_value InvalidFreeLeft([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int size = 16;
    for (int i = 0; i < count; i++) {
        char* p = static_cast<char*>(malloc(size));
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(p)) {
            continue;
        }
        free(p - 1);
    }
    return {};
}
```

**影响**

释放了小于allocation起始地址的内存地址，导致程序存在安全漏洞和崩溃风险。

**定位思路**

invalid free left问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/m1MIfwkKTgi85fsMCyUtbQ/en-us_image_0000003600142169.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3899354760717A4F4D2B440BD9A90DBC46E613CE770F533879E8822793F4A97)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现invalid free left异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/U5s1BFYtTK2TTL1F4o8Rkg/en-us_image_0000003600201711.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5C0FB698D23CDBDFAA7F3C9841156D99578B711DEE44B301C22BEC4A516A1F5)

**修改方法**

确认释放的指针是否位于内存块起始地址左侧，修正指针偏移，确保仅释放原始指针。

**推荐建议**

1. 确保内存申请与释放配对使用。
2. 避免释放偏移地址的指针。
3. 优先使用智能指针管理生命周期。

### invalid free right

**背景**

invalid free right表示程序释放的指针位于某个已分配内存块的“右侧”，即地址大于该堆块的结束位置，也不是合法的分配起始地址。调用free(ptr)时，GWP-ASan会检查ptr。如果ptr落在右侧Guard Page的范围内，则会触发invalid free right。

**代码实例**

```cpp
static napi_value InvalidFreeRight([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int size = 16;
    for (int i = 0; i < count; i++) {
        char* p = static_cast<char*>(malloc(size));
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(p)) {
            continue;
        }
        free(p + 1);
    }
    return {};
}
```

**影响**

释放了一个超出allocation起始地址范围的内存地址，通常是释放了偏移后的指针，导致程序存在安全漏洞和崩溃风险。

**定位思路**

invalid free right问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/6Lg4QTVlSjijWU5fEAwK2g/en-us_image_0000003600082223.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=62BC928B4B57FB6D6DFBF53D6D925C2B29F5800F2F184D7E0596EC91FCACE279)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现invalid free right异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/0ExohJ1YT0GIoAkWiqqwRg/en-us_image_0000003600142170.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6087E0CB3F0024687744C031738BE802148CE6695C34DBC07BE671F0B82B6C)

**修改方法**

确认释放的指针是否位于分配内存块右侧或尾部偏移位置。修正指针递增或越界计算，确保只释放分配函数返回的原始指针。

**推荐建议**

1. 使用智能指针管理生命周期，避免手动管理内存。
2. 避免释放偏移地址的指针。

### buffer overflow

**背景**

buffer overflow（堆内存访问越上界），指程序申请了一段堆内存。后续使用时因下标、偏移、长度或对象大小计算错误，访问超出该堆对象的合法范围。GWP-ASan将采样到的堆对象放入特殊保护区域。程序访问对象边界外的右侧Guard Page时，会立即触发检测buffer overflow异常。

**代码实例**

```cpp
static napi_value BufferOverflow([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int bufferSize = 512;
    int overSize = 128;
    for (int i = 0; i < count; ++i) {
        int* buffer = static_cast<int*>(malloc(bufferSize));
        if (buffer == nullptr) {
            continue;
        }
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(buffer)) {
            continue;
        }
        buffer[overSize] = 0;
        free(buffer);
    }
    return {};
}
```

**影响**

访问堆内存越上界，可能导致程序存在安全漏洞和崩溃风险。

**定位思路**

buffer overflow问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/6JWhSLk5RBqreqBIzie5IA/en-us_image_0000003600201712.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97D7FE3A69D3E6D14C6F6F06AF3B06B024342D1629AF72F42C83C63ED5C4A1E)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现buffer overflow异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/L7ojZTg1QH-KRO8UninkLQ/en-us_image_0000003600082224.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=48D287C82199194A4EAB83018116B4F18A515744716A8DAE8C81465C27C1799E)

**修改方法**

确认越界写入位置和缓冲区大小，修正索引、循环边界、长度计算或拷贝长度，确保写入不超过缓冲区右边界。

**推荐建议**

1. 访问数组或缓冲区前，确认下标、偏移量和循环边界是否落在合法范围内。
2. 使用memcpy()、memmove()、memset()、strcpy()等接口时，应确保长度参数不超过目标缓冲区实际大小，避免因长度计算错误导致越界读写。

### buffer underflow

**背景**

buffer underflow（堆内存访问越下界），是指程序访问了已申请的堆内存块左边界之前的地址。常见原因包括数组负下标、指针偏移计算错误等。GWP-ASan将采样到的堆对象放入特殊保护区域。程序访问对象边界外的左侧Guard Page时，GWP-ASan会检测到异常并生成buffer underflow故障日志。

**代码实例**

```cpp
static napi_value BufferUnderflow([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int bufferSize = 4096;
    int underFlow = -1;
    for (int i = 0; i < count; ++i) {
        int* buffer = static_cast<int*>(malloc(bufferSize));
        if (buffer == nullptr) {
            continue;
        }
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(buffer)) {
            continue;
        }
        buffer[underFlow] = 0;
        free(buffer);
    }
    return {};
}
```

**影响**

访问堆内存越下界，导致程序存在安全漏洞和崩溃风险。

**定位思路**

buffer underflow问题日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/d1i6gsHtTViMmNFy1yc89g/en-us_image_0000003600142171.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B170B538F7F244FAAA2D73E61010B63EFF6689E6A1F5BC9B1C9549A0A6A3834F)

若存在工程代码，直接开启GWP-ASan检测，在debug模式下运行以复现buffer underflow异常。单击故障日志调用栈中的超链接可定位到错误代码行，或通过反编译解析出具体代码行，确定问题根因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/RO6ukFHQQauE7i_9-KbxsA/en-us_image_0000003600201713.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8F5D4E0F079A7DFC786CAEDD76B14ECC3ADA7D2EA80EB2FC76374DF55779AAD)

**修改方法**

检查指针算术运算；验证索引值，检查是否存在负索引。

**推荐建议**

1. 减少原始指针操作，使用迭代器或索引访问。
2. 严格校验传入的偏移量在合法范围内。

### wild memory access

**背景**

故障地址位于GWP-ASan管理的内存池中，且无法明确识别为use after free、buffer overflow或buffer underflow时，报告wild memory access。常见成因为访问落入GWP-ASan内存池，或越界跨度大于2048B超出识别窗口。

**代码实例**

```cpp
static napi_value WildMemoryAccess([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    int count = 3000;
    int size = 64;
    for (int i = 0; i < count; i++) {
        char* p = static_cast<char*>(malloc(size));
        if (p == nullptr) {
            continue;
        }
        // For more details on IsInGwpAsanGuard, please refer to the document 'Instruction'.
        if (!IsInGwpAsanGuard(p)) {
            continue;
        }
        typedef void (*FuncT)(void);
        volatile FuncT func = reinterpret_cast<FuncT>(p);
        func();
    }
    return {};
}
```

**影响**

可能导致内存数据损坏、应用异常或崩溃，并存在内存安全风险。

**定位思路**

完整的wild memory access日志样例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/choXsChHTuKpV6Xboi52ZQ/en-us_image_0000003600082225.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FA5999E7F2FBA546D9E6E4A6E32DC8FBC839EFB2A421B7BC55C9887DE96127)

该日志包含如下字段：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/CAkralboSQm1G_R0NyRaig/en-us_image_0000003600142172.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBE47DCB7A8D5CBBCA867ED3E0240AA2BFB6C1F61E73E8CA8C9F662D5FB8DEE2)

日志分析步骤如下：

1. 优先分析Wild memory access at ...... here:之后的非法访问调用栈。
2. 检查故障代码中的数组下标、指针偏移和内存操作长度，重点排查memcpy()、memmove()、memset()、strcpy()等操作是否超过实际分配大小。
3. 检查指针是否存在未初始化、重复偏移、释放后继续使用或跨线程生命周期管理不当等问题。
4. was allocated by ...... here:之后的分配调用栈仅作为内存来源的辅助判断。不得据此认定故障地址即该内存块起始地址，也不得直接认定分配方为责任方。
5. 在开发环境中复现问题时，改用单独的调试版本配合HWASan复现，以获得更准确的错误类型和越界位置。具体使用方法请参见[HWASan检测](https://gitcode.com/HarmonyOS_Samples/BestPractice/blob/master/zh_CN/application-quality/stability/stability-testing/development-state-stability-testing/address-out-of-bounds-issue-testing/bpta-stability-hwasan-detection.md)。

**修改方法**

根据定位结果修正数组下标、指针偏移和内存操作长度，避免使用未初始化或已经释放的指针。对于跨线程对象，应明确对象所有权和销毁时机。

**推荐建议**

1. 访问缓冲区前，同时校验偏移和长度。
2. 优先使用带边界约束的容器和接口，并对来自网络、文件或跨进程数据中的长度和偏移字段进行合法性校验。

## 日志规格和日志获取方式

请参看[日志获取方式](../harmonyos-guides/address-sanitizer-guidelines.md#日志获取方式)和[GWP-ASan日志规格](../harmonyos-guides/address-sanitizer-guidelines.md#gwp-asan日志规格)。
