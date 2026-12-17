---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:865339fc1c4fecfd0070a05da0d7729791be7c67cb25bfc75e6d5911f5f97c61
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/yWFMxrMwSZucgJO8JWNB3A/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=2136771BAE3BA62D028D9214B4F8BD480A8119198A65B61C7183967929FC6D77)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/Ucn-TomwTCSGjw0YU2hrEg/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FC0B4863864E5ADCB3FC2E2D3DCCE90A3AFB4CA9463A578A4F475D6693409D9) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/heuDh-w4QL2ECxHf6N0GNA/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=4700F2C548339E75C0A817146D23DFFA341B2A5B10864714EF099018C7C9C1E7 "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/5XdevmxuTi6ThQJ5Qqu8Gw/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=12DDEECD00A25EBBB8BD051A42231E22C0022BEFE42FAC706E1962410374AB4C) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/ftBvT_yhSZ2Ehat7dKpmpA/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E0E8B0B47526DF938095957579BCE8F78AD91912AF28E85B1C55276686FEC5E "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/kEEuMaHeR0K3MuueiiBjsg/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EFF150F00D7832B1C3EE1975AD90681FF98BEF3F737A6FA6347A15A63674A9E) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/X0bsrH5YQZaWzuxnwYGX9g/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB14921F29B6088A888827E485B484EAB95115A1BBA1B08224B7D50EC27D422) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/iK18lCm2QqGdu139wqg9UQ/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=166A8D9471F43B552E2EB5C3887AEC74A7B75FE976DBC5A1B61425281814FE5D)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/i4RI6mj1T-GJtplo5z44kw/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=D56FDE1E95D0823A50B59C1C22A8550F8BD8DEE401D0E1C4042336357AAEC6E7)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/dx7EjnHQT32XuR-v66z7Dw/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA65F86B2CAA4DAFF3B44C4CBC92DB2989C69DE99C23971EFC86ACE4C0F5A365 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/2MQaioJ7SuyZldaNxyYzxA/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=250A846B9E76470E89CEF6080CE5337E3F2408F92479FAD9BC5808ADFD29615A) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
