---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:45+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:b279a8e558a9ef91c81ae367158fa933e8353f7b7662dab46aad5c144237733d
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/ugQ0a7joSmqO2O79_LXv6w/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3395A68F22B6412B254D4B100C224C9B4AE3FD0417A0AB11C0E887E2EF2EFD)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/HGpL66uKTCu5WJ3E10GQYw/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CB288AFD0A81F919F84FCAA046C7FBBA4DC43C5B039AF3AF186BFA32A771890) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/N3aM8UchQF-2_RqifDPg4w/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4674A106F0870668B12AE2832916C1D04BA60049363DA72C2BCF52070491511 "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/L-CoGeW8Rn68qLWwa9kVyw/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=6608324FF0AA6D02904FA6883E7267ADFBC66EA5E171EB2C00E600773E4B3D4C) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/vtCG2cHLRuGKCR7gajLH2A/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AB1FBBE18EB681965250B161982C6287A5B1CFFB4408912D7304233D2397438 "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/j-FmiFvdSLmLPuBPW8yobw/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A07D6F6FDFBFCDB3B34AAC7E5E3B0EE51A5C0D64E51219D7A3714772C2E4C87) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/9U4CdvhISE66LvusjHPpKQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=82648FF131245947843C0B05802034BF7DC9C1DFBBA1C800B21BF654C107599A) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/RKcB3g4RS7WaaCK1NHyUFA/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=478711AED246019FADB38BC70A707E43018AF478028EC6617DA1793FA5455FAC)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/bomNXpa2SD6FxsduIvv3MQ/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=61E4016E5C6F719C8BC948569C6F387A09DEBAA153FC36CE3A554D813CF47C42)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/eodj2UhqSVa11YPfWh61Xg/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A532A3ECA136B37168966BBABE75F76AA97F0BB6CBD24FDD49EAD62DFDBC582 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/H4w7p4iZQw6X81h-juoIEQ/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=39BE85CE7C6F031EA49B185BCBB986EE1CDA47AE55F65D93B22B42503A1782C0) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
