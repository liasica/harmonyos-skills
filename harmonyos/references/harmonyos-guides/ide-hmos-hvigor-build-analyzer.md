---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-analyzer
title: 分析构建过程
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 提升构建效率 > 分析构建过程
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:05+08:00
doc_updated_at: 2026-12-10
content_hash: sha256:3f062726f5de96a7f391dc64640ab29e6f5018e254cb30545bb1b69f5d797506
---

构建分析器可以展示编译构建过程的重要信息，开发者能够通过构建分析器的可视化分析来排查构建过程中的性能和内存问题。

## 进入构建分析器

构建分析器会在每次构建应用时默认生成一份报告，并在构建分析器窗口进行展示。可以在构建完成后点击左侧边栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/ipct2YWhQm6iIuGG3gMeEg/zh-cn_image_0000002798591342.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAB449DA8C4426D96C974606C7ACBE1AD3712ED4BAFB89D24B9304AB37A4DEE0)按钮打开构建分析器窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/8pKkguj_Q8W_aCi50JdQQQ/zh-cn_image_0000002798751260.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD41781E46B6816F5F291C576E5009EF6945FD59AF85D7DD0F155CB9530C4CC)

## 查看构建历史记录

构建分析器左侧的**构建历史**窗口中按时间顺序显示构建历史记录。点击构建历史记录可以显示对应概览和可视化图谱界面。

**说明** 

本工程的构建历史数据保存在.hvigor/report目录下，超过10条记录后，最早的历史数据将会被自动清理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/uW3A9Y77THuLhuG6NhmmzA/zh-cn_image_0000002827191183.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B285D3524E8CC14F1A02F51A88B89156E7B0DB6D3C16B5E058322CBA5E31428)

## 查看构建任务时间图谱

完成构建后首次打开构建分析器时，窗口会显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/LUAEDQQUSS-JMnUahVoJZw/zh-cn_image_0000002827191189.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E07DBC8B2221B41A4FE8E8180B0A507CEADD458D4B966967C7833074219ACCC)

如需查看构建任务时间图谱，点击下拉菜单选中并点击**任务视图**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/6JXFnn9KTNmFjP0ImrTR5Q/zh-cn_image_0000002798751266.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A09ADFFC7DC87EE51F81FF442BCB78454B0D435153DA628728204253E2CFA1F7)

默认进入时间图谱界面。该界面会分块显示构建历史记录、构建任务时长图谱、构建日志以及对应的日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/mlnLVeEbQgSO8q25gNACew/zh-cn_image_0000002798591348.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2B7E7AB8F965F430FB02BA08E7330484BF26658FB97D5F5DE960681992E72C)

图谱中的构建任务展示按照各个任务总时长占比，以相对长度进行展示。可以对时间块进行缩小放大，查看具体的任务名称及耗时信息。

图谱中构建子任务默认是折叠的，可点击**构建时间线**的节点信息，展开查看子任务的构建时长图谱。

图谱与日志信息是联动的，可点击图谱中的任务信息，即可联动对应的日志以及日志详情；相同的，点击日志时，也可联动对应的上方图谱信息。

**说明** 

构建分析器不会全部显示构建操作中的所有任务，而是重点显示决定构建总时长的任务。

图谱下方日志模块，展示每次构建的所有日志信息，并按日志级别（Info、Debug、Warn、Error）进行区分，并提供日志搜索功能。点击日志，可与上方图谱和右侧**详情**模块，进行联动显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/vkuqb8IPR9-mKLWKK09mYQ/zh-cn_image_0000002827031227.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FC01666212F3A6F25CEA90F9CAC1E2991FF9347D8CCBC629FE0D6679645CFD4)

## 查看构建任务占比图谱

如需查看决定着构建时长的任务的占比细分数据，请点击概览页面上的**本次构建通用视图**下方链接 ：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/fiv3lnVPREy9Lzl5Tfj2bg/zh-cn_image_0000002827191193.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAFFE46B674EF9211C2C2A8435590440BA2603E141679057914980DD34B4E6BF)

也可以从下拉菜单中选择**任务视图**并确认您要的任务分组类别。任务以模块、业务类别、Target以及同一模块下的Target、同一模块下的业务类别和同一Target下的业务类别进行分组。图表中任务按照时间占比从大到小排列，点击子任务可详细了解其执行情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/MbmfgIexTMmDYjAr4oE4MQ/zh-cn_image_0000002798751256.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9225E44FA8E6124E3E8985B041FA5153CDC947BD2074149CC3C0E129D40FDB7)

**说明** 

1. 由于并行线程的存在，分类任务计算时间可能会比实际总时间长；

2. 饼图中Configuration代表未记录的任务占比。

## 查看构建过程内存消耗曲线图

如果要分析构建过程的内存消耗情况，需要先[设置构建分析模式为Advanced](ide-hmos-hvigor-build-analyzer.md#section207890565217)，启用内存监测，构建后会生成内存消耗曲线图。

点击概览页面上**本次构建通用视图**下方的链接**构建过程内存使用**，也可以从下拉菜单中选择**任务视图**和**内存使用**分组，查看内存消耗曲线图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/wlZnVPk8SCizzj-kdYVpkQ/zh-cn_image_0000002827031235.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9719585E37B6E194BB2E569B2290440A854A590176388CFF9A5B68CA59419256)

## 设置构建分析模式

进入****文件 >** 设置 > 扩展 >** **Hvigor**下，查看**设置构建分析能力模式**选项：

* **None**：不记录该次构建数据，不进行分析。
* **Normal**：普通模式（默认选项），记录简单打点数据进行分析。
* **Advanced**：高级模式，记录详细打点数据进行分析。
* **Ultrafine**：超精细化模式，与Advanced模式相比，在ArkTS编译阶段记录更详细的打点数据，但开启后可能导致编译构建时间更长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/oAlKnElZTayI6P3g0QHwKw/zh-cn_image_0000002798751254.png?HW-CC-KV=V1&HW-CC-Date=20261215T145905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A7273ED96F88A21871F7AFBDF297589BE31AB46D92FEC12114C7B42DB20CC7B)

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
