---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-ark-runtime-detection
title: 方舟多线程检测
breadcrumb: 最佳实践 > 稳定性 > 稳定性检测 > 开发态稳定性检测 > 方舟类问题检测 > 方舟多线程检测
category: best-practices
scraped_at: 2026-12-29T10:56:56+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:19a4f2a4608ac20cc68ccc066c89429a2f6c01577848d9238984ee06db1ba149
---

## 概述

在JavaScript运行时环境中，多线程的安全问题是一个重要的考虑因素。由于JavaScript本身是单线程的，对JavaScript对象的任何操作都必须在创建该JavaScript线程的原始线程上进行。如果违反了这一规则，就会导致多线程安全问题。以下是关于如何判断和处理这些问题的一些详细说明。开启多线程检测会有较大性能损耗，请开发者按需开启。

## 原理介绍

* 单线程执行

  JavaScript是单线程执行的语言，这意味着它一次只能在一个线程上执行代码。任何JavaScript对象都只能在创建它们的线程上进行操作。
* N-API（Node-API）接口

  N-API接口直接涉及到JavaScript对象的操作。绝大多数N-API接口（约95%）只能在创建这些对象的JavaScript线程上调用。
* 多线程检测机制

  多线程检测机制会检测当前线程和正在使用的JavaScript虚拟机环境（vm/env）中的JavaScript线程ID是否一致。如果不一致，就表明虚拟机环境被跨线程使用，存在多线程安全问题。

## 常见多线程安全问题

* 非JavaScript线程使用N-API接口

  非JavaScript线程尝试调用N-API接口，可能会导致未定义的行为或崩溃。

```typescript
// Index.ets
Text(this.message)
  .fontSize($r('app.float.page_text_font_size'))
  .fontWeight(FontWeight.Bold)
  .onClick(() => {
    testNapi.multiCheck();
  })
```

```cpp
// napi_init.cpp
static napi_value MultiCheck(napi_env env, napi_callback_info info)
{
    std::thread([](napi_env env) {
        napi_value obj = nullptr;
        napi_create_object(env, &obj);
    }, env).join();

    return nullptr;
}
```

* N-API接口使用其他线程的env

  一个线程尝试使用另一个线程创建的env（JavaScript环境），这也会导致多线程安全问题。

```typescript
// Index.ets
Text(this.message)
  .fontSize($r('app.float.page_text_font_size'))
  .fontWeight(FontWeight.Bold)
  .onClick(() => {
    testNapi.saveEnv();
    const task = new taskpool.Task(createObject);
    taskpool.execute(task);
  })
```

```cpp
// napi_init.cpp
napi_env env_ = nullptr;
static napi_value SaveEnv(napi_env env, napi_callback_info info)
{
    env_ = env;
    return nullptr;
}
static napi_value CreateObject(napi_env env, napi_callback_info info)
{
    napi_value obj = nullptr;
    napi_create_object(env_, &obj);
    return nullptr;
}
```

**如何判断是否发生了多线程安全问题**

如果在运行时遇到以下致命错误信息，这意味着已经发生了多线程安全问题：

```typescript
Fatal: ecma_vm cannot run in multi-thread! thread:3096 currentThread:3550
```

当前线程号为3550，而使用的JavaScript线程是由3096线程创建的，这表明虚拟机环境（vm/env）被跨线程使用，从而导致了多线程安全问题。

**说明** 

若未开启多线程检查开关，即使存在错误的多线程写法，运行时也不一定报错。

## 使用约束

方舟多线程检测通过命令行参数开启，点击桌面图标无效。

## 开启方舟多线程检测

可通过以下方式启用方舟多线程检测。

* **方式一**

  点击**Run > Edit Configurations >** **Diagnostics**，勾选**Multi Thread Check**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/nKsxUELZT26PhqNps5BCQw/en-us_image_0000003600201738.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=0906A3D1CA59CA52E2EDAAAF41CDB71D5A95D32B6148BD3A6A48D5B5FF260A50)
* **方式二**

  通过命令行开启。

  ```screen
  hdc shell aa start -a {abilityName} -b {bundleName} -R
  ```
* **方式三**

  通过调用[setMultithreadingDetectionEnabled()](../doccenter-references/api/js-apis-util.md#setmultithreadingdetectionenabled23)接口开启。

## 使用方舟多线程检测

1. 运行或调试当前应用。
2. 当程序出现多线程安全问题时，会弹出Crash log信息，点击信息中的链接即可跳转至引起多线程安全问题的代码处。关于多线程安全问题的分析方法请参考[使用Node-API接口产生的异常日志/崩溃分析](../doccenter-capabilities/use-napi-about-crash.md)。

   如果是通过方式三调用setMultithreadingDetectionEnabled()接口开启，发生多线程安全问题时，该接口支持应用崩溃和不崩溃两种场景。

* **若设置为崩溃，则应用退出并生成cppcrash日志。**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/rrs6RIJtQRSkgtJLq5tYBg/en-us_image_0000003600082250.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=541D45755846098159F4A729A2F70B0A26EDAEAEFA438945B8E8192849203593)
* **若设置为不崩溃，应用不会退出，同时生成arktsenvsan日志，此时应用可通过[hiAppEvent订阅地址越界事件](../doccenter-capabilities/hiappevent-watcher-address-sanitizer-events-arkts.md)来感知多线程安全问题，并生成hilog日志。**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/KkC57p2uQw2PaWM5Dj92Zw/en-us_image_0000003600142197.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=F395B71CFEC34DA9321417ECAF45A299E15A8B6ECE8F71FFB8882CCD2A675E5B)

## 方舟异常检测码

若fatal信息为Fatal: ecma\_vm cannot run in multi-thread! thread:20296 currentThread:19953，则发生了多线程安全问题，意为：当前线程号为19953，而使用的JavaScript线程是20296创建出来的，跨线程使用VM。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/h3i9Z60BQ2WoP6tOxxi_VA/en-us_image_0000003600201739.png?HW-CC-KV=V1&HW-CC-Date=20261229T025656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D951A5FD05E15CF88FCB7C0F15E5006FF0CD78034367491D7D1E2880AE65A0A7)
