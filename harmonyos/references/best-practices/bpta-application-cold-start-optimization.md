---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-cold-start-optimization
title: 应用冷启动时延优化
breadcrumb: 最佳实践 > 性能 > 性能场景优化案例 > 应用启动与响应优化 > 应用冷启动时延优化
category: best-practices
scraped_at: 2026-12-01T17:27:08+08:00
doc_updated_at: 2026-12-01
content_hash: sha256:259c095a8293590b3e3df6d03f59394f964a66cc9099a9fafc80e3302d56901b
---

## 概述

应用启动时延是影响用户体验的关键要素，是指从用户点击桌面应用图标、通知或其他入口启动应用，到应用界面内容成功加载并显示在屏幕上的时间间隔。如果这段时间超过3秒，将显著影响用户体验。

应用启动可分为冷启动、热启动和温启动三种类型:

* 冷启动是指当应用启动时，后台未存在该应用的进程，系统需为其创建新进程。完整的冷启动过程，指从用户点击桌面图标开始，至应用首页首帧渲染完成、数据完全展示。
* 热启动是指当应用已在后台运行且进程驻留在内存中时，用户再次打开应用，系统可直接从内存恢复应用状态，无需重新初始化加载资源。
* 温启动是指应用进程存在，但主实例或页面已被销毁。此时启动应用只需重新创建实例或页面，启动速度介于冷启动与热启动之间。

冷启动的启动过程最为复杂、整体耗时也最长，是影响应用启动体验的关键短板，因此本文将主要介绍冷启动时延问题的优化。

当应用冷启动时延大于1100ms时，可以认为是应用启动缓慢，体验标准可以参考[性能体验设计](bpta-smooth-application-design.md)。

* [应用冷启动流程](bpta-application-cold-start-optimization.md#section196451814101216)
* [应用冷启动时延检测](bpta-application-cold-start-optimization.md#section860412154015)
* [应用冷启动时延问题分析](bpta-application-cold-start-optimization.md#section167931444111612)
* [识别启动缓慢问题](bpta-application-cold-start-optimization.md#section8516174361218)
* [提升应用冷启动速度](bpta-application-cold-start-optimization.md#section1770316268136)

## 应用冷启动流程

优化应用冷启动体验前，了解应用冷启动的流程和重要生命周期。应用冷启动分为5个阶段：应用进程创建&初始化、Application&Ability初始化、Ability/AbilityStage生命周期、加载绘制首页、网络数据二次刷新。

**图1** 应用冷启动流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/wO8vRlHwSh6J8jWmaakEAg/zh-cn_image_0000002512014501.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44B11A5BEF5DCB6C8E78DB9EDA9A1A540F6FFEF6E0F67371501A18A0E00882C "点击放大")

1. 应用进程创建和初始化阶段：此阶段系统完成应用进程的创建和初始化，包括启动页图标（startWindowIcon）的解码。
2. Application和Ability初始化：该阶段包括资源加载、虚拟机创建、Application&Ability对象的创建与初始化、依赖模块加载等。
3. Ability/AbilityStage生命周期：此阶段主要涉及AbilityStage/Ability的启动，执行相应的生命周期回调。
4. 加载首页内容，测量布局，刷新组件并绘制。
5. 网络数据二次刷新：此阶段应用根据业务需求对网络数据进行请求、处理和刷新。

若要提升应用冷启动速度，需缩短上述阶段的耗时。

## 应用冷启动时延检测

在应用开发中，网络请求时机、图片下载、页面资源加载、依赖模块的加载等，都会导致应用冷启动时延受到影响，合理处理代码逻辑可以提升应用冷启动速度。开发者可以通过[AppAnalyzer](bpta-performance-detection.md#section135451444171)对应用冷启动进行检测，针对诊断出的应用冷启动不达标问题进行分析和优化。

应用冷启动时延检测步骤如下：

1. 选择entry模块，暂时关闭模块build-profile中的混淆开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/y2iNRrA3S8O90Stolgks-Q/zh-cn_image_0000002510840649.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7835983FCD6CB6A2BCF64A3B832A5DD0862F9376D143860A193BE626743180 "点击放大")
2. 检查一下build模式，改为release。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/yLExMq5TQPuWB0JOlQMy_Q/zh-cn_image_0000002478640720.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED9C41D36D0D5069267A59295599F8E4B65953CD113FD3FC1F4B9EDA2022E4E3)
3. 点击菜单 -> tool -> AppAnalyzer，打开体检工具。
4. 选择“场景化体检”，点击“手动性能冷启动体检”。

   工具开始准备，会自动编译、安装、运行当前工程，此时需要“保持手机解锁状态”，当准备完成后，会提示点击开始按钮，开始体检。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/PIJ42wcNTy-EcH316NMsDQ/zh-cn_image_0000002478800706.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBC64AE6788428F57F1D72AC7972FB01CB00B0B479E49ED6E37565E707FE4BE "点击放大")
5. 根据提示在设备上进行手动操作：
   1. 首先，在最近任务列表关闭应用。
   2. 进入手机设置，在顶部搜索栏中输入应用名，点击进入应用设置界面，如果该应用还有进程存活，在应用设置界面可以点击强行停止按钮。
   3. 在桌面点击应用图标重新启动应用。
   4. 点击“结束”按钮停止体检任务，体检工具会将刚才的操作数据进行解析。

**说明** 

冷启动体检需要强行停止应用：

1. 进入手机设置。
2. 在顶部搜索栏中输入应用名并点击进入应用设置界面。
3. 在应用设置界面点击强行停止。
4. 在桌面启动待检测的应用。

## 应用冷启动时延问题分析

AppAnalyzer详情报告中会显示动态检测可能导致冷启动完成时延不达标的故障原因，并提供相应的优化建议，此处列举以下冷启动时延不达标问题原因进行说明：

### **高耗时非UI操作**

高耗时函数可能会造成应用卡顿，对于执行次数较多的函数，应尽量减少调用次数，单次执行但总耗时较高的函数，可以考虑通过异步方式进行优化。

在检测结果中，开发者可以通过点击报告表格中的对应方法名，快速跳转至对应代码片段，同时体检工具也会给出相应的优化建议，如将耗时函数放到子线程或进行缓存、使用多线程能力等，详细流程及示例可参考文档：[其他主线程优化思路](bpta-time-optimization-of-the-main-thread.md#section4365993361)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/hzB6c8joTUilK92V4-vW6w/zh-cn_image_0000002510841011.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4082D67D13DD679AAFB36FF2FD623A0B5415941C30A673E53C8562DCF5BB6DDA "点击放大")

### **import加载耗时**

体检工具可以检测出应用冷启动过程中累计加载的文件数量、未使用的文件数量和加载总耗时，开发者可参考以下优化思路和流程，对此类冷启动问题进行优化。

**import加载耗时问题优化思路**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/WhLYUuBnQWiF7OW6-pl00Q/zh-cn_image_0000002510761277.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D167A8E91E1FBD3CA875F084004F63D98EFDBE40C5B5E438DC489883FC3A69F "点击放大")

1. 分析模块使用情况：查看总结信息和未使用文件import列表信息，包括加载文件总耗时，和未使用文件数量和总耗时，了解未使用文件import情况。
2. 查找依赖关系优化导入：点击第一个“下载”按钮下载全量依赖关系文件，使用调用链搜索框查找未使用文件依赖关系，结合代码逻辑对未使用文件进行延迟加载。
3. 标记优化状态：点击第二个“下载”按钮下载全量import清单文件，统计已优化和未优化的未使用文件，分析全量文件的依赖关系。
4. 再次进行冷启动检测：优化耗时最多的几个文件之后，再次进行冷启动检测，验证整改收益。在逐步优化未使用文件导入的过程中，收益会逐步降低，开发者需根据实际情况是否需要继续“lazy import”的整改。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/qXB3ed7vRaad0UhwCOu8yA/zh-cn_image_0000002478801360.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4A8FE4D7E70BD43EBC94123D850E75299B89254275DD75F42E843750040AFE "点击放大")

**import加载耗时问题优化流程**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/FZBghOR9SEei21BZ_E8vSw/zh-cn_image_0000002478641376.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=9105931F4DA5DE5358230096D153A7B98A8AD3520ED74AFD4051D79FD3F9A1C4 "点击放大")

1. 查找耗时最高的未使用import文件。

   在本地浏览器中打开下载的依赖关系的文件full\_dependency.html，视图中左侧列表表示已加载未使用的文件，并且按照耗时从高到低排序；右侧表示已使用文件，开发者需要关注未使用文件中耗时较多的几个文件导入，例如DetailView文件的导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/yJjBeFARS8S_hLFyx73O-Q/zh-cn_image_0000002510841309.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=6558D2EB64109A81FB6E47CB822B289B866F7613B192FCC1094E325D7FB7A174 "点击放大")
