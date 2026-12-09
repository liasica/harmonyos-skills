---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-setup-hilog
title: 日志分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 日志分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:19+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:44a275cf6a656fcf1c48da52852e2b87b48eb50650ca1a665477e1b5883fd8f0
---

**说明** 

打印日志请查看[使用HiLog打印日志](hilog-guidelines-arkts.md)。

DevEco Studio提供了“Log > HiLog”窗口查看设备当前所有应用实时打印的日志信息。HiLog默认显示的日志为以下6个部分。

| 第一列 | 第二列 | 第三列 | 第四列 | 第五列 | 第六列 |
| --- | --- | --- | --- | --- | --- |
| 时间戳 | 进程ID和线程ID | 日志标签 | 应用包名 | 日志级别 | 日志内容 |

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/umbv-pXQT3OkBIgO9bY2xw/zh-cn_image_0000002793023874.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF3AA3D7701E9D34213C0DCEF0FA7038116865AB6689255B7D6AA05446F84B6)：单击该按钮可以向上翻页，日志窗口取消自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/0FXcu68YSFeF9oTCMmHJ_g/zh-cn_image_0000002821743815.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E883B31E1F00EEC763E2B8EB5626949820481174CD2367301B61C62412AE11F)：单击该按钮可以向下翻页，日志窗口取消自动滚动。如果翻页已到底部，日志窗口自动滚动。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/7Chg3EpiQDWbZfVCDV8w4g/zh-cn_image_0000002821743805.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=943E582B529979D94C62BF433884F198D9E581DC65846077FF6098FBD35DD165)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/7urKiYoyRqimb6oty8SjbA/zh-cn_image_0000002792863904.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABEE7065A6D2A3CFA8C0A25BD59A4340A9C2A2E6AD3153692290D61FF1D42847)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/hUO8cjKtQTuXMalHP1vk2w/zh-cn_image_0000002821823805.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=33690AA6ADAC81D9303FFBC0E52D93CDC4A5577712EB67E5A43C555180855511)：单击该按钮可以重新开启日志接收，会重新加载设备缓存日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/sMFrnqilRsC2lAm6zEcA-Q/zh-cn_image_0000002792863894.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=1551576B139792F290FCFE359FC1B7A10D79EB44B08780EF76800C76A7B0624C)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/m7S_552CSUaRsNsrIKrWDg/zh-cn_image_0000002792863910.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E662579827532BDEBD7392CD1A07F46C013543727FDED47DADC361F082BDE4B)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/yJU0IgMzRMGPXFUOJaI26A/zh-cn_image_0000002821823807.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=23370D563CCAC44DB992A83E323310D6A9DBBC05704F53C04CD283A8D6B66B3E)：单击该按钮可以对当前选择的设备进行录屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/xyacbMuFTGy04f-koY15Ng/zh-cn_image_0000002792863896.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C83FF71BD9269E7B927AAA654BF270B9E91CEF533E49688A3F152613D393AD31)：单击该按钮可以保存日志缓存到指定文件（在线日志）或保存离线日志文件（离线日志）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5qySUSgdR5io96CzzrRFZw/zh-cn_image_0000002793023872.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=722DD6CC9F7EC126C10D28C46A5C69E8AD8A31721AA810E3921B9EE66A009707)：单击该按钮可以自动选择和切换已连接的设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/W3Ucu6yaTs6EP7WnZdl7Kw/zh-cn_image_0000002821823795.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=815C9E6584C124EC555BAB41D2C9DEB4AB1D0FB3D5F8136B5629CFDFBF7D5E39)：单击该按钮可以切换日志视图以及自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/4zGFjUmUTdWgMMBw-AAmiw/zh-cn_image_0000002792863898.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B168BC8B4009AB0C6CE03885E9421D352E74325281F2402ADAE6DB4BD0B698A4)：单击该按钮可以关闭当前日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/c3MYzgIlS6mt5ehJSPeGyw/zh-cn_image_0000002793023830.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEA7CD7BAC6ED8FAE0ED2223572F4AD6F50A1D25EF75CCDAD5BD97E5ACF5825)：单击该按钮可以跳转到HiLog日志相关的在线帮助文档。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入希望过滤的信息，即可过滤显示所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/kuNLixKCQrW9uWhOJ2uOtA/zh-cn_image_0000002821823815.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=89DB194AC98093AF8BC31BB251702B97BA99447E7071D806B2E49442B21E5C69 "单击放大")按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/C7Mach_SRwCWUwO3QqcuQQ/zh-cn_image_0000002821823831.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=654EE25C213601D58BA3422F369B78A89EE407B2BC73AAA26DEB39E30F88FA90 "单击放大")按钮表示是否按照正则表达式匹配过滤，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/dgCSqAKLSrepyyp44wjmeg/zh-cn_image_0000002793023834.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=62484332FC525D8EAAF6A0E51F1892669DCD3239C75844F48058484133EA05CD)按钮表示关键字是否高亮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/s97bqPEGSY2NLSEN6kt-WQ/zh-cn_image_0000002792863872.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BFC0293655D94D4EAA705C2A486B0A795AF3B1ACF23D5640AB37BF1CF53C24C)

