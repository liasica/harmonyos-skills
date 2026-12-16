---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-arkts-leak-in-develop
title: 开发态快速定位ArkTS泄漏
breadcrumb: 最佳实践 > 稳定性 > 稳定性分析 > 开发态稳定性分析 > 资源泄漏类问题分析 > 开发态快速定位ArkTS泄漏
category: best-practices
scraped_at: 2026-12-16T17:15:28+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:08a3ec9b8a2b35bd60d5da8cbefcf90a2d778084fea33064a4d6ad1be11291d2
---

## 概述

在ArkTS中，开发者无需手动管理内存。但如果代码中存在不合理的引用，系统就无法正确回收内存，从而引发内存泄漏。本文将通过常见泄漏场景和ArkTS内存泄漏分析案例，帮助开发者快速定位应用中的内存泄漏问题。

## ArkTS泄漏根因

ArkTS运行时采用[HPP GC](../harmonyos-guides/gc-introduction.md#hpp-gc)（即高性能部分垃圾回收），将对象按生命周期划分为新生代和老年代。GC使用标记-清除（mark-and-sweep）算法回收内存：标记所有可达对象为存活，回收不可达对象。每次GC都从根节点开始遍历，根节点即GC Root。如下图所示，GC回收从GC Root不可达的Node H、I、J节点：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/9V4ksN1AQ02IfaC1IJ6R7w/zh-cn_image_0000002807782704.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=94247CFD663C20C0DF7171849B7DCE6C47DA231B4B62522E42847575DA4D5B0A)

理解垃圾回收（GC）机制的核心，在于把握一个根本原则：GC仅回收那些从GC Root不可达的对象。换言之，只要一个对象仍处于引用树的路径之上，即便程序逻辑已遗忘该对象、不再实际需要它，GC也无力回收。内存泄漏的本质不是GC失效，而是开发者留下了不该留的引用链。因此排查内存泄漏的关键，是找到从GC Root出发、让无用对象“存活”的引用路径，并在适当位置切断该路径。

## 常见泄漏场景

### VMRoot类型持有导致内存泄漏

常见构成VMRoot引用的来源包括：

* 模块导出对象：底层SourceTextModule系统对象持有export出的对象，且模块在应用生命周期内不卸载。
* 全局对象属性：通过globalThis.xxx=xxx挂载的对象，globalThis是贯穿应用始终的根对象。
* 内置原型链扩展：修改Array.prototype、Object.prototype等内置对象原型，导致意外全局持有。

一旦业务对象挂载到上述根节点上，即使页面销毁、组件卸载，VMRoot依然强引用该对象，GC无法回收。

### Native句柄引用导致的内存泄漏

在HarmonyOS的JS-Native交互中，Native代码可通过NAPI（Node-API）访问或持有JS对象。Native代码引用JS对象时，主要使用两种句柄类型：napi\_value、napi\_ref。其中，napi\_ref是一种引用计数的句柄，用于保持对JS对象的引用，防止垃圾回收器在Native代码持有引用期间回收该对象。

* Local Handle（napi\_value）：通常指在Native代码执行上下文中创建的、作用域较短的引用。Native代码执行环境切换时，系统通常自动清理这些Local Handle。Handle Scope管理Local Handle，具体规则如下：

  + 同步调用、NAPI框架异步调用等大部分场景下，系统自动为创建的Local Handle添加Handle Scope。
  + libuv异步调用等场景下，系统不主动添加Handle Scope，应用须自行添加，否则系统无法回收JS对象。
* Global Handle（napi\_ref）：指作用域为整个应用生命周期的引用。一旦创建，除非显式删除，该句柄会一直保持对JS对象的引用，通常用于跨模块、跨上下文、跨JS线程访问的JS对象。由于其持久性，开发者使用不当时，该句柄容易成为JS对象泄漏的根源。

当Native代码通过Local Handle或Global Handle持有JS对象时，两者之间即建立强引用关系。此时GC的可达性判定规则如下：

* JS代码清除对象的所有可达性引用（如JS代码内部引用、组件树等）后，若无Native句柄指向该对象，GC即可回收该对象。
* 若存在Native句柄指向该对象，该句柄则构成一个阻止根。Native代码持有该句柄期间，该对象对GC而言“可达”，GC无法回收该对象，可能导致内存泄漏。

### FrameRoot类型持有导致内存泄漏

正常情况下，函数执行完毕退栈后，栈帧销毁，其中的临时引用自动失效，内存随之释放。然而，若函数长期不退栈，FrameRoot将持续锚定局部变量/参数所引用的对象，此时即便业务逻辑已不再需要这些对象，GC也无法回收。

常见导致栈帧滞留的情形包括：

* 死循环或无限递归，函数永不返回。
* 在函数内启动了一个长期运行的同步阻塞操作（如同步网络请求、大文件同步读写）。
* 函数内部创建闭包，外部长期持有该闭包，且闭包捕获了该函数栈帧中的变量（导致整个栈帧无法释放）。
* 使用了生成器（Generator）或async/await但未正确消费，导致协程挂起，栈帧保留。

## 标准化排查流程

1. 复现与观察：使用DevEco Profiler的Realtime Monitor（Memory泳道），重复多次进出目标页面，观察内存曲线是否呈阶梯状上升。
2. 识别泄漏点：在操作前后各采集一次堆快照，使用Snapshot对比功能，关注新增对象数量和Shallow Size，从而识别泄漏点。
3. 查看对象引用链：在Snapshot快照的对象引用链中找到异常存活对象（如本该销毁的Component实例），通过“Shortest Paths”分析引用链情况。
4. 是否VMRoot持有：若引用链顶端为VMRoot/SourceTextModule，多为模块导出单例或全局变量未清理。
5. 是否Local/Global Handle持有：若泄漏对象的Distance为1，则多为Native侧持有未释放导致。可分为两种场景：

   * Local Handle：napi\_value未使用napi\_open\_handle\_scope()，或未成对使用（即调用了napi\_open\_handle\_scope()但未调用napi\_close\_handle\_scope()释放）。
   * Global Handle：napi\_ref未调用napi\_delete\_reference()释放，或未成对使用（即调用了napi\_create\_reference()但未调用napi\_delete\_reference()释放）。

   在这两种情况下，无法基于引用链分析，需要通过Allocation模板开启Local Handle及Global Handle录制选项来进一步分析。
6. 是否FrameRoot持有：若非VMRoot和Local Handle/Global Handle持有，则多为函数不退栈或外部持有闭包捕获的对象。
7. 代码审查：根据引用链中的关键节点（如EventHub、Timer、全局变量、napi\_ref、闭包上下文）定位代码中的持有关系。
8. 修复与验证：修改代码后重复步骤1~2，确认内存曲线回归平稳。

标准化排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/0I5wzWX5Q1ymf5mwV2TskA/zh-cn_image_0000002835662705.jpg?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=B669D3D43B4636034C8623260093FA5FD2E7E400C3C58396F21A5A3BE2E5861E)

