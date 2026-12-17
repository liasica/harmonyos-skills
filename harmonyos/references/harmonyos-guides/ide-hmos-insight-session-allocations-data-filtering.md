---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 优化应用性能 > 基础内存分析：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:50+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0176cd427486edfdecb2c92acb92087ab0a3acaae98f6972b8d40971b0b33e8d
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

在Allocation分析过程中，对Native Allocation泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在**Native Allocation**泳道的**Statistics**区域左上方的下拉框中，可以选择过滤内存状态：

* **All Allocations**：详情区域展示当前框选时间段内的所有内存分配信息。
* **Created & Existing**：详情区域展示当前框选时间段内分配未释放的内存。
* **Created & Released**：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/7iZPVqY1SHuwmlyC2zcnkA/zh-cn_image_0000002838367103.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC603CDE3F28CA146E5595D2C9E185985187DF03910B5CCC93D924D5B0F25D39 "单击放大")

## 通过统计方式筛选

在**Native Allocation**泳道的**Statistics**页签中，可以打开**Native Size**选择统计方式以过滤统计数据：

* **Native Size**：详情区域按照对象的原生内存进行展示。
* **Native Library**：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/AllwVyUaTTCn9VvaiTsrAA/zh-cn_image_0000002810327164.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E561951AE74787F5BEEB66D33AD2B3461802E42CA735AB5528E9C7CEC768004 "单击放大")

## 通过搜索筛选

在**Native Allocation**泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/qeW70mprRYmVt_qthtVkvw/zh-cn_image_0000002810167184.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=732E1FD2B002766860734A9D302C0BA92A2DBE4EB8D8F010F3E70C17F582DC1F)按钮可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/bHvcuyBDQWG9WoQ2lrfrhQ/zh-cn_image_0000002810327168.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=B478918029E2437007C3BA1A885B3708E3E23001CF699239CDF35E33AA9A7750 "单击放大")

## 筛选内存分配堆栈

在Native Allocation泳道的Call Trees页签中，可以通过**Call Trees**和**约束条件**选择框来筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* **按分配大小分离**：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；
* **隐藏系统堆栈**：隐藏内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/eHtp-dcQTtyy6tv5A6uk0Q/zh-cn_image_0000002810167180.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB13A616201BAA4FD7E3A0FF5CC8FC92EA0E63D879D9D1FF35D21E375A1FA9F4 "单击放大")

**约束条件**选择框也包含了两种过滤条件：

* **Count**：根据指定的内存申请次数过滤内存分配栈信息；
* **Bytes**：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/oWQu-7ZeTVmhuPZ6KrDU0w/zh-cn_image_0000002810327166.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAB9CD397D5E38667A61380BC6D77CE0B2AD99BA0BAA329F758D2B00BEE1644A "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/-jPIm_iTSVS0Et_Y3zDoLg/zh-cn_image_0000002810167182.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3B31C58F3D8782F2B85F6CA8277398CA7F9440A2A6951F4F821AF7130B129AD "单击放大")

在Call Trees页签，可以通过右上角的**火焰图**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/tUPG42PpSEagnzxvDvsWyA/zh-cn_image_0000002838447111.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=026F584101B7C86CD95A00D142AC64C096A28FCC9755856CBD183921E00C1652 "单击放大")
