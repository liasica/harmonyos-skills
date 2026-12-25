---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/self-verification
title: 开发者自验证
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 验证应用数据迁移 > 开发者自验证
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:34+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:18db4b79a6132b9580a2cfa35050376e3c96536eaf9bb5291abd41234fa489ec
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/krkmG3NMR7uuwc8w98ZsdA/zh-cn_image_0000002812585208.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=466CB5342CB13AB084B94BFE644EC6BBCE19B5B6AE6F37D147EF922B807046BB)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/smrSOqcZSnylU39GiT4DQg/zh-cn_image_0000002812745210.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=538C0CCE35D84634ECA12D84C73391493D57B14247C9BE9B21CE6C397125A71E)
3. 单击“复制”按钮，将数据复制到文件管理器的“下载”目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/cLCw6Q5qSwesIRd7U-FWyQ/zh-cn_image_0000002840745055.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A04D5ABA84EA2017BBFCCEDACD1426CE70ECC89FFB6B5A221EBA0117AD3A189) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/ujNCrDmyRtSAw9caRERzqA/zh-cn_image_0000002840625063.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D00D917E40327AE953A1022D2458DB97D1AF0403FD15E7CF3D55504EE7D063)

## HarmonyOS NEXT上模拟验证应用数据迁移

在应用沙箱数据准备好之后，开发者需要先完成所需[适配流程](adaptation-process.md)，再模拟验证应用数据迁移。

1. 安装目标HarmonyOS应用到终端设备。

   **注意** 

   “迁移调试”工具“205.0.0.110”之前的版本，仅支持调试release签名的应用。

   从“205.0.0.110”版本开始，“迁移调试”工具仅支持调试debug签名的应用。请开发者升级到最新版本，并使用debug签名的包验证。

   “迁移调试”工具版本查看方式：**设置**>**应用和元服务**>**MigrateTool**>**版本**
2. 打开迁移调试工具。迁移调试工具图标如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/enfz1YkiT_aYr_qinVB-tA/zh-cn_image_0000002812585210.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B735A00A6B760C8B2195A23C15E5AB6C74CA134F9D32D9BEBC7A64AB7350DA2)
3. 在“迁移工具”应用的首页，开发者通过单击“选择”按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/NGR8LjKhSDSk2th-cCofxw/zh-cn_image_0000002812745212.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D410379F60493727D7522213C9FC441863C5ACFCE9D69C7A8BBE58AFCD63A30)
4. 在设备文件管理界面，单击“浏览”按钮，进入浏览手机内部存储界面。单击“我的手机”，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/nrXdHSe_SxKZ8aLY7GHSZw/zh-cn_image_0000002840745057.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B34B47EDD5CBDCDC9676A4113D33CD763691C58649196135D457DFEF37768AB) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/-RlE4l5RSni8xHwmww-Eug/zh-cn_image_0000002840625065.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=39D2B5DF21D65A5FA50D9F4C4B65CDC8BFCF4054403AFCE0F78257F63C7EA186)
5. 单击需要导入的APK应用数据zip包后，会返回“迁移调试”工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击“请输入应用包名”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/wuqqvqsvSiSdS-nQeEhg1A/zh-cn_image_0000002812585212.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=B86827DF878562AFB6F2BFDB0E01964D55211CD37DE398AA9919A0F769D22CD0)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在“迁移调试”工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/je-tPVA9SbCU9DqlvueqPg/zh-cn_image_0000002812745214.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C1FFA10A5BA32A3B4AF9D4831027ED0ADF5DB5CECA0004E593F402855741F34)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/j8K_5QPBSQWM8tXImIhl8w/zh-cn_image_0000002840745059.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=75BB586979A120CD813F98EDD7BCE3BD932F6CC55FA350BE4CB4EE2E07CFCAD7)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击“启动迁移”按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Hr7WkEvITNq3hq8WKAScQw/zh-cn_image_0000002812745214.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E42EA9B5E31A4733FE3E92FAEFD635D51671DC27CF7963CD66F8EB4DC0A710D) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/P4snVdVdS2G5t9umAN98XQ/zh-cn_image_0000002840625067.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B86240DED68C88157B3EAC97AE506DA4B8037FF1E004257B81047032FDE8A40)
8. 应用数据迁移完成之后，数据迁移进度条上方显示“已优化完成”，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击“完成”按钮，切换回“迁移调试”工具首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   **注意** 

   **1、此处的数据迁移成功，仅表示“备份恢复框架”接入成功，APK应用的数据成功迁移到“备份恢复框架”需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配“备份恢复框架”的结果**。

   **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/zVFJRU6qS0iMelj6a0pGEw/zh-cn_image_0000002812585214.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ED54BEA0D7F94956E2C909FA6C1E11A4979CAA66D6A578259596D2B9D0BC9CB) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/x2QOgnboQA6P18BHh8G2tw/zh-cn_image_0000002812745216.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=61B0EC64B4D676EA05FE42498B3A80FC4F700A25B9654C1732901438776E9EF1)
9. 数据迁移失败的情况下，应用图标上方的状态显示“优化失败”。单击“完成”按钮，切换回“迁移工具”应用首页，在下方的“迁移日志”版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/iwwQPRQ6QbWq6NbHypoIgA/zh-cn_image_0000002840745061.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=5658B95B08AD745FC80E2D352DC40075864BE2D5CD6524A2C7EB6B472E99DDF2) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/v0lrDRt0R2WcQ9PT7njxhw/zh-cn_image_0000002840625069.png?HW-CC-KV=V1&HW-CC-Date=20261224T235933Z&HW-CC-Expire=31536000000&HW-CC-Sign=675B1E9317764BF3ED3F1A5B86543332B58A3A27C4D2C36D2F33ECBED83FD1CC)
