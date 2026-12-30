---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-native-so
title: so信息可视化
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > so信息可视化
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7aa307979b75ed65d3665d5a568b8cbdd43c7e841190c3beb991b6ccde13b6ab
---

在native调试窗口中，点击**Layout Settings**![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/3RIQyy25QdGWOz7ZsiWq_g/zh-cn_image_0000002792863554.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7A3B50D8284A67E8A6517AAE462F508D38B77A8CBE684615E5D6684DA8F3CCF)，勾选**Modules**，打开模块视图。

在native调试期间，**Modules**窗口会列出并显示有关应用使用的so信息。点击各属性可按升序/降序来排序，支持字符串匹配搜索。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/SQZ-iwdkR9OFl3pYBBq6Pw/zh-cn_image_0000002821823469.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=6163BE8CC728361F3665E78DC91C45855DCEF9F77309E7708390B161B9C215DE)

* 加载符号表文件

  如果符号未加载，可右键点击模块，选择**Load Module**，加载本地携带符号信息的so文件。加载成功后，Symbol Status列会显示"Symbols Loaded"。

  如需将符号恢复为初始状态，可右键点击模块，选择**Reset** **Modules**。
* 添加源码地址映射

  加载的符号表文件路径默认是编译时的路径，若与本地的源码文件路径不一致时，需要关联源码文件。右键点击模块，选择**Set Source Mapping**，选择本地源码文件路径，映射成功后，Source Root Path列会显示映射后的路径。

  如需恢复为默认路径，可右键点击模块，选择**Reset** **Source Mapping****s**。