## ArkTS内存泄漏分析案例

### 案例背景

**现象**：本案例中，通过复现“首页至消息页面”的反复进出操作，观察到应用内存占用呈现“阶梯式持续增长”趋势。在循环操作10次后，应用出现显著卡顿现象。

**初步判断**：典型的“阶梯式内存增长”，高度疑似内存泄漏。

### VMRoot类型泄漏分析流程

1. **Memory泳道确认泄漏**

   1.1 打开DevEco Studio，连接真机，单击Profiler工具的Realtime Monitor（也可使用Snapshot模板的Memory录制观察，本文以Realtime Monitor为例）。

   1.2 启动应用，选择设备与应用进程。

   1.3 单击录制按钮，在设备上重复执行“进入消息页面→停留2秒→返回首页”的操作。

   1.4 观察内存曲线：正常预期为每次退出后内存回落至基线附近，整体呈锯齿状；本案例实际现象为曲线呈阶梯状上升，多次操作后内存增长至314.1MB且无明显回落，存在内存泄漏，内存曲线如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/9y_A0nhTSmGKvu489gY6ow/zh-cn_image_0000002835942707.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=833CC4BEE7AA64D1789CF19B5D59939E48D76056DA4232DA61BFCBB370597459)
2. **堆快照对比定位异常对象**

   2.1 在Profiler中切换到Snapshot模板，请参考[Snapshot模板基本操作](../harmonyos-guides/ide-snapshot-basic-operations.md)：选择Profiler工具→选择设备与应用进程→选择Snapshot模板→创建Session→启动录制，操作入口如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/nRILnN5YTUiGubx89bqrLQ/zh-cn_image_0000002807502714.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FA8385A2984E798B944C18131AD5D27D68E4BE2736C3ADB6DF7AB1484C598D6)

   2.2 抓取快照1：首次进入消息页面之前，单击“Take Heap Snapshot”，操作如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Qx6ZPBJhTJmyRbnp2TkE5Q/zh-cn_image_0000002807782706.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5FCD1AF86FE4FBB828A78DA857E9EC52DAC246D04EE32E850DEF96D2483CFA1)

   2.3 抓取快照2：重复进出消息页面10次后，回到首页，单击“Take Heap Snapshot”，再抓取第二次快照，并停止录制，操作如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/-c8nqOtiRBSTWyGzJ1t6ng/zh-cn_image_0000002835662707.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC6AECC664A425FC6038586DD9641816B4E711195AC02DC5D98CFABC6AAA0AC)

   2.4 在快照对比视图Comparison中，选择CompareTo Snapshot1，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/2GoIAMCoT1ae2wU9PpBsFg/zh-cn_image_0000002835942709.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FABB154158105C85CA4D3E8460CD49A9987FB8AC66117387C077AFB359F1F68)

   2.5 查看对象新增销毁情况，优先关注以下两类对象：

   * 数量为操作次数的整数倍或整数倍+1的对象（export出的对象本身也有一条引用链）。
   * 业务对象，即Constructor的结构为“包名/模块名/文件路径#泄漏对象”的对象。

   对比视图中的异常对象如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/pjW9fO_1Rr-H98oaIap_KA/zh-cn_image_0000002807502716.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=706FA82670B07ECD11C4B57244CE12780451F6548EBEBD60858C85AD800430B5)

   关键发现：

   * 对比结果中，Test、LeakB、LeakC、LeakD等对象实例数量从0个增加到11个，上述对象实例泄漏。
   * 正常情况下，页面退出后垃圾回收器应回收组件实例，快照2中应只剩1个Test对象（export持有该对象）。
