---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-wasm
title: 使用JSVM-API接口进行WebAssembly模块相关开发
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM-API使用指导 > 使用JSVM-API接口进行WebAssembly模块相关开发
category: harmonyos-guides
scraped_at: 2026-12-19T07:29:05+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:51eb8756fdbfb26c418ce413b0e8fb565e60d0a7a08cfae3cf6d43eed1f8d5a1
---

## 简介

JSVM-API WebAssembly（简称Wasm）接口提供了Wasm字节码编译、Wasm函数优化、Wasm cache序列化和反序列化的能力。

权限要求：Wasm相关接口对JIT权限的依赖随版本变化。

* API版本26.0.0之前：需申请JIT权限（ohos.permission.kernel.ALLOW\_EXECUTABLE\_FORT\_MEMORY）。无该权限时，OH\_JSVM\_CompileWasmModule、OH\_JSVM\_CompileWasmFunction、OH\_JSVM\_CreateWasmCache 返回 JSVM\_JIT\_MODE\_EXPECTED；OH\_JSVM\_IsWasmModuleObject 与 OH\_JSVM\_ReleaseCache 不受JIT权限影响。
* API版本26.0.0起：jitless场景下JSVM会自动使能Wasm解释器，无需额外配置。此时Wasm字节码仍可经解释器编译、执行，但Wasm code cache与函数编译优化（OH\_JSVM\_CompileWasmFunction）不可用。开发者可通过是否获得该ACL权限、系统是否开启坚盾守护模式来判断当前是否处于jitless。

申请JIT权限的流程可参考[JSVM申请JIT权限指导](jsvm-apply-jit-profile.md)。

运行限制：坚盾守护模式下Wasm的可用性随版本变化——API版本26.0.0之前整体禁用；API版本26.0.0起Wasm字节码可经解释器编译/执行，但Wasm code cache与函数编译优化不可用。开发者需据此评估应用兼容性，具体技术规范详见[JSVM坚盾守护模式](jsvm-secure-shield-mode.md)。

## 基本概念

* **wasm module**：表示一个 WebAssembly 模块，(WebAssembly 简称为Wasm)，通过OH\_JSVM\_CompileWasmModule可以将Wasm字节码或wasm cache创建为wasm module。通过 OH\_JSVM\_IsWasmModuleObject 接口可以判断一个 JSVM\_Value 是否是一个 wasm module。
* **wasm function**：表示 wasm module 中定义的函数，wasm function 在导出后被外部代码使用。OH\_JSVM\_CompileWasmFunction 接口提供了将 wasm function 编译为优化后的机器码的能力，方便开发者对指定 wasm function 提前编译和函数粒度的并行编译。
* **wasm cache**：对 wasm module 中的机器码进行序列化，生成的数据被称为 wasm cache。wasm cache 的创建和释放接口分别为 OH\_JSVM\_CreateWasmCache 和 OH\_JSVM\_ReleaseCache (对应的 cacheType 为 JSVM\_CACHE\_TYPE\_WASM)。

## 接口说明