从DevEco Studio 6.0.2 Beta1版本开始，支持使用逻辑运算符&拼接多个关键字，精准搜索日志，&字符前后要有空格。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/P4979I3pRIumJ7SbuvraWw/zh-cn_image_0000002792863912.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=AACC8CBE0B0B855721ECB338257A3C465C90B3606D2C0C79638070F4A550C8C3)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，开发者不需要反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/r4jbBRViR76pzmcK0Tlm7A/zh-cn_image_0000002792863870.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=01A978C6AC5ED23928B56FAF20A2EE2DC01B644A9AAE827BA861228BC19C199F)

* All logs of selected app：按照应用进程过滤日志。
* User logs of selected app：按照应用进程过滤用户输出的日志。

当选择All logs of selected app或User logs of selected app时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

**说明** 

由于设备启动时，USB调试开关没有开启，部分系统应用没注册上，HiLog进程列表无法显示未注册上的系统应用，如需查看此部分的日志，可以[按关键字过滤](ide-setup-hilog.md#section1264082914019)查看，或者保持USB调试开关打开的状态，重启设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/rvsX-b3fTA-LCY8HyxZdew/zh-cn_image_0000002792863908.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A24722F91D88AB77CADEA3E5265A2EDC5E74C71B7717B8803B41EBA63CA31994)

进程选择窗口可输入PID或应用名的关键字搜索要过滤的进程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/jpVp7knXTNG9ncACWP73ZA/zh-cn_image_0000002793023846.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C9E2D6063365F6CBB6CB8D22E02E5E7BDC5D703DD5DE12E1C56B9B0C7BE514)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤某一级别及以上的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/rnBxmWKyQKK9gtiWPxwuLQ/zh-cn_image_0000002821823803.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CFE3F37DF0904EE9493F5FD7CD954327655DD303EFD0E7A899604DE1659BB3D)

如选择Warn级别，则过滤展示Warn级别与Warn级别以上的日志信息，即展示Warn、Error、Fatal三个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/6rTNcBrFTTK83HVE_uX4xA/zh-cn_image_0000002821743821.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E4DD4E750C9A75E0C871C9B249E8D7149571526D722506CDBF7DF0CA95BFCA0)

### 按日志标签过滤日志

从26.0.0版本开始，支持根据日志标签过滤日志，可输入多个标签，不同标签之间使用英文逗号分隔。如包含特殊字符，标签需要添加引号。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/4pAGH-yIQ_S6bGXstZ1OlQ/zh-cn_image_0000002821823783.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=6652300591D6208D1993997380ECFDEFA2724643F517E267F0FA086907219F36)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**Config custom filter**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/VtTQqGCDTMSwPl0I3rVa3A/zh-cn_image_0000002821743813.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E19C39BD44566FD6357E6BDFEBE426184D8713478C9659A342F696843A4DAB3)

先前介绍的过滤选项此处均可配置，同时增加了Package name和Set to all projects配置项。

* Set to all projects：此配置当前工程及其他所有工程均可用。
* Package name：按应用包名过滤日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/hz1Mz17qSvW3RkKUYx0OEQ/zh-cn_image_0000002821743787.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=56148499D566B10745D99AC10951A829C464C0D09092D94F7D8CC85B49391E80)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/NtKsYRRBR12OwML5bNOziw/zh-cn_image_0000002821743795.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=1447B028573A642271A8A575C9DFAA5C10A2AD1E958DE404445A74A4F16F9E7F)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 自定义日志显示格式

开发者可以通过配置自定义格式，限制每条日志只显示用户关注的信息。

点击左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/FP7JMOCsQVyYhy3VojY2bg/zh-cn_image_0000002792863892.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1EBEDC19E00720F1F3B865EB12B7B884821469B8941ED888386DC52C943AD6A)图标，将弹出自定义格式窗口。

* Standard Views：默认显示所有信息。
* Compact Views：默认显示日志级别与日志信息。
* Modify Views：进入“Hilog Format”窗口后，可以按照需要自定义日志格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/DBd8toXWRTqPZXZq7m-jUQ/zh-cn_image_0000002793023856.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE3C432FDEBD63C2AC6B31CDBC9ECFBCA7588CB1851007807B3AC4CB6D3BBD7)

