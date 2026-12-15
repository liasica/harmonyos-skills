---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-evaluate-log
title: 打印表达式
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 打印表达式
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:23bf5226ce0f0e2d095c6086da5ce9d7e8df8540f7615cc711ee1e6983772d51
---

开发者可以通过Evaluate and log能力在代码执行到断点行时打印开发者指定的表达式。

1. 在需要打印表达式结果的地方设置断点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/10_lvcXxTzGuFv6euuH_4g/zh-cn_image_0000002821822939.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6716408910A9811B138F1D891F4E603F5880DD91251AA658856EB406D7163EE)
2. 右键断点，然后点击**More**按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/LvtJWcPGTEWsP6cwPw26iQ/zh-cn_image_0000002793022992.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D894EAB75799BCA6645DAA1A8DEEF9A00AC5E6CDED82AD2C7C8A629AC24DFCBE)
3. 勾选**Evaluate and log**复选框，并在下方输入框输入要打印的表达式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/uKRrfgXnRjW-PpALf24ZsQ/zh-cn_image_0000002821742933.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EBF6523C56D5A57ECA46A8E3E31714E527704EEE3CD17C61CF6F64FA42894F7)
4. 启动调试，程序运行到断点时，切换到调试的Console窗口，表达式的打印结果将在这里展示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/1yGKsYJxQ5eQ4GYpnOxXuA/zh-cn_image_0000002793022986.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=59CB48F8D63EB5EB7D4E6648CE353D9F2AF95F758F10C6CD9566786F68CE8C2F)
