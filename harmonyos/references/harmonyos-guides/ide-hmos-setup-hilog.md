---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-setup-hilog
title: 日志分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 日志分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:67183238b5c99a99aaf0aa9e320a83ab94e45b72ae688432ce468ba09bf1a869
---

鸿蒙电脑DevEco Studio提供了“**日志** **>** **HiLog**”窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/h353JlAvQSClAMH0fxMg_A/zh-cn_image_0000002820720897.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=2349BB0084B49C373E977011A15D4BA7DBEC4989746B43086B1090C67FCC49C9 "点击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

| 第一列 | 第二列 | 第三列 | 第四列 | 第五列 | 第六列 |
| --- | --- | --- | --- | --- | --- |
| 时间戳 | 进程ID和线程ID | 日志标签 | 应用包名 | 日志级别 | 日志内容 |

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/4UIjzxKIQi-VUezm1MloSA/zh-cn_image_0000002792000928.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=8812BA15F61749A203EADC0056C6B68B879B870B3D0FABE95049E94E9AF0AE7D)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/zA4RTVWgQDyj7J5ZVrXOrg/zh-cn_image_0000002820720903.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=32C0A1FB04D726980F4B68A46CDA85C7AE07C9485521EC2209A9DBF1299B0836)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/BmmDmfA-Spm7a1a1DvzLBg/zh-cn_image_0000002820680887.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE990F9981DE819CCF3B5D125C7737B6F8964CC5294CCD09DCB867093E2B2B1A)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/yIQ4GmQGSXOqtKckp1nwEw/zh-cn_image_0000002820680889.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BA8A23D2AE946AEA213D3A7926970F59E8BB78D326C347B317561E1029B28ED)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/qxce-M70TxW5mUB_DVMNYg/zh-cn_image_0000002792000920.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=99D00E98BA3B2CA2E22688EE38013C743952E4E7FCA4EE0879B2B8C191F6FECF)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/AINM-LbpQvuwF6T7Is9Wrw/zh-cn_image_0000002820720891.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE083E4803100A22DC132E7472C9ABA9747BB93CA8B6AA18BEBE2BC2A9FE81A6)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/mr5ilwlQTkmt83xT4U69qA/zh-cn_image_0000002820720895.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=39AB65AA34B02657DCC3435962C120D1E1119DE4DEF1400DD4B29DA8124B7D8E)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/azDdhDnYSrC6gZxnmP7RmA/zh-cn_image_0000002791840954.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF1512DB5671337457D24964A36BD818ACAFD4E917585B33C7FE13A05220BEEE)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/NQVqBs5dThmv56NcxnlxJg/zh-cn_image_0000002791840970.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9F9E7B9C0CA49980A5D4278C737DE799561E780297217B3E4390DD5CB4F3CA8)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志**或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/ahXLIEU6SduVQacAJN5oPg/zh-cn_image_0000002792000922.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA6007A3D54C54A92E98610343EB0F92C0D25587882D9DEFAFE47B7BB9C441C8)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/y0fmVlcdSr6oSUis25q7qA/zh-cn_image_0000002820720889.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=492BFA717F2B9FC51D900514F64FB14C86E510E43C4997DACF2AF51EE4BBA821)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/9wbqg83KS_u_VFhTrjt5Sw/zh-cn_image_0000002792000924.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F6129288FE7E01318F0A7A16A5657CF23A700A738CF3D3FA0F5FC3AE1F28C4)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名**和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/6FH-Fr68TvSoSgxp2vLXBw/zh-cn_image_0000002791840942.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=59A0C809D98F60AC9EFA455C517BA4519C936F33B1132A5DF7AB77A472B46EA0)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/rVWbjvtOThCoTjy3wFn1qg/zh-cn_image_0000002792000938.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3698F7FFCF2A82952E2EFA3E55EFDDBC6746EAFFD89F642A1745766174C7F93)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/FkZ9RigLQIaY77GfWzqZAA/zh-cn_image_0000002792000916.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ADA514B19D2C355C6A2C2D24F551E06332948A76530E5B956D18068EA56C969 "点击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/YtEsMmnSSBa5kPO6pGrg4g/zh-cn_image_0000002820720901.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7998EBE36BC6F8B79F00AAE36E02EB4814A60EE3313D88A2071635C5ECA6757)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/9FZzBkxxRgSOOLWKGuKhhA/zh-cn_image_0000002791840956.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=94FB7E7048DA7F592DE6BE7BBBEDD79572D24522DEFF308F984088003CA5109D)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/elCuiFQzRIqCy2pYW69NoQ/zh-cn_image_0000002820680879.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE042A6361E874266A671543179CE0E7F3E34716B7F7BF96C14454ED3CDD8A71)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/dkuZAfcJQdC6DyvNC8vDzw/zh-cn_image_0000002820680903.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC07EB115726E32CDA31DB29D2F18C16634049A6C433B750A8E32BB4AEE8343B)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/VmhueYyDR92LpDmZkWfhWA/zh-cn_image_0000002820720907.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=78FB0B147AEA6ACC719F6941C2F161EDDD9EB4375DA41F23FD6CDF99461C8860)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/wEgK6s1_RHu03KCvxko_AA/zh-cn_image_0000002820720885.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F3C973952AC4D1F01DE43503E6ECD8160D4AE5F13FA36EF8DFD1C403067D48 "点击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/zQhdZPDFSL6cAdW7W4hjJg/zh-cn_image_0000002792000940.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B6B4FD918F38D67DFAE36E2A02F629AD506AEF3236B7650ECAB5026BDF76AF5)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/XwdSy8tJREOsZnz81WlsVg/zh-cn_image_0000002820720883.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=52A758E451499880668556593C55A641176AE92A2E82693263E2D1FF8B809C3F)按钮，将弹出两个选项**：清除控制台日志**、**清除设备日志**。

* **清除控制台日志**：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/RH9SPl34RpKS2NxhWbac6w/zh-cn_image_0000002791840948.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=925927760D0929471BDC0E1C2DC4E96A9AD733D12F3DD57B51A6BA15B60BF5BA)
* **清除设备日志**：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/T2amZPsWTaK75vcRUnefTg/zh-cn_image_0000002820720899.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=6693DDD0CE75510091DFED33D182FB7EBE82E42665BA189F7F0AA1F4DDD14C0A)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console**面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/f7Psk3WfRLyDTlLE5HHUng/zh-cn_image_0000002820680905.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C88D6ECD8D9297809BEFCCF0A5AD19E93003BBA055D77DEF9E5FA27DD858DF9 "点击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/h_LEligaSH-SxVsT6w6h3w/zh-cn_image_0000002820680881.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=4177BBA7643DDC6160C417D8A13D18818B134DBC912C2D3B3EA47A7C0E3B308A)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/X9R0ANE9TZKTS3HLVOx85g/zh-cn_image_0000002792000934.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=C81E78BACA00691153082AF8ADD657F6F05D1399B979AFDCD7A7F8B59F4BD430)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/3gCP_7BVTRm1Tn40ovkw0Q/zh-cn_image_0000002792000930.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD01577CC6DE52D7CC01E6EDF5998ACB844760F016655BE5724B598FF054D42D)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/6R38fQy-TW6jTtIo1N-TIA/zh-cn_image_0000002792000936.png?HW-CC-KV=V1&HW-CC-Date=20261201T092136Z&HW-CC-Expire=31536000000&HW-CC-Sign=31B67EA960E6746566D677786503B13C5498E5E5BB800AC81B0730AE9581ECA6)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。
