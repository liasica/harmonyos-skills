---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-app-freeze-in-develop
title: 开发态快速定位AppFreeze冻屏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 开发态稳定性分析 > 应用冻屏问题分析 > 开发态快速定位AppFreeze冻屏
category: best-practices
scraped_at: 2026-12-29T10:56:59+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:df093d43c18afc23d19ac08e44b4232dd6b2f1a792b00004e33ef58499c7f924
---

## 概述

当应用发生冻屏时，开发者通常会观察到以下现象：

1. 界面无响应：应用界面点击无效、画面静止、无法响应用户操作（如滑动、点击按钮等）。
2. 系统弹窗提示：持续超过3秒后，系统会上报警告；超过6秒后，系统判定为冻屏并弹出“应用未响应”对话框，提示用户等待或关闭应用。
3. 应用闪退或强制终止：若冻屏状态持续，系统为保障整体流畅度，可能会强制终止该应用进程，导致应用闪退。
4. 日志特征：在系统或应用日志中会出现特定的故障类型关键字，如THREAD\_BLOCK\_6S（应用主线程冻屏超时）、APP\_INPUT\_BLOCK（用户输入响应超时）。

本文将通过高频冻屏场景及分析案例，协助开发者快速定位冻屏问题。

## 高频冻屏场景

### THREAD\_BLOCK\_6S（应用主线程冻屏超时）

* **触发条件**

  1. 如果主线程超过3秒未执行判活检测任务，系统会上报THREAD\_BLOCK\_3S警告事件，并抓取一次瞬时堆栈（Warning栈）。
  2. 如果主线程超过6秒仍未执行判活检测任务，系统则判定主线程已冻屏，上报THREAD\_BLOCK\_6S主线程冻屏事件，并抓取最终堆栈（Error栈）。
  3. 两个事件匹配后，系统会生成完整的应用冻屏日志，并通常会强制终止应用。
* **根本原因**

  这表明应用主线程长时间阻塞，无法处理新任务。常见原因包括在主线程执行耗时计算、同步网络请求、大文件IO或复杂UI渲染。此外，死锁或消息队列中高优先级任务过多，也会导致系统无法及时调度watchdog任务。

### APP\_INPUT\_BLOCK（用户输入响应超时）

* **触发条件**

  如果应用侧的回执超时，系统即判定为用户输入响应超时，上报APP\_INPUT\_BLOCK故障。
* **根本原因**

  主线程繁忙或阻塞，导致无法及时处理输入事件。

## 标准化排查流程

冻屏检测会生成故障日志，其中包含冻屏堆栈（3s Warning栈和6s Error栈）。

**1.获取冻屏日志**

通过DevEco Studio的底部FaultLog模块或触发冻屏现象时DevEco Studio右下提示框直接跳转至FaultLog。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/ZRGh87HaTAedhF74QF2NFg/en-us_image_0000003600082368.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B8C32C0DAAE6A05EBD2852F5F288920CC719C70F5F7AB189F13493CA26400AF)

**2.查看信息分析故障类型**

进入Fault Analysis页签查看Freeze type。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/c16d1Id-SPy0GH62wQxa5A/en-us_image_0000003600142315.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0B06C1B3A5850293BA4A67E782645C8F45873B6B7B6EE1CE50E81BEEBF3AAE9)

* THREAD\_BLOCK\_6S：应用主线程冻屏超时（前台6秒，后台21秒）。
* APP\_INPUT\_BLOCK：用户输入响应超时。

**3. 分析主线程堆栈**

查看Sampling Stack定位故障指向，根据场景不同会存在没有采样栈的情况，有采样栈时需要检查采样栈是否一致。

* 采样栈一致：主线程阻塞需要分析堆栈信息。
* 采样栈不一致：如果占比超30%采样栈相同则确认为主线程繁忙，分析30%以上的堆栈定位；没有超30%采样栈时建议结合APMS大数据分析。
* 没有采样栈场景：查看3s/6s Compare页签对比3s和6s堆栈是否一致，一致时确认为主线程阻塞，分析3s/6s堆栈定位。不一致时说明主线程任务还在执行，无法确认卡死栈，需结合APMS大数据分析。

**4.优化代码修复问题**

结合指向的业务路径和系统负载信息，推断导致主线程繁忙或阻塞的业务代码逻辑并优化修复。

冻屏问题的标准化排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/lk44BA8lRJGRw-U_lB2mTw/en-us_image_0000003600201857.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=62CB1370A732D7C25F96902B5720B718A749D74EB62F1AFFB865AF0A7013EF52)

