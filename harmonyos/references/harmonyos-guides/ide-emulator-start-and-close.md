---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:4fb9ae04d3d6cf73d1eacb42b905c796271daa85776b405ba2b7be786208c822
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/0ZG_sp3yTVG6Iu61CZQFzw/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE6814A71E3C87C056B93C5F8F051C4A3AA686E210B74DC33A0B97C60B971505)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/fclZs4_dQq2fNuqXBdY1Eg/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFA402401BF0E1E1926A1F16394B45E01399031F3DDB4D07043E49EB99B5777A) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Zt1GaoJQQjinQMrV_D7U3w/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=730163C9596645255CFF1CA3F8AA42C0C8A2B9FAF110552067C22343E043036E "点击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/hvclGYZ9T_uJodtM-lryXA/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E9B9062D7153C4ACA994C6ED328B9069E7F594ED54D654C8D96A739D945112) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/q5xEL0RnTyebOweOvFD-Gg/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6470B17A8F3A8F50AD1EC544E2BC15ED7AE9F09622DEC43655CAD16C3A3FAB2 "点击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/fFHp20jtSruGftQrXuV6ow/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE079E29B54E1CCC64F491BE2D63103670F28AEDD9E122BCB0F097ABF5C868C) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/I-mOIYDGRoCM-wHawIuSbQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4737110C1F6362FCA923AB3A55CE7FA63EEF90F6625C019C4B613E37210C52D0) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/yZ7iSNR5SMSa6I7Hak98ng/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=5732713CB78E1054E4764F5DA1B85EB78F1F227804F84E6BCADFC4B2530FEF50)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/_i1E33v3Qwmit1lr_VIf4A/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F3B305028AA49ED6DAF151F1E076AF9AF521C23FCEDA02479E7D6F901CBA9B0)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/xsh-JA9PRTWYE01bRdkdwA/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC4235F1121662CDB47C16E325041B957FCB1867E2235A308EDF26EE1201AAB "点击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/abdhC7gOQL62woHXbR2nnw/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=46BA62D689E7D1D62103CAB0340C66DCAD4C7E9E4146918FE00C8655A1894D8B) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