2. 根据文件名检索文件调用关系链。

   在搜索框中通过文件名DetailView进行检索，该文件的依赖关系则会在下方节点视图中展示，并且默认会展示其子节点的使用情况，未使用的文件会被标红显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/iJNofmS4TSWNTHg9o-3vUg/zh-cn_image_0000002510761285.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EE84D112C52055F5658E2B7ADC3BAF3BD0B1F225D319B9DA24B28A8EE0B5619 "点击放大")
3. 查看检索文件的上层和下层文件节点信息。

   查找上层文件节点信息，即目标文件被导入的位置；查找下层文件节点信息，目标文件的耗时是否由其子节点导致，如果下层文件耗时较长，则需要考虑优化子节点的导入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/k3Hf4jo3QMiS9KIh-QC8Gw/zh-cn_image_0000002478801366.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=23085D1D8DDF0B4814D02C94ECA5A8BF282EDF6F15D9DCCDE12873A27A799418 "点击放大")
4. 判断上层文件是否为为其他module的Index.ets文件导出。
   * 如果上层文件不为其他module的统一对外暴露接口文件（例如Index.ets），则可以在上层文件中使用对该模块使用lazy import进行优化。

     ```typescript
     import lazy { DetailView } from '../view/DetailView';

     @Entry
     @Component
     struct Index {
       build() {
         // ...
       }
     }
     ```
   * 如果上层文件为其他module的统一对外暴露接口文件（例如Index.ets），则需要通过import路径展开性能优化。

     例如CustomLayout1上层模块为library模块的Index.ets，其中有多个文件导出。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/_Kzfg35FRcuFpOuQVha2eg/zh-cn_image_0000002478641380.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B2B1E0195EB7A0BAC237E636348F68224E66C2B7C0817E3CC50B81A472DBD16 "点击放大")

     在Entry的首页通过依赖对应模块引入，会导致冷启动阶段将CustomLayout2和CustomLayout3等冷启动阶段无用的文件导入。

     ```typescript
     // entry/src/main/ets/pages/Index.ets
     import { CustomLayout1 } from 'library';
     ```

     具体优化方案，则是通过在import时，对路径展开进而优化性能。

     ```typescript
     // entry/src/main/ets/pages/Index.ets
     import { CustomLayout1 } from 'library/src/main/ets/pages/CustomLayout1';
     ```
5. 在导出文件中标记已修改的文件。

   在下载全量import文件清单表格中，标记已优化的未使用文件，便于优化备忘，特别是当需要优化的文件比较多的时候。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/YU7u128wSd-h6KCRqUTgwA/zh-cn_image_0000002510841315.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D916394696427B80D01F3480632C6312522FEADDA15B71942E905CEB81090B "点击放大")
6. 重新进行冷启动场景化检测。

   当优化完成后，重新进行冷启动场景化检测，查看优化收益是否达到预期，如未达到预期，则需要重新进行分析优化。

### **网络请求耗时**

应用首页内容需要通过网络请求获取数据并显示时，网络请求耗时和网络请求发起的时机，对应用冷启动时长会产生一定影响。使用AppAnalyzer能够检测出应用中请求URL的请求耗时和点击离手到请求发起间隔。

* 网络请求本身耗时长

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/Aw9lkcEfQlaeDUgi09MQTA/zh-cn_image_0000002478801796.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=390A2184AE6437799FA21172B6C6B5F6B0EDB2F04CE82D9A7FC9A5FBA82CF447 "点击放大")

  网络请求本身是否耗时可通过检测结果中的请求耗时时长来进行判断，时间越长，则网络请求本身耗时越久。详细分析请参考：[网络诊断：Network分析](../harmonyos-guides/ide-profiler-network.md)。

  网络请求本身耗时长，可对该URL请求进行预连接和预解析来优化网络传输速度，提前完成DNS查询和TCP/TLS握手，即在应用启动或空闲时提前建立并维护一个持久的连接池；还可以使用CDN来优化网络传输速度，即将静态资源部署到CDN上。
* 网络请求发起太晚

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/2nnb4Bd8QriYIZ_X6s8TGg/zh-cn_image_0000002478641822.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD1A084DC681CBFE4682EB2F821D725EA0DAEFB33AAA43EB5BE84586F1D189E0 "点击放大")

  点击离手到请求发起间隔则表示用户进行点击操作后，到真正向服务器发起网络请求的那一刻止，这中间所经过的时间。可通过检测结果中的点击离手到请求发起间隔时长来进行判断，时间越长，则表示网络请求发起的越晚。可通过提前发起网络请求，来进行优化。可参考：[网络请求提前发送](bpta-application-cold-start-optimization.md#section199911250658)。

如果开发者既无法优化网络请求本身耗时，也无法将网络请求提前发起，可以考虑提前将网络请求数据缓存，下次冷启动时候直接加载缓存数据，再通过发送网络请求二刷刷新数据。

### **首页组件复杂度高导致构建耗时**

首页组件复杂度较高会影响首页加载绘制耗时，AppAnalyzer工具能检测出页面中组件自身创建是否耗时过长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/F0C5QsGdQoaV4YVWk9NQKg/zh-cn_image_0000002478641864.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D1FB53267E7A3738B7BBD2B3FF492F01940A2A5CA0C9B28A5A01DE7ACB1EBAE "点击放大")

在静态检测可能故障原因表格中，可点击源文件定位到创建耗时的UI组件，根据提供的可能故障原因，去对UI组件进行相应优化修改，即可减少该UI组件自身创建耗时。

开发者可采用以下方式，控制UI的渲染范围，防止页面卡顿或掉帧：

* **合理控制元素显示与隐藏**

  在应用开发中，控制页面元素的显示与隐藏是一种常见的场景，通过Visibility.None、if条件判断等都能够实现该效果。visibility属性可以控制元素在布局阶段是否参与布局渲染，if条件判断控制的是组件的创建、布局阶段。
* **懒加载**

  懒加载LazyForEach是一种延迟加载的技术，通常应用于长列表优化、瀑布流优化等数据量较大、子组件可重复使用的场景，当用户滚动页面到相应位置时，才会触发资源的加载，以减少组件的加载时间，提高应用性能，提升用户体验。

### **异步线程阻塞主线程**

当主线程长时间等待子线程或异步函数返回，会造成主线程长时间被阻塞，可能导致时延不达标的情况。体检工具会对主线程长时间被阻塞进行检测，可以根据检测结果中主线程空闲时间判断主线程是否长时间被阻塞，空闲时间越长，则阻塞时间越久，详细请参考：[主线程长时间被阻塞](bpta-click-to-complete-delay-analysis.md#section73671398291)。

## 识别启动缓慢问题

开发者需要分析启动过程的耗时瓶颈，优化应用或服务的冷启动速度时，可使用Profiler的Launch场景分析功能，录制启动过程中的关键数据，识别启动缓慢的原因。Profiler Launch可拆解应用冷启动过程，抓取各阶段的耗时数据，帮助开发者快速分析冷启动过程的耗时瓶颈。Launch的具体使用方法参见[冷启动分析：Launch分析](../harmonyos-guides/ide-launch-overview.md)。

已录制一段Launch任务，具体操作步骤请参考[性能问题定位：深度录制](../harmonyos-guides/deep-recording.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/uguh2zp1RgKgAzMB8wQa7g/zh-cn_image_0000002193851180.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBA078CAFDB1EE6605C4CD94F800FC405364433D5BA1B541B8C24198AFB97A17 "点击放大")

上图显示，Launch将应用的冷启动过程分为以下几个阶段：

1. Create Process：应用进程创建阶段，对应的trace打点为AppMgrServiceInner::StartProcess。
2. Application Launching：应用启动阶段，对应的trace打点为AppMgrServiceInner::AttachApplication##{bundleName}。
3. UIAbility Launching：UIAbility启动阶段，对应的trace打点为MainThread::HandleLaunchAbility##{bundleName}。
4. UI Ability OnForeground：应用进入前台阶段，对应的trace打点为AbilityThread::HandleAbilityTransaction。
5. First Frame - App Phase：App首帧渲染提交阶段，对应的trace打点为H:ReceiveVsync，H:MarshRSTransactionData。
6. First Frame - Render Phase：RS首帧渲染提交阶段，对应的trace打点为H:ReceiveVsync和H:RSMainThread::ProcessCommandUni。
7. EntryAbility：应用启动之后的阶段，渲染完成，首页显示。

**说明** 

阶段1对应图1中的第1阶段，阶段2对应图1中的第2阶段，阶段3和4对应图1中的第3阶段，阶段5和6对应图1中的第4阶段，阶段7对应图1中的第5阶段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/ZV6uzQLITzeqb8ZBZCZM4w/zh-cn_image_0000002194010752.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=65B4196085105CF3CAED9ACA6004600F4D86646924A46574389F9786779D9CBF "点击放大")