3. **追踪引用链**

   **方法一：基于聚类功能追踪引用链**

   自26.0.1版本起，构造器节点均支持聚类展示，详见[聚类展示构造器或对象](../doccenter-deveco-studio/ide-snapshot-basic-operations.md#section16681149195317)。在“Statistics”标签页中，使用Ctrl+单击（macOS中为Command+单击）选择Test、LeakB、LeakC、LeakD等构造器。单击底部搜索栏的References按钮并确认，即可合并展示这些构造器下所有实例到GC Roots的最短引用链。具体操作请参考[合并展示最小引用距离](../doccenter-deveco-studio/ide-snapshot-basic-operations.md#section1759111226)。在右侧“Merged Shortest Paths”标签页中快速定位异常对象的GC Root。聚类结果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/-877LYURQWOO8qJOKY8V7g/zh-cn_image_0000002807782708.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=C439A371EBED5EB3EC6D59ECE6F9497F9E740EEF371B02B257D4FE6DC7F4C038)

   合并之后可以看到从GC Root到叶子节点的完整路径，各对象的引用链如下：

   * Test对象：SourceTextModule(GC Root)->Test
   * LeakB对象：SourceTextModule(GC Root)->Test->LeakB
   * LeakC对象：SourceTextModule(GC Root)->Test->LeakC
   * LeakD对象：SourceTextModule(GC Root)->Test->LeakD

   **方法二：基于快照对比视图追踪引用链**

   在快照对比视图中，展开并选中一个Test对象实例，优先选择Distance数值较大的实例（此处选择Distance为“6”的实例），并打开右侧详细信息面板，操作如下图所示：

   注：优先选择Distance数值较大的对象实例，是因为此类实例创建频繁且未及时释放，表明存在潜在的内存泄漏问题，需要进一步调查以确定具体的泄漏源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/JLapJua1S6-ERue07L2swg/zh-cn_image_0000002835662709.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=83CABFBA89FC3BB7F8F43F89616A02C931424E67F7D2AC7FC6EF900F35316B9C)

   单击“Shortest Paths”，获得如下Test对象实例的最短引用链：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/MiBiisAmSFSZXniMjbVzXw/zh-cn_image_0000002835942711.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6A7283423B959E8C756542B080DD8598969F12547A23550809DF24D755F6C3)

   同上，查看LeakB、LeakC以及LeakD对象的最短引用链。
