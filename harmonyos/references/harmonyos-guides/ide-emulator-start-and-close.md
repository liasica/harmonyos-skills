---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:7365dec6a0dda0ec8dd2e645a5096e9af3d4c0ea764fba2d7e8d5711b0c587df
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/VhtUU6bpQcW-iTYsj14QfQ/zh-cn_image_0000002838709789.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=154B81E47DA23653B12FFE10C2EBE4FA756671720A5516FB11CFA1783475572A)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/NOsUm3jBRZaIacpUJTTNQQ/zh-cn_image_0000002838709779.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=110EBFE333D9BEA1ABE05676F73A4B86ED19D8B4889DC2E78753809C50ED6B97) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/IA5WTk0UTU-IKOijXxXR4w/zh-cn_image_0000002838589779.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=282EB9855EF7FC86E73627ECF7F017849D51FA895F64E6614E9BE1D07478669F "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/XI4zeTmNS4CTCOB8nQZjtw/zh-cn_image_0000002838709801.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CE7410D85CEE07E0F3028AFEEB8D0303CBA80C19CF83D706DE2BB09DE4E65CC) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/iojIcuBzQLm03kvwLgyU4Q/zh-cn_image_0000002838709795.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BC9154CFDC75D130F5B5B4A79E58D29673ED773098364CFCC3C8CD39432F087 "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/pZ_Vq1W3QYOKVWQZSJfYAg/zh-cn_image_0000002838709797.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A311325B8DA0F5918F55AC0A848271D59985584115E97201D36F639310C72E) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DV4AiiRrTDuOUgEWD344zA/zh-cn_image_0000002838589785.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E35ED1DC7A84D5F5B37362197EDFDDF187400435953C63F9F4A5943D985E32) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/G3B06fVDRUWWjXfhtaIVaA/zh-cn_image_0000002838589751.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C0D208636E7C7E0E0FFE3316F5D1750792F2C43904C434834D9F6130B0A1EC9)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/BM6EcUrjQbW4yss2rB72bg/zh-cn_image_0000002838709767.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B7A255B70187A06F3E67CE0222846ED503B8D59859ADC3ACEFB70948974DB0)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/kt4j-Z7US4SptKlvJSvh6g/zh-cn_image_0000002838589781.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=41BFB0771AD39FF1CB5862B361C7F3E7B3F1C4FC351C17EBBC7DD2C394A1D5E1 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/yoFpKwVyReer1bdRet0txA/zh-cn_image_0000002810429846.png?HW-CC-KV=V1&HW-CC-Date=20261223T001543Z&HW-CC-Expire=31536000000&HW-CC-Sign=3823DCA12A3DD6B0CEBB5DA7441813C1037EA7FB09CB3859C17251735B9CD4F2) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
