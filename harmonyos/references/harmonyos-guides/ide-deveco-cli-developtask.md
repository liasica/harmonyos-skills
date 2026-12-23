---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-23T08:16:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:eda49ba9ca1d60b7144ed25d05f9e9b83fc92aac30b32d1364a19a83a917ac51
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/YQOHrINSTqGH6cLGF0ANSw/zh-cn_image_0000002810431986.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED925F9D58E1A47152DEF3992A07C99166F75BCFB2CE3CC62BCBC99DDA2EA7C "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/_KcjJax6Q_ygjBBlmmL4Rg/zh-cn_image_0000002810431942.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1CD3EE0E3514C74AF822245CFEB4A9CD3A049C155DA09CACD49D50B45445892 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/M1RzhzrZRGGZiwOqJJqE1g/zh-cn_image_0000002838591897.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B6D62B3A2394764F64FAEE2FAED0FAD3FCF7DD99683F02FFC15DD2774024C41)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/MwDn4MEzTHuffEh2ax7cqQ/zh-cn_image_0000002810591940.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=23FEAB98BDD5592740D8DE1343A5735AA53DE01B2BC32075C2A6B2E681900537)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/gxp0h-sORCCJiHT1xpW-BQ/zh-cn_image_0000002810431982.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE7AF69902E7400E11C607ECBA5CBEE778D0E549325EC5B3BC8F50F518E23D4)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ePI3LETRR-6FqVzqhazKhg/zh-cn_image_0000002810432004.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F8013958070B14DC1F7EA9DC554D3B493850857A5C888A547F8F0FA73C41C78)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/5b3Kv2FTTSSk0suPjKMzYw/zh-cn_image_0000002810591994.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=379D9E33DCE0EBB3BBDD25B6712635FD1FAFF8A133332A3ED04CA334B6550F9D)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/4RAtfMbtTbucpzhgPi4I4Q/zh-cn_image_0000002810431954.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FB989C806B9FD7A377E3D765E1C005D6E590719AC864FE61E0A20172F489B7E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/xp6WkQz5Q5SebpjGzJMMeA/zh-cn_image_0000002810431950.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=34385634BBDE8D161F1C34FB2341D2EF4DA8DECF91181DE12D5ECDE23466112F)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/xkibhJGVQ-mS5eHBWziAww/zh-cn_image_0000002838711869.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=C168A48ED684208B9D7FD4AF2259E536BFC014829374CDBCE8306919A01205A9)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/BSBn1lFTSPCK-FbYj71Log/zh-cn_image_0000002838711935.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=E045D5F8C316995D4B03CDD7999C13CE55E5319175645FAC280A6AFF71CE15BF)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/UcwYrPqiQMqSKQ75P1ADpQ/zh-cn_image_0000002810591960.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=218363657075A35B4DBB83340DF32C21B5BB5DA5B3937918C30D465F678316BD)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/MD0xlynaT02KX8K7cuOYuA/zh-cn_image_0000002838591843.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=5528AD8B66AC55D3D50F5AF9B0B66A08E9C729FB8175A20B174FEA35C8555446)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/HMf_D7KFSlCjC3VJv8tmDg/zh-cn_image_0000002810591980.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E38CB5E47306EB3A8F36030934136E8756B8C86ABB2227E46DF1B9DC9F17E96)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/92NlxUyTS_-aJKnWpkks_w/zh-cn_image_0000002838711905.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=6386507EE0FAE70EFD71434B72842DCFB96435E5A9ED454B887ECD96C63CC51C)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/s0suLLTiQyS5y8dGnr50tw/zh-cn_image_0000002838591903.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=39F598F611316DFB80F468C4887058DBE8162B2360B37102D9E27B79A1B900BD)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/qvHalsaURLWEzhJdO2cK1w/zh-cn_image_0000002838591885.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA85A081998899A12FB3AE01FEC558F73384EA64F1138864E92F476337B4429E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/NbIDFGY_T1W4osA1pHusAA/zh-cn_image_0000002838591887.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=A11FE5B3FEE35F8B938AD5401D012683D85EF450BC42AA7AF9DF3C9E308EA577)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/JU8odO92R4G62E4ujuvzZw/zh-cn_image_0000002810591992.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=983A47ED7E6CC7A9E65AD3807914966174A7375E5A11B360F6FA7D847A0AB213)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/sKmbeMCCSNq99jPxx1vZ_w/zh-cn_image_0000002810591998.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=52DA991D30C816923E930E929B6FB489BDF1DD301B893251B864E9794DDE3CC8)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/vQLDZzoYRZm67PPLLZim_A/zh-cn_image_0000002838711887.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2E53C936FE317BBB3CAFDC0822B392B0C22278788995AE29B685C4B5389170)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/pLYxfw8VR0eh2XK_RF7oog/zh-cn_image_0000002838591849.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=06EF8224C9211A5A6200D35F05EB15E2D6AC3C9D4309BE2A590A12B025E42953 "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/WxiNoNyKRVi4fFc6ideI3g/zh-cn_image_0000002838591855.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=71895956540947673F0D8006EC395162E5E339DEEBCF0DF1280EE2B8CC3CDE02 "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/4DSgOlrpT4KgOgjIcuM0pg/zh-cn_image_0000002810431948.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=245C6AD6E2BC7CA63EAA57B19E869B92ECFF14D4B03E7BEAC3FB77D91195153E "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/5H1w8h3NS1GtSrTBBoKdEQ/zh-cn_image_0000002838591867.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=B70E5645307D276FECE63216340E6BACD13C1B4C503AE899D862D993810874F3 "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/vTQFh0Y-TQyKxTfkJnpV0g/zh-cn_image_0000002810431968.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=40E6A164E96193330C01B77EA456A446A50472B960E27BCEF575675A2255A300 "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/hgy-k8N5TCqiCD81PCNC_g/zh-cn_image_0000002810592004.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAD8969D8F6A162983E131B760232366696F9AF06800F2156F10B0A4E4F78743)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/w3wzL3rkRqCWQa4aCxOehA/zh-cn_image_0000002838711867.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BECED7553C4615D0B77527C8F20489FE9AC2DAE9F7D08EA696990C87D781728)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/bwkHE6zrTPWoL425OOLghQ/zh-cn_image_0000002810591958.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4E3DD06F37C76082CCA914751A526583F1248B232A8F8210BD08BAB4FB16E6D)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/fT3LbfjLRvODgU2WmRr6KA/zh-cn_image_0000002810431974.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=E396EAC9676A27CBFC09CA35B63848677784B679D2B91EDFB0BDAF1BF58E3305)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/RaBsYsGNSTa-3QzIToT6XA/zh-cn_image_0000002838591877.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=06BF1AE2DEB7E08AE09FB928D9FC079D165783F734283702339CFB3F0236211C)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/xwEBoYJrRUqZgM_rqilS6A/zh-cn_image_0000002838591917.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB2A03CF1929C11537BAE87263A06DD13053C52BB436EAA701704B1E0F9FC999)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/HEOGn4TbQYOiDqKFTHUjKQ/zh-cn_image_0000002838711873.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB16BC3AEE42C858F159DDA8CA056E8D5D76BAAA2A0D1349C27137127628C96)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/Kl2g2M_eRgCEn9R5OLXOHw/zh-cn_image_0000002838711861.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=B017B7D932437B96F1176CF9EA335B482FA5927900E639B50C256E1AA42D610A)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/HM_B68nyQ3qzOR3TUvXV5Q/zh-cn_image_0000002810591938.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A94B1FF48EB49C73A4D34CFABB61FCDB15B9BF7C54C1E74DF1DA12A6DEFE9E)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/9b4Fn46qSPm-X9nwzVrtDw/zh-cn_image_0000002838711855.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=2625D374D9B835039264D9B3342317CC24FF7E21CA5A9874D354043A061D2942)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/7ejIZuHvSZitoUSjNwC8IA/zh-cn_image_0000002810431992.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC73B54B016AFA5F38A99C2B69D0745B94FAA64029C1000DC26461113052388A)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/Bzc4wpXsR-eekT2j5Obl6g/zh-cn_image_0000002810591928.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EEF33924292E0822D8B6717F5DBA89561152F4B2C29A3D2412BD2AB087B20EF)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/NWxZiakETnavBzSeZVVs7w/zh-cn_image_0000002838711917.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30CFF2442FB7A622347178458A3CADC24BB344C56D8C1BF5A035AC34CF38257)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/ct8KiSH3TImOQX5mbhRy8A/zh-cn_image_0000002838711927.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A94001F422B6332987A7C518BCF88F27525D781FA8252C0EA884530324C35B)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/wf7ntB_zRDW_JawvfmnTxA/zh-cn_image_0000002810431952.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=2149244AC1E2B8633621CC031628E7AEF259104EEB83EB82D11FDDDC06B90BF9)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/Ehmqndf1RNuIA_SZNGuOZw/zh-cn_image_0000002838711895.png?HW-CC-KV=V1&HW-CC-Date=20261223T001601Z&HW-CC-Expire=31536000000&HW-CC-Sign=0309C1FBE7409EAAB30395F93B07575481270237B8E872A9B758C3B177E0ABFD)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