4. **分析VMRoot类型持有导致泄漏问题**

   4.1 根据步骤3得到的Test对象实例的最短引用链分析，该引用链的GC Root为SourceTextModule，符合模块导出对象持有导致的VMRoot泄漏类型场景，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/3X_MfVVZSTuECYMtmTgY-w/zh-cn_image_0000002807502718.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=74466201556F66A667F725EBB088F23F400C1E15B04A051ACAA50B3F330B6191)

   4.2 沿引用链向GC Root方向排查，找到第一个业务对象：CacheTest.ts文件中的CacheTest对象，其cache属性持有Test对象未释放。单击后面的跳转图标，打开CacheTest对象实例详细面板，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/MTgAv6FoTLCo7M7WQ7e57Q/zh-cn_image_0000002807782710.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=07170EC433DB679C27E91A2835EF921E7503B5AD53E185E56642BF4D6C1BED89)

   4.3 在CacheTest对象实例面板中，单击对象名后的跳转按钮，跳转到对应代码行，操作如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/NuY9P5JvT2a3KaWfTGkTEA/zh-cn_image_0000002835662711.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=911338C8AB3E14ED9CE606CEBE5B0F05E0F7593EA251C76D962999D723E2C2FB)

   4.4 跳转到代码后分析：CacheTest对象存在静态属性cache，该静态属性中保存了Test对象，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/R4Dz3gwWTz-wKI5qGlT9xQ/zh-cn_image_0000002835942713.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC090C6F3E8760A59FA17CFDABDF8F69C72BC0BD0464E0E8FF5CD44B59AAB1E0)

   4.5 结合业务代码分析：MessageCenterPage组件创建时向CacheTest保存了一个Test对象，但组件销毁时未清理该缓存，导致内存泄漏，如下代码所示：

   ```typescript
   @ComponentV2
   export struct MessageCenterPage {
     // ...

     aboutToAppear(): void {
       try {
         CacheTest.cache.add(this.testObj);
       } catch (error) {
         const err = error as BusinessError;
         Logger.error(TAG, `Failed to add test object to cache, code: ${err.code}, message: ${err.message}`);
       }
       // ...
     }

     // ...
   }
   ```

   4.6 修改代码，将如下代码中KEEP\_LEAK\_ON\_EXIT改为false，在页面销毁时清除缓存。

   ```typescript
   // Demo switch: when true, cached objects are kept leaked on page exit for memory profiling
   const KEEP_LEAK_ON_EXIT: boolean = true;

   // ...

   @ComponentV2
   export struct MessageCenterPage {
     // ...

     aboutToDisappear(): void {
       if (KEEP_LEAK_ON_EXIT) {
         return;
       }
       try {
         CacheTest.cache.removeLast();
       } catch (error) {
         const err = error as BusinessError;
         Logger.error(TAG, `Failed to remove last test object from cache, code: ${err.code}, message: ${err.message}`);
       }
     }

     // ...
   }
   ```

   修改后重新复现操作7次，并抓取快照验证：Test对象创建数量正常；但Proxy对象数量异常，创建70个未销毁，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/VuKDe4B9SiWUej5iYyuF1w/zh-cn_image_0000002807502720.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F2012BE590AF440DF4EFD8C353FB3B20F23F6906187AD69EF8A5F42924542F9)

   4.7 参考“步骤3：追踪引用链”，找到最短引用链。该Proxy对象的Distance为1，说明GC Root直接持有该对象，即Native侧句柄持有该对象未释放，属于Local Handle或Global Handle引用JS对象导致的内存泄漏，最短引用链如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/XV7umZkgSiaSnsx3MwHaCg/zh-cn_image_0000002807782712.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=33824799C517C089DDB8753D05F12B25C0142D7ECFF512717457AFE54AE64650)

   4.8 查看Distance为1的Proxy对象的References信息，确认Global Handle引用该JS对象导致内存泄漏，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/BTjsf5v7QXWtoG0EVcvHMQ/zh-cn_image_0000002835662713.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=177D007588EC3AC949F683445C84E993C1209414274B580AEB6C644B27448C54)

### Native句柄类型泄漏分析流程

上述步骤4已确认：Global Handle引用Proxy对象实例导致内存泄漏。此类Native句柄引用的泄漏无法基于引用链直接分析，需要通过Allocation模板捕获句柄相关的内存分配事件，定位创建该引用的Native调用栈。

