---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础内存分析：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:06+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c700d1b0ece81537da530ca922dea0976b88c961ce5cbfc690f4317510d95eeb
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation**泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/fPgNzs69S_y59sK4l3urnQ/zh-cn_image_0000002827031257.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D107B310F871D834A3F3BBA3719F6CE26B1CF5D4B06CFDA50FB53026F42039D4 "单击放大")

## 通过统计方式筛选

在**Native Allocation**泳道的**Statistics**页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/88nW6gczRGyc7XNGC8FQLg/zh-cn_image_0000002798591364.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=267C300BFB2EA836CAD7CC5A7C48B360EF002BA273EE4535AC183F636E21F995 "单击放大")

## 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/tNh687i4QAqaqB_azdmiZw/zh-cn_image_0000002798751284.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1669E68594077F714727426598102790FC76B6BF43375F61DB88F9BF19628650)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/YofiwdPaQfqMWBfd313VWg/zh-cn_image_0000002827191209.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE1865B1DB877FA79D1782AFC7945333D6AE9381EEAE63B844CD791D0B8C747 "单击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees**和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/hION9aMOQWury5_zjTf14w/zh-cn_image_0000002827031261.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C150E9EAF89A79F8B1713F764A0F675F4DBCD998CA86C4611A2D1C205FBE8406 "单击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/1gn-rmLbSd2xZfX9v17zrA/zh-cn_image_0000002798751282.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=282BC5152D844744BFD016B20B00AFA2E8AF23490D0DAE0ED833E8E3D033A164 "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/C7XdNfGQT4mXb_s7O5dxxA/zh-cn_image_0000002798591366.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AE021551B9688524CC8B73AF97727942043EEFA0B9AAF704C984222363A8DC3 "单击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/7-dssdunQwqA6p_wvrGF9A/zh-cn_image_0000002798591368.png?HW-CC-KV=V1&HW-CC-Date=20261215T145906Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E39DDF8B19AADB725A62A9262305F673790C60A57D3F4195957D792D5DD003 "单击放大")
