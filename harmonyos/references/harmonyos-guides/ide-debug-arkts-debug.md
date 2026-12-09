---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-debug
title: debug启动调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > debug启动调试
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:6d4845e60c1a38e67d3dc8e60dc2e2a4ad292430a88cffdc92f642248766f46b
---

可以按照如下方式启动调试会话。

1. 如果需要设置断点调试，找到需要暂停的代码片段，点击该代码行的左侧边线，或将光标置于该行上并按Ctrl + F8（macOS为Command+F8）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ITlPAoyJREq6TKZ61duocA/zh-cn_image_0000002821742705.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF3DDF7B527E0A7CD77B2EE596E2B91CF690A19659A828CA7BA34707CA7E9EB4)

   设置断点后，调试能够在正确的断点处中断，并高亮显示该行。
2. 在设备选择框中，选择调试的设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/KaaL_jJsQ5WqPRD8kt-qbA/zh-cn_image_0000002821822699.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E05DE0C30D6BFD1E1ABAA5B32035A6F3999E0715AF3569510E22103BC35730E)
3. 选择启动调试的配置，在模块选择框中选择需要调试的模块。也可以通过Edit Configurations[配置调试参数](ide-run-debug-configurations.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/v2W3O7mUQSSNFsoIVIJarQ/zh-cn_image_0000002792862794.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1EBD7FE456A3EAD9E81741FC985F62C60063F47DEC8BFEA9E348E42215B62DE)
4. 在工具栏中，单击Debug![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/43tF81NkTG2OOW_bfvSNMg/zh-cn_image_0000002821742701.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AD6E484F500FE13DE932F03A2AA500D90392C905DFF14687E4030EB2C7BDAEF "单击放大")。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/-8k9NHV0Rp64S7KauLuWlg/zh-cn_image_0000002821822703.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E32833EB77C020BD213689AC77D19C432B8806799F8E38B58054D9FA2920A4F)

   或者在工具栏中Run中选择Debug。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/qmokQq_9Q_qTnXQLvmHFaA/zh-cn_image_0000002793022764.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=D89A8C42ED433584524B1F7586AD6DBF7B6AD53CDB91AF8A81B41EEBA3F4755E)
5. 启动调试后，开发者可以通过[调试器](ide-debug-arkts-debugger.md)进行代码调试。

   如有断点会在断点处高亮，并展示当前断点处的Frames和Variables。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/7dUlT9KEQNaAhlChcM2-ww/zh-cn_image_0000002792862796.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD40FBD018A2842AEE7A98AC8C575E16D0F96D876B092C0197B3681559B26B1)
