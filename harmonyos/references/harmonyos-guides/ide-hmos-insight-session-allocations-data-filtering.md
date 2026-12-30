---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础内存分析：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:54+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:83dc8111912d47e2a4b402f2ae9ce870733a27fbe7a78c4cc41256b2bf8abf73
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation**泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/fsb10A5ATuWLf9gwfLX0Mw/zh-cn_image_0000002838367103.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AB5CD29DF73F0DDEAA7CC9689BB6A41F2F27A648A3D360573F439389E205DB8 "单击放大")

## 通过统计方式筛选

在**Native Allocation**泳道的**Statistics**页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/0dsJ6ylRRQ2EVnVWiSJ9TQ/zh-cn_image_0000002810327164.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=875F0FEB20722FA8D5693E807844FA1C38B2D4D3FF5E55F36E51EC5B310B45B3 "单击放大")

## 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/d9JAbDHWRGeRo840AbMN0Q/zh-cn_image_0000002810167184.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD940A9A7C6D536827A8B9006AFF33EE47598FB84993341FF48FAF620555306E)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ER31X5QeRUK61hOvP5z1wQ/zh-cn_image_0000002810327168.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0E55A689A60B21C68E305D2C19765A2B8D7E792F5431F15F1849E2962B348E "单击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees**和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/qdOsnlFRQIWWRt4qDiU_Vg/zh-cn_image_0000002810167180.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=45E7CD26AF7CF761A451465CC31D893C9F2670674F9400879111671B96556234 "单击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/72_k3NYrR-yJQ6X43AomHw/zh-cn_image_0000002810327166.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACCFE8D1363699320D7FA75A5E2CC6F61DEAEE672C0CA41A08552B0BE173AD61 "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/39VLG8g-R6Sr_511EJqUeQ/zh-cn_image_0000002810167182.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAACE8A8F7B5D8FB6003DF1F1BD5A163571F3AACB2E1E86DFB5D0ED8B10BF33B "单击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/TzHjB1OzQIe3r-EDTQ0wsQ/zh-cn_image_0000002838447111.png?HW-CC-KV=V1&HW-CC-Date=20261230T011654Z&HW-CC-Expire=31536000000&HW-CC-Sign=C525EB37438BD0AD383999875A3CCA326E222C705CB6CC8CDBFC3AE6D81C7375 "单击放大")
