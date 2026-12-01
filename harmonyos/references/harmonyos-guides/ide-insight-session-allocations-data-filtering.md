---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 基础内存：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:24+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:a6015dbb71260127b3872898a1341f90a6e465d38bb4e7e7184a086c8ab77bed
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

从DevEco Studio 6.0.2 Beta1版本开始，支持对Native Allocation泳道、Graphic Memory泳道的内存状态信息进行过滤。

从DevEco Studio 6.1.0 Beta1版本开始，支持对All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在详情区域左下方的下拉框中，可以选择过滤内存状态：

* All Allocations：详情区域展示当前框选时间段内的所有内存分配信息。
* Created & Existing：默认选中，详情区域展示当前框选时间段内分配未释放的内存。
* Created & Released：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/yDJfZlaBSyqFDHnahtmw9A/zh-cn_image_0000002821823829.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A9D74E389746C7C97EA960B5BBA58AB6D577AE8CDA07E0074CDC4116BA03DA4 "点击放大")

## 通过统计方式筛选

在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的**Statistics**区域，可以打开**Native Size**选择统计方式以过滤统计数据：

* Native Size：详情区域按照对象的内存进行展示。
* Native Library：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/HDlSy4oCQSaxv0EIZRP5OQ/zh-cn_image_0000002792863918.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A124A2E0CBB2B78C8E5839631951E7245F59F618CA0606E7E7E55E7065E0C01 "点击放大")

## 通过so库名筛选

非统计模式下，在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的**Allocations List**区域，可以单击**Click to choose**选择要筛选的so库以过滤出与目标so库相关的数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/EiX_ZijwSQ-SBhoServf3Q/zh-cn_image_0000002793023870.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=42A8BF2D575EAD27CB6DDAB8FEEB8A24C51AE269BF0FA4730DF5364BB45D3711 "点击放大")

## 通过搜索筛选

在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的<、>按键可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/SSF-_G8mS7aIyMHjOpVf1g/zh-cn_image_0000002792863922.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3131C0443359129DF27DAA45B6C14B38B276254B1FF1DA816C4AFFDCA273C01 "点击放大")

## 筛选内存分配堆栈

在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的Call Trees页签中，可以通过底部的**Call Trees**和**Constraints**选择框筛选和过滤内存分配栈。

Call Trees选择框包含两种过滤条件：

* Separate by Allocated Size：在内存分配栈完全相同的情况下，会按照每次分配栈申请的内存大小将栈分开；System Resources泳道中不包含该过滤条件；
* Hide System Libraries：隐藏内存分配栈中的系统堆栈。

**说明** 

**Category**字段表示函数调用类型，将调用栈类型归类如下：

* ArkTS：程序正在执行ArkTS代码；
* NAPI：程序正在执行的NAPI代码；
* Native：程序正在执行的Native代码；
* Native(G)：程序正在执行的Native代码所申请的Global Handle对象，DevEco Studio 6.1.0 Beta2版本新增；
* Native(L)：程序正在执行的Native代码所申请的Local Handle对象，DevEco Studio 6.1.0 Release版本新增；

  其中每一个类型的亮色和灰色分别代表开发者和系统的代码。其中，亮色代表开发者自定义的代码，灰色代表直接使用系统中代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Bv2xO6uQSuKp5pKAxbnP5g/zh-cn_image_0000002821823821.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3633B297EE33D5672552A6CF0DA0011EF3731EB9CA5F99F1C20D5F05A53546EF "点击放大")

Constraints选择框也包含了两种过滤条件：

* Count：根据指定的内存申请次数过滤内存分配栈信息；
* Bytes：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/OTguAU3OS1uiEb_ah-K-YA/zh-cn_image_0000002821743825.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBDE8EDE1E428F4F645271762B51BE1336F57C74C5B48F705CE6AB62D958F2D4 "点击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。System Resources泳道中不包含Bytes字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/RpYGMXbHT4aQywNeOhGkSQ/zh-cn_image_0000002821743819.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=77558894952197F0588F5F935DBF53EE7F042007F999146C8F62CF18F17C4634 "点击放大")

在Call Trees页签，可以通过底部的**Flame Chart**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/pyl_TmN8RjG9LJSFUe6E9w/zh-cn_image_0000002821743817.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BB77DED2309D20A864450C70472911D037D066FCB32E290229E9194D54A5012 "点击放大")
