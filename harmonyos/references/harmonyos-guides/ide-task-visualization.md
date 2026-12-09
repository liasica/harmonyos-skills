---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-task-visualization
title: 任务可视化与执行
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 任务可视化与执行
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:23+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:4b9aa1a7a0c59bbfcbceb50c61f15eb3f8772be99b9ba5ced34c9e8a1c3c0146
---

从DevEco Studio 6.1.0 Beta1版本开始，Hvigor提供任务可视化窗口，用于展示工程和各个模块常用的构建任务，便于快速执行。

1. 点击编辑窗口右侧工具栏的**Hvigor**，或者菜单栏**View > Tool Windows >** **Hvigor**，打开任务可视化窗口，会显示当前product和构建模式下的任务，切换product和构建模式时会同步工程，同步成功后会刷新任务列表。
   * Tasks：工程级的任务。
   * Run Configurations：Run/Debug Configurations窗口中的任务。
   * 其他目录：模块级的任务，如entry。

   其中工程级和模块级的任务，build和help目录下是Hvigor的默认任务，other目录下是开发者[自定义的任务](ide-hvigor-task.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/QZyggGs1TCC2GMZ1yGVgdw/zh-cn_image_0000002821743253.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED3B4F1341B003D4E802AE85C91E9E8ED81DD3E3377C23F23F4B1AE6EC24502)
2. 可以通过鼠标双击、鼠标右键或Enter键快速执行一个选中的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/SxF3GyQATvWsZC2NZpUJ-g/zh-cn_image_0000002793023310.png?HW-CC-KV=V1&HW-CC-Date=20261209T043923Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0A8AE772B4B52CE820C792E0605F2283F2D32E62CA1DB8DAAD96C85FF7BD4D)打开Run Anything窗口，搜索任务并双击执行。
