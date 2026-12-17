---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:51+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f61c6b63d86a3183e5c7fbef1892adf059062e3c9c5297f78c23b90659c45a70
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/Fll2uiqtSYuMAxw6YymktQ/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E3189C104FFDC9D58A423EB0E9D2E395F11E36F61B9934F9A56306C65244854 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/sovEDjFARQKKnLM03C5oLg/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=639E717161B61B92B0910B6B267481077608F0BA740B0018936B5C46617DAEF4 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/YI1mqLF2RY6IVnzPOtu17w/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4FB9B2978165BCAEE9A0DC7F7DC7C166EB4776E6FC7F0B676D4F8342C3E29B2)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/koP3OFNlSZinK0J-Hk9fmQ/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB07B12900026CE9C5C1629C4FFF1199EA4BC4CD3468267A2909F94BA9B28DE2)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/TYbkUTCWTL-MVeayBONbJg/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=277C2245C5FBF8A240EA53DF43BC312871F8534E8909827FEBDDD79069162029)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ioEtXpESS-SXRRUoPq9T8Q/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=17A659B5DAE607CB9BC8C0B0644A34D4314682AA525AB44EA5682218F41938C6)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/kUuH7zLhR76aNyLj7EdYhQ/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A53DF64621B5DF8AAC5564C3719BA8C666C6DD0B8AD6CCB5C98D42379069A87)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/0ayZ-uTQQzOHO1un08cQSA/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F7B225EC180743D529928C41B9342FAEC1F7333547BB81BC17CE62FC296DD01)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/qaNboGLZSHKEIZN1IO2AvQ/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=965989E500CABBAB719A1E0E9E070E005EA1775F1CFE6CCDB4CE73E0B8FD0FAC)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/BdUfXcrjTnG9u2n1YjDy7Q/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=92ED212B86403AF771F52422602546F5B8A02B95AE50659DD1AA3B32F5651F7B)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/wAupkxfUQkempmxesOAxoQ/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=E91CEFCA4AE4C3AA9C4A752408BDE0D7BE545AB4C6AD2AE77EF9206511418455)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/x24eT_mSRamVg0l2tlbn5w/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24769DF1C9C54A68511D8D94F400D83E97EAD3008E7B32DB4EE725426CD47CA)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/mVCIJ2FBTluPsSsaTpNsKw/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9FF67C70497C61B04DAA4BC06EBD5CA580B3BCFF50EDF8C69972165B6020F6)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/iBeRlr03SHW6PFeqIxMUpA/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=427B8E893B1E311C1409B049DE9153591C277A2B2F00E6068076B035AF069AFD)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/seZvpQoZQry5G6DJftF9Ng/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AAE850AD8EF83CE5FC54F5D3D123262A2F50FB6744B824B2D5A3D0FE96A93C5)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/SEM7d0soSeS4LNVYppoW2Q/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=7313775F23FF556A859D02AC47899D90EADAB594CF766E38FA33577C1373F7D8)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/cyLKkAzCTpCGs6X3_3WNjQ/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D67253F23155D99747337205E62D1F9124A51869801CD55174B967B595373E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0cceKsugTfSISRr-TPpuEA/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=60545D53477929662CCD4A1F45A09B4B74305DFBD966AF01DBD1471807E4945C)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/eVzY_u0SStKutKV0UZylOw/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A55C27A2A0786CDB008D0F347D73A23433EA0A107FEF5B953450B12CC38B522)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/j104rDgcR02I52QBedKMpQ/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEBAFC5A73CEF321F3DEA5CB1542D8059973FC26F4E76F9D5D01E6534A12E8EF)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rByt4r8eQw2T_Ek6a9CmXA/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D39F7FF8B42E0E6D888BD5ADBB2D822179CC1F952AF21B00190B45383FA355)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/jJ0FuhAzSxurWYoRXEVkLw/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=39DD309B8AF561BFA1DDD69827DEB266AB646562D10F067BF6E272A5163D397F "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/4iebOxmYTcWbN8X_KS6Zqw/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEF9E6B9273B70B5A1BA6E34589D4081DFF03496595C996F998CB19847B80D80 "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/n2jJ1ksaR22mX0sYt4VuGw/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5F715E6D81A80B89B2556A29D1C8B087A61F11B604C1FB7323484E143DABEB5 "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/ym7y0GtKSe6yEt_3MNh4yg/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E5A8252FE6FC3466DFC113A5037DD3C587CE620B9BE47D9758F12A267FF6218 "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/8h1I5U9SQNKviH7mFd4a3g/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E58DA4431587527DF91E465BE20E750E69B602FAC7FE52523F73514BFFAD172 "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/4Tu2L2nqQ-eAkA5b16QNWg/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA5EC5A3B49108F5651C4DAD644BDB443950603C9DB1C6289BD078A83FDC7D5D)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/hb4D1UuaSZiDrihHNUGr5g/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC621AEF82C3571B874BE593C5F821B756581E683FBAFD0E1FB9F7DD885ACB34)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/6Slr5WOkSdSy0qYC1L9kLA/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=17D57AA9DA49CAB20847AFAFB814F6A3BB9CAFC455ABAC04C09E43B1C27692FC)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/JJpVzCHXQXyGNrFrdzaXSQ/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=E165ED726852D9B88FF953089F8E0939D53C5741D296DFE8C46EF22D26BBC6C7)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/-OH7e7J8TxOxKzSFpLiQGw/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=0653908C9E35806E9785DE8074B92D044F610F282F9B71C59E2A722B1DA8618F)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/c2SCNxSTQnO2jd9o__MbrA/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=955B46879050BF16ADBED7A2E1FCBD5935DABA1FA7E8814B49B2D63E434BBF81)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/iB8OR5sBSDabjc0TLpAwlg/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=59A9951907E8D70C8F3FFC82B99414414BC33274F4E3D280F58AD54F3BAF7A6C)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/VoeftNJzRMiFxTmUl-dzpw/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDEFE9B84C9061192C39D789937DB98B738432EF8CADF72D56DACE33BDFAFB90)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/V-UqGZfCTyqxyaNeH__GoQ/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=E26586148FD20B74CE573CD4ED46F0BBA5A81BFCD0463F6B46AB99D3BDE56E83)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/I-LuHoQYT1GoOHclq3ezUg/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD0724AA1CEBE2E5FC715083D4746A2B9B4053E2BD2227163FF879BD93E8174)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/D1-NNDBnS0iqxebvoZ_fyw/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF898002755340A112FB4852004920E44A1DC2381CE193A5C55D4AB721614276)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/FMvUKR2kS8aqcxu-4bw8SA/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5ED01F73DC59228CA922DF6282BA5484B885675B1534EBE3D4F51C2FB141375)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/crBDL8i7TZGL5frq8qCz8A/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE7CADE508E914FC793E83EC5969CDAF129CA24B3C05A4D855F7452871ACF6A2)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/e6D31hXlQACTBcbhTFAWCA/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=70D1F4B186B9F1C53D7620E807D7DB9B024A93DFF10A2EF3736BD527C03CB850)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/zl_FsEmUQJOUHkVdn3gZJw/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=48471D9BC0384DA2455AA27343C0BAF8BAD283D03C66C45496A8B3812B4921F0)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/VFTinVnZTvOPgmw0FgIw8w/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B93D8CD2DEB3938D8B57D7018612CD35387537758A6842EBE9042770447383)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