**冷启动缓慢示例分析**

运行以下示例代码，开发者可以明显感知到应用启动速度较慢。接下来，开发者可以通过此示例，结合Launch分析应用冷启动缓慢的问题。

```typescript
const LARGE_NUMBER: number = 200000000;

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  aboutToAppear(): void {
    console.log('aboutToAppear');
    this.computeTask();
  }

  computeTask(): void {
    let count: number = 0;
    while (count < LARGE_NUMBER) {
      count++;
    }
  }

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

首先创建Launch分析录制，可以观察到整个启动时间较长。UI Ability OnForeground阶段在应用冷启动过程中耗时最多，达到了3.3秒。因此，需要重点分析该阶段的耗时。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/M576w00ASpm7Hu95tMPmYA/zh-cn_image_0000002375918437.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=22A404FA0CAD7694212D14071CAEACE01F63B0F2B7DD60F9EBD8AE2634F11A00 "点击放大")

针对应用冷启动问题的性能分析，可以选择分析主线程的Trace数据或采样得到的函数热点。

**分析主线程的Trace数据**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/0e7_pAUBQBO1XH6eqJDzoQ/zh-cn_image_0000002341876318.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8AF9456F958A1E17885318E78258BDF2CCB54064B4A103E4A25D6EC1F2C286C "点击放大")

1. 单击“Launch”泳道上的UI Ability OnForeground阶段，在下方“Details”面板中可查看所选阶段的耗时统计。
2. 展开UI Ability OnForeground统计信息折叠表，可查看各函数的具体耗时信息。
3. 根据Duration找到耗时最长的函数aboutToAppear。
4. 单击图标按钮，可直接跳转至主线程的打点任务，查看相关Trace数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/u3AR4P-6TXO_WHQo_brrxw/zh-cn_image_0000002375834697.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=18111E7207091A2FEE53F43B4BCBA81A97C4AD635C709CD2924A14870F4AC121 "点击放大")

在UI Ability OnForeground阶段的耗时主要由aboutToAppear引起。通过分析aboutToAppear中的代码逻辑，可以确定计算任务computeTask是导致耗时的原因。

**分析采样得到的函数热点**

开发者也可以分析采样得到的函数热点直观的显示应用冷启动过程中具体函数的耗时，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/N8mbfYjNQb6RUetjGIwZFQ/zh-cn_image_0000002375915041.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CC3C200B9C26F36B68CA288F48DEE1EAABB7D30219A776E895C6B3837CDB21F "点击放大")

1. 单击“Launch”泳道的UI Ability OnForeground阶段。
2. 选择“ArkTS Callstack”泳道，它会基于时间轴展示CPU使用率和状态变化，以及当前调用栈名称和类型。
3. 在“Details”详情面板中，可以查看这段时间内的函数热点，以Top-Down形式的树状列表展示。computeTask函数在aboutToAppear函数中耗时最多，占整个阶段的97.9%。双击该函数可跳转到源码。
4. 此外，点击底部Flame Chart按钮打开火焰图可以更直观的看出热点函数的耗时情况，如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/0GN07wPJQEG17OauCiMjwA/zh-cn_image_0000002342038042.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=74D7A58882325BC2815DC1D066977F1D364B22A2723087B435871FA57026E05B "点击放大")

**冷启动速度优化**

通过前面的分析，冷启动缓慢的原因是在aboutToAppear方法中执行了耗时计算任务。可以将computeTask以异步延时的方式处理，优化后的代码如下：

```typescript
const LARGE_NUMBER: number = 100000000;
const DELAYED_TIME: number = 1000;

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  aboutToAppear(): void {
    console.log('aboutToAppear');
    this.computeTaskAsync();
  }

  // ...

  computeTask(): void {
    let count: number = 0;
    while (count < LARGE_NUMBER) {
      count++;
    }
  }

  // Asynchronous processing of operation tasks
  private computeTaskAsync(): void {
    setTimeout(() => { // SetTimeout is used here to realize asynchronous delayed operation.
      this.computeTask();
    }, DELAYED_TIME);
  }
}
```

重新编译并运行程序，录制Launch过程。优化后，UI Ability OnForeground阶段的耗时显著缩短，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/tUYONp0YRgGIeC3oZmdfRw/zh-cn_image_0000002229450977.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=F05659898081F4EF24C070DD4B00FD39AAD52768E312929EDF26E8881772BC5A "点击放大")

**查看首帧卡顿**

为了识别首帧是否卡顿，可以先查看Launch的Frame泳道。应用的首帧渲染提交在First Frame - App Phase阶段，APP侧的这一帧表示应用渲染的首帧。如下图所示，此处首帧为36号帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/E1kK0NAvT3eGfL_m8sVlqg/zh-cn_image_0000002229336561.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=71E8A4B1FB5DAEAD1D9E6C42EA5EC17F271BA35636A070CD50CD496FE6470005 "点击放大")

如上所示36号帧被标记为了红色，表示首帧出现了卡顿。鼠标左键36号帧，可以看到它的期望提交渲染时间为左边白色竖线区域所示，这里出现了比较严重的延时。发现问题后，开发者可以参考前面讲到的示例进行问题定位和优化。

## 提升应用冷启动速度

本文将通过公共类优化的方法，包括[非冷启动必需的服务或模块延迟加载](bpta-application-cold-start-optimization.md#section1351981113010)、[减少主线程非UI耗时操作](bpta-application-cold-start-optimization.md#section17543719239)和[网络请求提前发送](bpta-application-cold-start-optimization.md#section199911250658)，以及结合应用启动的几个阶段分别介绍提升应用冷启动速度的相关方法。

### 非冷启动必需的服务或模块延迟加载

应用在启动前加载过多不必要启动项，同时这些启动项在主线程串行执行，该阶段耗时为450ms。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/tSzElLjvS4qRgZQ6Q6l1sg/zh-cn_image_0000002229451033.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E67AC96A83FD40DDA1A927A5811F8F57631FF1D1AABDF54849F0102FCF8A26 "点击放大")

应用冷启动过程中，加载不必要的启动项会增加冷启动时间。建议延后加载或并行处理，具体可以参考[延迟加载Lazy-Import使用指导](bpta-arkts-high-performance.md#section12861143418213)。

### 减少主线程非UI耗时操作

在应用启动流程中，主要聚焦在执行UI相关操作中，为了更快的显示首页内容，不建议在主线程中执行非UI相关的耗时操作，建议通过异步任务进行异步处理或放到其他子线程中执行，线程并发方案详细请参见[TaskPool和Worker的对比](../harmonyos-guides/taskpool-vs-worker.md)。

在冷启动过程中如果存在图片下载、网络请求前置数据、数据反序列化等非UI操作，开发者可以根据实际情况移至子线程中进行，详细请参见[应用并发设计](bpta-app-concurrency-design.md)。

### 网络请求提前发送

当前大多数应用的首页内容需从网络获取，发送网络请求的时机显得尤为重要。应用发送网络请求后等待网络数据的返回，网络请求的这段时间应用可以继续执行启动流程，直到网络数据返回后进行解析，反序列化之后就可以加载首页数据，因此网络请求的发起时机越早，整个冷启动的完成时延阶段越短。

将网络请求及初始化流程放置在AbilityStage/UIAbility的onCreate()生命周期中。仅执行网络相关预处理。等待网络请求发送后继续执行首页数据准备和UI操作。在服务端处理相同的情况下，应用可以更早获取网络数据并行展示。

**图2** 应用首页框架加载时进行网络数据请求

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/7jwJDhhYRYqT975pdSlDLg/zh-cn_image_0000002420612214.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4BFB41940C8352271425CFCA47990C4D4BA801B71AD14B1C82691005564EB57 "点击放大")

将网络请求提前至AbilityStage/UIAbility的onCreate()生命周期回调函数中。这可以将首刷或二刷时间提前，减少用户等待时间。为了体现性能收益，将网络请求放到了更早的AbilityStage的onCreate()生命周期回调中。

**图3** 网络请求提前至AbilityStage的onCreate()生命周期回调中

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/zh1EnY9WQ_ypj3KZbfHNoA/zh-cn_image_0000002420772730.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=05BDC82841A33AD7A2A2980A53813BC96567F88F22627019CDFD5B81960AB462 "点击放大")

【优化前】：在首页根组件的onAppear()回调中发起网络请求。

```typescript
// entry/src/main/ets/pages/Index.ets
import { httpRequest } from '../utils/NetRequest';

