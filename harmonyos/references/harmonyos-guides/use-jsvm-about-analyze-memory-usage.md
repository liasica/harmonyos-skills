---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-analyze-memory-usage
title: 使用DevTools进行网页内存分析
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM性能调试指导 > 使用DevTools进行网页内存分析
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:21+08:00
doc_updated_at: 2026-08-14
content_hash: sha256:80e0fd16133929d9f594cbb0156ce57aee9c186e3fec7c6f37f4c5cb05489888
---

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/LWGIorjWSw2U52TwRPf5wA/zh-cn_image_0000002815739492.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=C84D8376EF2C6679CED4F49704AC0EB63E34EE66EEB2E9CA871680905DBFDB0E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/VQeQTbJ1RYq1vsSQ-z3viw/zh-cn_image_0000002815579522.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=233F13CA234905E02897681E3C9FB677DCBC45B3283EF4E057D8DBDA650F7C4C)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/Y_9zQHpoSdGAm-rw4x-mgA/zh-cn_image_0000002843859265.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6BD3634BA7E143629960649CAB432EF98E9CEED7FB320608CB033DA8CD1A27C)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择“在快照2和快照3之间分配的对象”，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/1xSNiF9NQnWcQgYPESTlwg/zh-cn_image_0000002843779285.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C4110EFC64E0CFD2920141BAFDC2A42F41713CD128689A0CF9264B2BB849CF3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/4cNL_j2aT9-MWZGRbem6nA/zh-cn_image_0000002815739494.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB3DEF7789757CE8DE6FCD4734BE41E0EAB38BAD1A7F474DA642A235280030A)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Ne5mYBKFQv-wFj2zA6Clmg/zh-cn_image_0000002815579524.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E2237C637CD52A62CD197147F36EBD13387E1B1718E7A7E998B9830B9BB911)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/tUWOk1jjQSuXoZWi97QGLg/zh-cn_image_0000002843859267.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8647E5A7E595D4F5BBE067F68D0F7CBAC598F6CB0C100849FD02BA677614273)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/imMDqswAQIGcslRTc7455g/zh-cn_image_0000002843779287.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D707FCF048B29B008973BA23FD3E0DCB8E1071A6332AF486FBD999127D159A7)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/BNxqOoSmT-OjYAZukgHgkQ/zh-cn_image_0000002815739496.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=F304166BBACFDA008866527CE22F6E3535DF4785517D2BE818145DD2CD7A4072)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/DpKccTARRJ2A6j41B_IGNw/zh-cn_image_0000002815579526.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D0BA572F731DEB2360B2E53DF6F4696E8B2A99288E9C2B356BB4662E466FAB3)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/bUkHEoxZRjyrLkl2u3QQfw/zh-cn_image_0000002843859269.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA33216BDE421E96A3B11DE627D34D913BD2686BB18BA762EE85192BDCE6800D)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Jsqdfb_3SbadXjBlheyqGQ/zh-cn_image_0000002843779289.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F02DCAEA855990F8A6D84330FDB7415093EF3BAA5F4BEBA822724FEA5DF6939)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择“时间轴上的分配情况”选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/7XjEh3AwQ9mm8cOIB87KoA/zh-cn_image_0000002815739498.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABA752C4D2521D48846F480F0A46CE8E6181F160B7FE5A986760C2D79FA1E40D)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/0c8qm-ocS0e2EtyqCvVSUg/zh-cn_image_0000002815579528.png?HW-CC-KV=V1&HW-CC-Date=20261226T232921Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C56CC60EBE53E746CA2D14FBBA21F59DB43F7C50FD21FF59F021EB62F2C70DE)
