---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hvigor-build-analyzer
title: 分析构建过程
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 构建应用 > 提升构建效率 > 分析构建过程
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:38+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:831ee8d3565d14c8ff1832d0adb8f0315874a8379b7d3b682afab0d12930af37
---

构建分析器可以展示编译构建过程的重要信息，开发者能够通过构建分析器的可视化分析来排查构建过程中的性能和内存问题。

## 进入构建分析器

构建分析器会在每次构建应用时默认生成一份报告，并在构建分析器窗口进行展示。可以在构建完成后点击左侧边栏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/8wZ7rLEQTAWdgoPILbgZUw/zh-cn_image_0000002820721157.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=40639D096269BF366D7E2378289CC1AA254A6D2C894C6D026E4EC8E11174A656)按钮打开构建分析器窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/0-uDomrgSdqZ5E46Rvb8PQ/zh-cn_image_0000002792001190.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=063F44578C1A0E68888D2BAB8D8B32E5DA47E86E71DC3CE84337175122DA6C7A)

## 查看构建历史记录

构建分析器左侧的**构建历史**窗口中按时间顺序显示构建历史记录。点击构建历史记录可以显示对应概览和可视化图谱界面。

**说明** 

本工程的构建历史数据保存在./hvigor/report目录下，超过10条记录后，最早的历史数据将会被自动清理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/--dgBMYUQROPBY8qJx5Low/zh-cn_image_0000002792001194.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C21FAF907E8345AB51D4DDBDD6CF61FD482689889AED73438697B88B784DA5)

## 查看构建任务时间图谱

完成构建后首次打开构建分析器时，窗口会显示构建分析概览，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/1ftUCFxFSRi8SScwRk71qA/zh-cn_image_0000002820681153.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44007B52C58A589DF55C931ED1C282F6EC355F0ABE48758EB5D96028394A9EF)

如需查看构建任务时间图谱，点击下拉菜单选中并点击**任务视图**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/5fPYy4VeQSiIWBsPUsoj8w/zh-cn_image_0000002791841222.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE47A8968ED5009BEA576E6C57572E4341742DEE4B5F5DF211D99978A6A34987)

默认进入时间图谱界面。该界面会分块显示构建历史记录、构建任务时长图谱、构建日志以及对应的日志详情信息，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/kmYRGMO4TB2M0moKAernKw/zh-cn_image_0000002820721159.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=15052B25CF69886A02BDF1C2F10479047B39791C6783B6F2FA19E00D31B011A5)

图谱中的构建任务展示按照各个任务总时长占比，以相对长度进行展示。可以对时间块进行缩小放大，查看具体的任务名称及耗时信息。

图谱中构建子任务默认是折叠的，可点击**构建时间线**的节点信息，展开查看子任务的构建时长图谱。

图谱与日志信息是联动的，可点击图谱中的任务信息，即可联动对应的日志以及日志详情；相同的，点击日志时，也可联动对应的上方图谱信息。

**说明** 

构建分析器不会全部显示构建操作中的所有任务，而是重点显示决定构建总时长的任务。

图谱下方日志模块，展示每次构建的所有日志信息，并按日志级别（Info、Debug、Warn、Error）进行区分，并提供日志搜索功能。点击日志，可与上方图谱和右侧**详情**模块，进行联动显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/TSGGJoBLSdeF3E5wnb14qQ/zh-cn_image_0000002792001192.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=32B987FDB372197238F6A6D25807499E033DE2844FABA9199B8A38F4A5941CF3)

## 查看构建任务占比图谱

如需查看决定着构建时长的任务的占比细分数据，请点击概览页面上的**本次构建通用视图**下方链接 ：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/p4Yo6ZzuRkyebqNNeMJxfA/zh-cn_image_0000002791841220.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=796D322781CA9C3DA3D1E3C351110CD4366E8D1D6F2ACFEA6DB2FE2A562803D7)

也可以从下拉菜单中选择**任务视图**并确认您要的任务分组类别。任务以模块、业务类别、Target以及同一模块下的Target、同一模块下的业务类别和同一Target下的业务类别进行分组。图表中任务按照时间占比从大到小排列，点击子任务可详细了解其执行情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/_fkYNC6STaKR2IaRSmkW_w/zh-cn_image_0000002791841218.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC8DDB74A6E2FCBF6975B2AA6FB696D0E70D7306157A0E5912817E76EB492E23)

**说明** 

1. 由于并行线程的存在，分类任务计算时间可能会比实际总时间长；

2. 饼图中Configuration代表未记录的任务占比。

## 查看构建过程内存消耗曲线图

如果要分析构建过程的内存消耗情况，需要先[设置构建分析模式为Advanced](ide-hmos-hvigor-build-analyzer.md#section207890565217)，启用内存监测，构建后会生成内存消耗曲线图。

点击概览页面上**本次构建通用视图**下方的链接**构建过程内存使用**，也可以从下拉菜单中选择**任务视图**和**内存使用**分组，查看内存消耗曲线图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/AbaNVIL4Rjqd_uRqJ2ODDQ/zh-cn_image_0000002791841216.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=92CFF0A1250EB8E3A8BCC38414B828627C92DAD6D269F2F5BEB7FF91D5A688FB)

## 设置构建分析模式

进入****文件 >** 设置 > 扩展 >** **Hvigor**下，查看**设置构建分析能力模式**选项：

* **None**：不记录该次构建数据，不进行分析。
* **Normal**：普通模式（默认选项），记录简单打点数据进行分析。
* **Advanced**：高级模式，记录详细打点数据进行分析。
* **Ultrafine**：超精细化模式，与Advanced模式相比，在ArkTS编译阶段记录更详细的打点数据，但开启后可能导致编译构建时间更长。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/kCjv1Hv-Rv-p01PbFjmPtA/zh-cn_image_0000002820681155.png?HW-CC-KV=V1&HW-CC-Date=20261201T092138Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DA25AE73C78A9829C6B10387815C13816952CF522D145659351F594046443E)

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
