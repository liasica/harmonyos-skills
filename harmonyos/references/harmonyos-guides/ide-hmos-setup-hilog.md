---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-setup-hilog
title: 日志分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 日志分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:2eb76f84c6e880c4f25fbca2050b1328ac9a7343a59db827178f421cb636e275
---

鸿蒙电脑DevEco Studio提供了“**日志** **>** **HiLog**”窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/kgjVTpcIQ_eF4GINh8DPUQ/zh-cn_image_0000002838447149.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5BD1DAC4ABC810EFE2CE3EB2BBC850F137F2B46FCC37F69E8BC44EEEB9D963C "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

| 第一列 | 第二列 | 第三列 | 第四列 | 第五列 | 第六列 |
| --- | --- | --- | --- | --- | --- |
| 时间戳 | 进程ID和线程ID | 日志标签 | 应用包名 | 日志级别 | 日志内容 |

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/8va14C-VTk2LMM-d-t2zxQ/zh-cn_image_0000002838367163.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=F77F52F5DE7444A8CB8DA5A04C524BE6BDD56153D174D3E918D4DD4E0F1C8100)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HXK_gLvjTJaP7iCpp75nFA/zh-cn_image_0000002810167238.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=53F12494B733D7134DB8A32D65EDBCD7B0E9585415EEDD14C0C66886479A85D8)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/bKS2NQpDQCGNAVPT1kfZfA/zh-cn_image_0000002838367161.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B2544AAC202D560DD4B1C09E44AE6D72F7B5C97CFDE1DBBC3154886072B0807)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/pRQS2slNTjCplCJ5pHYpoQ/zh-cn_image_0000002810167224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=C30AF2D7457AB5E547A3CC34550CF19ECA1D8F3E1D325485402B2BA17997006F)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/dgTuqHV0SjGuRnetFzTomA/zh-cn_image_0000002838367157.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=677BAA2D1AC495E0D45D2DBC714C8386474C52C4CFC109E0EB014001607339E4)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/cR7m8CQSShK3i1LCJ7NL9w/zh-cn_image_0000002810327200.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCFAA04DA21AF354EB48583AC6C53481559ED62319BB4973CDCBE228A6042C2B)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/U6LjQBCJSzaFWm5VIhQVfA/zh-cn_image_0000002810327224.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FEB2F8D813D294D7611CD008AC435CA34118BD069DA7E9A437F0360FAC24A37)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/RXj-hpPYSgykIKMXGUyQcg/zh-cn_image_0000002810327208.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9297AC818E9B6A1F08ADD07EC1B89C6A66BA0164254B37062CAD6E9A0B04D1B4)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/TmcQomZvTpKudJg0mC6X_Q/zh-cn_image_0000002838447169.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F5532BEC2E9BF437C911D2F5A9F3008635307F45A0897470031CD8B13795BC5)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志**或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/xJ3jaIlVSQqImlNFuiTLLA/zh-cn_image_0000002810327212.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC8715F97B133AFADBD1DA629F9658F23BEA0668CC0F2346C9328AF87B7D9CAD)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/z9tE5VzARNKoEB6vNZWVEQ/zh-cn_image_0000002810167216.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=74D2FE5BC0D51518993E65F32D13713DB811F181AB327199F1B2B776684D9E0D)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Q5hyr-6JTYS7UYAZk0otgQ/zh-cn_image_0000002838447159.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=8068CCA00F7178B9D0720D6106DF13F0EFC8065460850617DB498DFB1CE28E3C)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名**和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/x4A7Gh2AQVmCmVxZFxR7zw/zh-cn_image_0000002838367139.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABD59C05782680D1426B090F85D6AEA976EE933731E653574280F91169807A55)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/NayYxmFKTq2MZ0zSj6G7CA/zh-cn_image_0000002838447165.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEA07DC6A83F90E00FB5C9EA360B4A91DEAB705D743EAED38106078225BB824A)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/v1Rta5ErQ8yRipILPW0NBw/zh-cn_image_0000002838447153.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=4013C47171021F5F830C3C73D9B9FD3B7E090F1D95FF5213F0B32AA18CD5DDB0 "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/bGG9l0s9QQylDJfQOMMQqg/zh-cn_image_0000002838367147.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FB9FDFD36BE20790AC2D7ABFC09CD8DE95BD5C56ACD964EBEF2D710DB4CBF3B)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ee-Gl6yGRw6fLbFA4ew_Ww/zh-cn_image_0000002810167232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=E62D7C810406D8C5C3690A4FD770004422F98ACF9A1581077A5E8087E14BC17D)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/N5ox2IGrTAW2IpC-L9eAbg/zh-cn_image_0000002810327222.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E2D8A2A1A4934721FCAD4A7CC766E5AF9023D5AC0D1213992829A5C3DE847FD)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/iO1ZHC5uTjax-ro9x3zjkw/zh-cn_image_0000002810327206.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=565DCE7EC10B1177AE266030882F41805BC3D372A3095A4B87AE31E8DE5C3F6E)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/ob-HwExfRJmKN-i0APQiKw/zh-cn_image_0000002838367159.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=B428D5F583EA4F7AC27F9149CA289EF4EEC8355882B43C36A1FE6249A667E076)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/bpKmdVmwQM6WvFwBkjWKCw/zh-cn_image_0000002838367137.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=91EBFB1791B9BCE215F3D371392A914BA89FD314315F708B09FDC40B07624961 "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/zMb_HZ24SDu8se5PN0ImAw/zh-cn_image_0000002838367143.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A58DE18F0DA74337B0473C3AA985718DEAEDF333FF0BAE9E9B94C00E383A6A)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/Wv2Xn87_TSC3U09bJCxBzA/zh-cn_image_0000002838447171.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=4636F3AEB4C5C91C299E611819E0030B92B0DF2514E552B1F449B66A0006D328)按钮，将弹出两个选项**：清除控制台日志**、**清除设备日志**。

* **清除控制台日志**：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/02DblhrAR66M04dMMjUGKA/zh-cn_image_0000002810327218.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BA75F37B8CA16D4EF2033332E645EBD976901B948A9AFFA3F9F3F12136A278B)
* **清除设备日志**：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/CyMVk3rIQnmI5bVmJw-VZQ/zh-cn_image_0000002810167218.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C4851E553F6854803073B02322CAC33304EC1C9772175CED5C5A9EA0C876BE)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console**面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-6En-D5EQIyBTR57uyFRXA/zh-cn_image_0000002838367153.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B51169F81A65990F39449DAD9C93305EDAC715CD2ADBD88D19C206015E5273 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/og26dzSRQfemJlwDLxSZsA/zh-cn_image_0000002838447147.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC6C08F60F3BB0AD9FB6460930A89583C651B5711B55CDA29CA536B6B0B1CCA2)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/nLa0paObTP-9wKVAkcDysw/zh-cn_image_0000002810167240.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A26AB65BA5B1EE0D149B69C4207DCD97387117D8D71463F07E115C0E104AB4B)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/G5OJO-OTTHm0hZjuoclLNQ/zh-cn_image_0000002810167222.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=1967E1CE57A9192F046DAF0F77186ECFA5179BB0ACE49F06BA525BA9ADAF29EF)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/vGve1u_3T0qU-Ck73_Gtvg/zh-cn_image_0000002838447145.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EE5077BACA72ADECB6AB36A9DC4870236A516391A559377CC75357DA362D479)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。
