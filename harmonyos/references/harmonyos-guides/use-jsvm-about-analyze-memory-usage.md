---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-analyze-memory-usage
title: 使用DevTools进行网页内存分析
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM性能调试指导 > 使用DevTools进行网页内存分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:03+08:00
doc_updated_at: 2026-08-14
content_hash: sha256:bc06142a7715f4b3fc57c08542a7a401e0bda0c17df484aa21e04b0fc36eb619
---

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/7E4sZTUaSSygL8nFGdoTFQ/zh-cn_image_0000002826633107.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=546667443DDB3DED832790D24B4C48C5C1FD600DE6AEB1D999127F3441E44943)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/B-nC1oF_SkyZN6vYjz6Y-g/zh-cn_image_0000002826513167.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A72B6E9DE41D044C284C55A56F950DA041A1F405A9B1A5721BD11FFA59BD7EF)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/WVl0mmktRP-0aVP8nIIvZg/zh-cn_image_0000002798153166.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B9656666AFAD899DCE82E9A0CAFBD760D2B8DBCD5F2CA683A6479E12C9522DF)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择“在快照2和快照3之间分配的对象”，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/8w8VORLLTP-uP8dfOpbrQg/zh-cn_image_0000002797993238.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2940D904BC49AF91B8FA903AC7880AD770EF477DD0159FC105C9512430ACCA7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/34mmgGbnQMa8_7ybOQN12w/zh-cn_image_0000002826633109.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4A9935A91952387C847842992D46314477F633D57A451C4E1045040734862AC)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/TmYXOueeSuyUkDGxs2CGPA/zh-cn_image_0000002826513169.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C4711DA8990AD8D116BBD35C0CAEA6B4A9357F4D44DA19E01DE8E1D0097DB7)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-lCBa-n-Sie-1idxYCSUng/zh-cn_image_0000002798153168.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2C858B21B44AA66B5A9F180BAFD76CCE09ED280C9B0A47D77DD9C419209ADA3)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/FpeIHn2YRyq42ArpvLbJtQ/zh-cn_image_0000002797993240.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DA568995157BCC66C6F8C4ECF9B8A2AD86CE6DA7C09679873D461F74DF7A3D3)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/FmtHhiFpTiy-xj-_QIaYvw/zh-cn_image_0000002826633111.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4FBF97D14277EB8EA1146FE43DEFD2C2BF2EA835E8C7CBF037D4EAA00FA9A19)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/R4IhDQ5uRi29ISTsLeaKQA/zh-cn_image_0000002826513171.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=82ED77980B2FD1D2A5E362B5630A04A3245296EA05BD77987CCBE6CACC3134FC)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/GYKO87xxSnCn4YJiwy1WFg/zh-cn_image_0000002798153170.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=095DED1D4244FF7C7DA2778C38A6EB9777754D08D7318319EB6A1BEF9555B8E3)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Rtx0_QQASB6lnB55TZHPoQ/zh-cn_image_0000002797993242.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9CC8C521457B29AC1D5ACEEA4F5799BBC1C8A298E1F7BEDF9515AEDB32DFBD2)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择“时间轴上的分配情况”选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/M5AQJDNjRqCeO6MIISuyRg/zh-cn_image_0000002826633113.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC9C3862A7843ADAC0CA0F2E685EA372A496A6372952EFAC5241A174FC954F6)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/IyGHNYCjR6qHzqwsTyz2Aw/zh-cn_image_0000002826513173.png?HW-CC-KV=V1&HW-CC-Date=20261201T092103Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA38458D870922683439732B564E13D242EAF193B39EC7473566F39EAE185C6)