import { number } from '../utils/Calculator';

AppStorage.link('netData');
PersistentStorage.persistProp('netData', undefined);

@Entry
@Component
struct Index {
  // In order to reflect the performance benefits, refer to the execution result number of the time-consuming function.
  @State message: string = 'Hello World' + number;
  @StorageLink('netData') netData: PixelMap | undefined = undefined;

  build() {
    Column() {
      Text(this.message)
        .fontSize(32)
      Image(this.netData)
        .objectFit(ImageFit.Contain)
        .width('50%')
        .height('50%')
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .onAppear(() => {
      // Send a network request
      httpRequest();
    })
  }
}
```

```screen
// NetRequest.ets
import { hilog, hiTraceMeter } from '@kit.PerformanceAnalysisKit';
import { http } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { image } from '@kit.ImageKit';

// Download picture resources from the Internet through the http request method
export function httpRequest(): void {
  hiTraceMeter.startTrace('Http Request', 1);
  http.createHttp()
  // The actual development needs to "https://www.example1.com/POST?e=f&g=h"replaced with the real website address to visit
    .request('https://www.example1.com/POST?e=f&g=h',
      (error: BusinessError, data: http.HttpResponse) => {
        if (error) {
          // The follow-up logic is not executed when the download fails.
          return;
        }
        // Processing the data returned by network requests
        transcodePixelMap(data);
      }
    )
}

// Use createPixelMap to replace pictures of ArrayBuffer types with PixelMap types.
function transcodePixelMap(data: http.HttpResponse): void {
  if (http.ResponseCode.OK === data.responseCode) {
    const imageData: ArrayBuffer = data.result as ArrayBuffer;
    // Create a picture source instance through ArrayBuffer
    const imageSource: image.ImageSource = image.createImageSource(imageData);
    const options: image.InitializationOptions = {
      'alphaType': 0, // Transparency
      'editable': false, // Is it editable?
      'pixelFormat': 3, // Pixel format
      'scaleMode': 1, // Abbreviation
      'size': { height: 100, width: 100 }
    }; // Create the size of the picture
    // Create PixelMap through properties
    imageSource.createPixelMap(options).then((pixelMap: PixelMap) => {
      AppStorage.set('netData', pixelMap);
      hiTraceMeter.finishTrace('Http Request', 1);
    }).catch((error: BusinessError) => {
      hilog.error(0x0000, 'NetRequest.ets',
        `transcodePixelMap createPixelMap error,error code: ${error.code},error msg: ${error.message}`);
    });
  }
}
```

```typescript
// Calculator.ets
const LARGE_NUMBER: number = 100000000;

function computeTask(): number {
  let count: number = 0;
  while (count < LARGE_NUMBER) {
    count++;
  }
  return count;
}

export let number = computeTask();
```

【优化后】

1. 在NetRequest.ets中进行网络请求以及数据处理。

   ```screen
   // NetRequest.ets
   import { hilog, hiTraceMeter } from '@kit.PerformanceAnalysisKit';
   import { http } from '@kit.NetworkKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { image } from '@kit.ImageKit';

   // Download picture resources from the Internet through the http request method
   export function httpRequest(): void {
     hiTraceMeter.startTrace('Http Request', 1);
     http.createHttp()
     // The actual development needs to "https://www.example1.com/POST?e=f&g=h"replaced with the real website address to visit
       .request('https://www.example1.com/POST?e=f&g=h',
         (error: BusinessError, data: http.HttpResponse) => {
           if (error) {
             // The follow-up logic is not executed when the download fails.
             return;
           }
           // Processing the data returned by network requests
           transcodePixelMap(data);
         }
       )
   }

   // Use createPixelMap to replace pictures of ArrayBuffer types with PixelMap types.
   function transcodePixelMap(data: http.HttpResponse): void {
     if (http.ResponseCode.OK === data.responseCode) {
       const imageData: ArrayBuffer = data.result as ArrayBuffer;
       // Create a picture source instance through ArrayBuffer
       const imageSource: image.ImageSource = image.createImageSource(imageData);
       const options: image.InitializationOptions = {
         'alphaType': 0, // Transparency
         'editable': false, // Is it editable?
         'pixelFormat': 3, // Pixel format
         'scaleMode': 1, // Abbreviation
         'size': { height: 100, width: 100 }
       }; // Create the size of the picture
       // Create PixelMap through properties
       imageSource.createPixelMap(options).then((pixelMap: PixelMap) => {
         AppStorage.set('netData', pixelMap);
         hiTraceMeter.finishTrace('Http Request', 1);
       }).catch((error: BusinessError) => {
         hilog.error(0x0000, 'NetRequest.ets',
           `transcodePixelMap createPixelMap error,error code: ${error.code},error msg: ${error.message}`);
       });
     }
   }
   ```
2. 在AbilityStage的onCreate()生命周期回调中发起网络请求。

   ```typescript
   // MyAbilityStage.ets
   import { AbilityStage, Want } from '@kit.AbilityKit';
   import { httpRequest } from '../utils/NetRequest';
   export default class MyAbilityStage extends AbilityStage {
     onCreate(): void {
       // Send a network request
       httpRequest();
     }

     onAcceptWant(want: Want): string {
       // Triggered in specified mode only.
       return 'MyAbilityStage';
     }
   }
   ```
3. 在首页Index.ets中展示请求获取的图片。

   ```typescript
   // Index.ets
   import { number } from '../utils/Calculator';

   AppStorage.link('netData');
   PersistentStorage.persistProp('netData', undefined);

   @Entry
   @Component
   struct Index {
     @State message: string = 'Hello World' + number; // In order to reflect the performance benefits, refer to the execution result number of the time-consuming function.
     @StorageLink('netData') netData: PixelMap | undefined = undefined;
     build() {
       Row() {
         Image(this.netData)
           .objectFit(ImageFit.Contain)
           .width('50%')
           .height('50%')
       }
       .onDisAppear(() => {
         AppStorage.set('netData', undefined);
       })
       .height('100%')
       .width('100%')
     }
   }
   ```

使用Launch分析工具，对比优化前后启动性能。分析阶段从启动Ability（即H:void OHOS::AppExecFwk::MainThread::HandleLaunchAbility的开始点）到应用接收到网络数据返回后的首帧刷新（即H:ReceiveVsync dataCount:24Bytes now:timestamp expectedEnd:timestamp vsyncId:int的开始点）。

**图4** 优化网络请求时机前   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/4QQ3b3COTNm-PKK4HXUshA/zh-cn_image_0000002194010676.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=8474DED160B99B1A078312C2DD39CAA08FE7626E8F153C246B9D338FBB37D3D3 "点击放大")

**图5** 优化网络请求时机后   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/P57wN6v6QvCEo6BHpf3RFQ/zh-cn_image_0000002229450941.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6DC0E1C2A8E3DCC5EE58C6C25E35BFB435CB21D4D7FE3AA6B5E33CC5805F66 "点击放大")

对比数据如下：

| 方案 | 阶段时长(毫秒) |
| --- | --- |
| 优化网络请求时机前 | 1700 |
| 优化网络请求时机后 | 885.3 |

因此，可以通过提前网络请求的方式减少应用冷启动耗时。

### 缩短应用进程创建和初始化阶段耗时

应用进程创建和初始化阶段包括系统完成应用进程的创建及初始化，以及启动页图标（startWindowIcon）的解码。建议使用不超过256×256分辨率的图标，以减少图片解码时延，提升体验。

**说明** 

建议开发者优先使用[Code Linter代码检查（ArkTS/TS）](../harmonyos-guides/ide-code-linter.md)进行代码检查，重点关注[@performance/start-window-icon-check](../harmonyos-guides/ide-start-window-icon-check.md)规则。若扫描结果中出现该规则相关问题，可参考本章节提供的优化建议进行调整。

**设置合适分辨率的startWindowIcon**

如果启动页图标分辨率过大，解码耗时会影响应用的启动速度。建议启动页图标分辨率不超过256像素×256像素，如下所示。

```json
{
  // ...
    "abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "description": "$string:EntryAbility_desc",
        "icon": "$media:layered_image",
        "label": "$string:EntryAbility_label",
        "startWindowIcon": "$media:startIcon",
        "startWindowBackground": "$color:start_window_background",
        // ...
      }
    ]
  }
}
```

下面使用Launch分析对比优化前的startWindowIcon（4096像素\\*4096像素）及优化后的startWindowIcon（144像素\\*144像素）的启动性能。分析阶段的起点为Process Creating，阶段终点为First Frame - Render Phase，优化前后的启动耗时如下图：

**图6** 优化前使用4096px-4096px启动页图标应用启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/sIMiecGXTGiCQQJiTe7UAA/zh-cn_image_0000002229451013.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B038833622BA43A274AD3A7F5D2C2EBEC539B613E9A7A5C53177528358952FAC)

**图7** 优化后使用144px-144px启动页图标应用启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/u6SldSOKS0adtOEFp83ELA/zh-cn_image_0000002229450965.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=51AAA1D27D1A4B28D9DFA81396301627C9E377FC15FDE6DBD9814C259935DACA)

优化后，应用启动时长缩短了37.2ms，设置合适的startWindowIcon分辨率能有效减少应用进程创建和初始化阶段的耗时。

### 缩短Application和Ability初始化阶段耗时

Application和Ability初始化包括资源加载、虚拟机创建、相关对象的创建与初始化及依赖模块的加载。

主要耗时点在资源加载阶段，分为以下几个步骤。

1. 文件加载：查找并解析所有的文件到模块中记录。
2. 依赖模块解析（实例化）：分配内存空间来存放模块所有导出的变量，此时内存中并没有分配变量的值。
3. 文件执行：运行.ets文件，将内存中之前未分配值的变量赋为真实的值。

本章节将详细说明这三个阶段的具体优化方法。

**减少import的模块**

应用程序在执行代码前，必须找到并加载所有导入的模块。每个加载的第三方框架或模块都会增加启动时间，具体耗时取决于模块的数量和大小。建议开发者优先使用系统提供的模块，并按需加载，以缩短应用程序的启动时间。

```typescript
// Optimize modules that reduce import
/*import { ConfigurationConstant, contextConstant, wantConstant } from '@kit.AbilityKit';
import { GesturePath, GesturePoint } from '@kit.AccessibilityKit';
import { distributedAccount, osAccount } from '@kit.BasicServicesKit';
import { Configuration } from '@kit.ArkUI';
import { atomicService } from '@kit.ScenarioFusionKit';
import { sim } from '@kit.TelephonyKit';*/

