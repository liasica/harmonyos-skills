---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础内存分析：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:39+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6bc2adcb96c66ea935b369d3ca5a6fb511bb56eceafc2574cb918d8db8291bd4
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation**泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/tg25y6RYTd2NZQXmtEjsUw/zh-cn_image_0000002820680911.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFA21F1254643E6CD41375B49AD11AA27B45C2CF8B1E4CAF7B44FE22AF5327D9 "点击放大")

## 通过统计方式筛选

在**Native Allocation**泳道的**Statistics**页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/Y_hCFF6SQbChzGrbo0sLVQ/zh-cn_image_0000002820680907.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=4174917566BCAB5EF18C0C2AD0A4D74C56CF6557E685B319592C7FED4F36F8CB "点击放大")

## 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/dPELd9riSSmyP0O-5Ol29w/zh-cn_image_0000002820720913.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=26935AC489E203C822A54BFC5797AC60A9F0F83E73BA278FAEA11175163187E6)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/iv38VP-dQ5KG_8oRTidNEA/zh-cn_image_0000002792000948.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E807618DE350326FE6674BC4056D163F8A723F7FBBAC8FDFCAA51467CD10CB2 "点击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees**和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ya0OzBIMRl6VZagWq1b3sA/zh-cn_image_0000002792000944.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=6748F2B458D3E4C6B7F426781B433FA10678512AAE02353C9E5D6EEB211BE32A "点击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/3BsEmLAiR8O_UH_KbJ2FrA/zh-cn_image_0000002791840972.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FAC7A4EA4ADD20A9851D71BE80A39165CBB71EB3E6D0D3E79A45D70D099A6B "点击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/3i4hEELfQ8WcHilgbA9JgA/zh-cn_image_0000002820720911.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=C01B4EA8F9A74CFD02E76704755BEE936C92921D4B9409AD5895CB5DE3A93FD8 "点击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/7dbqHnosQYG3Loc-mznAlg/zh-cn_image_0000002791840976.png?HW-CC-KV=V1&HW-CC-Date=20261201T092139Z&HW-CC-Expire=31536000000&HW-CC-Sign=089508013DA0185F68E8D7C43D445788FE2147FBE823D7EB0A8F6F82BE9A3380 "点击放大")
