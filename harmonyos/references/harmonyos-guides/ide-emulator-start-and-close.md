---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-start-and-close
title: 启动和关闭模拟器
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 管理模拟器 > 启动和关闭模拟器
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:2ec8ed67d563ca5aa8d82176cabb37e542519fd6f78b0969d85fb7796ca99155
---

在设备管理器页面，单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/3877kmYBRo2Mt6S3l7uqCA/zh-cn_image_0000002793022068.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=989D1A07319116BC8C806B39F3A90D17ED3BEBE21839E077E66619CB4D8607B1)即可启动模拟器。模拟器启动时会默认携带之前运行时的用户数据，包括用户上传的文件，安装的应用等。如果是新创建的模拟器，则不会携带用户数据。如果想清除之前运行时的用户数据，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4RsXau8BRV2cryQ28lSFBA/zh-cn_image_0000002821741961.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4D72F1AA71C45EEECB05F2EA707C61D35A2B82DE39ACD609C19EB125DD29AB3) **> Wipe User Data**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/7UTc4Zh3SXOoB_gLLyeSsw/zh-cn_image_0000002821741971.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=85EA16065B753A508CCFD75983E8F25A1C199F3DAAB6C3364B05DE16E1A79A8D "单击放大")

从DevEco Studio 6.1.0 Beta1版本开始，如果创建模拟器时选择热启动，则启动模拟器时会加载上次关闭时保存的快照，启动后会恢复至上次关闭时的状态。热启动后，多屏状态会恢复为单屏状态。

从26.0.0版本开始，如果热启动后出现异常，可点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/_4Iop9jeTDCHsAXlahrsHQ/zh-cn_image_0000002792862060.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B40FF4BA6DCE38E194D354C3547952A4513D71DA0AEF4A155A4B4D75378D1662) **> Cold Boot**，本次将以冷启动方式启动模拟器，并且会保留之前的用户数据，关闭模拟器时仍会保存快照。

例如推包运行后关闭模拟器，再次启动时会显示在上次运行的界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/F8Ga0wf4QuiMahF0xTSJKw/zh-cn_image_0000002821741993.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D6182F102CB5B06F5E5FE33551D7255450DED67838A1E861E2474B18AC9B899 "单击放大")

在模拟器运行期间，可以点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/SSI46R7LQsO_0JJLQ3e4fA/zh-cn_image_0000002793022030.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4FCA1631F98BEF4D562CB485508850A7C888C13D392175354B58D68D48FFB47) **> Show on Disk**显示模拟器在本地生成的用户数据。点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/iCfeC5MYSNKW9uLudd3k5g/zh-cn_image_0000002821822015.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89673A493BE5067F021E3A61CCDD9BC9F1EA8008EDDBE46E9774D5220AEDF5E) **> Generate logs**可以生成模拟器自启动到此刻的所有日志信息。想要关闭运行中的模拟器，可以在设备管理器页面点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/6wntFSGRQqyelLQ6DVKf0g/zh-cn_image_0000002821742001.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=7073606D26D6D7738F938F5AE64B14EF9555B67B8C9148A08F5D7E323EEE52E4)，或者点击模拟器工具栏上的关闭按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/X_mZhaCRTUKyvQ5hUKL7lg/zh-cn_image_0000002793022048.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A6E2984CED6EF0930CE9F6C61BB7926BDD4CFAE1C31B1E1FCD218052421F7F7)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/kcDKWRViTRmEygGksKT3qQ/zh-cn_image_0000002792862098.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0E962727B7DA4FFE3705F5EBF5E91374EE00E20E4F2E8E01784D3C463A285EC "单击放大")

模拟器关闭后，点击**Actions >** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/mNpoV4KNQ9mq4izgVgbqEQ/zh-cn_image_0000002792862146.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB18FF673FFBE30E23CFDD68175BDA046B9E4310BC048B3EE95B1269A4CF5464) **> Delete**可以删除模拟器，并清除模拟器的用户数据和配置信息。