| 接口 | 功能说明 |
| --- | --- |
| OH\_JSVM\_CompileWasmModule | 将Wasm字节码同步编译为wasm module，可选传入cache先行反序列化。jitless场景的行为随API版本变化，详见 [OH\_JSVM\_CompileWasmModule](../harmonyos-references/capi-jsvm-h.md#oh_jsvm_compilewasmmodule)。 |
| OH\_JSVM\_CompileWasmFunction | 将wasm module中指定编号的函数编译为优化后的机器码，目前只使能了最高的优化等级，函数编号的合法性由接口调用者保证。jitless场景的行为随API版本变化，详见 [OH\_JSVM\_CompileWasmFunction](../harmonyos-references/capi-jsvm-h.md#oh_jsvm_compilewasmfunction)。 |
| OH\_JSVM\_IsWasmModuleObject | 判断传入的值是否是wasm module。 |
| OH\_JSVM\_CreateWasmCache | 将wasm module中的机器码序列化为wasm cache，wasm module不包含机器码时会导致序列化失败。jitless场景的行为随API版本变化，详见 [OH\_JSVM\_CreateWasmCache](../harmonyos-references/capi-jsvm-h.md#oh_jsvm_createwasmcache)。 |
| OH\_JSVM\_ReleaseCache | 释放由 JSVM 接口生成的 cache。传入的 cacheType 和 cacheData 必须匹配，否则会产生未定义行为。 |

## code cache 校验规格说明

| 规格 | 规格说明 |
| --- | --- |
| 完整性校验 | 由用户保证。 |
| 兼容性校验 | 校验生成cache的JSVM版本与编译选项是否与当前一致。 |
| 一致性校验 | 由用户保证。 |

## 使用示例

本示例需已申请 ohos.permission.kernel.ALLOW\_EXECUTABLE\_FORT\_MEMORY 权限；jitless场景下 OH\_JSVM\_CreateWasmCache 返回 JSVM\_OK 但不生成缓存，缓存持久化、释放与反序列化步骤均不适用，详见 [OH\_JSVM\_CreateWasmCache](../harmonyos-references/capi-jsvm-h.md#oh_jsvm_createwasmcache)。

参考 [使用JSVM-API实现JS与C/C++语言交互开发流程](use-jsvm-process.md) 了解 JSVM-API 接口开发流程。本文仅展示接口对应的 C++ 代码。

cpp 部分代码：

```
#include "napi/native_api.h"
#include "hilog/log.h"
#include "ark_runtime/jsvm.h"
#include <vector>
// ...

#ifndef CHECK_STATUS
#define CHECK_STATUS(cond)                           \
    do {                                             \
        if (!(cond)) {                               \
            OH_LOG_ERROR(LOG_APP, "CHECK FAILED");   \
        }                                            \
    } while (0)
#endif

// 判断一个 JSVM_Value 是否是 wasm module
static bool IsWasmModuleObject(JSVM_Env env, JSVM_Value value)
{
    bool result = false;
    JSVM_Status status = OH_JSVM_IsWasmModuleObject(env, value, &result);
    CHECK_STATUS(status == JSVM_OK);
    return result;
}

// 由 C 字符串创建 JSVM string
static JSVM_Value CreateString(JSVM_Env env, const char *str)
{
    JSVM_Value jsvmStr;
    JSVM_Status status = OH_JSVM_CreateStringUtf8(env, str, JSVM_AUTO_LENGTH, &jsvmStr);
    CHECK_STATUS(status == JSVM_OK);
    return jsvmStr;
}

// 由 C int32_t 创建 JSVM number
static JSVM_Value CreateInt32(JSVM_Env env, int32_t val)
{
    JSVM_Value jsvmInt32;
    JSVM_Status status = OH_JSVM_CreateInt32(env, val, &jsvmInt32);
    CHECK_STATUS(status == JSVM_OK);
    return jsvmInt32;
}

// 对 wasm module 进行实例化
static JSVM_Value InstantiateWasmModule(JSVM_Env env, JSVM_Value wasmModule)
{
    JSVM_Status status = JSVM_OK;
    JSVM_Value globalThis;
    status = OH_JSVM_GetGlobal(env, &globalThis);
    CHECK_STATUS(status == JSVM_OK);

    JSVM_Value webAssembly;
    status = OH_JSVM_GetProperty(env, globalThis, CreateString(env, "WebAssembly"), &webAssembly);
    CHECK_STATUS(status == JSVM_OK);

    JSVM_Value webAssemblyInstance;
    status = OH_JSVM_GetProperty(env, webAssembly, CreateString(env, "Instance"), &webAssemblyInstance);
    CHECK_STATUS(status == JSVM_OK);

    JSVM_Value instance;
    JSVM_Value argv[] = {wasmModule};
    status = OH_JSVM_NewInstance(env, webAssemblyInstance, 1, argv, &instance);
    CHECK_STATUS(status == JSVM_OK);
    return instance;
}

// 获取 wasm 字节码 (add 模块)
static std::vector<uint8_t> GetAddWasmBuffer()
{
    /* 以下 wasmBuffer 对应的 wasm 字节码文本格式如下所示，只包含了一个函数 add
     * (module
     *   (func $add (param $lhs i32) (param $rhs i32) (result i32)
     *     local.get $lhs
     *     local.get $rhs
     *     i32.add
     *   )
     *   (export "add" (func $add))
     * )
     */
    std::vector<uint8_t> wasmBuffer = {0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00, 0x01, 0x07, 0x01,
                                       0x60, 0x02, 0x7f, 0x7f, 0x01, 0x7f, 0x03, 0x02, 0x01, 0x00, 0x07,
                                       0x07, 0x01, 0x03, 0x61, 0x64, 0x64, 0x00, 0x00, 0x0a, 0x09, 0x01,
                                       0x07, 0x00, 0x20, 0x00, 0x20, 0x01, 0x6a, 0x0b};
    return wasmBuffer;
}

// 验证 wasm instance 功能 (add 模块)
static void VerifyAddWasmInstance(JSVM_Env env, JSVM_Value wasmInstance)
{
    JSVM_Status status = JSVM_OK;
    // 从 wasm instance 获取 exports.add 函数
    JSVM_Value exports;
    status = OH_JSVM_GetProperty(env, wasmInstance, CreateString(env, "exports"), &exports);
    CHECK_STATUS(status == JSVM_OK);

    JSVM_Value add;
    status = OH_JSVM_GetProperty(env, exports, CreateString(env, "add"), &add);
    CHECK_STATUS(status == JSVM_OK);

    // 执行 exports.add(1, 2)，期望得到结果 3
    JSVM_Value undefined;
    OH_JSVM_GetUndefined(env, &undefined);
    JSVM_Value one = CreateInt32(env, 1);
    JSVM_Value two = CreateInt32(env, 2);
    JSVM_Value argv[] = {one, two};
    JSVM_Value result;
    const int argumentCount = 2;
    status = OH_JSVM_CallFunction(env, undefined, add, argumentCount, argv, &result);
    CHECK_STATUS(status == JSVM_OK);
    int32_t resultInt32 = 0;
    OH_JSVM_GetValueInt32(env, result, &resultInt32);
    CHECK_STATUS(resultInt32 == 3);
}

// WebAssembly demo 主函数
static JSVM_Value WasmDemo(JSVM_Env env, JSVM_CallbackInfo info)
{
    JSVM_Status status = JSVM_OK;
    std::vector<uint8_t> wasmBuffer = GetAddWasmBuffer();
    uint8_t *wasmBytecode = wasmBuffer.data();
    size_t wasmBytecodeLength = wasmBuffer.size();
    JSVM_Value wasmModule;
    // 根据 wasm 字节码得到 wasm module
    status = OH_JSVM_CompileWasmModule(env, wasmBytecode, wasmBytecodeLength, NULL, 0, NULL, &wasmModule);
    CHECK_STATUS(status == JSVM_OK);
    CHECK_STATUS(IsWasmModuleObject(env, wasmModule));

    // 对当前 wasm module 中定义的第一个函数 (即 add) 执行编译优化
    int32_t functionIndex = 0;
    // 注意：当前只支持 high level optimization，即传入 JSVM_WASM_OPT_BASELINE 和传入 JSVM_WASM_OPT_HIGH 效果是一样的
    status = OH_JSVM_CompileWasmFunction(env, wasmModule, functionIndex, JSVM_WASM_OPT_HIGH);
    CHECK_STATUS(status == JSVM_OK);
    // 对编译得到的 wasm module 进行实例化
    JSVM_Value wasmInstance = InstantiateWasmModule(env, wasmModule);
    // 对实例化的 wasm instance 中的函数进行功能验证
    VerifyAddWasmInstance(env, wasmInstance);

    // 创建 wasm cache
    const uint8_t *wasmCacheData = NULL;
    size_t wasmCacheLength = 0;
    status = OH_JSVM_CreateWasmCache(env, wasmModule, &wasmCacheData, &wasmCacheLength);
    CHECK_STATUS(status == JSVM_OK);
    // 期望 wasm cache 创建成功
    CHECK_STATUS(wasmCacheData != NULL);
    CHECK_STATUS(wasmCacheLength > 0);

    // 通过将 wasm cache 赋值来模拟 cache 持久化，实际使用场景可能将 wasm cache 保存到文件
    std::vector<uint8_t> cacheBuffer(wasmCacheData, wasmCacheData + wasmCacheLength);

    // cache 一旦保存完成后，需要显式释放，以免发生内存泄漏
    // 注意：传入的 JSVM_CacheType 必须匹配
    status = OH_JSVM_ReleaseCache(env, wasmCacheData, JSVM_CACHE_TYPE_WASM);
    CHECK_STATUS(status == JSVM_OK);

    // 使用 wasm code 反序列化来生成 wasm module
    bool cacheRejected = false;
    JSVM_Value wasmModule2;
    status = OH_JSVM_CompileWasmModule(env, wasmBytecode, wasmBytecodeLength, cacheBuffer.data(), cacheBuffer.size(),
                                       &cacheRejected, &wasmModule2);

    // 传入的 wasm cache 如果是匹配的，且内部校验通过 (如版本)，则会接受 cache
    CHECK_STATUS(!cacheRejected);
    CHECK_STATUS(IsWasmModuleObject(env, wasmModule2));

    // 对反序列化得到的 wasmModule2 进行同样的操作：函数编译、实例化、验证功能，期望也都是通过的
    status = OH_JSVM_CompileWasmFunction(env, wasmModule2, functionIndex, JSVM_WASM_OPT_HIGH);
    CHECK_STATUS(status == JSVM_OK);

    JSVM_Value wasmInstance2 = InstantiateWasmModule(env, wasmModule2);
    VerifyAddWasmInstance(env, wasmInstance2);

    JSVM_Value result;
    OH_JSVM_GetBoolean(env, true, &result);
    OH_LOG_INFO(LOG_APP, "JSVM resultInt: %{public}d", result);
    return result;
}

// WasmDemo 方法注册回调
static JSVM_CallbackStruct param[] = {
    {.data = nullptr, .callback = WasmDemo}
};
static JSVM_CallbackStruct *method = param;
// 将 C++ callback WasmDemo 函数注册为 JSVM globalThis.wasmDemo 属性，供 JS 侧调用
static JSVM_PropertyDescriptor descriptor[] = {
    {"wasmDemo", nullptr, method++, nullptr, nullptr, nullptr, JSVM_DEFAULT},
};

// 样例测试js
const char *SRC_CALL_NATIVE = R"JS(wasmDemo())JS";
```

预期输出：无报错（需已申请JIT权限，jitless场景不适用本示例）。
