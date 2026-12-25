---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-analyze-memory-usage
title: 使用DevTools进行网页内存分析
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM性能调试指导 > 使用DevTools进行网页内存分析
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:54+08:00
doc_updated_at: 2026-08-14
content_hash: sha256:9d2db6c2f5aca84fa4d267d28a3185599e70fd7c5d979faba8c8ea14a88f2e16
---

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/YkgHBtB3QEqjd5-FxQCymQ/zh-cn_image_0000002840626395.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D0340E2E4122DD969C814F54D976274B78F7D32B95DCB282256821DEE515E0)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Uy9WepuJS5KCiKonJQYuGg/zh-cn_image_0000002812586540.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8455701C5F64B7C127C773FFD42808065BD93CFD6195F65F38F9A5B87D8AA33)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/XBBE31FXQdW6xyuESGHX5g/zh-cn_image_0000002812746546.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F80DA0634A3FE97A5D3CC9DD9D7ABE821BFE18367BF2B89F029A5A06BB39CD5)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择“在快照2和快照3之间分配的对象”，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/qbzm2SNyRmSfU90Ozt99JA/zh-cn_image_0000002840746387.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2B8AFA2946AE19DFE6EC418A7A92E9DA2972814FF3496F506FB5044409B96A4)

### 比较(Comparison)

在比较(Comparison)中可以将当前快照与另一个快照比较，跟踪对象属性和内存占用的变化。其中：

* 构造函数：对象的构造器。
* 新对象数(New)：该对象构造器下有多少新的对象被创建。
* 已销毁(Deleted)：该对象构造器下有多少新对象被销毁。
* 增量(Delta)：新对象与被删除对象的差值。
* 分配大小(Alloc Size)：两份快照间分配的内存大小。
* 已释放大小(Freed Size)：两份快照间释放的内存大小。
* 大小增量(Size Delta)：分配大小和已释放大小的差值。

可以根据比较界面不同快照间的差异分析内存问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/2kzjlXSXSN-endpDGlKv9g/zh-cn_image_0000002840626397.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=A66A06267161D56195D5426E04ED686D0058AB30B9BC8F965328198C78FB8208)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/0gS5XgQWRV2_UZ7uRaoB6w/zh-cn_image_0000002812586542.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B565D3E052B43B9510141CA532BB8C29CE0B918CD13B1946F1CA939D06D8AC1)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/wolPmJrwRGuOgZPyQb3aYw/zh-cn_image_0000002812746548.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=9586D0841B39D716212301F9D834D2922502579869CCAFEBA83929A05ADEDBB0)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/eFwPKXU9RzK9vF_6v6H4zw/zh-cn_image_0000002840746389.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D517E5D4095F93D1B8583A0483DE8FF73A4D11B232D17F9D512EE56261BB175)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/Vy2AeZniQZOE5fSqjK73LQ/zh-cn_image_0000002840626399.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3D43CF82633C284D1384A2B196D840892E73336DF1CB3C315728F3382D2EC38)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/DTY_j1ErQ06oFuetFnVKCg/zh-cn_image_0000002812586544.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=B82C7E3D567B32C90D9C576C9B92E543B7072BA6BF8EFA47EC229C3B56C90561)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/VgL_N3jEQDSrkEKBHyhOXw/zh-cn_image_0000002812746550.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=51584FDA39DD9814DB60BEC27EE2DA2812983C478BCD01B8CBA4E88B8F2DDB77)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/49J612r7TUmTRCpsHVDMQw/zh-cn_image_0000002840746391.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A5F1D561DF3661F1D7823E5AE9FE3B8432044FD98CA04B71E386C12A40B532C)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择“时间轴上的分配情况”选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ZodCV-2bT9eK04LLHkt4ig/zh-cn_image_0000002840626401.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=277B96FDBC200ED92223ED38EBDF97AF611F571BBD2D4005E154D4B164A2F512)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/j2bY0KspTZW9G28OkZNZ9Q/zh-cn_image_0000002812586546.png?HW-CC-KV=V1&HW-CC-Date=20261225T000054Z&HW-CC-Expire=31536000000&HW-CC-Sign=52E3F3E61F71EFB17135713F33267C46699F536DE552567032C2A594063AB5BD)
