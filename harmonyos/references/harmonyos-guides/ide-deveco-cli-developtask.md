---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d81c8e497f1e4c24bcf6bbdbcfb984bf90f987ac272e0378e1a7c346252f47c4
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/cUVclwO0Rz6N21J3b2F6ug/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=91B5692EFFAACC6ABBC2FECFE07B8323F5A01E4DD41ECB53D6D3BECFF080A234 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/LbV25GvgTr2Z86c-ECrUFA/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5A9B470EBF66551F1496C7DD4752AE27A560D9A1C32C9EA89DC22A1BE63F140 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/papNpVejS9-VUytT5HPN7g/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C2C9250FF81EBBA4DF10980DCE0968DABB7527D24B7B55A1B1E88E57738531)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/nb3XIL_STiCxXtdC0lGuYg/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA841EBAF03B8AA214568A8C145FF20B76DF5F69838C337BCCE441311A56B2A8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/j508DK-BRcGBennMMvhJHw/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=366AF1629A311FEB361F1DD7F4E2EFD5A9ACBDF4E702D8514BBDF0393D7BF996)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/gBlsCn1jTpSyUoJmE9wcgg/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAA80EFA356B61DDC2227C897B70D12C602BBB2212992D456710B4CC2407DD9D)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/LzwXlVAzS5Sgekc5Bht1rQ/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=2479B90BA3E74D43BC6EA7BF92CB5030EBDE564907BC86231C7D98750DE9B147)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/EbjlNXVUSCiB_W8EfQ8WHQ/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=D550BEBC770BA5611A081B25C36168EB7715051E39A79AFD37BF9FC61B1BE2D6)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/5sVsVWO2QVimXSkJzcRkbA/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=82C8188EFD87F7DACECD46F00A1EF944A240984C411B81339E1F0BB4B6E3DB9F)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/-Fa09cYcRzmYCScXPvrUbQ/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BAA96C7679D7053D43F9E919D3F68866A3B4D20BCED2B141192B4F14397E256)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZwmRIW1wS-SIIy83zMcyKA/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C4CCF07657301EDE1D7F98AD1A1795AFD8CDA08139CB5680DA4AE59672E20F)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/ijHNBVRLQCCf0vTRwNevOg/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE59E5F7A076EDB3F0C61F5D2B432729B974C7D47CFA0248A2950B4E0B69FA1)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/VA-Y2upkQtWc_Xe1kEL1Sw/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=18D9D3056D7546507F3A4B48B008B88E8A91005D3400C6107C0942CD65F46D3D)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/m3h3O4oPSiS0FXFVLyvGwQ/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=7361C4A3AC9DD8374743C72F957489CD78A5EE1E82D94E0E090DED53E7DED057)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/25i3MuopTX-68LEvllAAqw/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6BB2A787E320D8B732E01219B622D14CFC8D017138E1D5836A5008C9650509A)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ahSLZnWpS5CMdQA3zP-vEQ/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F97D731257A2DD230201774DFAA955E66F839C4632475AD867FB19B7C4EB60B)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/h3AiUf2bTUGO9L1vHPiPIA/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=C72F4B9162DD3821304D0FAEA24EC8501C58D68EE85D40454FB66B40667D4610)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/pyD9IJztRfuhp4m85jHIDg/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=00AEA5AD419C579E230998A2F84C71ED83CAFF72055374CD90EACED6DC8A4237)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/JGGTKemtTfy_279t6Q48XA/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=67C0C2012AE8BCF5182137A1568D514FA6E56B61DF019C35CA73FAD5BCD5F8EA)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/P35An32lTAeRp7H_V3kcRg/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=1212229FD58B4DD960F12C45B46D01BC2218F7021ABE205DBBE7C544A737BB71)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/ZWtq-TEYSmery8HzmzJseQ/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DB76574F1449552E807B51D1CD11541E040BEB10F302A04E4DDC428142C5951)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/2RpeAzs4T_SjUliH8uab8g/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=1674EEF6C756D78FA0C0303A2AF36F3552EF43DA8A9F5349A5C523E29AD87CE7 "点击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/yS3jKI12RHCyfAbxUlAawQ/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4D1B01AFE200C4650185A615FF80BA7B982306654D8D305833E5455AB1BA4E9 "点击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/fU8Hl1bURwu9JcSU60qOeg/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1106C6E4DB2D5AC5B2AA436C5A7B0B28F534EEA7409F6EF9215805E0A98F01A "点击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/fu94W1K9RPeVeYLTZZSS1w/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD47BD6D917D12F637D5582DCD46AF286EDE9B97FA59508C5B08563A681B68A4 "点击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/NHncJX9PS_uqT46lNyzgsw/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=67733E32909FB0732B2D7582A056943BA1284EA9CD49142D32FFC4290455DF53 "点击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/zGnIu8GRSBG3be1Wg61ZGA/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=888BE7FD93CCE9466CD216392F1F4A7D5EF260BB88B757921A71788DF261CDDC)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/FnJT8DPxSemYwGDqW5HYyQ/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D3B45AB57ABA67463077FAB0A49C09149F62A40E7A87D5D99219E583ADA1EB3)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/HGDuXnKKS8aoiPNszaU_Ug/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DF366D39A2A1DB5FE382C91077A339ED900F653EC9F0D1A82053B06D3D8E5B6)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/ny2fZ_wOSFy7a3YRxwIiJA/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=89386740323D5F17D2CECE0221E544C0C064CA35D143CC5E012BC6E028BF6F83)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/rHmqePbPRCuD0Jxmbtt4hw/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=E73BC896B557CFD27B9E90EBEAE018BFA882693086C6DEAA690162A3CB2EF289)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/u9St9LAeTymgpqvGwQVhIg/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2332DBF8F7428705F3243D7457C712BDD09FB724F3B43C4595DE02E35EF86AF)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Bqsm6dM0RYmnrXt938xRPg/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=D80DC11F8F60AAA682B2C52ABAB2DD54BB9747D20DBF05FFCE1FD50602CA9A26)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/EopS3CtoQM6b24tvVX-A9A/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AB3B1091C8CC941A839BE499674B160551C8A25CEA3868F1AC4F212DD88D8E8)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/MT0-5PwPTL2QCbf6KJfA7w/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB4D4758785B7440E723EFFC026B88D5FD866A3932A0856765E5571ED6C53203)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/qigsRgMRSamAj8GFAm3pWQ/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3181C9AB95992508A89F4CD579DE5BFEC109CCB9E254617BEB855587CB1A9A3)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/-_16SAcEQkWEFS2FIBRMUw/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=55565D5345E722283C8FD22133978FFA0C6E0E1FA332743EE9424FCDF8630DCD)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/jgvzqCoGRxapF34LrVAEqQ/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B45AFA7C01F0CFF78D5B1FAEDCDAEEC9E41C1F63F384875888C6BD58A301FA)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/GgMfHxmwSKG5hPLZLH8efw/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=68D16F7BA7137110BFD5259778A9492AAD7922D280481E50F71E467A5E9097E1)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/xGfC6A2DT-qhfibRvTWLVA/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2F47DDA596C7FFF3B8031609B72F2B00A37DDAF279B5F7441293AC939B0F4E)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/zY7krbTWS9Ollxrm3HYzyw/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BBC9BA92D353A1A10A8C9E325FFA5E4FACF2CAE18D960F716E4972FB1364A1F)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/MSkvJsEGRZylspufqQ707A/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261201T092142Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2907ADA42C7186A7155F07DE3461660756D0D2F575D3FD8B1488ADE8CC051C)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
