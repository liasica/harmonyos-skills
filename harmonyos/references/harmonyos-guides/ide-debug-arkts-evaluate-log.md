---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:37+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:c6366f1bc79e3f9b63c1dba9e47c97f0d521a0544a241823ccd525720e8187bd
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/nKwlSsrkTpqYMgX2GtJVWg/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=23C856C62FFF9294D981175B6CDB99EC7F1DA6524F5B82764BC610F1F9270642)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/q1Yd2CHoRbel1-ZdsTP4RQ/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9D32C9A929B6AA3DECC6CE69D67FEA9637A3A0D47BC1AA539415DBD8146B8B)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/HAcHFGvqSJ-4lnv8Prv11Q/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAFE0524B014428D3C5139EC547FB3A47B40525897A4D9C65B88DFC8110A5A0C)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/04ByJskjRPSCmBy7xFNNDw/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B97A788889DE5B6E20665C36AAF07470E53C4E85D2150CC7E0107183C9C5726)
