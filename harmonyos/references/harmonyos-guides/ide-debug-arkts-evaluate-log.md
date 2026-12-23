---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:6c252206f48cdcad9cd3d248294a7e510daf23340870f99c503def07cd412308
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/sWgQ60EGRmyJo6Kk7Nlxzg/zh-cn_image_0000002810431384.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=672874682AC37A5EB9DACB22CF59821ED9636979335247B934D705774B5E13D9)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/uv579ceOR-2DBMkB-l95RQ/zh-cn_image_0000002838591299.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E4775C119E3C07BD795E92AF2366B9BAFACBEB6DAD6C3C021C233D271DCE47)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/g0nbWTv9TfCyvowak4PjUg/zh-cn_image_0000002810431386.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70C57FE68BC352F0B3BDAB18ADA1C9F0A710DB5A93F5B56C6191491DFD82C3D)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/384bDgreSHey-_9bd19YwQ/zh-cn_image_0000002838591295.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=81F1904354402EE3CA9D9FDB8DE3E16BB5FE9BFD7BD19A68039641D3FCC6DA68)