在“Hilog Format”中自定义日志格式：

* Use as default view for new windows：新建的HiLog窗口以Standard模式显示还是以Compact模式显示，新建后开发者可再自行切换其显示模式。
* Show timestamp：是否显示日期时间 。

  Format：Datetime/Time 显示日期时间/只显示时间。
* Show process id：是否显示PID-TID 。

  Include thread id：是否显示TID。
* Show domain/processname/tags：可以勾选以下三个选项决定是否显示domain、processname、tag。

  Show domains：是否显示domain。

  Show processnames：是否显示processname。

  Show tags：是否显示tag。

  Total column width：domain/processname/tags列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示以上勾选内容的完整信息。
* Show package names：是否显示应用包名。

  Package column width：包名列的最大宽度，超长信息将会缩略显示并以ToolTip形式显示完整信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/eSosc0F8S6StAmps-e02tw/zh-cn_image_0000002792863902.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB8F09E2F0CC095C787ACF14AC29FDB4DE5A19709875E48D482FEB85287D1CE)

## 超长日志自动换行

当日志的消息过长时，日志窗口可能不能完整显示日志消息，需要拖动滚动条查看信息。此时开发者可以点击**Soft-Wrap**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/EXOJDwenQ_aimUCR2yEZEQ/zh-cn_image_0000002821823781.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=780F67E4D8698C4974B1F62E9F0970C9221840FBDB63FF69DD6122BB3A516614)控制日志消息自动换行。

**图1** 未开启自动换行  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/g-zc_32KQSCnKRFH0sLMCA/zh-cn_image_0000002792863920.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF9650C46CA754FD487E484BD64E7ACB9B1BA943C3B65099A5AA0F022012B8E)

**图2** 开启自动换行  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/vO6E-U0zRTaQF1FXuFvmlQ/zh-cn_image_0000002821823787.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=2676FD67DDF95C817EE920ACA96217AB417867AB2D1F57320EF6C2A6DD11A8CC)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击**Scroll to End**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/_J1wzovFRaiKzaY7b824XA/zh-cn_image_0000002821823809.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=68890F8353B77F9137405335C7AC06BBAD003557D3CB362D3ECC4E4475B4597C)使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Qbab882PRmCQKROoEKFLwQ/zh-cn_image_0000002792863888.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB2662368D1D3918E7C108CD56C4B64FA7B3C6F2EAE3E3097DE4660E84A4C7E4)

## 导出日志信息

用户可将经上述步骤过滤后的关键日志信息保存到本地，以便进一步分析。

点击**Export HiLog**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/bPlQwa0mTdWsBhMq752Bfw/zh-cn_image_0000002793023838.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AF2F459133139E57343131188E33DAFD4A4C0013CAC9D42B6827C7F15F06C1E)，在弹出的Export HiLog To窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/B0mVDcr2RZiyFaf6yxOpgA/zh-cn_image_0000002821743785.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=39574444BA85FA7ACB121BC3EEDF55453CFD71AC07B6B676B2F28E84B13230F6)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. Log组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击**Clear All**按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/5wyPy6MrRBiWg1K3NtEvvw/zh-cn_image_0000002821743781.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=D594D71DE89CE604E251329291CA783186B35002444B1B42832FB1B8BE06B4B8)，将同时清除设备日志缓存和HiLog窗口日志缓存，以及当前已经打印的日志。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/kBP1OZ0lSnWYrMlDgSxiAQ/zh-cn_image_0000002793023842.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=347E591510EB485785B0EFBAEE56AF48DB7FF1A49B03FEA600954A28CE8DA399)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

点击**Settings > Buffer**，进入缓存设置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/U-uUeSLQSFe75ykwYNMayQ/zh-cn_image_0000002793023868.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F8B422FC2776442E26843C49377AFE4AD96A85A50801E9919E530622B27B501)

默认缓存大小为4096K，变更缓存大小需重启HiLog窗口后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/QwfUrYmdTraVEwJreYQdJg/zh-cn_image_0000002793023852.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=0502090D3E017BDBFD56167F8C105966BE6D7A59E5252C7111C3725CF5FC3109)