import { UIAbility } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  // ...
}
```

下面使用Launch分析，对优化import的模块前（模块数量15个）及优化import的模块后（移除不必要的模块剩余5个）的启动性能进行对比分析。分析的trace点为H:SourceTextModule::Evaluate，优化前后的启动耗时如下图：

**图8** 优化前import 15个模块   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/OVZiHOjZSam0C-_tFCD1JQ/zh-cn_image_0000002229336481.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=36D1F1BD539B7095914199A6C5AFC9755636F88EC822A1E11D3CC9990F91E20A "点击放大")

**图9** 优化后import 5个模块   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/z1D9ac4MSAOPpHyQ_wObFg/zh-cn_image_0000002229336453.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F524F2890468337EB5AFDE1EC522A265EDE949EF750EDC9DC1D0BF83FA8A197 "点击放大")

对比数据如下：

| 方案 | 阶段时长(微秒) |
| --- | --- |
| 减少import的模块前 | 6239.5 |
| 减少import的模块后 | 119.7 |

减少不必要的模块导入可以缩短应用的冷启动时间。如果某些必要模块的导入较为耗时，建议采用动态导入方式。具体方法可参考[动态加载](../harmonyos-guides/arkts-dynamic-import.md)。

减少使用嵌套的export \*和import \*方式。

* 减少使用嵌套的export \*方式进行全量导出

  在应用冷启动过程中，HandleLaunchAbility会执行冷启动相关的.ets文件。所有被主页面import的.ets文件均会被执行，包括数据结构、变量和全局函数的初始化。首页所需的变量和函数可能来自其他.ets文件，并通过export形式提供给首页使用。详细信息请参见[减少同文件大量export \*导出方式](bpta-arkts-high-performance.md#section1218510102815)。

  使用Launch分析，对比优化前（嵌套8层export \*）和优化后（直接从目标文件中import）的启动性能。分析阶段从开始加载abc文件（H:JSPandaFileExecutor::ExecuteFromAbcFile）到abc文件加载完成。

  **图10** （优化前）存在8层嵌套export \*   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/KpXoCvAIQK2fYPDwQEm9LQ/zh-cn_image_0000002193851128.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0446C4E6758AA8A50D0E114B5713EC6F46A06AB7A5A031D40BC01DF4E27940 "点击放大")

  **图11** （优化后）不存在嵌套export \*，从目标文件中直接import   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/oAe-kmTLRXSJFLpJOrSjVQ/zh-cn_image_0000002194010744.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=80A6E97DECA6CC4EBB31EBD36B4F0409348914F9969CEF8E8A6393C93E65A3E8 "点击放大")

  对比数据如下：

  | 方案 | 阶段时长(微秒) |
  | --- | --- |
  | （优化前）存在8层嵌套export \* | 492.6 |
  | （优化后）不存在嵌套export \*，从目标文件中直接import | 388.7 |

  可见阶段时长已缩短。减少多层文件嵌套导出可以提升应用冷启动速度。
* 减少import \*的方式全量引用

  应用程序加载时，通常将相同类型的变量或函数放在同一个工具类文件中。使用时，通过import方式引入对应的模块。当工具类中存在较多暴露的函数或变量时，推荐按需引用具体的变量，以减少.ets文件的执行耗时和文件中所有export变量的初始化过程。详情请参见[减少同文件大量export \*导出方式](bpta-arkts-high-performance.md#section1218510102815)。

  对优化前（使用import \* as nm全量引用2000条数据）和优化后（使用import { One }按需引用）的启动性能进行对比分析。分析阶段从H:void OHOS::AppExecFwk::MainThread::HandleLaunchAbility(const std::shared\_ptr<AbilityLocalRecord> &)的开始点到结束点。

  **图12** 优化前，使用import \* as nm全量引用2000条数据   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/xcZJfBp6REG2WSlIOoovYQ/zh-cn_image_0000002229450969.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=45A6EDB1A2EC9BD8AB7F0D662FB2D9FBA89AF4365A359AB22BC08DF67F9335B1 "点击放大")

  **图13** 优化后，使用import { One }按需引用   
   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/eQ92eT5sQqasMwZOOnt0qw/zh-cn_image_0000002229450953.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFE78A949030CB892F3D9FC049FB2D824BBEE567B9940FB69BFD76CE84F6CDB1 "点击放大")

  优化前后的对比数据如下：

  | 方案 | 阶段时长(毫秒) |
  | --- | --- |
  | （优化前）使用import \* as nm全量引用 | 16.7 |
  | （优化后）使用import { One }按需引用 | 7.1 |

  可见阶段的时长已减少。使用按需引用的方式，可以进一步缩短应用冷启动的完成时间。

  **说明** 

  此优化方案仅可将冷启动阶段耗时缩短，但是可能导致其他场景耗时增长，即变量初始化过程从冷启动阶段分摊至其它使用阶段，例：当二级页面使用到Numbers.ets中Two变量，此方案会使二级页面跳转过程对比优化前耗时更长。

**合理拆分导出文件，减少冗余文件执行**

应用程序加载模块后，需执行应用侧的.ets文件，进行初始化并执行全局变量和函数的初始化。文件可分类为冷启动强相关文件（如首页展示界面及组件相关文件）和非冷启动强相关文件（如跳转后二级页面）。冷启动过程中仅执行冷启动强相关文件，以缩短应用启动时间。

【场景示例】

应用包含两个页面：首页Index和二级页面SecondPage。首页展示HAR包中MainPage.ets文件的Text组件，该文件中没有耗时操作。点击首页中的Text组件时，跳转至二级页面。二级页面引用HAR包中的SubPage.ets文件，该文件包含全局函数的耗时操作，这些操作在模块加载时执行。

HAR包中的导出文件Index.ets同时导出了MainPage.ets和SubPage.ets两个文件。当首页直接使用“import { MainPage } from 'library/Index'”的方式进行导入时，会导致应用在冷启动过程中执行非冷启动强相关文件SubPage.ets，增加了冷启动时间。

**图14** 优化前，加载模块时执行了非冷启动相关文件SubPage.ets。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/sC_swMMjQ4mgWYB4iGB76A/zh-cn_image_0000002454292713.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=90F617695D3BA59FE46EC1452206FC118E2B3790384C8E947E2AB8142171523A "点击放大")

以下为示例代码：

```typescript
// entry/src/main/ets/pages/Index.ets
import { MainPage } from 'library/Index'; // Unrecommended usage: Direct import of subPage.ets files related to cold start non-strong
@Component
export struct Index{
  @Provide pathStack: NavPathStack = new NavPathStack();
  build() {
    Navigation(this.pathStack) {
      Row() {
        // Refer to the custom components of HAR
        MainPage()
      }
    }
  }
}
```

```typescript
// library/src/main/ets/components/mainpage/MainPage.ets
@Component
export struct MainPage {
  @Consume pathStack: NavPathStack;
  @State message: string = 'HAR MainPage';