## 冻屏分析案例

### 案例背景

开发者测试应用时（如点击按钮、滑动屏幕、按键），应用界面完全无反应，仿佛“冻结”了一般。持续等待约5秒后，系统终止应用进程或弹出“应用无响应”提示框。

### 分析流程

**1. 配置获取App冻屏增强日志**

查看采样栈数据之前，需要在AppScope/app.json5文件中配置如下环境变量，获取App冻屏增强日志。

```screen
"appEnvironments": [
  {
    "name": "DFX_APPFREEZE_LOG_OPTIONS",
    "value": "mainthread_sampling:enable"
  }
]
```

**2. 查看FaultLog**

打开FaultLog窗口，双击app冻屏日志，查看FaultLog头部的Event、Timestamp及Reason字段可以初步定位场景。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/Q3Cr8c31Q467OC8Hi1dx_A/en-us_image_0000003600082369.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1CCFAA1765A965FF325D02F98E1B82B20DED8F37D5FA35CF86798CB86B84A82)

**3. 查看** **Fault Analysis**

Fault Info右侧会出现Fault Analysis页签，点击Fault Analysis页签，会展示结构化的日志信息。

查看Freeze type确认场景为THREAD\_BLOCK\_6S（主线程卡死超时）。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/UImXC_xHR_-3jddHBqF6Ew/en-us_image_0000003600142316.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7EC4C0C3C437493C07258129E829567875B49A20CDB3EC6CC20A6C892DDC095)

**对比3秒（Warning）和6秒（Error）的堆栈**

* 3秒和6秒的栈不一致：说明线程仍在执行业务代码，可能是任务过重导致主线程繁忙，需结合采样栈进一步确认。如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/QOG-ioyRQEKNbVfW3Sol_Q/en-us_image_0000003600201858.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A6D982CD326A27DDAE669158ECD01CECCA91E27F679C5D7B4D85EE503DCA2E4)

**4. 分析Sampling Stack**

Sampling Stack页签展示应用堆栈（绿色标识）和系统堆栈（蓝色标识）。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/A4ZCIqBGREmeUeIeXy85vg/en-us_image_0000003600082370.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FAFF6EBA82113405429B4592E5A9E3218DFE8763AED23C15B1F0227BFB66A3D)

点击切换图表类型按钮，可切换到堆栈火焰图，并通过不同颜色标识堆栈类型。其中红色代表异常堆栈，图中异常堆栈指向业务Page，结合前面步骤3s/6s堆栈不一致的场景，此时需要定位Page中导致主线程繁忙的业务逻辑。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/_lTFegXbQQu10WHPkjOLWw/en-us_image_0000003600142317.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFF941B8824E44C39C6C572315CF241ABC4D1D6F1604FB768B1EE0AE8BAC5015)

开发者检查对应业务代码后，可发现两处导致主线程繁忙的严重问题。

1. 这是一个空循环，在主线程上持续运行3秒\*\*，\*\*循环体内没有任何操作，纯粹占用CPU资源。在此期间，主线程完全阻塞，无法响应任何UI事件、触摸输入或渲染更新。
2. 超大规模的同步I/O操作。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/nbu2LvYWQIGAhTBOSxM2HA/en-us_image_0000003600201859.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=FABF7A82F1C7508284DDE5131151E376F6B173A581ED7758A24F669B763602F4)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/yplh8TFARx-7AJKeKwNQyA/en-us_image_0000003600082371.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0737EBA31563C83EBD5BE77E0D2B5CDF28CB8970A0446F59260B221FEAF1D8A)

### 优化修复

1. 移除忙等待循环。
2. 使用异步API替代同步API。
3. 根据实际需求设置合理的循环次数。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/wC_y-7xvQoW8k6RmHzGhwQ/en-us_image_0000003600142318.png?HW-CC-KV=V1&HW-CC-Date=20261229T025659Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EF7F5E0A30617E643CC73B15142C237C4B5EDD55715493AB2C744F9C138C53A)

## 常见修复建议

根据问题特征，冻屏根因可分为以下几类：

1. 应用代码问题：如执行耗时函数、内存泄漏导致频繁GC、高优先级任务过多。优化方法包括将耗时操作移至子线程、减少内存泄漏、合理控制任务优先级。
2. 死锁问题：堆栈显示持锁等待。需检查代码中的锁使用，避免循环等待。
3. 调度问题：trace显示主线程长时间runnable。需调整任务优先级或联系调度域协助。
4. 系统库或IO问题：堆栈卡在系统库调用或IO操作。需排查系统库接口的耗时或IO阻塞情况。
