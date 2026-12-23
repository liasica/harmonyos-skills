---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:7311d8a87791417c9098340dd44cddc9adf168f5337a7047634d20c3be9aae57
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/zoD4vJh6QfWOIMGJy6ktUQ/zh-cn_image_0000002810431470.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE3E251BBF815D5A10898ACB7AD88FA9DE0D14EA8F3FF26EE4CEC2D3C440FDEB)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Z2owV8PmQu6XbS7xOKLRtA/zh-cn_image_0000002810591470.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=6805E25B462DD2FD176019B4395E770D68420D2AE824D41A16F77967AD39A069 "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/kRlLomGWSPy1WXCFJLDvCg/zh-cn_image_0000002810591464.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=353070386FAD4D909704695499CF987EEEC634E9AF6A1B2F54B1783AC72C98A7)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/IaJbu9emTa6A_x8eW4kYKg/zh-cn_image_0000002838591385.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8561422D37CD53C1DFD83BB3BB9B632F0E16B709197C9514DDA964A177B36A)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/LGMr8zgXSbGBXKnIXUKhcg/zh-cn_image_0000002810431468.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA1A62EC3B119B2103204E8323A69407EEF138F8407174B989FD80CDE69F55A6)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/XnNL7fEJRCmrLklt8PxRcA/zh-cn_image_0000002838591381.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=76DE7A9E7B3B869BBD743C27ED32D300645921F8C31566B74909EF751F5E8FBF)
