---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:41+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9677de52091c141ca7e49710c67b45d03a2bd07e11dce77b784ed93d6740500b
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/S8m-xTymQsGLmCMp3IX9ug/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=B317223925842B4F1815739D5909F7389E337568F09F3CEC0F52CA2CDD0A2900 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/GC-zgcJBTgSl-CK2xhG4GA/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5F41B3F351800E8AFD331D7E664808029D2BD378784EDB116A8E3DFA0698F20 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/vCmLD05dR3q8ftSF_TcVTw/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF567EC805A1E8511F39800689D55EA07468BA0C7DF4D521E1594B3E3D1CE9CF)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/kmnV2BxzQiWT9JpjGSPjuA/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=358FDA4E10C85F2E64AACC8DDB896CDD474E5D1CC63882D571E34CFC772D449C)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/jB9MT-B5R-G984K65GCbtg/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=19522A3D4678D3A043711B76052A4D922E71260394AC52281AC6BC77E2020DA3)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/26GAXG8KSUetV0LTt2jayg/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2D25002FD6DE671333AD197A2EB4E5C2210207C91531F14E978B0F20948C04F)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/e4FB8qaPRuWkKXyvGcAf5g/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=62868A5C49492364CA38CB9E9588B524B6F1FC3525A202797CB2FF42B9C197CB)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/59PwsbBkQIe55y1wexH5wA/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=46388793A1BE78C107B9C7F87EE243F7C6724340E8B6B36748BAF24F91C4A3D8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/1BmfWOpoQ1uyP044uDQwFw/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=177F99B498EEA72D7587959EC878D48E24C42DBFC8C6149F72B103EA8371F040)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/ivDUAVXYQh69NZKUFNw0BQ/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB660DF94DA2761534F0F638D8A28C905E24EA7F2CBD682C550E6373DCDFBFD1)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/_BrhKomVQ92oQN_xO45rNA/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6760A3087DB2C969F90C233DF896CE6F30D05729D0DAFD7A805AA2746BADFBF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/phLtvlTOSI-1lj61jDlcfA/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CB04FADDE53FE602FD2914100169F53FB381A8919090C582C6DAD1E903C50AC)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/MU_pBnCWTv-JaV390GgtaA/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=695D445045913FF342F8B728621BA570DD17894D2757E64E89E69A692512A105)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/_pzYc9KlTsqtQGyVK9gLyw/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA36EB8B80750F2E32DF8AFE4A987B028B57616DD1D96E7116BC5A78953F252D)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/dJ-qYc16R96FIdN9m0V20Q/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=03194B290B90C1BEE1E7E6B1E9E8594202105B6EC26F1E80593652FA22F7BF83)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/_Uj17-pOQrCQc-QTTpEAPQ/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FC8D7766C0B2AABAF5F9A7ECAA68E382E6EC9A559B54F18B15E378E108F273E)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/CQbaAm7SQQm88YlEIGR4Ig/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=A90A35FB9897E1A88AE6F6729995E101F2068B480F29665382A00066DD4E825B)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/gyau6RYQQXmAR20jZChQyQ/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=234B167E6FA235B2624E313A2E9A1F8DB69CAB5FE9A9F629F62CE4DF04ECD079)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/0DQUySm5TjqVuoai54Fi0A/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=64544DF02ADD101F7E3C7790D00E1E97BD41BA4962C529CAC8AA062FCFE36931)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/H-GWQbGeS-aUEIUHef1OeQ/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=82DF324449DC798F75FCF8045873683E360E8BF1419CEF16672A6BF21D3F1E0B)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Ym4nBjMvQO6_yvMOVbrhpA/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C0F30E99C2C68B272FDA21E5F00DE094609B82F94967113042EB8BE7EF7C787)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/nqssLn42RbSBlknB47W16w/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0864E5E9D9F92AA4F1C0A5A69AF7E2A31F7AD69917A2E9D0905CF17CF94753F "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/uEGtR4eqRuS4ayeS6Si1yw/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=961A70560AD2AD07B17106E0A51783372293A2A8EB815E816C0EE584F2FB0C34 "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/ugkW6d5eSI6yuzp3ihhoBg/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3AAAFEC25EBCB40D01597E17462D987523BA11F9D72C11A1935199BAE9B8254 "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/bJ48--oiTnODgw7RPzDDXA/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=955F44766862796A3730247CA5D7D38D5C31CEF96DBBAE16CACFAA8EB2CFA5B3 "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rFurPI6qRbuJHGQ2TCvKrg/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=E072706AC1B6E147C5644FDAD3929E3D20C73650C17E29958E759D666A2E1E5A "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/07xPNLrQQvmd0VuTUrIaQQ/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C4E4EB4C21F5F513FC060F7A301B404B0777E22A0F842052B25FA3E246DF4D)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/CyorBUhkTJuggVNIc9Dpig/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0DB0920054F3DE6EB252E3A5AAB11CD4A52DBFE54EB8FE394606F112F3B6130)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Ah5BPlNxQm-z4yUO_ET-OA/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=29856C3A30C244CA9EDA05E4BC8EA658C5F46006910D2CBBB8C0596CAA24FA3B)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/G1TE5hUCSvGfWn5JEPdS_w/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=25E445DDA8D01094009B859F6E7D735C3A37F41B300212DEEA221A0C39E51FE5)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/iwluGsJbSJOsR2PRxApcOQ/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=981394F0A6F5D50FBCC23C307F3339277FF34B21BCF505B0878E6FFB45E0E984)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/AcpmXDkjSIiWYMrop_k1RQ/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C80BED619D710D4C42D037E7E94391969A4CCDC026F9220E2DA85BA8D53D0B)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ThYA0bBpSoqPS5jNfJAJeg/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=72AABFDFC2B9D3CFC8BFD8CC2A1F8B6DC3467C644CB9125BF33F1CC57FA7003E)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/p2RMRJMfQRKY0tVRfx4AHA/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=F17970F703AD8BC8BBAEF874BF82739442D6E733680AE7B7F5B0DE248F08F3AD)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/PCuitcwuRaadxXh8-9_IMQ/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=B61EB6001196C1B77907795C9F245E942A31CC1B9ECF2E84F18FD46CB3C49A65)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/6Ldkus4lRPGx7S9aoCa2SA/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB9FD356DFF44685792D96C98D6CF4ED206B16A427416FF561F0731C04DBEDC1)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/rjJkBogBQZG11jV_YHK7UQ/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=48D35DDAE254A0EB9E6D6868FF628465DF1167999FC8C1FACF874FD514DD87A1)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/t5WTfInWTWqrEW5cLlwPZg/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=8090048E01F441F41F0FAC53FE90B8465DF9A5E5268D9D25D526EADCB0AFA1D1)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/QaRjUU41Qea_ieqn_M-fRw/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CF16C2AE92DB19FF532D61E2DEE60F1878A7F8A4E677B3170FD0A736EA64031)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/U_WkKJEpS2-Gqv8SL19Aww/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC49D9F9095C783BE1578E61F4DB9D697B7EFE411E2493FCE665589B42F1093B)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/iMFJiFamRaWK1Zw5q5lYdg/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=5871ACC4334A4317C28BEFDDB6BB9D7C357FE3F4E881E116AA566E3C89E62268)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/OJcXMDVESYWn5smJTdQEeA/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261209T043941Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAEE8BA7EC3607ACB98F8CA40129B179A8BE952BC60FF086CCBB67A6F8F12594)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