1. **配置Allocation录制模板**

   1.1 连接真机并运行项目：①单击Profiler工具；②选择对应的真机设备及进程；③选择Allocation模板；④单击Create Session按钮创建Session。操作如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/QovIYJYbSU2tUtdC_3rZhQ/zh-cn_image_0000002835942715.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F12FE0C0CD1FADF366EC68BB2D098DA0370CA5E4D3DB0B2F33810C14EA45253)

   1.2 配置开关：勾选“Local Handle”和“Global Handle”，这是关键配置。Allocation将专门捕获与JS-NAPI句柄相关的内存分配事件。如果底层镜像不支持该功能，则会提示“当前镜像版本不支持，请升级镜像”，配置界面如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/LXUgvKB3T-GBFUnpu8QF5w/zh-cn_image_0000002807502722.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0A35F6649E1D63A3BDE8AB77D392878EFBB69217AB414F265CA6E224A6368A8)

   1.3 配置泳道范围：勾选ArkTS Snapshot泳道。Allocation将在录制结尾时自动抓取一份Snapshot快照用于关联分析，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/DvLTeAYwQiy-yBc8t1YgAw/zh-cn_image_0000002807782714.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D6C3A63827247687ED2BF60DA2711ED6D1EB656CBC0EDF158F173D8BC51D775)
2. **启动录制并捕获数据**

   2.1 启动录制：勾选“Local Handle”开关后，若本次为应用生命周期内首次录制Local Handle数据，系统会弹窗请求重启应用以便录制对应信息，此时单击OK允许重启即可，弹窗如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/6ixkU427TCSCYkTRTgF3dw/zh-cn_image_0000002835662715.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=25340AE314E1F36645D4964579500E1C9E8C46A1EA5556AA6FAEDBCBCBE68F7C)

   2.2 运行应用程序：运行目标应用，反复执行疑似引入内存泄漏的业务操作，以增加内存压力并捕获更多内存分配数据。

   2.3 停止录制：停止后系统自动抓取一份Snapshot快照用于关联分析。单击快照，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/fuqzN1pBQHigQvmBg8pfhg/zh-cn_image_0000002835942717.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D6A6F37B21EACA4CC33F1AD36C546D697698EED18C552DA65F4CE514091508)
3. **定位泄漏对象并分析Native句柄引用**

   * 虚拟节点handle：Snapshot内存快照中，虚拟节点handle包含四种RootType的虚拟节点信息，对应四种GC Root类型：VMRoot、FrameRoot、LocalHandleRoot、GlobalHandleRoot。RootType虚拟节点仅代表GC Root的类型，根据持有GC Root的RootType虚拟节点即可判断其类型。其中，API24及之后版本的内存快照支持查看LocalHandleRoot和GlobalHandleRoot，API26及之后版本的内存快照支持查看VMRoot和FrameRoot，handle节点如下图所示：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/oL_2ioICQQ6fPW8q9FfA9Q/zh-cn_image_0000002807502724.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA4AB876C11F84AB82B966D869D410A3274BFC72375FFFF32000C443B3780033)
   * GlobalHandleRoot聚类分析：本案例为Global Handle引用导致的内存泄漏，因此选择GlobalHandleRoot进行聚类分析。在“ArkTS Snapshot”的“Statistics”标签页中，选中并展开handle虚拟节点，选中GlobalHandleRoot，对GlobalHandleRoot进行聚类，如下图所示：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/6u7LcwTVQ2KFAmv8DUcSrg/zh-cn_image_0000002807782716.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B46E4410F1F0997B83E7FBEAAF36CE40BEA1DBC6B69B528B4E266A5B657B96C)

     **说明** 

     GlobalHandleRoot聚类分析功能自DevEco Studio 26.0.0版本起支持，低版本DevEco Studio的Profiler中不提供该功能。具体可参考[聚类展示构造器或对象](../doccenter-deveco-studio/ide-snapshot-basic-operations.md#section16681149195317)。

     展开并选中一个Proxy对象实例，并在右侧“Native List”标签页确认节点信息，可以看到调用栈底层的符号为ArkGlobalHandle，如下图所示：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/mrPh5MSTRR-llxjT_xwA4g/zh-cn_image_0000002835662717.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC31E8364A581F7097D46B9BEA5E61B0BEC9D0EC044E5DB0F2B2AC8C675D9487)
   * 关键信息：通过调用栈定位应用Native代码（可能是ArkUI框架代码或应用自身代码）中创建napi\_ref的位置。

   **注意** 

   若该JS对象不是Local Handle或Global Handle引用的对象，则会提示“No Detail”；若Local Handle或Global Handle确实引用该JS对象，但对应的Native内存分配发生在本次录制开始之前，则本次录制结果无法展示对应的内存分配调用栈。此时需要重新录制，并尽量在业务逻辑开始执行前启动录制。
