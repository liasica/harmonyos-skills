---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-allocations-data-filtering
title: 内存分析数据筛选
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 基础内存：Allocation分析 > 内存分析数据筛选
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:53+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:5cd7e34b393a87c3fb5528e57bb694ff63f4acbde8ae2445e8ea5cff2b7b4490
---

Allocation分析过程中提供多种数据筛选方式，方便开发者缩小分析范围，更精确地定位问题所在。

## 通过内存状态筛选

从DevEco Studio 6.0.2 Beta1版本开始，支持对Native Allocation泳道、Graphic Memory泳道的内存状态信息进行过滤。

从DevEco Studio 6.1.0 Beta1版本开始，支持对All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的内存状态信息进行过滤，便于开发者定位内存问题。

在详情区域左下方的下拉框中，可以选择过滤内存状态：

* All Allocations：详情区域展示当前框选时间段内的所有内存分配信息。
* Created & Existing：默认选中，详情区域展示当前框选时间段内分配未释放的内存。
* Created & Released：详情区域展示当前框选时间段内分配已释放的内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/gE5G7pEJRD-lHg5cUJj2cQ/zh-cn_image_0000002821823829.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AF8EE63AD27E2FCF31AAB7BEAAE5DE7B2FD278F3818E143544DD22B89310285 "单击放大")

## 通过统计方式筛选

在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的**Statistics**区域，可以打开**Native Size**选择统计方式以过滤统计数据：

* Native Size：详情区域按照对象的内存进行展示。
* Native Library：详情区域按照对象的so库进行展示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/IAkGP9p5SyKbLSj8DKviSQ/zh-cn_image_0000002792863918.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=4305B964AC3A2B3AE4875619024C75646D9CC883B974A3E110669E21C9A0E10D "单击放大")

## 通过so库名筛选

非统计模式下，在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的**Allocations List**区域，可以单击**Click to choose**选择要筛选的so库以过滤出与目标so库相关的数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/BVMr-vbAQ4qOtpGtAL5dYg/zh-cn_image_0000002793023870.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4CC2700B4265A98EC3CA03F60410AE6FB69385D553F2812D9C5BB97C26D216C "单击放大")

## 通过搜索筛选

在All Heap & Anonymous VM泳道、All Heap泳道、All Anonymous VM泳道、System Resources泳道、Graphic Memory泳道的页签中， 根据界面提示信息输入需要搜索的项目，可定位到相关内容位置，使用搜索框的<、>按键可依次显示搜索结果的详细内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/5QUzj7wvRwmKSoomt5715A/zh-cn_image_0000002792863922.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=F953C9BCB1A555B9EF15EB3466C88C406FC56BB2FFF19297C3F6311D3664DB38 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/97Gu2Zb3QPeNszwD_6bGyg/zh-cn_image_0000002821823821.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FCC36491597E8E3C1035C6E86C4BF1DB4EE5F1F45C5B7255C519DA316C5FB9B "单击放大")

Constraints选择框也包含了两种过滤条件：

* Count：根据指定的内存申请次数过滤内存分配栈信息；
* Bytes：根据指定的内存申请大小过滤内存分配栈信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/MEAVzrR8QA2N408skXerNQ/zh-cn_image_0000002821743825.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D31164517DF373D17460ABBA6A06CD1C6061E20FE78C3B9A81241CFFEF1772F "单击放大")

在Call Trees页签的More区域，单击**Heaviest Stack**旁的隐藏按钮可以单独控制是否显示More区域最大内存分配栈中的系统堆栈。System Resources泳道中不包含Bytes字段。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/SI-VgfCmQSiN4rRSAk1wPg/zh-cn_image_0000002821743819.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=61E15ED4460787E7447A81B4F75602106221D6613CDBC4550562927F982FC3A5 "单击放大")

在Call Trees页签，可以通过底部的**Flame Chart**切换到火焰图视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/HouhjCyKSWq3QYLpKERrbg/zh-cn_image_0000002821743817.png?HW-CC-KV=V1&HW-CC-Date=20261215T145852Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BF6382E7C15665B3D26855202AD4C95034C6584D130A3189BF9DE3DB69D5B14 "单击放大")
