---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-developtask
title: 常用开发任务
breadcrumb: 指南 > DevEco CLI > 常用开发任务
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:0bae0b1ccd1e4e9e938c730c11e24069f77405e2f86c08d7850b0ed1bdafac5d
---

以开发一个音乐类型的HarmonyOS应用为例，介绍DevEco CLI常用命令。

## 开发准备

### 初始化CLI环境

输入自然语言“将devecocli的skills或mcp服务配置到opencode中”，让Agent调用鸿蒙开发相关能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/W9n7wFusQ7qM__sF-_3FWw/zh-cn_image_0000002792863158.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB6690AD750B1D25E2A086BE93D024C9A7D32EDB236EB95687EF5B2E6AEA07AD "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Srk9U9HDQJmQQuPpKCkIgw/zh-cn_image_0000002821743025.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=82F7DD9CEAF63EA85740FF0A5B392D34AA417E222BA8885C341F46DD54A9419A "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/KaaxSmFyS6yDbqJwkQFY1A/zh-cn_image_0000002792863162.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D996DECB25E3C1C722DB682CBD13B8A1742C525DC445906773889F22A16966E0)

### 登录华为账号

登录华为账号，以便进行签名配置、构建或发布等需要账号权限的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/8eaq3qSTR_uY0xJiEqMgWg/zh-cn_image_0000002821743069.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=02ABA60994D2FE13D7E25A776146A0FE09119816D05367486A81AEEBB1A9B6A1)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/4_Wex9evSTuwuWNWnf3z5w/zh-cn_image_0000002821743075.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F05206424882D97C373A4E069F286D672630B86CC2C922B47DBDDE1133BA8E)

### 查询文档

搜索并查看鸿蒙开发文档，了解指定组件或API的用法。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/908H9GpqRlqYYUOJYEe_uw/zh-cn_image_0000002821823029.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9997FA0E1230F801A60BB15BA5C2AF96E4F30D245DCB54C6DFF2E93957E2C69)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/djKyf6PfSryJEG5aWItksw/zh-cn_image_0000002793023052.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=967FDF65CA740C6FBEDD8B18373F1D5EA126A4B48F621C3C6D6E46CF9F2A0426)

## 创建项目

### 创建音乐应用工程

创建一个音乐类型的应用工程，自动生成基础目录结构和示例代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/kstzPL9OSfelJsDM9USiSA/zh-cn_image_0000002821743021.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FDD3598823D11A1607A6E3AA34BDAC9F419DA0C78D70DEDE3C67E8A9F4FA9F5)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/vULB6HO-TJ6k75_oXTUTMA/zh-cn_image_0000002821823043.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2404C87C9F5491B7D41B2FDFFAA4D41DEBD094562E5AFC99690A8887EB36073)

### 配置签名

配置调试签名，使应用可以安装到真机或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Fl58nGL_SmyA02TRJfF59w/zh-cn_image_0000002792863140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD5EB1B01E817D49976CDDD10745F23F1D5F5B99FBFC6E1147142711F5AB55DB)

## 生成代码

### 编写播放器核心功能

编写音乐播放器的核心功能代码，并在编写代码过程中自动查看相关API的用法，对生成的功能代码进行检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/lqncwDNkTmmziyxnVcIVUA/zh-cn_image_0000002793023094.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E119EB8A16B33AA8398BC1F46E0AF96BF3C304D4A94AE8EE577085F1074218F8)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Rm3uu2gCQmOJJCrY3mWUPA/zh-cn_image_0000002793023108.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E4F359D357A9B3BE7FF149B3AF076EE0E215270AAFA112B48C9B3EC23712EA8)

### 检查代码规范

检查代码是否符合ArkTS编码规范，并给出改进建议。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ImQrJNIfQZ-IlLnZWqyazQ/zh-cn_image_0000002792863144.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CDC685768102669F6B0E976BA408148932003CCCCE511367314955CE9B72984)

### 检查兼容性

检查项目在目标设备上的兼容性，排查潜在的兼容问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/UuEpkbHyS7OXo_cbwvXZAw/zh-cn_image_0000002821743073.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7BBA902EC905251FA230F068159D5D09CAE9ACF03E9335CB6A14FCBFA15C7CD)

## 构建与运行

### 调试构建

执行调试构建，将应用安装到设备或模拟器上进行调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/-7Ccf6CHRPSpi44TD0dppQ/zh-cn_image_0000002793023140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A2849400A384C10F29BBC292EFC26F6C716311198B96C6D24B16AA318D59D51)

### 清理构建产物

清理构建产生的中间文件和产物，释放磁盘空间。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/2EK6LsiBRt2YbgaDb2s_Hg/zh-cn_image_0000002821823063.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=77EBE99B0E1D05FFADE958D99E4D1C0DC84DAA4A5F6E9EC59A3BD7EAF5AB01CA)

## 热重载开发