  build() {
    Row() {
      Text(this.message)
        .fontSize(32)
        .fontWeight(FontWeight.Bold)
    }.onClick(() => {
      this.pathStack.pushPath({ name: 'SecondPage' });
    })
  }
}
```

```typescript
// entry/src/main/ets/pages/SecondPage.ets
import { SubPage } from 'library/Index';
@Builder
export function SecondPageBuilder() {
  SecondPage()
}
@Entry
@Component
struct SecondPage {
  pathStack: NavPathStack = new NavPathStack();
  build() {
    NavDestination() {
      Row() {
        // Refer to the custom components of HAR
        SubPage()
      }
      .height('100%')
    }
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack;
    })
  }
}
```

```typescript
// library/src/main/ets/components/mainpage/SubPage.ets
// Global time-consuming functions in SubPage
const LARGE_NUMBER: number = 10000000;

function computeTask(): number {
  let count: number = 0;
  while (count < LARGE_NUMBER) {
    count++;
  }
  return count;
}

computeTask();
// ...
```

```typescript
export { MainPage } from './src/main/ets/components/mainpage/MainPage'; // Cold start strong related files
export { SubPage } from './src/main/ets/components/mainpage/SubPage'; // Non-cold start strong related files
```

【优化方案一】

将HAR包的导出文件Index.ets进行拆分，IndexAppStart.ets文件仅导出首页相关文件，即MainPage.ets。IndexOthers.ets文件导出非首页相关文件，即SubPage.ets。

优点：使用此种方案优化后可以将冷启动阶段（加载首页文件）与非冷启动阶段（加载非首页文件）需要执行的.ets文件进行完全拆分，类比其他需优化的场景也可以使用本方案进行拆分。

缺点：拆分后，需确保IndexAppStart.ets中的导出文件不引用IndexOthers.ets中的导出文件。

**图15** 优化方案一，拆分HAR导出文件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/W9rfiZWwSu6J7ETNej9rfQ/zh-cn_image_0000002454173657.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=A591C760F6DA63DD66783DCF6DED5D7BC7C4947FB3B1FDFE13880F8EA1D6D543 "点击放大")

示例代码如下：

1. 将HAR包的导出文件Index.ets进行拆分，IndexAppStart.ets文件仅导出首页相关文件，IndexOthers.ets文件导出非首页相关文件。

   ```typescript
   // library/IndexAppStart.ets
   export { MainPage } from './src/main/ets/components/mainpage/MainPage';
   ```

   ```typescript
   // library/IndexOthers.ets
   export { SubPage } from './src/main/ets/components/mainpage/SubPage';
   ```
2. 首页Index从IndexAppStart.ets导入MainPage。

   ```typescript
   // Index.ets
   import { MainPage } from 'library/IndexAppStart';

   @Entry
   @Component
   struct Index {
     @Provide pathStack: NavPathStack = new NavPathStack();

     build() {
       Navigation(this.pathStack) {
         Row() {
           // Refer to the custom components of HAR
           MainPage()
         }
       }
       .height('100%')
       .width('100%')
     }
   }
   ```
3. 跳转后的页面SecondPage从IndexOthers.ets导入SubPage。

   ```typescript
   // SecondPage.ets
   import { SubPage } from 'library/IndexOthers';

   @Builder
   export function SecondPageBuilder() {
     SecondPage()
   }

   @Entry
   @Component
   struct SecondPage {
     pathStack: NavPathStack = new NavPathStack();
     
     build() {
       NavDestination() {
         Row() {
           // Refer to the custom components of HAR
           SubPage()
         }
         .height('100%')
       }
       .onReady((context: NavDestinationContext) => {
         this.pathStack = context.pathStack;
       })
     }
   }
   ```

【优化方案二】

在首页的Index.ets文件中导入MainPage.ets时，使用全路径。

优点：无需新增文件即可汇总导出所有冷启阶段的文件。

缺点：引用时需对冷启阶段的所有文件路径进行展开，增加开发和维护成本。

**图16** 优化方案二，首页导入冷启动文件时使用全路径展开

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/MZdnybE7S4mI_cY_lM1sMg/zh-cn_image_0000002420614820.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E352FCE655DBED8BD9B7FF0FAC563EEA5844F3FB02AD1FD0D894D0D739386FA "点击放大")

示例代码如下：

```screen
// Index.ets
import { MainPage } from 'library/src/main/ets/components/mainpage/MainPage';

