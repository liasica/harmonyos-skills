---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-analyzer
title: 分析构建过程
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 提升构建效率 > 分析构建过程
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:53+08:00
doc_updated_at: 2026-12-10
content_hash: sha256:34dba6c14bb37817d39f5bd772c0def0bb5b4f178fc9170a28b001a5a3e699f8
---

构建分析器可以展示编译构建过程的重要信息，开发者能够通过构建分析器的可视化分析来排查构建过程中的性能和内存问题。

## 进入构建分析器

构建分析器会在每次构建应用时默认生成一份报告，并在构建分析器窗口进行展示。可以在构建完成后点击左侧边栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/iBqBg7LIQVOjRUjue9_Hdg/zh-cn_image_0000002810167236.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=C289601251475B25487F947E23E0DCCBA3A9EB2E10FA9B5C5FF4D5897C8E8610)按钮打开构建分析器窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/7P9aggKbRle8oik6Of1XZQ/zh-cn_image_0000002810327210.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=73677A87D7A2D23D955F414449C60FD579DC29E67B20105465BDF5F070416A73)

## 查看构建历史记录

构建分析器左侧的**构建历史**窗口中按时间顺序显示构建历史记录。点击构建历史记录可以显示对应概览和可视化图谱界面。

**说明** 

本工程的构建历史数据保存在.hvigor/report目录下，超过10条记录后，最早的历史数据将会被自动清理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/85ULkQZ4QyKwVte6bR3iCg/zh-cn_image_0000002838367141.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=A137141DC16D3CABBCC45BFACD62871EA30A33F6FBCB18B6F09BB159BA0551EA)

## 查看构建任务时间图谱

完成构建后首次打开构建分析器时，窗口会显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/z7moVjX9RNe1_tTgChYISQ/zh-cn_image_0000002810327216.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0574937B9122DFE79F5D01517267484D644E2E88EA706B47C99DFC36B1E7F72)

如需查看构建任务时间图谱，点击下拉菜单选中并点击**任务视图**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/HRijG0FrTzKRgag1q8F-jw/zh-cn_image_0000002810167226.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=F74654B5154DDF266679DDBF3D8561E201E5F55CE4B3934EC874D1104B19DCF0)

默认进入时间图谱界面。该界面会分块显示构建历史记录、构建任务时长图谱、构建日志以及对应的日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/YVRjhnL1QceWJoUo2elO9w/zh-cn_image_0000002838367151.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=212D9E08E56FD3F943A621ABA658DCACAE4CD89908A46428CCA1262975E8E6AD)

图谱中的构建任务展示按照各个任务总时长占比，以相对长度进行展示。可以对时间块进行缩小放大，查看具体的任务名称及耗时信息。

图谱中构建子任务默认是折叠的，可点击**构建时间线**的节点信息，展开查看子任务的构建时长图谱。

图谱与日志信息是联动的，可点击图谱中的任务信息，即可联动对应的日志以及日志详情；相同的，点击日志时，也可联动对应的上方图谱信息。

**说明** 

构建分析器不会全部显示构建操作中的所有任务，而是重点显示决定构建总时长的任务。

图谱下方日志模块，展示每次构建的所有日志信息，并按日志级别（Info、Debug、Warn、Error）进行区分，并提供日志搜索功能。点击日志，可与上方图谱和右侧**详情**模块，进行联动显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/iHvF-8nTQvOpu536m4XngA/zh-cn_image_0000002838447163.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68A51622C1542235DEAA5418495F14DD48BCEE53720B6DBD2C41B1CCDCE18C3)

## 查看构建任务占比图谱

如需查看决定着构建时长的任务的占比细分数据，请点击概览页面上的**本次构建通用视图**下方链接 ：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/qmt8CJjtRaCw9iFzcrlx9A/zh-cn_image_0000002810167230.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A948AAFEA0F214D4B802B9D27A2B058AC1503109E8E6F1497A5EE553A57381E)

也可以从下拉菜单中选择**任务视图**并确认您要的任务分组类别。任务以模块、业务类别、Target以及同一模块下的Target、同一模块下的业务类别和同一Target下的业务类别进行分组。图表中任务按照时间占比从大到小排列，点击子任务可详细了解其执行情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/DKwTrkggSwelgikAMFC21A/zh-cn_image_0000002838447157.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=18DB39F476ED23E47CBD96835CE25C1349B8DDCC9527A476FCF98690C01C9E59)

**说明** 

1. 由于并行线程的存在，分类任务计算时间可能会比实际总时间长；

2. 饼图中Configuration代表未记录的任务占比。

## 查看构建过程内存消耗曲线图

如果要分析构建过程的内存消耗情况，需要先[设置构建分析模式为Advanced](ide-hmos-hvigor-build-analyzer.md#section207890565217)，启用内存监测，构建后会生成内存消耗曲线图。

点击概览页面上**本次构建通用视图**下方的链接**构建过程内存使用**，也可以从下拉菜单中选择**任务视图**和**内存使用**分组，查看内存消耗曲线图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/QyAvJ7MJTZ-_9QB_t8j0Uw/zh-cn_image_0000002838447151.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=65637A44DA92CCD9D0467E84D8D47F4645B8277F9BEC4025621E9E7D4BF345FA)

## 设置构建分析模式

进入****文件 >** 设置 > 扩展 >** **Hvigor**下，查看**设置构建分析能力模式**选项：

* **None**：不记录该次构建数据，不进行分析。
* **Normal**：普通模式（默认选项），记录简单打点数据进行分析。
* **Advanced**：高级模式，记录详细打点数据进行分析。
* **Ultrafine**：超精细化模式，与Advanced模式相比，在ArkTS编译阶段记录更详细的打点数据，但开启后可能导致编译构建时间更长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/51G47tXRTNGkWpAvRSL3Dw/zh-cn_image_0000002838367145.png?HW-CC-KV=V1&HW-CC-Date=20261230T011653Z&HW-CC-Expire=31536000000&HW-CC-Sign=2498CA784BC7AF7F8944D84143CA72B377A93C56287BA5E53B35BA9199FA6E72)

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
