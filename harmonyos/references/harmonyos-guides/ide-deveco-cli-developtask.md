---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:57+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:373c86267c6757f6a9c8818eaa31fd56012ebec01bb711a97723321aec6d5c08
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/yQcY5mtNRr-Qi3IzLMwG-w/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=416B6A71BEE6A011E30D429AF15DF7DD36D8228E928CC6644C90C8E4CAB6C6F0 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/oq4NG0hsRZ-uzTkoXyFJkg/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=07081BFED06376B7E708F0EA044589B4DD3477F84E412E35729D62BC0C602F12 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/X5_-Ut5UQiyyAp2I7hgTEQ/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=879937FB509367530CABABFC48DA4A1FD3F14A101E636B2FCE96FD9AEF7CC8E5)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/ko4ccDReSZKpueemBjP-UA/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62FD02775ACFB4ADD5EBA12D93F5B8BBC45A05BC9A8415AAC8FB412E3FBABBE)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/uER0k1TQTayoKANcZDNKqQ/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E5BD19B22B376030A6F83AC51036BF3EDEE797E3AC257E690F0EDB54F47AEA3)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/xfO70kEBR0S0ix_cS-39pw/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B093A9C268483094CB809F6C4331240F32752A3271DD2AB36AB29FBE5181CDC8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/6DdFoBvJRGqn68qbABqC3g/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E59A411097062B8E1C67F3EC2FF4A06E5F8B304777E7B518E290A09D2A4428A)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/R_rKKSC_QY6oVdDNxXyp1g/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=1750619DC037336B82ED8EFE00F6FC1B17ED4F407F03B384D8BD1214E5F45B5A)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/Sh5ltPVkRSKqnuT6Iout1A/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4882F250A262B448F6085BF4A84152A31351C925DAAC75D7B3262BDF2F6D3D7)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/5IZM-HGJTxm4wQA712dzIQ/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4D57261B581FFA0AD72102C5DD9F5FE8341929523393A58A58DE3A475995960)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/vVkxxgPRRxmSbd71CPAvHg/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF55A2F1A752BE1553A2BDF450E19F55640ECCD4A4AF11B70D7289B0CAFB3693)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/UHIf5CCCT_O2fXbrywdSpA/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E89E8FCFC5ABFFC6EEF760CC77A73D266FA72BB299C65ADCE75AA5CC78B1F04)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/qqo2RDEASyipOKKPCutVsQ/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=2356CD2509E52EC958EBE605F4A386E4D1C36833E0F5440E053F1C6741D61C09)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/RcpuQWr9TEaBrEAkgLV-5w/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=99537CD9F607FB598B552253E81FF12E1101536D1FEF5F0E7519775E82175A83)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/UMFRrPOsR-SfGAcYal8MQQ/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A00C9E1534CE7742BB61329EDE0CEE90A16418F44F57A944B7F12D30CACDD035)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/QMPMTfCeSr6DhttEGD2Wvg/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B86AD551366ADE33FCD64426221C3CA36D07CB0BAA25EE4FD815EAEB7A88F6BD)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/s9c48P7ETNKb9W64PmL_2w/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB4A8007BE3D8874185B84B62D236C8321B1150AC771EFA5A220D31D3B3F73A8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/9q_6RvVvT-y7a7xIvdlOEQ/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9E70734E4B357FBF6C70185E90A01AE30E0DC53435A825B14CE954DDB3716F6)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/HAsSXs_GTl2sFSP0kqCQeg/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C537699F7405CC06A3B6E6314EC0564E2769B2C4DC3F51E0342191B970607499)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/LbHF8ffLQxS4Wx3PO85amg/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F8710359E55A0812C83C4CCA96C34E12AFB0730106A0EBD2F578C543465683)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/JmZ-v0wMRN6wPNLaoetibw/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E04E238B24024283CABB7DEF5802341C5A2DE26D0FD551305E650F067812962)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/NPzxLqJuSC-V2OPsjthpRg/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C604EEFF26DC27A04E149C444ADE75B9EA494C99EACCB61ED3D93FD8FCE225A "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/sIspEA6mTOCp6sGtqe6yDA/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A62B360E005034415FDA759E3063A42DD225CFDDC979744A5524C524C673BEC9 "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/I4KGUrjYSX2aMexOhmLcyQ/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=661CBC2D5F3A644C0A596DB7BF93209355607705DDD53E2B6F5098EDEE51AA3B "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qDNX-OakQRC2cJqLzdEqNA/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=18999A3F029CEFB8DF3148E33DB37BB585B34C8354363CE6D5D34622C6D99ADA "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/RH-PMGCTQ_Sxk1vCYIjN0g/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A98F39808F9D18630F00D5ECB3F258E5A80F99B2E0D54B96323D4BF454599005 "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/LppI1xTNQFSKT9twOynlCA/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C36812109A968636B74593CB94DFF3ED815FC515B4A2E6909FD3C1F9FFF53685)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/zmpezxH2RAii8y1sitvm1g/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E711D6A417DCA31E9F6E371AF8E96E33516B1D76F419699B5EDC5323B08398E)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/46a3p8wlRYqTOzEU1s2Ewg/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=17CE2AC0B0CAD7B6B8CBC2CF85D5735086DF17E778348C371864262849A9E10F)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/J7usCjvyTFuASZp8P2IIeQ/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A2B5E9F18F0F09010F93682297683EF11F9CEBD5B22CBDCE62D921EF76E1358)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/wM-ss7guQ0W268iure_ipw/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=019190C3F18D76578D09B72DB998B1112C98FFB283D9D3CFF01D5FD342CC71E1)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/PB25CvzQQYm-uNrjK0udSg/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=58B9F3A9E1072F11D92E15BCE937A3D9020E1920DB780B014AA3BD39AA705081)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/GR-LONGJTcGf9YvrwNptFg/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC8E67D860EA7996F9EF2DF056BD9EB3ECB4B3C103C72D47D8539A46F2DAB37)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/ed_m504JSZyAecsNCspmyA/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=1468D178B7207D8FBCE5615BE8CEE87A38676D12A07187572EF7E8BAECEC59D8)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/e3wKFIaJSquqh9Fx3FlcYQ/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E3DE4389B14F9E57EAC2C401853A67107095C8A48D6BE0B0698AC60AC5BE481)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/b6LsCl36QsevdwmS3tSBYw/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32A7ECB2E5BD714CDDF9463E9D8F8BBC56A43602C6269109F92EF3F902BE941)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/VY29qSLVReqVbHwkznUdbg/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A190B4686BA0ED4446CF90A7F9075B218C756C0467D0D38D7E78A48FB9F31A1)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/_2IdbiBCSFCWzRmsGHPQtA/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A1E0C9EB1B3E50C7E9BE0C3B438C2BD8C9C8FAF35AFEF4C7CA96CF306A66AE2)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/zo8Qg3_nTYq7RZAS3gMDTQ/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=3146A62F90A3E4B251689ABEEF4BAB338E8923113971FA020D3802669765F491)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/XlIHAGuxRP6yIVnETIN4iw/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A5E3865DFBE562C6CA86E1903E94FE91E3B5CA0229C07344F26F672FAE81CD1)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/gE0rkQVQRTaAF192NUDC7Q/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=09A4655DA0B9208AA80BB359E29A68510FA259EE32C873D4C3A64831ADC29968)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/SpEOn8-cT32Zhd2jDpBwrQ/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B98FC2B7A70988A56017FC557546D5D5903BB87D6F3279D87D72A451B835FA)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