重启HiLog窗口操作：先点击下方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/7rJUtBeKQj6lh63sfZDCWw/zh-cn_image_0000002821743797.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D596A61439D55047140E4D84085F1B1C0DD8CCDAF11FFE69F350FF3EB0D9BA4)按钮，再点击上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jJ5WJNpQSWSH6wrE1x5rfQ/zh-cn_image_0000002793023832.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E0970F550B1F2F54852F954C7D6E5120629B2F44AB1F6353371AF92B18D06A1)按钮中的Online Log即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/xJzECAiNSGWsxMi1FsnO8A/zh-cn_image_0000002821743773.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C937302B4FC5F30F31A957A80B1D2A96D9CBBFA096FDDEEB68522A0EEC28471B)

当日志量超出缓存时，顶部的旧日志不断被清除，因而顶部日志信息处于不停滚动的状态。此时若想查看此处的日志信息，可在日志滚动时，点击右键，勾选**Pause Output**暂停窗口打印，查看完后再取消勾选，重新开始打印日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/xxsgZq2hTvOofpQ_w9QeUQ/zh-cn_image_0000002792863914.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D7B4F7C485876E71D1BF491807DF9F2F7F836CEB2AEF0E3B23537501461F82)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存，默认为256K。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/rs3__7VuQLSeTyz5rB7ldw/zh-cn_image_0000002821743811.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=49F8DE84A626B96711E625420A9593F5098DF7A7401F2ABAECE1F896146E301A "单击放大")

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/kMT40mfzQv6U_UN4DQ9ylg/zh-cn_image_0000002793023878.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0B24C12DE7816904A6E7C6B6C590627C0AD2FEDD82B8BCA22D6F6B88DEDDA6B "单击放大")

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/GbcUeyWdT1OVyUkjEPoUBg/zh-cn_image_0000002821743799.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=735D4D9B450D7F2092C8239EBBD1FE135666CB287C86F7F31F0B0D566876A417 "单击放大")

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。

## 查看/导出设备离线日志

DevEco Studio提供查看设备离线日志的功能，支持查看设备中/data/log/hilog路径中的日志，离线日志窗口中展示的是经过解析和DevEco Studio格式化之后的日志。

点击HiLog窗口左上角New，随后点击Offline Log即可打开离线日志窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/2xy6nKsdTmCdajCO67eSpg/zh-cn_image_0000002793023862.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D5DCD4FE08A1CC9A3E400522792F5BF9A824A9BFA6AE199E1C420C59D2BE5F)

离线日志窗口左边工具栏中的按钮、日志级别下拉框和搜索框和在线日志的功能一致，设备下拉框仅支持选择真机和模拟器。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/3UbEXQVcTaqnDU1VpHw8MA/zh-cn_image_0000002821743801.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=452B09AB8DDA9F96BDCDAECDE51CE1D02562187337277126610D76B9F25386ED)

离线日志支持通过时间筛选设备上的日志文件，默认时间范围为打开窗口时的前三十分钟，除显示格式外，也支持通过键入yyyyMMddHHmm后回车进行时间输入。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/epcUi3m8Sw2h3ApkH9txNw/zh-cn_image_0000002821823785.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=45F6621A27C6911BDF613ACDE6101B69547246FFD42B007578BFC40FDF0F5205)

在输入时间之后，日志文件下拉框会进行刷新，点击文件会从设备端下载并自动解析后输出到离线日志窗口。

由于最新的日志文件内容还在更新中，在达到设定的大小前，内容会不断增多。如果重新打开离线日志窗口或者修改时间，日志文件列表都会刷新，会从设备端重新下载最新的日志文件，解析的内容会更多。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/rjwQp3nIRU2Rgt3KJInLng/zh-cn_image_0000002821743793.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=86AAE8E18EABB12F8AF9BE36EC1CE2E176504AEFACFC986F0EC878301E98DF94)离线日志窗口能输出的文本量可参考[设置HiLog窗口缓存](ide-setup-hilog.md#section106741332995)进行设置，设置较小可能无法显示选择文件的所有日志，推荐设置6M(6144K)。

通过设置窗口的缓存大小可能无法展示完整的日志，可点击左侧工具栏的保存按钮导出离线日志，支持导出解析后未经DevEco Studio格式化的原始日志文件，导出的文件可以看到完整日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/5AEyYMOsReCdUjKKIbSG5A/zh-cn_image_0000002793023840.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=08FCB0C0BA0560F71174BD6456C9FF86B5864ADCAAA7CCD73BB8E09BA7921FA1)

## 终止应用

从DevEco Studio 6.0.0 Beta5版本开始，在日志窗口点击**右键 > Force Stop App**，可以终止该日志所属进程的应用，不支持系统应用和release签名的应用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/4QQCgVaGTyei4h3dV-6ylQ/zh-cn_image_0000002821823825.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=1944FDEB5D882B2D30578053F6913424F3E6685B4387AA3CBB942DF97D57CE55)
