---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:10+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9c40ae7a7752997044f647ff819af444346e320fecd285e9ef99411cfcb68e89
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/_cmQDm6VSeit5-bOoSQ3Ow/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8FA0D43E7E8E4AB42357625CA1C700C5659D1CE690CCC92AF499052C6CF187A "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/gMVXBYRdT8W5mqW-k9TkEQ/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F5CEC48CFB2A7B626F6506D44A2DF5467A29D7E362D5B1E46D515710D8F344F "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/Vq9DZxbQRxWlVLxMiNbrkA/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E07DBB58F95C97EDAC7C25FF6BB49244A0DE3EB3BD9889F3ADB4A8FE12BBD35)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0EyNcNruQtim8fg4EwKbUA/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB3D686383F8612CB783981FE9C57A3C24EC11B4EFC3DACE10D9337DE9359B32)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/db4IK2ZeQcGHh6KWjRPSjg/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC2BDB08CEE56DC56F30446022D71961A29818DB86C3ECA6281077E609B31F79)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/vSHNnUDlTeqzZ7IlzfmJFw/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D7EF6029D58945743E0D7E40E78A6B15E1E0C15017A95FB5B5CADD65D61A286)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/YZZ4dt9SQzOWw_gs0IXHaQ/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABFE4D604E9E8F394B4B4C4DED90894998D6B52974241F6A0D19A72263B09C0D)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/jmr9Sc5dTkeEjyvoKyQ7jA/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD53AAE583D403964AA583BE0D584C6F8E044CB5603B7F7F056BEB022BCAEEA0)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/gcDtREjGRoaNPzcWeOrAFg/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=3441C4E43363F34AA7082DC242C0241BFE062062E9D25F809479AEF58B3AC19E)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/BqE4HMNqQPC-2XxuZ4IaMg/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=A24837408D5047D53B3782E52FF60B87EC018885ADE7BF61D29131448CF45EE9)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/agZVvRZ4SmeNGb1r86-60Q/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=59BF6C806CC812E91414822E4B11743D07ED11088B5A03F201CC0297CB39309B)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/tMmO72xsTP-kh-jMnxCy8g/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB2C550B3B81531218A07F1F39737752D6203FE2E918733A187D36785CB6DD90)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/DTAHHtzKT7efVsKtjCTNfQ/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=51978C02B61D4F59E29A475FB120DEB14EDA17DF93E1D42A5B14AA4393F62BD1)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/j_KxUyN_S0SM61QmktYxew/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=B058498D38BF80AE298A954E92E4FFECD301CC30B0BC974A294D0E80F7EA9F6A)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/L0tvPzH6TdmfNhNkjrhmEg/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=26A4522C92F3422290BAF702A64931F9E2C7210455BCEBC3C8984C35344E742A)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/MjCqWDC6SNG0oeSAI7GfvA/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=343B3DD449BA93429381F6DD54CF85E9C3E755D8266D26EA9CDEFD2ABB4148A1)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/y2uBwVQ0TDqZlr_Oxgvpnw/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC23BBA8673BBBC071CA7872D73A3AAD9CB3F6362BD3F83C6E043C457809A2A2)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/JncDUKnvQ-mrePbgo2pO8Q/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC9D80958B723969E4E2AD717D37CD28035D452189F4808AC00A77933EA038F2)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/caCvxC6CT5SEX2IClM--gA/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DBADA41B7815247638B5A9CEC8F7082EBCC27224F409E740142422067E84697)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/riCwXKxPREmT2n94X42p0Q/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3CC3DC2E4E3372024D29BEA39508313A34C0829BA4C1CEAF21458CAA836034)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/s-g-lV3OSWKk0-PUL3frLQ/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=3315DB29E92B1FB15156BA3253932DD3E745B665FFBEAB1F6FAF541E9A51B108)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/d9P0gedtQL2seYKFg369dA/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=180798FAFF4190471899D37D1FE62FE0E3B29FBA9C77D116FECECD6BB1FBFFAA "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/vj9zeRJiRaWY4BWsJatKkA/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=481D44992628A667987A48FA5E533C1DB33918F93AFF5A0D8E03DFD1D79E0EAA "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/sbA4IFXRT9OTAjMElkvEOg/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=813AEE4AB80D0C814C159F8C36D35D91A2E621470CFC7D18A84A94AED1F6C0AB "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/x7cpvNXRT_iA5ivHFQbQTg/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7412838EC9E9AB690FD770315837BF8441B82EAE4DE5FBC2845F764C1344EE9D "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/6Pei7AtuRNW_B-uSH-L4uQ/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=92BCB03ED00E4E12F1EE6F871AFC67FD86A3197FBCB490AA7F50FB8A41193CFD "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/hI7c4qnBSvyZNM-HZzfLoA/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD4D05EAE8EE85BB3EFC4EB75E66BFFD847E5978505DB60997E66E436CF5607)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/C-R9yppVTG2W4HaZ-I4djA/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9744AF14B79588668804E1FCDE8112E982237CD9BD4F09621CA697EFF457A683)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/uwjQFUFcRtiMEfww3toxyg/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DBEB026EA1CC63F2475CFF05036377748C556577429C9187E0A2A9BE422364)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/e3XXL7LvQZaa3wjjhKmnmg/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=1907FFBEE01663F2DCFE87A401E025B670F24D2AE72043E288763B05640D6E4F)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/VIPx4CuaTyq-Fv5M-U49uA/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7B2E5C5542C7E5CBB2EFB3970F2C8BF81527FCA024D173B662D1DFD2187F5B)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/ANB4VoAtQlWjyN3T96nfRg/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEB30D227667FB94A6D3F856A0CF2800BB7366A69BAF7AC6942F692326839982)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/GKlnwvPqTbaU4yP8eqlFDQ/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=16E0D8B8E1B89D4E3A3D57ADC8542CA2C70BDED465E663930E995CB09C27BB3A)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/tetYM3WhRISrAQ2G-XsDUA/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FBCF79D8A509F782A67F112F59DD0DEBF04C607C228972191F13086A20BDBDB)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/DoloY_OOSKennwv3RXxJcA/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=D569547EE95B9F73A8B6AB90D5CF54E0616717B08725A641F463080D5B69F31B)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/BBKkroZ8QTafYE3agUsJ3g/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EC51442902EBFC1B1C54BE0128E15E4568F5AA8A4B9A0D68004E5F3214E28B1)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/BegtSjzfT5WkM1SgG4nkEw/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC34665C904225072B5067A5F1E99230C40AFDC0D517C04DEA576A42203926E5)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/7sLqSjuOSbuaoYeIJZG2-g/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7800C425FED42BF9DEFF765B4D254A571EB7DA79F5D7DF1FB309198C27A122D2)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/qynt_Of7RRKUqbpHaQArcQ/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA3A966B0379A12FA1CF59A115B60A1CA2B08773F442BC1848DA6F2A90C5AA33)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/_cjHdep7S0uJAzV2yf4hsQ/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A6024C44364F2E741DB6AF7F5C807D17E9470488E7A7FA4792C0F08201566ED)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/MMFboKuOS3iOFkVB3YN0Sg/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3DDDF6B2D3F57048D2746BC7C8382569A5C09D4819894226A5A762650F229B8)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/CG6i7OjBR3SXKtxZB9veRg/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=C29C39F4A909015002EFA2B7113B7D76A707061423927BDAF9F615AC49044108)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
