---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-analyzer
title: 分析构建过程
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 提升构建效率 > 分析构建过程
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:58+08:00
doc_updated_at: 2026-12-10
content_hash: sha256:7db5b621d57f94fbeb3049283c72331167465054e80fd66762cc65682b54dcb8
---

构建分析器可以展示编译构建过程的重要信息，开发者能够通过构建分析器的可视化分析来排查构建过程中的性能和内存问题。

## 进入构建分析器

构建分析器会在每次构建应用时默认生成一份报告，并在构建分析器窗口进行展示。可以在构建完成后点击左侧边栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/QJ82AQbWTHuQCyr0QVpdxg/zh-cn_image_0000002810167236.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=834CD733A7BDF4F00F73AEFD326A66D95F630EA546C3F5418A5B4E608BEC1764)按钮打开构建分析器窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/u3yFdRcCR2i38FpbSJTx2w/zh-cn_image_0000002810327210.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=C679C1A8EB459E629FDA6A367628632992A7007ED32D583952DF910EF7A5A400)

## 查看构建历史记录

构建分析器左侧的**构建历史**窗口中按时间顺序显示构建历史记录。点击构建历史记录可以显示对应概览和可视化图谱界面。

**说明** 

本工程的构建历史数据保存在.hvigor/report目录下，超过10条记录后，最早的历史数据将会被自动清理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/yiRMPPxTTo2FpprUwVNh7w/zh-cn_image_0000002838367141.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=3230D7B919D451FAB824326565957BB42634F4EE0748DB21AF60FEDEC0EC00C5)

## 查看构建任务时间图谱

完成构建后首次打开构建分析器时，窗口会显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/RgrrUlnIRnqJL-5Apd1pRg/zh-cn_image_0000002810327216.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=236DC40D3C1723827A43C5ACEC00EC0636783E5E0D1EA92C3DF0133A6C3F17BC)

如需查看构建任务时间图谱，点击下拉菜单选中并点击**任务视图**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/W-QfqoSbR_arYGqv6XSp_g/zh-cn_image_0000002810167226.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B8AA6EEF7FACADCE685B5096BF49683DC273BD135A53EC3D50C0CB2A8C0BA9)

默认进入时间图谱界面。该界面会分块显示构建历史记录、构建任务时长图谱、构建日志以及对应的日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/5riHupYEQtK5F3-u7uKDRA/zh-cn_image_0000002838367151.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=A93F1A7D9CC88E4E3E82356C95BD66C8CFE1DF957EC67F977417D616D2A788DE)

图谱中的构建任务展示按照各个任务总时长占比，以相对长度进行展示。可以对时间块进行缩小放大，查看具体的任务名称及耗时信息。

图谱中构建子任务默认是折叠的，可点击**构建时间线**的节点信息，展开查看子任务的构建时长图谱。

图谱与日志信息是联动的，可点击图谱中的任务信息，即可联动对应的日志以及日志详情；相同的，点击日志时，也可联动对应的上方图谱信息。

**说明** 

构建分析器不会全部显示构建操作中的所有任务，而是重点显示决定构建总时长的任务。

图谱下方日志模块，展示每次构建的所有日志信息，并按日志级别（Info、Debug、Warn、Error）进行区分，并提供日志搜索功能。点击日志，可与上方图谱和右侧**详情**模块，进行联动显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/6I4sJhfURwWP8I8FmyV9Kg/zh-cn_image_0000002838447163.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=6877D13F6E55CCD91672113368D5874897E1E70B7F921029F6A348E91E874AFD)

## 查看构建任务占比图谱

如需查看决定着构建时长的任务的占比细分数据，请点击概览页面上的**本次构建通用视图**下方链接 ：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/iQ-ItnkxQOqXhGqgCdbr9g/zh-cn_image_0000002810167230.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=0984D868A7276B1FC3F86F4A39C4D4CC757C26EAFDAB9342F44CA269E241215C)

也可以从下拉菜单中选择**任务视图**并确认您要的任务分组类别。任务以模块、业务类别、Target以及同一模块下的Target、同一模块下的业务类别和同一Target下的业务类别进行分组。图表中任务按照时间占比从大到小排列，点击子任务可详细了解其执行情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/Dc6YwnH7ToaFVGKN27EQWQ/zh-cn_image_0000002838447157.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8E6201D3E3181E315158065146397FBF81EE33F59AD81DC40CC3551323BBC58)

**说明** 

1. 由于并行线程的存在，分类任务计算时间可能会比实际总时间长；

2. 饼图中Configuration代表未记录的任务占比。

## 查看构建过程内存消耗曲线图

如果要分析构建过程的内存消耗情况，需要先[设置构建分析模式为Advanced](ide-hmos-hvigor-build-analyzer.md#section207890565217)，启用内存监测，构建后会生成内存消耗曲线图。

点击概览页面上**本次构建通用视图**下方的链接**构建过程内存使用**，也可以从下拉菜单中选择**任务视图**和**内存使用**分组，查看内存消耗曲线图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/dB54WZdhQ5Sy3j0uknHWEw/zh-cn_image_0000002838447151.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EE5902AB5615C700F62B30D7AACFDC7E4DA5CA5441522B9A5F6E14E3B012A35)

## 设置构建分析模式

进入****文件 >** 设置 > 扩展 >** **Hvigor**下，查看**设置构建分析能力模式**选项：

* **None**：不记录该次构建数据，不进行分析。
* **Normal**：普通模式（默认选项），记录简单打点数据进行分析。
* **Advanced**：高级模式，记录详细打点数据进行分析。
* **Ultrafine**：超精细化模式，与Advanced模式相比，在ArkTS编译阶段记录更详细的打点数据，但开启后可能导致编译构建时间更长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/AqUkDfBLR6yt19cA1pdQWw/zh-cn_image_0000002838367145.png?HW-CC-KV=V1&HW-CC-Date=20261223T001558Z&HW-CC-Expire=31536000000&HW-CC-Sign=F265D16ECBD89676E2B1595A5604B208DFF417F97C61A47ECBAB6B8CA43F0D31)

## 生成构建可视化html文件

* 通过命令行方式生成构建可视化html文件。如生成HAP模块的构建可视化html文件，命令如下：

  ```bash
  hvigorw assembleHap --analyze=normal --config properties.hvigor.analyzeHtml=true
  ```
* 通过[hvigor-config.json5文件](ide-hmos-hvigor-set-options.md)中properties.hvigor.analyzeHtml字段生成构建可视化html文件：

  ```json5
  { 
    "properties": {
      "hvigor.analyzeHtml": true  // 生成构建可视化html文件
    }
  }
  ```

  再执行构建，例如执行以下命令：

  ```bash
  hvigorw assembleHap --analyze=normal
  ```

执行以上命令后，在工程的.hvigor/report目录下生成对应的html文件，该文件可直接在浏览器中打开。
