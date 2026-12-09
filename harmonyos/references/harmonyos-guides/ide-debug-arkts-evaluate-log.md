---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:18+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:488d6b89359dd47ceec144afad102f080719bb0ad68e9f9488768024694deecc
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/d3rg8TayQa2e-4_Gl73nzg/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CD13BEA52B1346E5E3DE0A917966E862340A870234F05955F9AC2C90E247C22)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/gLr0vFybRQyI8ugC6SQqGQ/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3607EB57317DAE779B29DBDAB530F16D6EA090A0AA6F7F6E81BDA3B935F5535)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/y1Ku7KJ-R7C7DI8jafqNCw/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AFE87ACFC9D46F00239AA02058AF387C501A4A55B4114AE724491BA62E1BC83)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/eclyUNsFQd6A8JGTA3yvYQ/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261209T043918Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0C5E812AC1376D67A582C3DFDF58237F67C809B7E9C338C4AEB87C07D62ABB)