将主题色改为亮色，通过热重载在不重启应用的情况下验证UI改动生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/gh3qb5XgSwOv2Hl5w0D1-g/zh-cn_image_0000002792863086.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0AB1A36A880D2EBA539E2F8307EC118AAA05CAD601C1CE22F076F45686B4269)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/v6X0s2LCSAmxDL3SYmb3Ug/zh-cn_image_0000002792863164.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBF62EEFC50424D664DD7AA25744F40AB580650E171A21CCB3D73C5C50ECC8B)

## 模拟器测试

### 镜像管理

查询适用于当前工程的模拟器镜像。Agent读取工程的API配置，调用DevEco CLI的镜像查询能力，检查手机镜像的系统版本和下载状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/FVCKQiiASu2__jMU3rhEhg/zh-cn_image_0000002821823023.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8C151A8981E6FD12C4D52B99C7254B9CE7DF27DCE45BCD7C238379599DD9A1D)

Agent选择本地已下载的HarmonyOS 7.0手机镜像，供后续创建测试实例使用。需要其他版本时，可以继续获取所需镜像。

### 创建专用测试模拟器

为音乐应用创建专用测试模拟器。确定名称后，Agent调用 DevEco CLI的实例创建能力，再查询实例列表，确认MusicApp\_Phone已创建成功。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/-IQmJCFJSdKsd2hwo2QoIQ/zh-cn_image_0000002793023098.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF1D329D16B3CF00D3C39D521C97468D7F0072DFBC4BAF51EB6ABC1984408D8)

### 启动模拟器

启动测试实例。Agent调用 DevEco CLI启动模拟器，并查询运行状态和连接信息，为后续部署应用确定目标设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UPg7apR0S2axEDohVkLzhQ/zh-cn_image_0000002792863138.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE5CF7BD82942CE7A951FF93B6A0CCB493A42F3D3B7C2115B62166966364585)

启动完成后，模拟器显示系统界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Z54KlefWQTaec6aEpNdlVw/zh-cn_image_0000002793023082.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDFA3119BA469671399A4805AED1AF5970EC05AFCE9B7158158CB26B1C1156F9 "单击放大")

### 在模拟器上调试运行应用

将音乐应用运行到已启动的模拟器。Agent结合工程模块和目标设备，调用DevEco CLI完成调试构建、安装和启动，并根据返回结果反馈部署状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/jNQ0edO0TICKEUAxzUzGuA/zh-cn_image_0000002792863180.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7ABB89E0550A852375787B8125C2C2624F735F9298F23A149EBF978D7FA772C "单击放大")

应用启动后，可在模拟器上查看首页的推荐歌单和歌曲列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/TOxI4PA-Q5KhAegyzm3Eog/zh-cn_image_0000002793023078.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=8143BCAE905C489FA657BB5AD366101CA8B37AA7CE69BEF895CBD9068A346E24 "单击放大")

### 调整模拟器音量

在测试过程中，调整模拟器音量。Agent调用DevEco CLI的模拟器控制能力，将音量操作应用到当前测试实例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/oulEFpdXSXitlbdqayq8wg/zh-cn_image_0000002821823003.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=41AE3685FD5A2F0F9DD36337A174A02188F9FFE726E2BC17ED6E2033D3E127CF "单击放大")

结合系统音量面板，观察播放器页面和应用首页的显示效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/45xhmOBMTk2V-6AEY0wMpg/zh-cn_image_0000002821743033.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DA37E5AF02AD0653B03A985D70AD94E06F12BF202F91C7481AC9DF8539AFB0F "单击放大")

## 调试与日志

### 查看设备日志

获取测试设备最近的日志。Agent调用DevEco CLI的日志采集能力，读取最近100行内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/SQI-jh9zQUyZG7z0Tux-pA/zh-cn_image_0000002793023090.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5CEE7E91FD9A7BA92F91E3AAB2D07037DCA709BA2127FEDA26D7AAFC64BCB34)

当返回内容主要为系统应用日志时，可以进一步限定应用范围，继续筛选。

### 音乐应用专项日志

只查看当前音乐应用的日志。Agent根据工程包名调用DevEco CLI的应用日志筛选能力，提取应用启动和页面加载等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/SVW5fNcKRtuNec3zedEgQg/zh-cn_image_0000002793023040.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8E270DE9BEFC532D182A3367F7B81CEAF7D271BF373701EA06F9B71BE4A8CCF)

Agent将生命周期日志解释为应用创建、窗口创建、进入前台和页面加载完成，帮助判断启动过程。需要进一步分析播放行为时，可以按播放器的业务标记筛选相关事件。

### 实时日志跟踪

持续跟踪应用日志，同时操作播放、暂停和切歌。Agent使用DevEco CLI的实时日志能力采集运行信息，将新产生的日志与界面操作对应起来。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/VAwT2zS7QHeyebJqy9D80w/zh-cn_image_0000002821823007.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAC75A0BE88AEF564C7E579F10FF48D9BEA93D6EA7AFF1F1810EE552419F634B)

### 查看历史日志

