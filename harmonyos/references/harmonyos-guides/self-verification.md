---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/self-verification
title: 开发者自验证
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 验证应用数据迁移 > 开发者自验证
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:14+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:e28f061484d820103e1b35af90628b8687d6bf204fcf60e0a2bc40e470c61fff
---

## 简介

在开发的过程中，当开发者完成所需[适配流程](adaptation-process.md)后，可导入提前准备好的APK应用沙箱数据，自验证HarmonyOS应用数据迁移适配结果。

在HarmonyOS应用适配完成并上架到华为应用市场之后，开发者仍需要将终端设备从HarmonyOS升级到HarmonyOS NEXT，[端到端验证](e2e-verification.md)应用数据迁移结果。

## 开发者自验证流程

### 应用沙箱数据准备

请自行构造APK应用沙箱数据，并将构造好的APK应用沙箱数据按指定格式打包成“{APK包名}.zip”。

**说明** 

在打包‘{APK包名}.zip’文件时，必须使用UTF-8编码格式进行压缩，否则压缩中文命名的文件时，文件名会出现乱码。

| **APK应用沙箱目录** | {APK包名}.zip目录 |
| --- | --- |
| /data/user\_de/{userId}/{APK包名}/ | {APK包名}/de |
| /data/user/{userId}/{APK包名}/ | {APK包名}/ce |
| /data/media/{userId}/Android/data/{APK包名}/ | {APK包名}/A/data |
| /data/media/{userId}/Android/obb/{APK包名}/ | {APK包名}/A/obb |

打包好的“{APK包名}.zip”解压后，要满足包含一个“APK包名”根目录，根目录下包含对应沙箱目录文件夹，文件结构如下。

```text
─com.demo.demo
    ├─A
    │  ├─data
    │  └─obb
    ├─ce
    └─de
```

1. 将打包好的“{APK包名}.zip”推送到外部存储设备（U盘或者移动硬盘），连接终端设备和外部存储设备。

   **说明** 

   当前终端设备支持识别NTFS格式的外部存储设备，请使用NTFS格式的外部存储设备连接终端设备。
2. 在终端设备中，打开“文件管理”应用，长按选中外部存储设备中的“{APK包名}.zip”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/bkOaRCQNRJqcvuy2zgE2ig/zh-cn_image_0000002805985588.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD4460481B519F645BA0A074858D92E47A827669E69F6A42E7F04A334F54302D)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/mZLj0qCLROOjwGGRQULkwQ/zh-cn_image_0000002834465271.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B23FF73EF2674F01298233BF74ACB177007FEC07345C240496BCD1C2D4E1E16)
3. 单击“复制”按钮，将数据复制到文件管理器的“下载”目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/9MHqO-WERAaRvH3GjV65_A/zh-cn_image_0000002806145522.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B40996BC40BDE176D88270DC82253ABFD62887FE612FFEC7C1E1DB0ACEB2432) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/EHETnYxgSTKEFXOhg25WJA/zh-cn_image_0000002834385279.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=310257D723C62B569B2FA3E91DD2BE7A1773FB6135277C66EA0C4280FD38DBF1)

## HarmonyOS NEXT上模拟验证应用数据迁移

在应用沙箱数据准备好之后，开发者需要先完成所需[适配流程](adaptation-process.md)，再模拟验证应用数据迁移。

1. 安装目标HarmonyOS应用到终端设备。

   **注意** 

   “迁移调试”工具“205.0.0.110”之前的版本，仅支持调试release签名的应用。

   从“205.0.0.110”版本开始，“迁移调试”工具仅支持调试debug签名的应用。请开发者升级到最新版本，并使用debug签名的包验证。

   “迁移调试”工具版本查看方式：**设置**>**应用和元服务**>**MigrateTool**>**版本**
2. 打开迁移调试工具。迁移调试工具图标如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/8YlQhYTZRt-sOKJEwpnySw/zh-cn_image_0000002805985590.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21E2F97E8BDD3DA89CBC5931D10DC4226CC31A4DB1117CB4BA87424AB1CC08D)
3. 在“迁移工具”应用的首页，开发者通过单击“选择”按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/R-3kWEhyQBe-QbLf6KZlwQ/zh-cn_image_0000002834465273.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAA9D3114F79E67164671B94FA7954BE7570FCAF8538A34CFA346B067A557971)
4. 在设备文件管理界面，单击“浏览”按钮，进入浏览手机内部存储界面。单击“我的手机”，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/PQ0F8JOURJyOdgUa3I5rlw/zh-cn_image_0000002806145524.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=360D218732670DDC41ABCA22A438A8BC4335CF085E92F02E97A515DC4EC221CA) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/0zQSseZpReWTOXVU1eeYgg/zh-cn_image_0000002834385281.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=00390F2620E82A72486348719D451A14AA5E1A57CA6E56B7E74CB58BD2D84DE4)
5. 单击需要导入的APK应用数据zip包后，会返回“迁移调试”工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击“请输入应用包名”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/FoM8qihHQxS2wP8uE95DfA/zh-cn_image_0000002805985592.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0D5D35389F8EC219887DAE8B7FA39E626D1B3315694F484A478FC1B278D4431)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在“迁移调试”工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/rURx2Q-uQ2Olr8T9B6EpKw/zh-cn_image_0000002834465275.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A7536E26A0BB3FB2224BFC7628A24A03C4E408890356B9D342392241342125A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/gxepqSsGRYmfEzNtJNUY2Q/zh-cn_image_0000002806145526.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ABDD24D081164397CED4E2C70644FC62BCB200B1FEDDCA5D23A1BF1D9BD5C0E)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击“启动迁移”按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/T2S8D8hoQ_2IkWT4dLKjgQ/zh-cn_image_0000002834465275.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D87BD005F5C8D212875EC8E0E0BCB0BF6CA92F218909455E1BD78CE1439ADA) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/TDwGUhzMQj6rGXiEiSCX7A/zh-cn_image_0000002834385283.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=13A9634E64B5EF274FFB4A77F66F535EB52CD2DA6F061280CA49A00ADD0F8ABB)
8. 应用数据迁移完成之后，数据迁移进度条上方显示“已优化完成”，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击“完成”按钮，切换回“迁移调试”工具首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   **注意** 

   **1、此处的数据迁移成功，仅表示“备份恢复框架”接入成功，APK应用的数据成功迁移到“备份恢复框架”需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配“备份恢复框架”的结果**。

   **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/h02r1R5bQQqgx-YbeArJGA/zh-cn_image_0000002805985594.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=871ED53C943EBFD83D6511264C70573A7C53E90DA43D4E544B62DDA4297C47A5) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/5ZuaokGSQw6bisje7I-Dng/zh-cn_image_0000002834465277.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A5D547F5E1EE1612C9913C9BC674A7A673FCAF175E19228D4C646A0EBDE7137)
9. 数据迁移失败的情况下，应用图标上方的状态显示“优化失败”。单击“完成”按钮，切换回“迁移工具”应用首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/rDdWzfYERCa6AoYalgGqZA/zh-cn_image_0000002806145528.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EC72095887B815E89DD2E81631D29543819C817BD4B7D10BB6B26F3DE424889) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/CiXZh6JbS4ysscl_2akpPQ/zh-cn_image_0000002834385285.png?HW-CC-KV=V1&HW-CC-Date=20261215T145714Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B0E8F818EEB1C8D6B5C7F704A094A72F60C223B9904243D67F887733F958BA3)
