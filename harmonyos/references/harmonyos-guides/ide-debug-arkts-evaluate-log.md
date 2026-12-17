---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a5906422270a4b6c46faac9c77392d9e8c51e4bfdac9e52e71692e637fb0d800
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/y3lX84mTSN6yLaCoqnQn-w/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=690C81A8F5E4D128CC0B91305AA25272D4E0C62EB6B8887B271D0FD976674DA3)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/yf2Y9AdFSx6kZlufwbGk-Q/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=326D5E9E7E1DF48D51F67AACF6AD87914EE5F73DC26998259C7AD9C1DE93B564)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/QivdXRzpQLGM1aIGZvftbw/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BA359D392B3E614F0570658BE9E7D8D609BCFE33AF29F9E17091CBAF6B46186)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/WWtJzVL6RhmQ1pjKVJ8yLg/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=85EE6B736317D142F04686B155D2F878F6B397047C77EC5998D3C852556EF898)
