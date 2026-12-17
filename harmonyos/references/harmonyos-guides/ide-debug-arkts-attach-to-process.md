---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process
title: 等待调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 等待调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:89515e4080fa5b3667dd5f16041e96c70f1335a43ea4f2241dcebbe6439f94d5
---

开发者可以通过将某个应用设置为“等待调试模式”，需要调试时拉起应用，即可快速进入调试状态。

**说明** 

* 应用设置为“等待调试模式”后，此时如果启动debug调试，将会取消当前的等待调试模式。
* 设置“等待调试模式”前，需要将应用安装到设备上。

## 操作步骤

1. 在设备选择框中选择调试的设备，并点击**Run > Attach to Process by Name**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/OrhRl_mJRj6Sxzi1svMRqQ/zh-cn_image_0000002821743883.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCD5D51AD25813D65EC24FF4A6DC52E21EE83DED4305A8877D3F56EE1A68D69A)
2. 选择需要设置为“等待调试模式”的应用（默认为当前工程），选择调试类型，点击**Attach**，即可将该应用设置为“等待调试模式”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/u6atUEoHTo2x7gBK6cu1Ig/zh-cn_image_0000002821823887.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D7CD88FCB694630A46632A985C3BCABC87A0CBA58E139D3BD3DCBC00D1C345B)

   此时DevEco Studio底部会显示一个等待进度条，在应用被拉起之前，一直处于等待状态。可通过进度条右侧的取消按钮进行取消。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/JBb8tpsKQN2jWh6iqD4Y8w/zh-cn_image_0000002792863980.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB620ECBC396DA975B3B14FBD98FF4F12EDA690CDEE4D81BC0B6A60AC5F095CB)
3. 拉起设备端应用，此时将会进入调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/2Wx250pSRHqiaU2e0wpZ1w/zh-cn_image_0000002793023942.png?HW-CC-KV=V1&HW-CC-Date=20261217T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=2442B58776669C657ADFB6B6C1B90E5460C49C41EC8C416DC20D9C5636D1EB79)