查询指定时间段内的应用日志，例如当前时刻10分钟前至5分钟前这段时间。Agent 将时间范围转换为日志查询条件，调用DevEco CLI获取对应记录，并解释该时段发生的操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/_YLMOU3-QMSt-IHNmTZn7A/zh-cn_image_0000002821823039.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B91132C434059CB36FEBB4406AB4EF99174F92C42A42592158F5242BE6BA8C32)

查询结果包含应用创建、进入前台和页面加载记录，可用于回溯启动过程，或与异常发生的时间进行对照。

### 分析崩溃日志

在测试代码中加入越界访问，点击“下一首”触发崩溃，用于演示故障定位流程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/gx2byQHYRNu00Y53HpVAHw/zh-cn_image_0000002821823081.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=454EA3EBDF1F1EEB31823CA98235DBAF304FA44A998D6ABA53AE34460E01D1C0)

应用崩溃后，分析原因。Agent调用DevEco CLI获取崩溃日志，提取异常类型和调用栈，再读取对应源码进行定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/nyk07TtwRICJEmEpGory-g/zh-cn_image_0000002821743087.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=73E6B83ECB45B0E32DA6AB3182B8E3833FE8073845A4709918A2E4FB16AEC67B)

Agent定位到“下一首”逻辑中的歌单越界访问：读取不存在的歌曲后继续访问其名称，引发异常。根据这一结果，可以继续移除演示故障代码、检查歌单边界，并通过DevEco CLI重新构建运行，按相同操作复验。

## Skills（可选）

### 列举可用Skills

查询HarmonyOS应用开发可用的技能。Agent调用DevEco CLI的技能查询能力，获取skill列表，并按ArkUI开发、崩溃分析、多设备适配等用途进行整理。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/w_aNf56WSuakSUGoZx_PHA/zh-cn_image_0000002821823085.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=951D50A6B5CEA65B9A3EB35A18964E123DB3B00F59390349A6594C22DB3D2A65)

### 查找所需Skills

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/zI2TojTgQw-boVtfyJ3f4Q/zh-cn_image_0000002821823011.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=486AE5C1551F5D8FC1A8CA71AC322A7EF62108A522608E4E661936C5C9672889)

Agent结合各项技能的描述，选择多设备适配入口，以及折叠状态、窗口尺寸、屏幕方向和交互方式相关技能，并说明选择理由。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/zAKY1BBdRtquGH8KAgrHbQ/zh-cn_image_0000002821742997.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1D647D6F1698B5D955BACBB907A09FAA8AE18D2E8B11BCA0849D99295844618)

### 安装Skills

将选定skill安装到当前工程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/uP9oP1GHTQWweq-tlyLZcQ/zh-cn_image_0000002821743057.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FAF144135280D31B8ABA5B867F43882541945B36C11059FCC25AFEDDB8E2F1B)

Agent调用DevEco CLI的skill安装能力，完成五项技能的安装，并反馈安装结果。Agent可加载对应技能，依据其中的指导开展适配开发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/SDT8WbYmR3yX86aP6PfYfQ/zh-cn_image_0000002792863156.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F38CC8113073C995D92AD593F94254103DB3BFCDC24B0C87C02EE6B654C624A)

## 应用发布前检查

### 兼容性检查

检查当前代码的系统版本兼容性。Agent先调用 DevEco CLI查询可用的检查版本，再结合工程配置确定源版本和目标版本，执行工程扫描。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/IX1_24rAS8ybfreIZTdXzA/zh-cn_image_0000002821743017.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B63C0393F56911BEFF88DE6437E4ED868AE9332800224B110FBB88103F15DC74)

DevEco CLI返回API变更及代码位置，Agent据此整理接口定义、视觉布局和接口行为等方面的影响，指出需要关注的调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/iDTTUQu7QV-k54CtRn87qA/zh-cn_image_0000002821743047.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8D3E34E813CBC7772C9EDFD60DE453C361E1C75272B2CD1B113A92C30A8AA7C)

### 签名检查

检查工程签名配置和材料，确认是否满足构建及发布要求。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/12GCRAM7RUWFqxlV7ZxdUA/zh-cn_image_0000002821823027.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3D23751F5E7D3D0307C0AA4B278D2AE00FF0BB0A6342552A2D78112D89407AE)

Agent读取工程配置，检查构建产品与签名配置的关联，再核对证书、密钥库、profile、应用包名和有效期，汇总检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/dQLouuEAQSG5P5TnzdkoHA/zh-cn_image_0000002821822993.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=98255F8B078A2F07E073B51878492241C838365135A232E76EC065C7EFD6EDCB)

### 发布构建

执行发布构建。Agent根据工程配置调用DevEco CLI的release构建能力，检查构建结果，并查找生成的应用包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/eYgZ5qJrStWLBY2f0uOuSw/zh-cn_image_0000002793023104.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=43F95B2E62CE083AAC644C74A67502EF6833AB4AF77D09EEF0796E5D72C1C2DA)

构建完成后，Agent汇总已签名和未签名产物的位置，便于继续测试或准备交付。