@Entry
@Component
struct Index {
  @Provide pathStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pathStack) {
      Row() {
        // Refer to the custom components of HAR
        MainPage()
      }
    }
    .height('100%')
    .width('100%')
  }
}
```

**说明** 

1. 上述两种优化方案假设MainPage中不存在对SubPage的import。

2. 当MainPage中存在对SubPage的直接import时，需使用[动态加载](../harmonyos-guides/arkts-dynamic-import.md)方法来进行优化。

3. 开发者可自行根据优化方案的优缺点权衡选择合适的优化方案。

使用Launch分析优化前后启动性能。阶段起点为UI Ability Launching，终点为应用首帧即First Frame - App Phase。

**图17** 优化前：加载模块时执行了非冷启动相关文件   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/H8A7XObRQxmqy_MejjU1-w/zh-cn_image_0000002229336505.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=878A1AE5CC2A3DF2E8A88297ED6230A6C58F64278CAA21D0FD168A3D37EA017B "点击放大")

**图18** 优化方案一：拆分HAR导出文件   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/TEAbOyiPQKqqOrU1hHAaNw/zh-cn_image_0000002193851072.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC0D4DE796F500C39AB2CDAACFF7FCB6847126BA8A6295C4175205959B1C20D3 "点击放大")

**图19** 优化方案二：导入冷启动文件时全路径展开   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/feh49R_IRf-D_KEqRduXAQ/zh-cn_image_0000002194010672.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6913D49CA64A847D8F3F0A8F91C7A302742EC9EA4F8EBE3EA92FDD1B056E35 "点击放大")

优化前后的对比数据如下：

| 方案 | 阶段时长(毫秒) |
| --- | --- |
| 优化前 | 140.1 |
| 优化方案一（拆分HAR导出文件） | 62.9 |
| 优化方案二（导入冷启动文件时全路径展开） | 61.3 |

可见阶段的时长已减少。为减少应用冷启动时.ets文件的执行耗时，可以采取以下措施：拆分HAR包导出的Index.ets文件，或在导入冷启动文件时展开完整路径，从而提升应用冷启动速度。

**减少多个HAP/HSP对相同HAR的引用**

在应用开发的过程中，可以使用[HSP](../harmonyos-guides/in-app-hsp.md)或[HAR](../harmonyos-guides/har-package.md)的共享包方式，整合同类模块，实现多个模块或工程间共享ArkUI组件、资源等相关代码。同时，避免多个HAP/HSP引用相同HAR。详细信息请参见[多HAP/HSP引用相同HAR包的影响](bpta-modular-design.md#section9492615385)。

**优化加载HSP时间过长**

对于单窗口应用的APP工程，其仅包含一个Entry类型的HAP。如果划分的模块没有按需加载的需求，建议业务组件和公共组件采用HAR的打包方式。最终构建应用HAP包时，这些被依赖的HAR将被编译进HAP包中。HSP采用动态加载，在启动过程中会将依赖的HSP加载进来，增加额外的IO与运行耗时。在单HAP场景下，如果使用多模块的话。推荐使用多HAR，不推荐使用HSP。

以下为示例代码：

```typescript
import { add } from 'hsp1';
import { add2 } from 'hsp2';
import { add3 } from 'hsp3';
import { add4 } from 'hsp4';
import { add5 } from 'hsp5';
import { add6 } from 'hsp6';
import { add7 } from 'hsp7';
import { add8 } from 'hsp8';
import { add9 } from 'hsp9';
import { add10 } from 'hsp10';
import { add11 } from 'hsp11';
import { add12 } from 'hsp12';
import { add13 } from 'hsp13';
import { add14 } from 'hsp14';
import { add15 } from 'hsp15';
import { add16 } from 'hsp16';
import { add17 } from 'hsp17';
import { add18 } from 'hsp18';
import { add19 } from 'hsp19';
import { add20 } from 'hsp20';
```

下面使用Launch分析，对比HAP与20个HSP混合打包以及将20个HSP包设计成HAR包的启动性能。

**图20** HAP+20个HSP混合打包   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/mIgqXNbMS4SCR1VHjV7qBQ/zh-cn_image_0000002229451061.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4214BF6A9D790453ADB930F60262A12D5004D53FF59129AFA4B490C72C1A2FA "点击放大")

**图21** 将20个HSP包设计成HAR包   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/wRHiUImHRwaW42NvUFg-jg/zh-cn_image_0000002229450981.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B631109FBD681B5E2F16F9164FB600064E25E874EFF63072FB62CCA1D0D1BCCB "点击放大")

对比数据如下：

| 方案 | 阶段时长(微秒) |
| --- | --- |
| HAP+20个HSP混合打包 | 34643.7 |
| 将20个HSP包设计成HAR包 | 36.4 |

在单HAP场景下，如果需要使用多模块，建议使用多HAR，不建议使用HSP。

### 缩短AbilityStage生命周期阶段耗时

AbilityStage生命周期阶段执行相应的生命周期回调。

**避免在AbilityStage生命周期回调接口进行耗时操作**

在应用启动流程中，系统会执行AbilityStage的生命周期回调函数。不建议在这些回调函数中执行耗时操作，例如onCreate。建议将耗时操作通过异步任务延迟处理或放到其他线程执行。关于线程并发方案，可以参考[TaskPool和Worker的对比](../harmonyos-guides/taskpool-vs-worker.md)。在这些生命周期回调中，推荐仅执行必要的操作。关于AbilityStage，可以参考[AbilityStage组件管理器](../harmonyos-guides/abilitystage.md)，以下为示例代码：

```typescript
const LARGE_NUMBER: number = 100000000;
const DELAYED_TIME: number = 1000;

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  aboutToAppear(): void {
    console.log('aboutToAppear');
    this.computeTaskAsync();
  }

  // ...

  computeTask(): void {
    let count: number = 0;
    while (count < LARGE_NUMBER) {
      count++;
    }
  }

  // Asynchronous processing of operation tasks
  private computeTaskAsync(): void {
    setTimeout(() => { // SetTimeout is used here to realize asynchronous delayed operation.
      this.computeTask();
    }, DELAYED_TIME);
  }
}
```

使用Launch分析，对比优化前同步执行耗时操作和优化后异步执行耗时操作的启动性能。分析范围从Process Creating到First Frame - Render Phase，优化前后的启动耗时如下图所示。

**图22** 优化前同步执行操作（computeTask），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/p23ZATA8QU68zW7sgh6eKA/zh-cn_image_0000002229336541.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0505E8FADB0CBB6900D97F8101D028992C3F4EC759D9B83B62C46EAAC31601B)

**图23** 优化后异步执行操作（computeTaskAsync），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/5hcKlMnmR7aNAjSrZE2O1g/zh-cn_image_0000002229450973.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=95ABF9FB37C3B760FB972CE053F80B1AE3B72BC28C675CE1A086F15415045017)

使用异步后，应用冷启动时间从2.2秒减少到220.9毫秒，速度提升显著。

### 缩短Ability生命周期阶段耗时

Ability生命周期阶段执行相应的生命周期回调。

**避免在Ability生命周期回调接口进行耗时操作**

在应用启动流程中，系统会执行Ability的生命周期回调函数。因此，不建议在这些回调函数中执行耗时操作，建议通过异步任务延迟处理或者放到其他线程执行。线程并发方案可以参考[TaskPool和Worker的对比](../harmonyos-guides/taskpool-vs-worker.md)。

在这些生命周期回调里，推荐开发者只做必要的操作，下面以UIAbility为例进行说明。比如在生命周期回调函数onCreate、onWindowStageCreate、onForeground等中执行耗时操作都会导致启动缓慢问题，关于UIAbility组件生命周期的详细说明，参见[UIAbility组件生命周期](../harmonyos-guides/uiability-lifecycle.md)。

**图24** UIAbility生命周期状态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/mL_MXlf2RVCsu1DkX762EQ/zh-cn_image_0000002454294977.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=43B3FA5E039E5B0E608C66972881703B42AC263FB879EDB288DFF426918A6B2C "点击放大")

下面示例代码在UIAbility的回调函数onCreate()中分别执行了同步和异步操作：

```typescript
import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI'

const LARGE_NUMBER: number = 100000000;
const DELAYED_TIME: number = 1000;

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Time-consuming operation
    // this.computeTask();
    this.computeTaskAsync(); // Asynchronous tasks
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index', (err, data) => {
      if (err.code) {
        console.error('Failed to load the content. Cause: ' + JSON.stringify(err) ?? '');
        return;
      }
      console.info('Succeeded in loading the content. Data: ' + JSON.stringify(data) ?? '');
    });

    // Time-consuming operation
    // this.computeTask();
    // this.computeTaskAsync(); // Asynchronous mission
  }

  onForeground(): void {
    // Time-consuming operation
    // this.computeTask();
    // this.computeTaskAsync(); // Asynchronous mission
  }

  private computeTask(): void {
    let count: number = 0;
    while (count < LARGE_NUMBER) {
      count++;
    }
  }

  private computeTaskAsync(): void {
    setTimeout(() => { // SetTimeout is used here to achieve asynchronous delayed operation.
      this.computeTask();
    }, DELAYED_TIME);
  }
}
```

下面使用Launch分析，对比优化前同步执行耗时操作和优化后异步执行耗时操作的启动性能。分析从Process Creating阶段开始，到First Frame - Render Phase阶段结束。优化前后的启动耗时如下图所示。

**图25** 优化前同步执行操作（computeTask），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/YTXC4US_TLioavICYfYSgw/zh-cn_image_0000002193851092.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AA2D150FE3C180A879915E1158B25AFD4AD2910C7B7C21DEF38E3B4DA89F874)

**图26** 优化后异步执行操作（computeTaskAsync），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/uxs-PqezTN27XLeBd7pOQw/zh-cn_image_0000002194010748.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=C99D09B6AF92E259A5F63A397A795E9D0272EC82EB232F08B0E77FDCDF055F38)

使用延时异步后，应用冷启动时间显著提升，耗时从2.1秒减少到220毫秒。

### 缩短加载绘制首页阶段耗时

首页加载绘制阶段主要包含加载首页内容、测量布局、刷新组件和绘制。处理页面生命周期时，避免耗时操作，优先创建首页需要显示的组件，使用if分支语句隐藏不需要显示的组件，减少创建过程的耗时。耗时操作建议通过异步任务或放到其他线程执行，线程并发方案可参考[TaskPool和Worker的对比](../harmonyos-guides/taskpool-vs-worker.md)。

**自定义组件生命周期回调接口里避免耗时操作**

自定义组件的生命周期变更会调用相应的回调函数，aboutToAppear()函数会在创建自定义组件实例后，页面绘制之前执行，而onPageShow则是在页面进入前台的时候显示，因此避免在这两个回调函数中执行该耗时操作，不阻塞页面绘制。关于自定义组件生命周期的详细说明，参见[自定义组件生命周期](../harmonyos-guides/arkts-page-custom-components-lifecycle.md)。

**图27** 被@Entry装饰的组件（页面）生命周期

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/ITU_8eySRPiZ_NuOBL85MQ/zh-cn_image_0000002420776488.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FE4FD09117B530CD696C48D32E80371DDF11D925A90EEAC55D69602C382CD6 "点击放大")

在Page的回调函数aboutToAppear()中分别执行同步和异步操作的示例代码如下：

```typescript
const LARGE_NUMBER: number = 100000000;
const DELAYED_TIME: number = 1000;

