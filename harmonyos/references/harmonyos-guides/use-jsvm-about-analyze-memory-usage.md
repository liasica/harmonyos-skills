---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/use-jsvm-about-analyze-memory-usage
title: 使用DevTools进行网页内存分析
breadcrumb: 指南 > NDK开发 > 代码开发 > 使用JSVM-API实现JS与C/C++语言交互 > JSVM性能调试指导 > 使用DevTools进行网页内存分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:06+08:00
doc_updated_at: 2026-08-14
content_hash: sha256:ec46558c30571c66adb1ecf6cfb32b727c291eb8ce4b45bbea6f8231750f336d
---

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/5iStglhKQ1278QNFvhvApQ/zh-cn_image_0000002829708509.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4B3B830BD00E170DE912ECC9FE55180BA030C2956497F03DC352C96C7D9BECE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/kXUok0dIQm2NHfkHUTKrrA/zh-cn_image_0000002829748453.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0AA6815C915C51D75A4A3C237DF5ED5C9B5F35AF1A17565720DDB1BDC86DF3C)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/qt8aaaONSbiuz3W9-875Iw/zh-cn_image_0000002801308598.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D868D923E47FBCA2E441297A538559DA6024EBD8B695F2A2123C03A14AF3A11)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择“在快照2和快照3之间分配的对象”，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/lfLX5agtTZCAwKm0RJKpjQ/zh-cn_image_0000002801148656.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=128267CB62F905E96871892F27246F93FCE06FAE6780A702BEC83B44E7F78553)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/qmFJ_yFLTmuaGQ3ImONw8w/zh-cn_image_0000002829708511.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB051866D938509C4E1B414045453D072E3CB150D6307097C39B8E3C8EB8FA70)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/9FVN0lELQEufCUV3yvrWew/zh-cn_image_0000002829748455.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D9CCE91B279C4F3FC930E322CEEC28557151613E8DFBE2A8BDDEA854460A8CE)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/o4O6VPuaSbuM4pWmhWb3ew/zh-cn_image_0000002801308600.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2333AF562FA0B1427EAED2FB135FBB5BF476E7FC7A8CA758E130ECEFD3D430E)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/QsyljX7DTliWnqbUt4BZcA/zh-cn_image_0000002801148658.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=42C1F0494598D388A5E51DF29FEF10F1A83FC2658B8ED56F8E7347834661AE5B)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/wK4W_S_aQICzUGWTZhDj6A/zh-cn_image_0000002829708513.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=53E605FDA15A641A81CFBC719DC17D4D0D03F3F52176D4A069B51196BAE1CE98)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/0A-mIQhbT0KuPy6JvU75DA/zh-cn_image_0000002829748457.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D7CEBB63D17FD8B0372B1C06196B44B774231AF887E0F671B18762A9E41074B)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/tKMSlpUcRwWziXhfa7BFxg/zh-cn_image_0000002801308602.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F8FBFE868702BA7FF0FA1E4C7BEF50BDF915D9FA8A7A9DB5FDEA3D1F9AD5D7B)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/7p1Y_nmZTGuEnd7Gqwm0dA/zh-cn_image_0000002801148660.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E42DF1DA6510FA9459AC16661D7711B71972EC91633E9E074454676AA6456B1)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择“时间轴上的分配情况”选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/O7hEP9AsRcicvkJsPwahyg/zh-cn_image_0000002829708515.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C30D0C4290EDBD3F3C44D69BF314D6F2441F14E859D3FCA44ECCA5166EBA3F4C)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/-3rc6MY_SgOaQymWSAqtgw/zh-cn_image_0000002829748459.png?HW-CC-KV=V1&HW-CC-Date=20261209T043905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F0BC1C408C36EB09D586419873397961F89EDAF49770AFDE5E423E301E97D13)
