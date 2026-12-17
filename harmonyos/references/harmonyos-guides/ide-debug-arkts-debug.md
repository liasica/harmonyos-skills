---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c878db7fb16fc856d94d1f7eae3d5efe6ac00b16da597763d365ffc6199165a5
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/I56-ucyMQ6C2_ulaq9Cruw/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=167F16EC2CE70DBEAFE847E308D3B4A224467E5AC9EA036C124971ABBAB81DF7)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/tCogDshUS5-YswwrVBX2LQ/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC00F9AFCBEC9F6E9D7BCC38CF2B19280944972198BD14549BE7656C16DD65C8)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/gKiuKlJTRBKNbXm1OoB_gQ/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CBE991511EC86439C2CC93C9078AD95B70CF0BCC8CAC02E3BF7670D51957284)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/xhyIeAZtTWepjdptri7JQQ/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3CBA561B96DF503341A8DBBF96CDDECE7B64FA9E6F8C78B2F202B6A4B4E5B98 "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/PZy6yYVnQwGj-FFDjKhFHw/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA8723D5175BDA175ACB0F4D26A8F4668042305F1EF0AF17F1F01D86DC1FF97)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/zU9g5zTXQgOKq-g-hcELHQ/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=D30D0F745C66FFD0E3BBABA4FCA9065827EB867172707AA9F7D7BFB66D2A21F9)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/d0VmFHzjTVW5_nLR51B_qA/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=A97EA8BA1698C098DE217F22ECA2AB92E5AE47687A258EC79D05335018A7D8F1)