@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  aboutToAppear(): void {
    // Time-consuming operation
    // this.computeTask();
    this.computeTaskAsync(); // Asynchronous tasks
  }

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
    }
    .height('100%')
  }

  private computeTask(): void {
    let count: number = 0;
    while (count < LARGE_NUMBER) {
      count++;
    }
  }

  // Asynchronous processing of computing tasks
  private computeTaskAsync(): void {
    setTimeout(() => { // SetTimeout is used here to achieve asynchronous delayed operation.
      this.computeTask();
    }, DELAYED_TIME);
  }
}
```

下面使用Launch分析，对优化前同步执行耗时操作及优化后异步执行耗时操作的启动性能进行对比分析。分析阶段的起点Process Creating，阶段终点为First Frame - Render Phase。

如下图所示，优化前后的启动耗时对比：

**图28** 优化前同步执行操作（computeTask），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/CfdgUNHHTBWiZwDuugpZIQ/zh-cn_image_0000002229336521.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E32C77B1A8E92647D2DEEFEEC8CC1DBBDD761F0EFEE3DF74391794BA88341CC7)

**图29** 优化后异步执行操作（computeTaskAsync），应用冷启动耗时   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/o64AKMwOQAKj0TuiHlRqsg/zh-cn_image_0000002229336501.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2D5A182D29F362A05A0BC352A589D233EB64F61AEE0E80F820550B194610A0 "点击放大")

使用异步处理后，应用冷启动时间显著提升，耗时从2.4秒减少到238.3毫秒。

**使用本地存储加载首页数据**

在应用启动流程中，大部分应用的首页数据信息需要等待网络请求返回的数据解析结果，因此可以将首页数据通过应用数据持久化的方式进行本地存储，再次冷启动时优先展示已存储数据，网络请求后再次刷新首页数据。

**图30** 使用本地存储首页数据流程图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/BMKQyB1JSV2DbOUK5gMXDw/zh-cn_image_0000002420776904.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=99AC234F23A11B54C4EAE5133B07A5AC3969D1E17CA0B0CEF474301AE0B9F4B5 "点击放大")

使用本地**存储**优先展示，可减少首帧展示延迟，缩短用户可见白屏时间，提升冷启动体验。

**说明** 

应用需根据自身对于数据的时效性要求，来决定是否使用**本地存储**数据。例如时效性要求为一天时，一天前保存的数据就不适合进行展示，需从网络获取新数据进行展示，并更新本地存储数据。

【场景示例】

应用首页需展示从网站获取的图片信息。在aboutToAppear()中发起网络请求，数据返回并解析后展示在首页。图片信息存储在本地应用沙箱内。再次冷启动时，首先从沙箱获取图片信息，若存在则解析并展示。网络请求返回时，更新图片信息。

以下为关键示例代码：

```screen
import { http } from '@kit.NetworkKit';
import { image } from '@kit.ImageKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { abilityAccessCtrl, common, Permissions } from '@kit.AbilityKit';
import { fileIo } from '@kit.CoreFileKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const PERMISSIONS: Array<Permissions> = [
  'ohos.permission.READ_MEDIA',
  'ohos.permission.WRITE_MEDIA'
];
AppStorage.link('net_picture');
PersistentStorage.persistProp('net_picture', '');

@Entry
@Component
struct Index {
  @State image: PixelMap | undefined = undefined;
  @State imageBuffer: ArrayBuffer | undefined = undefined; // Picture ArrayBuffer

  /**
   * Download picture resources from the Internet through the http request method
   */
  async getPicture(): Promise<void> {
    http.createHttp()
      .request('https://www.example1.com/POST?e=f&g=h',
        (error: BusinessError, data: http.HttpResponse) => {
          if (error) {
            return;
          }
          // Determine whether the resources obtained by the network are of the ArrayBuffer type.
          if (data.result instanceof ArrayBuffer) {
            this.imageBuffer = data.result as ArrayBuffer;
          }
          this.transcodePixelMap(data);
        }
      )
  }

  /**
   * Use createPixelMap to replace pictures of ArrayBuffer type with PixelMap type
   * @param data：Resources obtained from the network
   */
  transcodePixelMap(data: http.HttpResponse): void {
    if (http.ResponseCode.OK === data.responseCode) {
      const imageData: ArrayBuffer = data.result as ArrayBuffer;
      // Create a picture source instance through ArrayBuffer
      const imageSource: image.ImageSource = image.createImageSource(imageData);
      const options: image.InitializationOptions = {
        'alphaType': 0, // Transparency
        'editable': false, // Is it editable?
        'pixelFormat': 3, // Pixel format
        'scaleMode': 1, // Abbreviation
        'size': { height: 100, width: 100 }
      }; // Create the size of the picture

      // Create PixelMap through attributes
      imageSource.createPixelMap(options).then((pixelMap: PixelMap) => {
        this.image = pixelMap;
        setTimeout(() => {
          if (this.imageBuffer !== undefined) {
            this.saveImage(this.imageBuffer);
          }
        }, 0)
      }).catch((error: BusinessError) => {
        hilog.error(0x0000, 'ScenariosExample.ets',
          `transcodePixelMap createPixelMap error,error code:${error.code},error msg: ${error.message}`);
      });
    }
  }

  async saveImage(buffer: ArrayBuffer | string): Promise<void> {
    try {
      const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
      const filePath: string = context.cacheDir + '/test.jpg';
      AppStorage.set('net_picture', filePath);
      const file: fileIo.File = await fileIo.open(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
      await fileIo.write(file.fd, buffer);
      await fileIo.close(file.fd);
    } catch (err) {
      let error = err as BusinessError;
      hilog.error(0x0000, 'ScenariosExample.ets', `onAddForm err code: ${error.code}, message: ${error.message}`);
    }
  }

  async useCachePic(): Promise<void> {
    if (AppStorage.get('net_picture') !== '') {
      // Get the ArrayBuffer of the picture
      const imageSource: image.ImageSource = image.createImageSource(AppStorage.get('net_picture'));
      const options: image.InitializationOptions = {
        'alphaType': 0, // transparency
        'editable': false, // Is it editable?
        'pixelFormat': 3, // pixel format
        'scaleMode': 1, // Abbreviated value
        'size': { height: 100, width: 100 }
      };
      imageSource.createPixelMap(options).then((pixelMap: PixelMap) => {
        this.image = pixelMap;
      }).catch((error: BusinessError) => {
        hilog.error(0x0000, 'ScenariosExample.ets',
          `useCachePic createPixelMap error,err code: ${error.code}, message: ${error.message}`);
      });
    }
  }

  async aboutToAppear(): Promise<void> {
    const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
    await atManager.requestPermissionsFromUser(context, PERMISSIONS);
    this.useCachePic(); // Get data from local storage
    this.getPicture(); // Obtain data from the network side
  }

  build() {
    Column() {
      Image(this.image)
        .objectFit(ImageFit.Contain)
        .width('50%')
        .height('50%')
    }
  }
}
```

下面对比优化前后的启动性能。分析阶段从启动Ability开始，到首次解析Pixelmap后的第一个vsync结束。

**图31** 优化前未使用本地存储数据   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/kXA6i4UUQzuv7uRvPVkjMQ/zh-cn_image_0000002229336461.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6140C3F691A5C430725EED865E4F8D86C4B28D5CE2840E87AA1945228A7A51F "点击放大")

**图32** 优化后使用本地存储数据   
 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/ppm5_8m0TRGkx9l8AWYnIQ/zh-cn_image_0000002194010688.png?HW-CC-KV=V1&HW-CC-Date=20261201T092707Z&HW-CC-Expire=31536000000&HW-CC-Sign=21F21F8A1248C1897192413687F908B299BC630FC1F2D97D86CC15649B28DFB3 "点击放大")

对比数据如下：

| 方案 | 阶段时长(毫秒) |
| --- | --- |
| （优化前）未使用本地存储 | 641.8 |
| （优化后）使用本地存储 | 68.9 |

使用本地存储后，应用冷启动时从Ability启动到图片显示的阶段耗时明显减少。

**优化首页显示速度**

启动过程从用户点击应用入口到首页数据显示在屏幕上，这是对用户点击事件响应的过程。开发者可以通过UI优化、并发优化、代码逻辑优化及IPC通信优化等方法来提升首页的响应速度，具体可参考：[点击响应时延分析](bpta-click-to-click-response-optimization.md)。

## 总结

本文介绍了应用冷启动的流程，如何识别和分析冷启动缓慢问题，以及针对冷启动各阶段的注意事项和优化方法。

* 非冷启动所需的服务或模块可以延迟加载。
* 将网络请求提前至AbilityStage/UIAbility的onCreate()生命周期回调函数中，提前首刷或二刷时间，减少用户等待时间。
* 建议将启动页图标startWindowIcon的分辨率设置为不超过256px\*256px。
* 在AbilityStage、UIAbility和自定义组件的生命周期回调函数中，不建议直接执行复杂的计算任务、同步文件读写等耗时任务。建议通过异步任务或在其他线程中处理。
* 按需导入模块，移除初始化阶段不必要的模块导入，动态加载耗时的模块。
* 减少使用嵌套的export \*全量导出和import \*全量引用。
* 拆分HAR包导出文件或导入冷启动相关文件时，使用全路径，减少应用冷启动的.ets文件执行耗时。
* 避免多个HAP/HSP对相同HAR的引用。
* 在单HAP场景下，建议模块使用多HAR，而不推荐使用HSP。
* 建议通过使用合理的布局结构和懒加载等UI优化方法来减少首帧绘制时间。
* 建议使用本地存储首页数据，以减少首帧展示完成的时延，并减少用户可见的白屏或白块时间。

希望通过本文的学习，开发者可以了解和识别应用启动耗时的问题，有助于开发者提升应用冷启动速度，提升用户体验。
