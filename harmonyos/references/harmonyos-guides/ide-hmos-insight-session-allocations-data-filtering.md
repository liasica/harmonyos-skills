---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础内存分析：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:07+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:abdf2ddc127c537f918fc7bad9fa733067d0bb75f63f9c3e4e2ef1b654c0cc91
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation**泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/RrRLZLTiS-WcycWCpFe-Ig/zh-cn_image_0000002827031257.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D88F5073689B0DF0CAA8B86C81760362CCCBCFEF1616DAE38DD85AC708BF6AC "单击放大")

## 通过统计方式筛选

在**Native Allocation**泳道的**Statistics**页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/JNSTg8lAQHuSq83vx1ntyQ/zh-cn_image_0000002798591364.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC3B6530FC0D8D9CF277F5FF6007356C0E3F9E6C3071ACE9A8BBA0D763D91596 "单击放大")

## 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/8yS1T6f8QTq12vaUZJJQgg/zh-cn_image_0000002798751284.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=054A9BFB993609E7A6440E9FC77E91A5E56DBAEDC6DF1CC58B20BA41F41CB4BC)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/vnlgoSFTTgGIWIrOPhxYXw/zh-cn_image_0000002827191209.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=F146230A34F5ECECDDB332311798D721F0F34F4380238B9E821608843CDCF96B "单击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees**和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QHIp4tQqRFWYpFoC6-GNug/zh-cn_image_0000002827031261.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=406386BCEFD154479E70F28A2CDD8347424BA784D39B65D9DE9CE5BE7F11F4F8 "单击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/LC_MUjawT2WYfU7qBuGFvw/zh-cn_image_0000002798751282.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=679955A322E3E55D0C757114A741CD441E01498F830DFE95C9AB39822A51A8B6 "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/ch7kKz7xRhiLGzqduMf1_w/zh-cn_image_0000002798591366.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=A960CBFC364ED381E60A666CA4E5F81020881724F3CB4324EE78639751B9EBDD "单击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/zxKCjp6oSY6Dy2yeONgz0Q/zh-cn_image_0000002798591368.png?HW-CC-KV=V1&HW-CC-Date=20261210T084807Z&HW-CC-Expire=31536000000&HW-CC-Sign=742A49DF2D03F99AB921EB13FCF294A3EDD84A560C11B067F2044C419B9971E0 "单击放大")