4. **分析内存分配调用栈**

   在“Native List”标签页中查看调用栈，定位对应业务代码。关键排查点如下：

   * 检查是否在适当的时机调用对应的句柄释放接口，如napi\_delete\_reference()。
   * 梳理这段Native代码引用ArkTS对象的合理性，识别引用的生命周期是否过长，是否应在某个条件满足后释放。
   * 对于napi\_ref，其引用计数是关键。确保在不再需要引用时正确调用napi\_delete\_reference()。注意，引用计数可能因其他代码路径的创建或删除操作而意外增减。
   * 检查libuv异步调用等场景中，句柄作用域是否正确添加Handle Scope。

   调用栈分析结果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/_tbPJS-ISEa0uV1DDSfEGA/zh-cn_image_0000002835942719.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=544F51D3401497BA22CC0D11276B85D2EB64F77E960B5C00C2649BE1EFDF50FA)

### 优化修复

1. 根据上述调用栈分析结果，在Native代码中调用napi\_delete\_reference()释放引用，需要将如下代码中KEEP\_REFERENCE\_LEAKED设置为false：

   ```cpp
   // Demo switch: when true, the created napi_ref is kept leaked for memory profiling
   static const bool KEEP_REFERENCE_LEAKED = true;

   static napi_value ReferenceLeak(napi_env env, napi_callback_info info)
   {
       size_t argc = 1;
       napi_value args[1] = {nullptr};

       napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);

       napi_value proxy = args[0];
       TaskRef* taskRef = new TaskRef();
       napi_create_reference(env, proxy, 1, &taskRef->ref);

       if (KEEP_REFERENCE_LEAKED) {
           delete taskRef;
           return nullptr;
       }
       napi_delete_reference(env, taskRef->ref);
       delete taskRef;
       return nullptr;
   }
   ```
2. 重新运行应用，再次使用Memory泳道监控。
3. 重复多次进出消息页面。
4. 验证结果：

   * 内存曲线恢复锯齿状，每次退出后回落至基线。
   * 再次抓取快照对比，多次操作后业务对象实例数量无明显增长。

优化修复后的内存曲线如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/e_tXH-SUQbKPKmGno6DXkA/zh-cn_image_0000002807502726.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=453318D9A14EA03A1C1EE0D45EA75508EE5FC22B7074EC729EB2FF29F190A52D)

快照对比结果如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/slLooZIJRrylrHteJNfa_Q/zh-cn_image_0000002807782718.png?HW-CC-KV=V1&HW-CC-Date=20261216T091528Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FEE3FE91BAA9F1CC7814FCF5E1155E37A45D3173E9D5047705B6258F5C7153D)

## 术语介绍

本文涉及的关键术语如下表所示：

| 术语 | 解释 |
| --- | --- |
| **GC Root** | GC Root（Garbage Collection Root，垃圾回收引用链根节点）是垃圾回收器进行可达性分析的起点。从GC Root能访问到的节点对象是“存活的”，垃圾回收器回收其余对象。 |
| **引用链** | 在ArkTS中，“引用链”就是从某个GC Root（如VMRoot、FrameRoot等）出发，经过一连串的对象引用，最终到达目标对象的路径。  如果该路径存在，则该对象是“存活”的，GC不回收该对象；  如果从任何GC Root都无法找到一条到达该对象的引用链，该对象就是“不可达”的，GC将其标记为垃圾对象并回收。 |
| **VMRoot** | VMRoot是ArkTS虚拟机层面的根引用集合，代表GC遍历的起点。 |
| **FrameRoot** | FrameRoot是函数调用栈帧在GC遍历过程中的根节点。函数调用时，当前栈帧引用函数的局部变量和入参对象，这些对象从而成为GC的“可达”起点。 |
| **Local Handle** | Local Handle（本地句柄）是一种短期引用，用于在本地作用域（如函数调用栈）内持有对象，防止垃圾回收器回收对象。当作用域结束时，系统自动释放这些句柄。 |
| **Global Handle** | Global Handle（全局句柄）例如napi\_ref，用于长期持有对象引用，确保对象生命周期内垃圾回收机制不回收该对象。使用此类句柄时，开发者需要手动管理其生命周期，包括创建和销毁，以避免潜在的内存泄漏问题。 |

## 示例代码

[基于ArkTS实现应用内存泄漏检测](https://gitcode.com/HarmonyOS_Samples/BestPracticeSnippets/tree/master/ArkTSMemoryLeak)
