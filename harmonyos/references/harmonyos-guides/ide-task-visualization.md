---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-task-visualization
title: 任务可视化与执行
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 任务可视化与执行
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:22+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:64731e57e9f15481588b0353f702f96465dd666df97b3a97921d760f0e047d42
---

从DevEco Studio 6.1.0 Beta1版本开始，Hvigor提供任务可视化窗口，用于展示工程和各个模块常用的构建任务，便于快速执行。

1. 点击编辑窗口右侧工具栏的**Hvigor**，或者菜单栏**View > Tool Windows >** **Hvigor**，打开任务可视化窗口，会显示当前product和构建模式下的任务，切换product和构建模式时会同步工程，同步成功后会刷新任务列表。
   * Tasks：工程级的任务。
   * Run Configurations：Run/Debug Configurations窗口中的任务。
   * 其他目录：模块级的任务，如entry。

   其中工程级和模块级的任务，build和help目录下是Hvigor的默认任务，other目录下是开发者[自定义的任务](ide-hvigor-task.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/nyhZ6KUWTdyj5gwT4AzjVw/zh-cn_image_0000002821743253.png?HW-CC-KV=V1&HW-CC-Date=20261201T092122Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2A5DA6FD20ACD7C66FC72B0D232406A6665C819B7E7E2714D51513E914436F)
2. 可以通过鼠标双击、鼠标右键或Enter键快速执行一个选中的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/UUT2s5AiRJKFUJ443wn9KQ/zh-cn_image_0000002793023310.png?HW-CC-KV=V1&HW-CC-Date=20261201T092122Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17D602408998548E61C538D4596958B7743F02AA1AF65180233B30D6CF24E89)打开Run Anything窗口，搜索任务并双击执行。
