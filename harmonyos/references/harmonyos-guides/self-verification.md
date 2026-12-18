---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/self-verification
title: 开发者自验证
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 验证应用数据迁移 > 开发者自验证
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:28+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:3b1a7f613a03e40192952a70c96ec032d8f3204fa7b499a149ff6ba59945b481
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/rL-K3IUfTU2Tl08y-F4AhQ/zh-cn_image_0000002838523961.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBEBC3B35D5E6CD1002544875AA5DDB09D3E1DE33BAEEBB6A4B4A24137CCC72)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/AJhdXsQAR0C_Kbz108Y_EQ/zh-cn_image_0000002810524060.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=26CC4A84034CDA5929984D31DC4836A2580FBD7F0FC9423EB9B393B79D5DD9EC)
3. 单击“复制”按钮，将数据复制到文件管理器的“下载”目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/uewcKBUOTPqizb5SB4dZ6g/zh-cn_image_0000002838483993.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=901888843CCA8193E27F76FEB65F4C146885AC5753504AEF32802F683F6486C5) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/4yr8eRimQm-jsNgXLrehvg/zh-cn_image_0000002810364066.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=E63377875C867057302AF385886EF5FA82CB39BBF3685561C17B75D1878EB36F)

## HarmonyOS NEXT上模拟验证应用数据迁移

在应用沙箱数据准备好之后，开发者需要先完成所需[适配流程](adaptation-process.md)，再模拟验证应用数据迁移。

1. 安装目标HarmonyOS应用到终端设备。

   **注意** 

   “迁移调试”工具“205.0.0.110”之前的版本，仅支持调试release签名的应用。

   从“205.0.0.110”版本开始，“迁移调试”工具仅支持调试debug签名的应用。请开发者升级到最新版本，并使用debug签名的包验证。

   “迁移调试”工具版本查看方式：**设置**>**应用和元服务**>**MigrateTool**>**版本**
2. 打开迁移调试工具。迁移调试工具图标如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/CNS8YHykRzyxSK8TI_UqaA/zh-cn_image_0000002838523963.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=D94D10FE9A485B212842BA5AD16B89B2AF81C52E36D7EEADB27B2325BF62A479)
3. 在“迁移工具”应用的首页，开发者通过单击“选择”按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/GGFvcN_JRRCqT_LExc3smQ/zh-cn_image_0000002810524062.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=30C8373A6B3BC64E6BEA85C2ADC791189801D9442160474FB3645563FA7608FB)
4. 在设备文件管理界面，单击“浏览”按钮，进入浏览手机内部存储界面。单击“我的手机”，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/1I_P_GVAQRGe8h_PGiZ65Q/zh-cn_image_0000002838483995.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC21B61EDDF907BFC18521147C1867B7715C514A9B7A8C7700E55CE0BBC2DB1) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/OceO8-hJQJuz0nVjh2Pwug/zh-cn_image_0000002810364068.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=D97CF3102AD0F1887D80DBC2A898804DEECC733F2301A741AC3E93A8F19A8D82)
5. 单击需要导入的APK应用数据zip包后，会返回“迁移调试”工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击“请输入应用包名”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/-41lzVFiRSubk9mSE5M17g/zh-cn_image_0000002838523965.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE74B598D188EB29F8EC4ECCEBB75397AC77F02E6B32F48D225A3B2E93A3596)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在“迁移调试”工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/G8STYJ6UQqeiHMEdmWsV5w/zh-cn_image_0000002810524064.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED3DE36B1F30B668168A441072A07361F0ED920BD2AF0748C48528EE93B9B983)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/LF0Gl8sTS2eqzpCjLdxazg/zh-cn_image_0000002838483997.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B8B018549D1FE79A2548D552DAD2AB4BBAA04A0150049D322A9D8C0BFDE377B)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击“启动迁移”按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/RqeMUoRmT9SpZ6-xeJdJTQ/zh-cn_image_0000002810524064.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=2264B148E3FD3FB5CF40B37209B2D27B650EFE646681A765E242BBA5B1991926) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/U5iCwT-nQjCHA466T7e0rA/zh-cn_image_0000002810364070.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=5408D8003CEF47F735231C602B6A247647A3E4677C7E2B048298F9486438CB05)
8. 应用数据迁移完成之后，数据迁移进度条上方显示“已优化完成”，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击“完成”按钮，切换回“迁移调试”工具首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   **注意** 

   **1、此处的数据迁移成功，仅表示“备份恢复框架”接入成功，APK应用的数据成功迁移到“备份恢复框架”需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配“备份恢复框架”的结果**。

   **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/dPIGF7NVRwWXYEv-_0SeaA/zh-cn_image_0000002838523967.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C46155731C057CF35769994787FA18AAF83D968CC85FAE7DB0508D4B8CB01F) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/ZQdJMi8TSYGDA25WSsTYGA/zh-cn_image_0000002810524066.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=10D589DA410C46F2D0A4E94C4052BD68EC5C9BDAE37B39D96DDDE76D1859D1A8)
9. 数据迁移失败的情况下，应用图标上方的状态显示“优化失败”。单击“完成”按钮，切换回“迁移工具”应用首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/iBS9tXARQqCVkOD2fpdJLA/zh-cn_image_0000002838483999.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=F981CD3A9AA0B24AC48737E2E325744F593CE7C98A6109EC5F2ED697A5C19744) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/1H2ax_1UTrCxszle5fGjfA/zh-cn_image_0000002810364072.png?HW-CC-KV=V1&HW-CC-Date=20261218T232728Z&HW-CC-Expire=31536000000&HW-CC-Sign=52F0A14630EEAD04C3F13E3055B98DC8EF251CA3F4073D981E05930057D80BAC)
