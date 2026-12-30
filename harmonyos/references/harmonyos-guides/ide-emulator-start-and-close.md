---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:36+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:d89c7baf2d8fa4bb89e48356e229abf842ff84182d160a5cb348f18e7bdc70ea
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/uRw-BRnXQlKTFITliWenGw/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3BE8FA273B9DE9184A9D74D51E93A1C1CAE94A8823596FA98B42D2411D6163F)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/pD46QYAZT9Sncpo7-39yjQ/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=8615DD2F6171E92C363BC4E75ACD57134E95ECF8595265B2C06030F7B676BFD8) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/gX5lPGA8RwOSmjazotIonA/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0FF2081557EEF6B9E5AC6D0FDEB29EB5EEDE523DD317FCDCB6C7740BD2394FC "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/KPv8SRHfQv-PZo2hY5AYwg/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=53DC251DD7CB118B5BABB9394FE42A86D3D25D090788072E587441CA9201CC2D) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/hwBt2ma0TQSBoc6HchEJkw/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C592D8EBD2ACAE91F063568845D6BB21109466A282611E62FF0D5423A07BAE1 "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/y3FEWlwdQ6Ka4BKSjiq__A/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0085395DC87363C6BA01B555FBAA5A3C5F6B0926034CA7A35598FD650D06190) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ifOj2KLTStKlTkjuTb3xFQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DA9E9D41A69D72479FFE94C5AC27CD5CC1957312B7F29EF4E8623D8CEA9868) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/LC2Al3NXS9eoIN3SZoPssg/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A392E0F6492210119E23C1D0E8DEFFC87D72071DE4958CA2DCA1EF9256DE09)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/BO2a-KIZS8SMY1oTBR26rQ/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F4AAC15E733FEDF3972B0F7C17E4EDF2D83A970E33F24E0C0FF5E5648F83D99)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/rkS-bZhpTtOFuZ59sYF60Q/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=62E92FBAD33BEEF67D1D9D063D30EE918F9557DCA62368FFDD9EFABDB5E35BB2 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/2w8aZ3gXTrqze2EliPgvEQ/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261230T011636Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4C5FAD7D5B6DF4F95C51035951AC5B33271D1D4DA85C96C68A97E6A1F9985A0) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
