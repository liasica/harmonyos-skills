---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/self-verification
title: 开发者自验证
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 验证应用数据迁移 > 开发者自验证
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:31+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:08479d75e0d50887ee4c72511e49082f1036d964cca83dc03e0563d53868dbea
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/JhBNZWZvTIasXKiPx3TuwQ/zh-cn_image_0000002798151840.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B96B4EDE4EF5131F65CEC26169FF722A36DE35964C1067CBA2B0B1C6E5BE47B)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Md0iebdnQcazbc9p_91STA/zh-cn_image_0000002797991910.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=97BFF7E43EABB1524AA1542CEDFAEE7BB0C2E21FB564A97CDB9AD9F24234D014)
3. 单击“复制”按钮，将数据复制到文件管理器的“下载”目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/0jMnADdxTSqrFa4GJTtsUQ/zh-cn_image_0000002826631781.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=863C9AD3B5DA7F8443861CB351A047859E390E023D775C70F7F884C1B6E07237) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/PWCqOTtGRKaNUFH9wf3xXQ/zh-cn_image_0000002826511839.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A71CD748207925177EA0204194BDEED66284D6463C30BE498ED717815E29D4C)

## HarmonyOS NEXT上模拟验证应用数据迁移

在应用沙箱数据准备好之后，开发者需要先完成所需[适配流程](adaptation-process.md)，再模拟验证应用数据迁移。

1. 安装目标HarmonyOS应用到终端设备。

   **注意** 

   “迁移调试”工具“205.0.0.110”之前的版本，仅支持调试release签名的应用。

   从“205.0.0.110”版本开始，“迁移调试”工具仅支持调试debug签名的应用。请开发者升级到最新版本，并使用debug签名的包验证。

   “迁移调试”工具版本查看方式：**设置**>**应用和元服务**>**MigrateTool**>**版本**
2. 打开迁移调试工具。迁移调试工具图标如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/LUoALqmbS2qISdH3U3MfMA/zh-cn_image_0000002798151842.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=08262E4C328DAEBB1DFD9A10C600CFC90EACFF83747DB705A01D5EE7701A3AA8)
3. 在“迁移工具”应用的首页，开发者通过单击“选择”按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/eeOslBq9RnG15eS8E1FReA/zh-cn_image_0000002797991912.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AFE35AA3B1DF5632EEFD50334A8672CC8543CAF04F2144EED69B21744460F0F)
4. 在设备文件管理界面，单击“浏览”按钮，进入浏览手机内部存储界面。单击“我的手机”，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/mTFaWXsnS4iEnJeDK3fsfw/zh-cn_image_0000002826631783.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=7412F9FED4EB400A8BB412AE9A6E9F65D4D0E81090AB2FB4617823C137292163) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/9UEPFSCDSYmAZCXZPaXqfg/zh-cn_image_0000002826511841.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCE451DAEDF00A71FDF60EBB613A67A21B672D2188213B98917663E8948CF044)
5. 单击需要导入的APK应用数据zip包后，会返回“迁移调试”工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击“请输入应用包名”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/c5Z11_ngTmaWOTTAntJSrg/zh-cn_image_0000002798151844.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0560DBEAD06363A4F98C10E77D1C6940736567D4AA8C23D465B4440284FBCEB)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在“迁移调试”工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/IQNukCQORVKuFj0pM3G9XQ/zh-cn_image_0000002797991914.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=76622A62FA133F71585C487F93B48DEB278166DFF65BBD754B126A907A866BFE)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ITBwIBH5QYCRehypULy_tQ/zh-cn_image_0000002826631785.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AA1E2D1C77433F57A03C3B0E21E392FABB8DE1AEBA983CB0E5C8E6F1C50CF15)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击“启动迁移”按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/XAboOKC8T-qsGIsHhHqyLw/zh-cn_image_0000002797991914.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=622750DB7EFDFC504AEC12E7B109059DD0CF3F29AF9374DDDCAA13BDB0102101) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/HTuuD8WgR8uP-fDva6r1OQ/zh-cn_image_0000002826511843.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F30B2969C769F2BCD79BD023A96E2804403D6C1CC2F946A30628CFF0DC9159A)
8. 应用数据迁移完成之后，数据迁移进度条上方显示“已优化完成”，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击“完成”按钮，切换回“迁移调试”工具首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   **注意** 

   **1、此处的数据迁移成功，仅表示“备份恢复框架”接入成功，APK应用的数据成功迁移到“备份恢复框架”需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配“备份恢复框架”的结果**。

   **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_dR-SK86SoWxMAM93oCJGQ/zh-cn_image_0000002798151846.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=9782E65EBF486418DF64DAE1D9C28F4549F2D9ACBC4F343494C4C16C61D87C1E) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/idWM23OLQ3ei8Z85Of-WaA/zh-cn_image_0000002797991916.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=93F74758E84337BF55D381EB77AA70510F4792C2E318E5048F37D2302F541F67)
9. 数据迁移失败的情况下，应用图标上方的状态显示“优化失败”。单击“完成”按钮，切换回“迁移工具”应用首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/gZcFkvB9QKS2q4_zIlqZsQ/zh-cn_image_0000002826631787.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=7620BD0D5D91CC7DD6A0ABF77E6A367F7FED442A35502784EC137B41C001291F) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/DdV682ywStKgpYMx42vWAA/zh-cn_image_0000002826511845.png?HW-CC-KV=V1&HW-CC-Date=20261201T091930Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A0FDA6BEED603D9CCD71F761A947B7F9E7B6A6CEF392BD00858B300619DAF8B)
