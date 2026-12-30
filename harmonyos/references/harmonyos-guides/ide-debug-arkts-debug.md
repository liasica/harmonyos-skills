---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:36+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f2f921a1f2bf3123575af5f637c83f15a612016ef492abc03fc577c687c4c961
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/jAvc9p22STO-v1VAR3wXZA/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CD5A36C04DF1DA46BBFD65BA7D1039D55AB9E2EA3499693BC722C1CCACD4C03)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/hKKN89RZQeq7e7U7oQtfwg/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=304F98DE1351DEACA2E8F72D8F952FF460701202921E58708AAD76A545D9374C)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/K0-nxux4S96eyzj8A13m1A/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F94DDB9BEF885BC681C3CF78157610E6A99A7DAE827FD191ED8A08E155F377EE)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/-5ugTiVtQ2iI5xsosE2zPA/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3C0716EEE868A8F14427445612931BD792A9A6D23213BCEB2E0ECA2A143273 "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/bfzDz-hiStCn-MDO1yDZxw/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF2E089E8CB745B50AB253F678E04AD253DA80D7A69CEB6AF43627057B3BBE1A)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/LnT7AzzwRoqfjRGdFUhKKA/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=781511C072631127557A7CF9F2CDD2E48B1E39277E5159B5EB6903338F77EFDA)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/u-wpEnMWQn2d9H19fVwCTQ/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3DBF08CBA7902FCABF4E857AB84330687786FEF140CCA305C3D4606FCEB2753)
