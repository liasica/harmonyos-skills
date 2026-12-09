---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-setup-hilog
title: 日志分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 日志分析
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:239f61c79d706f508a8a1d469cc6b15f9e3f40096756c712a750b2866ad96a67
---

鸿蒙电脑DevEco Studio提供了“**日志** **>** **HiLog**”窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/zolx6tZ4Tg-Lk5w0Rogp8g/zh-cn_image_0000002827191147.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF48241265579C8D1ED5E9F8FD4EE5092E3E5DABC00CC48226A4CD1AC59B3797 "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

| 第一列 | 第二列 | 第三列 | 第四列 | 第五列 | 第六列 |
| --- | --- | --- | --- | --- | --- |
| 时间戳 | 进程ID和线程ID | 日志标签 | 应用包名 | 日志级别 | 日志内容 |

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/dcej-dxnTGyW03kRcDUkoA/zh-cn_image_0000002798591300.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7F4D49CEB1C568BA6A54AAA09BBD88F793B8B7564E69E1949DE30E8FE601F6)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/8N1mHmc9SLe7Pswydp-KKw/zh-cn_image_0000002827191157.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4712710FD8619A854F438BC516CFBE7ECA0A0EC05CAB9891880FF9F8369D94DA)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/LMl0hOjzTDunRTcpXDK9aw/zh-cn_image_0000002798751226.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=8286F5ECDA9AC4807B9B1E06A7E6FBEDCAF8395E21EE9DC943C7EB19913CE649)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/iB1W0YvrTji0_ZuJwAmGpQ/zh-cn_image_0000002827031199.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=435A0178C5CCADF858E7110CEC1AB918F70BA67180FE3C80D67962FC0575E593)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/S6SroEXVRjWylgI_B_JvcA/zh-cn_image_0000002798751218.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D30873C8F37E36CDCE9F78FD8F9E422ACE3F9B920E5B9FFA756E0EDE30DA539)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/q6Fto42mRz6O6RBXQxRUGA/zh-cn_image_0000002827031193.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=83C864A867F0534A7B8BAB9C5AB66C228F069F63E0F1229CC6714F4AD4A25E79)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/wehCWOkkQCGKyDGM4YfnNA/zh-cn_image_0000002798751220.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=1120C16A330153995C382BC0F3BF602B4FCC7776A590291934FE6000178F797B)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/loX1oGaOQbOI0ZDDZQYTfA/zh-cn_image_0000002798751222.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2EB5D9BDB0E1AD24CE32737C1916140EDC2A4B35DECCAA2279C02E341C21043)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/DiGorQG4SOKMwuK0Mb-GpQ/zh-cn_image_0000002798591318.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=649FF2E0E68529BDD264923A5A950B6319CE1C1560CC4697021EE6D5B77CF966)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志**或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/ax3t2k-WTYq6l2P9x5_BKA/zh-cn_image_0000002798591302.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=D027FDC99FCE6C45F76034002228F604ED4F5FFDA83341C24FFCBA6C4EF0D4DD)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/FuiCydAYRhesBjkf3t4gGQ/zh-cn_image_0000002798591304.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=564CA8BFBC0D343726784D50297D77166AD73A50A718F48A52D9E7707393ECB2)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/Ne9MqcowQYODvz4F0fo_Mw/zh-cn_image_0000002827031197.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A5442DE99525DB52BDA391A1726ACE6EDE6DC3ECD23E3961595D6193FA32532)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名**和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/TB7bFm4dQaSQp1s-3yDY2A/zh-cn_image_0000002827191153.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8287C9BF6B14C3A267A9AAD92EFBB875F43AE273247C2A8C6E44ED678687A9A)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/wsPBSVh1Rb23Uh1z7LH3rQ/zh-cn_image_0000002798751232.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E9941D25A0CC5B5F906A1703BFBF6B54DE0F396F0F690815A9551F0981593E)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/lbX49Q8cSEy_hda0dYBiCA/zh-cn_image_0000002827031189.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0609940CD645756220C19202D45A8A436AA00C13D94128FC1F57CF999E29D12 "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/VS5jAaIMQRG6m2j7CWNr-A/zh-cn_image_0000002827191155.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A33D67302DCF70F73C635DC12F0A896DF7D9AA46A32F07E5EBC7E65DD178F49)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/LEn4wG9KTqyppnv4BKQuHQ/zh-cn_image_0000002827031201.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9F2B46F236424BF4A9BD460CD1958B9F08FE4AF4CFFCAF6266251D7905298FE)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/iZGXJoEDT66aNkKuNGoyzw/zh-cn_image_0000002798591312.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=60CFA1AD28FFD988A146341D4D2AE53DEC916B0A92E754F3AC877932007648DC)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/r63wcLXEQdGvv4_oJf-1qw/zh-cn_image_0000002827191159.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=77B8EE01882BB26051AF148517FFA020EB63FA63E0BBC1B079E1A72CB750DB1C)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/ZvhKOQMLRvOnh0E_1KKe7A/zh-cn_image_0000002798751230.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CAD85BB5BF1331EACFDA04946C8008BC637B29A53CFDDCE9C62063D424AF11E)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/qMk4Lp5SSS-hfz5-2wvKig/zh-cn_image_0000002798591306.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=B91F1859E800617E81FD1346B460BBE676C766E03BC8EC3E62DDB44D56AAD486 "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/4MYLyeL6Q8amb3Z2g1EwJA/zh-cn_image_0000002827191149.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=396F9229032DDDF6DEA17EC79CFD972A92FE633DDE8A803B8AFCD557E65A16B4)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/HP2Yuk2nSsGRb0fs9aMTTQ/zh-cn_image_0000002827031203.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD3C64D3D22C234A949EDE3C72EFF1B8DD9F1BD6EBD1106D063CC36EA495007)按钮，将弹出两个选项**：清除控制台日志**、**清除设备日志**。

* **清除控制台日志**：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/b0KlZxQYRHyv6vxkj46MFw/zh-cn_image_0000002827031207.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CFCFA970E0544C5874154F8A6391E3E10BE0687524F2BE8E485EAFDB2BC4C86)
* **清除设备日志**：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/RS9EhGepTlKWY60tqqLT9Q/zh-cn_image_0000002827031205.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9BC27345B6BAC47A6E8EF38D0C7D29C4D9E50D40E06F3F04588596C31EDCB85)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console**面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/FcOcduuATP-r4ZbHYSTYgg/zh-cn_image_0000002827191151.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=63B905DCA4B9861F2067B061E2B9EC2177461E177E8FBFBD4C4891F41869C930 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/d3KJ_wy0TQaOclzHSi_7ww/zh-cn_image_0000002798591316.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D647CDACA5C6A95B178A2E8BFC6C81395734C710E386ADC8E117F75D19AA7E)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/gmWJ11fARiCJz-EO0PL49g/zh-cn_image_0000002798591310.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=05B648FF81A6B45DB3BFEBC8E46DE748685FFA0D7FD422551CACB896D4A4EA27)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/SV6U_LGcSwqTWAZsOG4gZw/zh-cn_image_0000002798591314.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=27A4547EAF06DD5722F62ADF8962CEC687CBAD3EAF6B7ACC4F38736F7A58DD11)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/cn6vGO3kTFG0JbzoyC4B5Q/zh-cn_image_0000002798751228.png?HW-CC-KV=V1&HW-CC-Date=20261209T043935Z&HW-CC-Expire=31536000000&HW-CC-Sign=42134835F94544C7B1419ACB5A75176BBE1FFEA1E9F2EF618D63DF33D79FA5F2)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。
