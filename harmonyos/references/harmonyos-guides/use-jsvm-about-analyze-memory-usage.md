---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-analyze-memory-usage
title: 使用DevTools进行网页内存分析
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM性能调试指导 > 使用DevTools进行网页内存分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:34+08:00
doc_updated_at: 2026-08-14
content_hash: sha256:f572104355658766ae9df641accd2da0f40939034c99213def818070d5d76fcf
---

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/9WJv9-NLQWyPBxge6mYkww/zh-cn_image_0000002834386617.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0DDDCB865A683F427A1CB666533136AEED2A9487DC8638854136EDF5FBC7AD)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/eh1KWG0ZR7KPB926Ymb_WQ/zh-cn_image_0000002805986928.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B48F92BF654A055E2331274EC230252812DB6FC45BF2E895FA4E6EAAE767DD0)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/rdxEdAfZS0aNgqhhKOcOfg/zh-cn_image_0000002834466611.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB52A270E74020664F12F7055A55AC138303C0DBAC95275ED2CAC5A1F8C2527E)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择“在快照2和快照3之间分配的对象”，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/pL2sfqzET-qEfU3F0ebFUw/zh-cn_image_0000002806146858.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C39526CFA3891D6C39A8656D4419733A8F83367087F9ECA93F724B1823A93620)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/h36O-O4pTyayBD5REHmvmg/zh-cn_image_0000002834386619.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=74ED4CA07B55CB94C0DFA461264260F291150E78F94CAE8BF18B0315FCF0BC0A)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/hrtSjwmJQXWsRmxvW2UIYg/zh-cn_image_0000002805986930.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=82D6A92AB1DE831CCAD7E7B959F865D709F35375EDC9E9E95CF53469669CC91B)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/6Ke9OgMUR-2GtAFVQ7kafA/zh-cn_image_0000002834466613.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DE03F3C00B510754B6CB0D109B5294A888B006741174623ECCC23384FDFD142)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/HL4eQpqCR7OIIXB8k2MVfw/zh-cn_image_0000002806146860.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04483CE28A2FC14801B71AAAAEF6ABE432753943106F3E47F96BAD22F5F1C1F)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/2CFzbWYmS3-zt1sXUndwpQ/zh-cn_image_0000002834386621.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5255FB0A7B0A73D3FE4910223C3DDCE28D31788192D0685D8F72F619A07A3F7)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/xgm3fo5OTkaP_xMnvRFcvA/zh-cn_image_0000002805986932.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B0945937094B111D3BD5DAEC603A9398B2989080EE5029A506FBFA37945037)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/FipSNoMeQfe5fyh3Sa4rOw/zh-cn_image_0000002834466615.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FABFEF2D58A33B7CE94B1255A0FE06D9C1438FD9319B813A080EED0BE004DACC)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Wof3y-w2R2q42eEesNnxTw/zh-cn_image_0000002806146862.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22B0711EDF4191F904E43EC9173413AB6644F108159B61225EFAE60E5BA416B)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择“时间轴上的分配情况”选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/XR1Ie051Tau-aKMoWs2DMA/zh-cn_image_0000002834386623.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=940498E58935868D37D6C880694CE14DEC249F7F1E2100BB3249C7EB0B447906)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/aFnHCFAGQNmUjcXPvhz3qA/zh-cn_image_0000002805986934.png?HW-CC-KV=V1&HW-CC-Date=20261215T145834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D0EAD56EC28B009A0E163D8170B16A6131A8D3F06E67BCEA2313BC590769CAE)
