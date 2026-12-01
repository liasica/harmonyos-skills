---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:17+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:8002a7709f3397dbe4136601110fb228283235d435824e8c167ed9e228766e53
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/K6V_72kgQySnmyXdiJK8Bg/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4FC6105C628BA06FD386805319698B93095EF5B5BEB81AE464C717BE99F01FF)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/iV4xft5iQ-2vpPMK3oLyrA/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E138320E15E80251E70C30B8AB4F56721168460B29425EA6865104A4843076A)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/fmLGHQTtQjS3qRTrHsCF-w/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=8217D8B76816F845CBE42112A3AD8E5F5D6D21554898DFD6E09F9D61126EE899)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/J1xGJSjKSvaCDbbW3Z_Kdw/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D585FD48A14463256A1636F081869399F8D6EC454BE12EAFC72CC042F9EE7B6)
