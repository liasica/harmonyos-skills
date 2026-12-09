---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:d2a7b416a7605fbe1b70aa1ba3a4f9b58d7189f3267cc12e713c5639878351fb
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/iyT_6WpSSQWNz1VcZ7ig4g/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=059C37E8ABE29F96BD262C7E985F2875F78F4A34068E9573DE71BDD01EF1ECF2)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/jnKtLWJISNClBSmiW9H_Yw/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1FC347ED38F53D3D0F66F727B3811A24D78544D21EDF225352A2C020F8098B9) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/2eHJGPQ8Q2icpo23SDS4RQ/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFE020B170D6014ACBB3A6880FCE792033815CC95807EB94A30C6708F99E4350 "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ROpk9STJR6mPh0jdwAPHNw/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=B069EFBC96E67CB3D6065955C9CA2184ABA55F8FA1DD5D6F3EE9F7CBADC4558D) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/HECgzAx0QsSsb85XC7NEMA/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C271D97C8AF6ABCD9EDB2C0AA272B21CF1BCDB25ED1D80758DEF79C98C9CFDD "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/NKatxiFVR-uLwdkbWmif-g/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=965CE841E2EBB90BF60B2632658C1A278EB057EBAF599239123AA7AD10A3689F) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ktqCi85jTHGwzUBo3GWUVQ/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=86B8DD1CA53DF9B2FB571D936E60E02E3A79B40E0D5193830A67C580CEA8F612) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/3XD1DIXER324MTaiS2HUBw/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=44590C8175C111DBC6FD847CDD3656CEEF2A2260DF09C4B69687869F5BC0C54E)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/JMmQKf3YRnepPQfSJ2KVgQ/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15D5295705E69E5704C495791693604F68C6551FB053F67594026EBFF6B6918)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/2JSQUlwWTaW10eX2YlAw6w/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=71B3E2B10EC7D0D767F60992CCAFB45B71CAEA5CA4A0AD3C1858B40720E1E078 "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/eixxJgV6RxWbPigyw0fhtg/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=90BE2DDC0BE0B1A96ABAE9548A22D0BCFCAA4763CFC59E75ABB6B38B8C4AE3A8) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
