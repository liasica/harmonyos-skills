---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-jsvm-oom-js-object-held-by-native
title: JS对象被Native持有导致内存泄漏故障模式说明
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 稳定性故障模式说明 > 内存泄漏故障模式说明 > JSVM OOM故障模式说明 > JS对象被Native持有导致内存泄漏故障模式说明
category: best-practices
scraped_at: 2026-12-08T14:48:53+08:00
doc_updated_at: 2026-10-15
content_hash: sha256:b5a08da2b486b1f55bda0eb2bd9376a2cb48df482f17232764ca83458400bd30
---

JSVM-API允许开发者通过创建引用、作用域等方式管理JS对象的生命周期，应合理使用这些接口，避免应用运行过程中产生过大的内存峰值。本文列举了五种JSVM-API错误使用的场景，分析JS对象被Native侧引用导致内存未及时释放的问题，并通过堆快照文件展示这些场景的堆内存特征。

本文将介绍以下内容：

* [根因描述](bpta-jsvm-oom-js-object-held-by-native.md#section195923221756)
* [问题分析思路](bpta-jsvm-oom-js-object-held-by-native.md#section757914312136)
* [关键字](bpta-jsvm-oom-js-object-held-by-native.md#section561510114274)
* [案例一：JS对象引用未删除导致内存泄漏](bpta-jsvm-oom-js-object-held-by-native.md#section915417229281)
* [案例二：未正确管理引用计数导致内存泄漏](bpta-jsvm-oom-js-object-held-by-native.md#section10364014102813)
* [案例三：大对象生命周期超出实际业务需要导致内存泄漏](bpta-jsvm-oom-js-object-held-by-native.md#section18426258154718)
* [案例四：未关闭Handle Scope导致内存泄漏](bpta-jsvm-oom-js-object-held-by-native.md#section96598594204)
* [案例五：未销毁env导致内存泄漏](bpta-jsvm-oom-js-object-held-by-native.md#section19604474275)

## 根因描述

JSVM-API允许Native侧通过接口持有JS对象或其引用，辅助业务逻辑完整执行。有五种典型的使用场景，以及可能触发OOM的情况：

1. JS对象引用未删除导致内存泄漏：[OH\_JSVM\_CreateReference()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_createreference)、[OH\_JSVM\_DeleteReference()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_deletereference)可以让Native（如C++代码）侧引用某个JS对象，延长JS对象的生命周期， 配合完成业务逻辑。当大量引用未调用删除接口时，会引发OOM。
2. 未正确管理引用计数导致内存泄漏：[OH\_JSVM\_ReferenceRef()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_referenceref)、[OH\_JSVM\_ReferenceUnref()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_referenceunref)可以管理引用计数，这两个接口通常与第一点中提到的引用创建、删除接口一起使用。业务逻辑通常会在OH\_JSVM\_ReferenceUnref()出参返回的新计数值为零时，调用OH\_JSVM\_DeleteReference()删除引用关系。因此，引用计数管理出现非预期的引用值时，会导致引用未删除，引发OOM。
3. 大对象生命周期超出实际业务需要导致内存泄漏：[OH\_JSVM\_OpenHandleScope()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_openhandlescope)、[OH\_JSVM\_CloseHandleScope()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_closehandlescope)可以管理Native侧创建的JS对象的生命周期。当大对象生命周期超出实际业务需要，应用内存占用处于较高水平，容易引发OOM。
4. 未关闭Handle Scope导致内存泄漏：OH\_JSVM\_OpenHandleScope()、OH\_JSVM\_CloseHandleScope()未成对调用，JS对象的生命周期和内存占用与开发者预期不符，容易引发OOM。
5. 未销毁env导致内存泄漏：[OH\_JSVM\_CreateEnv()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_createenv)、[OH\_JSVM\_DestroyEnv()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_destroyenv)可以管理用于执行JS代码的上下文结构（简称env），env中会存放生命周期较长的对象，包含虚拟机本身的各种方法，以及JS源码创建的Global对象。当env中包含大量Global对象，且未销毁时，会引发OOM。

## 问题分析思路

1. 获取问题场景的Heap Snapshot，使用Chrome浏览器的DevTools展示各类JS对象在内存中的占比。
2. 将内存占比从高到低排序，关注Global handles、Handle scope、NativeContext的内存占用。
3. 开发者可结合源码，逐对象分析内存占用的合理性，找到引发OOM的对象。

## 关键字

在Heap Snapshot引用链中找到以下关键字：

* Global handles：C++代码为了长期保留一个JS对象的引用而创建的持久化句柄，在生成Heap Snapshot时归入Global handles。
* Handle scope：Handle scope本身不是具体的JS对象，它可以抽象为作用域的概念。在Heap Snapshot文件中，Handle scope下面挂着的JS对象是在当前Handle scope范围内创建的JS对象，这些对象会随着Handle scope的销毁被释放。
* NativeContext：可将其理解为独立的JS运行沙盒，global\_object展示了它所包含的JS Global对象。
* global\_object：JSVM-API创建的env下包含的Global对象，在生成Heap Snapshot时归入global\_object。

## 案例一：JS对象引用未删除导致内存泄漏

以下为负向用例，用于说明JS对象引用使用完成后未删除导致的内存泄漏。该用例首先调用[OH\_JSVM\_CreateArray()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_createarray)在当前作用域创建数组对象，随后调用OH\_JSVM\_CreateReference()创建数组对象的引用，并注释掉了对OH\_JSVM\_DeleteReference()的调用，最后调用OH\_JSVM\_CloseHandleScope()关闭当前作用域。由于对象引用未被删除，其引用的数组对象也无法随作用域关闭而回收，最终导致内存泄漏。

```javascript
static int32_t TestJsvmReference()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmReference");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Create a JS array object and fill its elements.
    JSVM_Value array = nullptr;
    const size_t arrayLength = 1024;
    OH_JSVM_CreateArray(env, &array);
    for (int i = 0; i < arrayLength; i++) {
        char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
        JSVM_Value string = nullptr;
        CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
        CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
    }

    // Create a reference to the array object.
    JSVM_Ref ref;
    uint32_t refCountInit = 2;
    OH_JSVM_CreateReference(env, array, refCountInit, &ref);

    // In principle, when the usage of an object reference ends, it is necessary to call the
    // OH_JSVM_DeleteReference(env, ref) interface to delete the reference, ensuring that the memory occupied by the
    // reference and the referenced object can be properly released. Here, we deliberately omit calling the
    // OH_JSVM_DeleteReference(env, ref) interface to observe the heap memory situation.

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmReference([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmReference();
    return nullptr;
}
```

[HeapMgmtTest()](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/blob/master/Jsvm/entry/src/main/cpp/napi_init.cpp#L78-L110)函数封装了[OH\_JSVM\_TakeHeapSnapshot()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_takeheapsnapshot)的调用细节。作用域关闭后，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解对象引用在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](bpta-overview-of-jsvm-oom-fault-modes.md#section08171224103515)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/psneMkQzRKuQqyMG9_akAA/zh-cn_image_0000002800525676.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C262CCCEDB01A08A2DED6999490260A324A6CF30522B37937EC068EA0A2D4D0B)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见68%的内存分布在Array对象中，Array中包含大量字符串元素，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/0r9kMlpyRxqRDeCWris5_A/zh-cn_image_0000002829205485.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=490F4E1165F06801E5A2C4CAE95A9CAF70FAA7A6FC94018AA83764C9C4C1AD6E)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/FWs9AIilSaib8lW0u6tIkQ/zh-cn_image_0000002829085543.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BA5EA529450B7BE97596C50748094A2CF3916842F014D65C756DEDBD7B007D1)

可见大量内存被Global handles引用，这是Native侧对JS对象的引用。

5. 结合内存快照中给出的对象类型以及其他信息，找到OH\_JSVM\_CreateReference()调用点，并梳理其对应的OH\_JSVM\_DeleteReference()是否正确执行。

### 预防建议

引用的管理与Native代码结合，注意引用创建、删除是否成对出现。

## 案例二：未正确管理引用计数导致内存泄漏

以下为负向用例，用于说明未正确管理引用计数导致的内存泄漏。该用例依次调用OH\_JSVM\_CreateArray()创建数组对象、OH\_JSVM\_CreateReference()创建数组对象引用、两次OH\_JSVM\_ReferenceRef()将引用计数增加2、一次OH\_JSVM\_ReferenceUnref()将引用计数减少1。由于引用计数与创建引用的初始值时不一致，OH\_JSVM\_DeleteReference()未被调用，导致内存泄漏。

```javascript
static int32_t TestJsvmReferenceRef()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmReferenceRef");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Create a JS array object and fill its elements.
    JSVM_Value array = nullptr;
    const size_t arrayLength = 1024;
    OH_JSVM_CreateArray(env, &array);
    for (int i = 0; i < arrayLength; i++) {
        char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                        "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
        JSVM_Value string = nullptr;
        CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
        CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
    }

    // Create a reference to the array object.
    JSVM_Ref ref;
    uint32_t refCountInit = 2;
    OH_JSVM_CreateReference(env, array, refCountInit, &ref);

    uint32_t refCount;
    // Increase the reference count using OH_JSVM_ReferenceRef.
    OH_JSVM_ReferenceRef(env, ref, &refCount);
    OH_JSVM_ReferenceRef(env, ref, &refCount);
    // Decrease the reference count using OH_JSVM_ReferenceUnref.
    OH_JSVM_ReferenceUnref(env, ref, &refCount);
    // Because OH_JSVM_ReferenceUnref was called one less time, the reference count differs from its initial value when
    // the reference was created. As a result, the following condition is not met, and the OH_JSVM_DeleteReference
    // interface is never called.
    if (refCount == refCountInit) {
        OH_JSVM_DeleteReference(env, ref);
    }

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmReferenceRef([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmReferenceRef();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH\_JSVM\_TakeHeapSnapshot()的调用细节。在作用域关闭后，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解对象引用在堆内存快照中的特征，以辅助分析类似问题。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](bpta-overview-of-jsvm-oom-fault-modes.md#section08171224103515)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/z4773ItUQTCoTcJJb_3kLQ/zh-cn_image_0000002829085555.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=823200E163AD4B6BFA901FDC07E10AB9EF2C6DCC39BF54B8625A13011FE25C62)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见68%的内存分布在Array对象中，Array中包含大量的字符串元素，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/dVuAC2ezTLa44a-HeTZ2Bg/zh-cn_image_0000002800685628.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=64FA992ADB7FA967BD7388E6E43AD293EC32992533BACD769281638731DAA15B)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/9lLTdOCWQuG0Lkd7SyUtUg/zh-cn_image_0000002800685622.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1244A3598ADFF4AB6568C8341981A18A0ED64E0014C0B4E7E7161797343D9A1)

可见大量内存被Global handles引用，通常情况下这是Native侧对JS对象的引用。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，找到OH\_JSVM\_CreateReference()对应的JSVM\_Ref对象，在业务代码上下文中梳理对该JSVM\_Ref对象引用计数的管理，即OH\_JSVM\_ReferenceRef()、OH\_JSVM\_ReferenceUnref()是否成对出现。

### 预防建议

引用管理在Native侧代码应用较多，需注意引用的创建与删除及引用计数的管理逻辑，在多线程场景下需注意数据竞争导致引用计数出现非预期的情况。

## 案例三：大对象生命周期超出实际业务需要导致内存泄漏

以下为负向用例，用于说明大对象生命周期超出业务需求导致的内存泄漏。该用例调用OH\_JSVM\_OpenHandleScope()构建管理JS对象的作用域，随后使用花括号构建C++作用域，在C++作用域内调用OH\_JSVM\_CreateArray()创建数组对象。由于C++语法限制，该数组对象仅在花括号内可用，但其生命周期与管理JS对象的作用域一致。因此，在右花括号至OH\_JSVM\_CloseHandleScope()接口调用之间，数组对象占用的内存即为泄漏。该用例借助花括号语法凸显问题关键，在实际业务场景中，开发者应注意大对象生命周期管理，尽可能早地释放大对象。

```javascript
static int32_t TestJsvmHandleScopeEscape()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmHandleScopeEscape");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);

    // Create the outer Handle Scope.
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
    {
        // Due to business logic requirements, a large array object needs to be created here. In principle, this large
        // array object requires an independent Handle Scope to precisely manage its lifecycle and avoid prolonged
        // memory occupation.
        JSVM_Value array = nullptr;
        const size_t arrayLength = 1024;
        // Because the inner Handle Scope was not created,
        // the lifecycle of the large array object is bound to the outer Handle Scope.
        OH_JSVM_CreateArray(env, &array);
        for (int i = 0; i < arrayLength; i++) {
            char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
            JSVM_Value string = nullptr;
            CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
            CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
        }
    }
    // Outside the scope, the array object cannot be used, but the memory it occupies is still not released.

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmHandleScopeEscape([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmHandleScopeEscape();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH\_JSVM\_TakeHeapSnapshot()的调用细节。在右花括号至OH\_JSVM\_CloseHandleScope()接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可分析该快照，了解作用域中JS对象在堆内存快照中的特征，以辅助分析相关问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](bpta-overview-of-jsvm-oom-fault-modes.md#section08171224103515)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/QWz154OJSjuFJGNwwdbm4A/zh-cn_image_0000002800525688.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E5ECAE4F1107B1BF419CFF4C6A471C6ECFF5B50886119CF6F3B975ABC487754)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见66%的内存分布在(string)类对象中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/3m5chEsFSUGlNjZW6WhSYQ/zh-cn_image_0000002829205495.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=65100C4CB34712D70A8EF41ED645EBA06C9E7919E263AC7611E9D63E5BB053BE)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直到无法进一步拆解，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/qG0Bqp01T0WzDYx8cHU5ag/zh-cn_image_0000002800525682.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=444A70E0591B59F0ADF4ECB854F1E45E4D834A5A8E6F5CED58CA50D2CBCFA3B2)

可见大部分内存被Handle scopes引用，这是创建在作用域内的JS对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，结合业务上下文，找到该大对象创建的位置。

### 预防建议

大对象在符合业务需求的前提下应尽可能早地释放。

## 案例四：未关闭Handle Scope导致内存泄漏

以下为负向用例，用于说明未关闭Handle Scope导致的内存泄漏。该用例两次调用OH\_JSVM\_OpenHandleScope()构建出内外两层Handle Scope，并在内层Handle Scope中调用OH\_JSVM\_CreateArray()创建数组对象。该用例注释了内层Handle Scope的OH\_JSVM\_CloseHandleScope()调用，导致数组对象的生命周期从注释处延长到下一个OH\_JSVM\_CloseHandleScope()调用之前。在此期间，数组对象所占据的内存属于泄漏。

```javascript
static int32_t TestJsvmUnUseCloseHandleScope()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmUnUseCloseHandleScope");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);

    // Create the outer Handle Scope.
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
    {
        // Due to business logic requirements, a large array object needs to be created here, and an independent Handle
        // Scope should be constructed to precisely manage its lifecycle, avoiding prolonged memory occupation.
        CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);
        JSVM_Value array = nullptr;
        const size_t arrayLength = 1024;
        // The lifecycle of the array object is bound to the inner Handle Scope.
        OH_JSVM_CreateArray(env, &array);
        for (int i = 0; i < arrayLength; i++) {
            char newStr[] = "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ"
                            "AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQIISSTTUUVVWWXXYYZZ";
            JSVM_Value string = nullptr;
            CheckRet(OH_JSVM_CreateStringUtf8(env, newStr, JSVM_AUTO_LENGTH, &string), env);
            CheckRet(OH_JSVM_SetElement(env, array, i, string), env);
        }
        // The OH_JSVM_CloseHandleScope interface was not called to close the inner Handle Scope,
        // so the large array object remains alive.
    }

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    Check(OH_JSVM_DestroyEnv(env));
    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmUnUseCloseHandleScope([[maybe_unused]] napi_env env,
                                                   [[maybe_unused]] napi_callback_info info)
{
    TestJsvmUnUseCloseHandleScope();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH\_JSVM\_TakeHeapSnapshot()的调用细节。在右花括号到OH\_JSVM\_CloseHandleScope()接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照了解JS对象作用域中的对象在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](bpta-overview-of-jsvm-oom-fault-modes.md#section08171224103515)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/X8MkAXlYQ16lIzE_ImDo4w/zh-cn_image_0000002829205489.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=13AE8AC17BD94AAF88208132FD4C97EFBCDE0A432DEE4E7133FE7EA0EE031106)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见66%的内存分布在(string)类对象中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Wp0-zSdXQ3SZIhQKhwV-gw/zh-cn_image_0000002800685634.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E297A42FF7484C25129A39CB0998F3DA7D2BFABEF9F5849250D33A76DC06E72A)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Y7HuI2sMQqGROR3B1UbuWQ/zh-cn_image_0000002829085539.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=180A07DF6347993F2C1BCB8CE8494E94538C86523349F233C3D290A09538858E)

可见大量内存被Handle scopes引用，这些是创建在作用域内的JS对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，结合业务上下文，找到这个大对象创建的位置，并检查对象所在作用域的OH\_JSVM\_OpenHandleScope()、OH\_JSVM\_CloseHandleScope()是否成对出现，OH\_JSVM\_CloseHandleScope()是否有被执行。

### 预防建议

要确保OH\_JSVM\_OpenHandleScope()、OH\_JSVM\_CloseHandleScope()成对出现，正确管理Handle Scope。

## 案例五：未销毁env导致内存泄漏

以下为负向用例，用于说明未销毁env导致的内存泄漏。该用例调用JSVM-API构建JS代码执行环境，随后执行JS代码创建全局对象largeArray。JS代码执行完毕后调用JSVM-API销毁JS代码执行环境，在销毁环境的过程中，注释OH\_JSVM\_DestroyEnv()调用，env被保留。因此，挂载在env中的全局变量也不会被回收，导致内存泄漏。

```javascript
const char *SRC_CALL_NATIVE_UN_USE_DESTROY_ENV = R"JS(
    var largeArray = new Array(1024 * 1024 * 20).fill(0);
)JS";

static int32_t TestJsvmUnUseDestroyEnv()
{
    OH_LOG_INFO(LOG_APP, "TestJsvmUnUseDestroyEnv");
    JSVM_InitOptions initOptions = {0};
    JSVM_VM vm;
    JSVM_Env env = nullptr;
    JSVM_VMScope vmScope;
    JSVM_EnvScope envScope;
    JSVM_HandleScope handleScope;
    JSVM_Value result;

    // Initialize the JS engine instance.
    if (g_aa == 0) {
        g_aa++;
        Check(OH_JSVM_Init(&initOptions));
    }

    // Prepare the JSVM environment.
    Check(OH_JSVM_CreateVM(nullptr, &vm));
    Check(OH_JSVM_OpenVMScope(vm, &vmScope));
    Check(OH_JSVM_CreateEnv(vm, sizeof(descriptor) / sizeof(descriptor[0]), descriptor, &env));
    CheckRet(OH_JSVM_OpenEnvScope(env, &envScope), env);
    CheckRet(OH_JSVM_OpenHandleScope(env, &handleScope), env);

    // Execute JS code, which will create global variables. The lifecycle of these global variables is bound to the env.
    JSVM_Script script;
    JSVM_Value jsSrc;
    CheckRet(OH_JSVM_CreateStringUtf8(env, SRC_CALL_NATIVE_UN_USE_DESTROY_ENV, JSVM_AUTO_LENGTH, &jsSrc), env);
    JSVM_Status status = OH_JSVM_CompileScript(env, jsSrc, nullptr, 0, true, nullptr, &script);
    if (status != JSVM_OK) {
        OH_LOG_INFO(LOG_APP, "JSVM OOM Test: UnUseDestroyEnv compile failed");
    } else {
        OH_LOG_INFO(LOG_APP, "JSVM OOM Test: UnUseDestroyEnv compile success: ret is %{public}d", status);
    }
    Check(OH_JSVM_RunScript(env, script, &result));

    // Destroy the JSVM environment.
    CheckRet(OH_JSVM_CloseHandleScope(env, handleScope), env);
    CheckRet(OH_JSVM_CloseEnvScope(env, envScope), env);
    // Without calling OH_JSVM_DestroyEnv to destroy the env, the global variables bound to the env remain alive.

    // Export the JS heap memory in Heap Snapshot format.
    JSVM_CallbackInfo info;
    HeapMgmtTest(env, info);

    Check(OH_JSVM_CloseVMScope(vm, vmScope));
    Check(OH_JSVM_DestroyVM(vm));
    return 0;
}

static napi_value RunTestJsvmUnUseDestroyEnv([[maybe_unused]] napi_env env, [[maybe_unused]] napi_callback_info info)
{
    TestJsvmUnUseDestroyEnv();
    return nullptr;
}
```

HeapMgmtTest()函数封装了OH\_JSVM\_TakeHeapSnapshot()的调用细节。在OH\_JSVM\_DestroyEnv()注释点到[OH\_JSVM\_CloseVMScope()](../doccenter-references/api/capi-jsvm-h.md#oh_jsvm_closevmscope)接口调用之间，调用HeapMgmtTest()函数导出堆内存快照，开发者可通过分析该快照，了解JS全局对象在堆内存快照上的特征，以辅助分析类似问题场景。

### 分析思路

获取问题场景中Heap Snapshot的方法已在[堆内存快照](bpta-overview-of-jsvm-oom-fault-modes.md#section08171224103515)章节中介绍，本节介绍通过Chrome浏览器DevTools分析Heap Snapshot文件的流程。

1. 打开Chrome浏览器，按下F12打开DevTools。

2. 在Memory页中，单击Load profile，上传内存快照文件，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/C3ilwYVQTg2jtyqdYy1M8A/zh-cn_image_0000002800685632.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A4D12D81D42F5D7A79B03D6BB6D133381CE201B625B491CFECFD805019BC24)

3. 打开后，默认显示Summary视图（按对象构造函数分组），按Retained size从大到小排序，可见100%的内存分布在global\_object中，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/1912ojlCSCqvXEbhdqg8Kg/zh-cn_image_0000002829085549.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=25F0980F32C35A9F1AE8AEC168642D511CBC39EFB68C5717DE542724D1F3592E)

4. 切换至Containment视图（按引用关系追溯），按Retained size从大到小排序，依次展开Retained size最大的节点，直至无法进一步细分，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/DnZUOELaSYScq18zWXPwyg/zh-cn_image_0000002800685638.png?HW-CC-KV=V1&HW-CC-Date=20261208T064853Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC628624F3A5361ACD64437D7A33F41B69A3423310645719F0DE014455DF272C)

可见大量内存被global\_object引用，内存占用集中在全局对象。

5. 结合内存快照中给出的对象类型以及其他信息，走读代码，找到这个全局对象对应的上下文环境，检查OH\_JSVM\_CreateEnv()、OH\_JSVM\_DestroyEnv()是否成对出现，OH\_JSVM\_DestroyEnv()是否有被执行。

### 预防建议

要确保OH\_JSVM\_CreateEnv()、OH\_JSVM\_DestroyEnv()成对出现，正确管理env。
