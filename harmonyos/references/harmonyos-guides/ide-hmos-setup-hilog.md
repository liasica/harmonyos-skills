---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-setup-hilog
title: 日志分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 日志与故障分析 > 日志分析
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:0d2f0a87b4c9b5ba4ef2c3c9b7aeab619c731a1f821ec150184e460c67e9506c
---

鸿蒙电脑DevEco Studio提供了“**日志** **>** **HiLog**”窗口来查看设备当前所有应用实时打印的日志信息。点击DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/w4KrOdLdT9aNi2XZap-XnQ/zh-cn_image_0000002827191147.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B783EF0AAE4DAE35B22D82DE0F004B979E04943EB808F8F850A7FC70F2D75F6 "单击放大")图标打开日志面板并点击**HiLog**，进入HiLog日志面板。

HiLog默认显示的日志为以下6个部分：

| 第一列 | 第二列 | 第三列 | 第四列 | 第五列 | 第六列 |
| --- | --- | --- | --- | --- | --- |
| 时间戳 | 进程ID和线程ID | 日志标签 | 应用包名 | 日志级别 | 日志内容 |

开发者可通过设置包名、日志级别和搜索关键词来筛选日志信息，还可以使用自定义日志显示格式、日志导出、显示最新日志等功能。

HiLog窗口左侧各个按钮的作用为：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/kmbzo8G9TImRoLWmWKWepQ/zh-cn_image_0000002798591300.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F02015725FA04DDBB6D91A258CF4A6F20BDF64ED55CDFBEFBC02325A6AFE60)：当该按钮处于选中状态时，日志自动换行显示，否则日志按行显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/a4C6fNvHTEaZCew3ynaxAw/zh-cn_image_0000002827191157.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E60B096CBEDC54AE15A51D839D9380FE6705260C2EC176FBDF54A5E6DD0C8260)：当该按钮处于选中状态时，日志自动滚动到窗口底部，否则停留在当前日志显示处。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/26w_ztg8R-WerYeDC_zKlg/zh-cn_image_0000002798751226.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8FAD6E3A12FB70AF5EB95BD35ACB73737DC99AFAB438D6D2A3DD450CE32726)：单击该按钮可以清空窗口日志和设备缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/RDOp43rpTAW3p1whzM51xA/zh-cn_image_0000002827031199.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B05C8D920064C050185D79D3506293DA8B7BBA3BA03CCFBA7990160256B5887D)：单击该按钮可以对当前选择的设备屏幕进行截屏，并保存在本地。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/O-fIqqaQRg-WBoEGEBa_QQ/zh-cn_image_0000002798751218.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B58288FC33223A24BEB90F5E09A6504A58034AAEA57F38115D8C49BB02AEC8BC)：单击该按钮可以保存日志缓存到指定文件。

## 过滤日志

### 按关键字过滤日志

在HiLog搜索框中输入需要过滤的信息，即可过滤所有包含此信息的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/kjAEiaknTC-bWS9WIUUQnw/zh-cn_image_0000002827031193.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D03773A4FFC873E5F5DCBE5973390E0D38E31439E28F3187FC2BFC9F7F96739)按钮表示是否区分大小写，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/tIiuiUzpTE6hj0Li30nIQw/zh-cn_image_0000002798751220.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=0776BE430A7E2501D508BC5CB4104BA0CDA060A34F43F4001E23D453AAE7E197)按钮表示是否按照正则表达式匹配过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/ICaM47XvRP6zE8CTaQj9Cg/zh-cn_image_0000002798751222.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9F23E212B7893E35020E5188B4F3421B59AE2ABD576DA1C63577E9C2BF78A23)

### 使用默认提供的过滤配置

HiLog提供多种默认的过滤模式，无需反复输入关键字过滤日志信息，只需要切换相应的过滤项，即可快速过滤所需的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/B7ipobhbTZWyEk1iMk9DRA/zh-cn_image_0000002798591318.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6AA9DED76623F5DFDA77480EFB15F90D332CA0F5DE61CEBFD93AA5584E11870)

* 选中应用的所有日志：按照应用进程过滤日志。
* 选中应用的用户日志：按照应用进程过滤用户输出的日志。

当使用**选中应用的所有日志**或**选中应用的用户日志**时，进程过滤下拉框处于可选状态，可选择相应的选项过滤想查看的进程日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/TiRd1uVfRISDc1KAE-ZcmQ/zh-cn_image_0000002798591302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=90D2A70DB641048C0AAB21D926476B061F3564AA2706A0728073A7DBBD3966C6)

### 按日志级别过滤日志

HiLog提供日志级别过滤，用来过滤一个或多个级别的日志。日志级别分为Debug、Info、Warn、Error、Fatal五个级别。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/oBWPE2uETdy7phzRO8ADYg/zh-cn_image_0000002798591304.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C695148BF6025615C5E621DA98B9DFC7328DF9BE2E02231EF1F703E4A40125D)

### 按自定义过滤项过滤日志

除默认过滤项外，HiLog还提供配置自定义过滤项的途径以供开发者按照实际需求过滤日志，并保存此过滤配置以供重复使用。

点击**新建自定义过滤配置**时将弹出自定义过滤配置窗口。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/s6bJcw1cShe6dbGpoUdW_g/zh-cn_image_0000002827031197.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA0B4EF4A2A30C1118838A56AFD540E43BAA43A3D1F455A846D35A5328EF227)

先前介绍的过滤选项此处均可配置，同时增加了**应用包名**和**同步至所有工程**配置项。

* 同步至所有工程：此配置当前工程及其他所有工程均可用。
* 应用包名：按应用包名过滤日志。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/SoBNPGGGQ7KMKB7ILFC9YQ/zh-cn_image_0000002827191153.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=920B0F2C653266B42A67DF72B7F01573304634D71D0C498D1ABC38596828ED77)

当配置完后将自动切换至此过滤配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/F6_WwabvTciMJXBgY4Mozw/zh-cn_image_0000002798751232.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=75D878428C16512719BED426FBB434CD79D126CD7131527A24203BBA6C2C6DD9)

切换至此自定义配置时，日志级别过滤窗口和关键字过滤窗口将在此自定义配置过滤出的日志的基础上再进行过滤。

## 修改日志显示格式

支持开发者修改日志显示的格式。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/1PZk3b0sSDy9-XL1ESGNuw/zh-cn_image_0000002827031189.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4472476E268DC827CB85464DD0DA3499E41E52D2BD114BCF214FEA557F63FCB "单击放大")图标。

* 标准视图：默认显示所有信息。
* 紧凑视图：默认显示日志级别与日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/gt1v9_6MSIuYYc6CezUgzg/zh-cn_image_0000002827191155.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3773B82F0648B1B314646D594357DA19F164BC92F955216C6D5893C008AF2A9)

## 超长日志自动换行

当单行日志过长时，用户可点击自动换行来使日志信息自适应当前窗口宽度，在末尾自动换行，在当前窗口中完整显示。

当日志消息过长时，日志窗口可能不能完整显示，需要拖动滚动条查看信息。此时开发者可以点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Lux6jgD5SF-pFGMD8rVluQ/zh-cn_image_0000002827031201.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FF7A24A5EDB1098C91B5EBAC2842F56442E91137FADB143F9A6C657B768A76C)控制日志消息自动换行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/psRM7i-5RDqxAlINfwitwg/zh-cn_image_0000002798591312.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CA7EF7BA58AC13B08FD9FD38398DFF2DC58F1A83B1F290FD0D543EC51F157FC)

## 显示最新日志

设备输出的日志信息会实时刷新到HiLog窗口底部，用户可点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/YDBZqoGATpOhMtcf_zpnWA/zh-cn_image_0000002827191159.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B316506F99DB614797569BB9F8A1D67D15C292608F96F034752C3DD9B91E43F8)按钮使HiLog一直显示底部的最新日志信息。当观察到需要的日志时，点击HiLog窗口，即可停止滚动，停留在当前行，以便查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/WzuP2kkBSYyagY-vOupzSg/zh-cn_image_0000002798751230.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=E911EF597B1CF51F8A0D440CC43B76E60FB06D35C84113C80BBCD7185B47787B)

## 导出日志信息

开发者可将经过过滤后的关键日志信息保存到本地，以便进一步分析。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/OYeeUtTlQgu88P6cmLOeVw/zh-cn_image_0000002798591306.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=1436338DA6EDA4350683D7E611D90C0FC3389DC12A01B07A5D9A176180E01448 "单击放大")按钮，在弹出的窗口中选择保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/c698mmHeSu6kELVhD7TrEg/zh-cn_image_0000002827191149.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=00070A7AEBE1E624F06FD41399903A104E7634EFCDCA861A911757EE9E5D25E1)

## 清除日志缓存

与日志相关的缓存有两个：设备端日志缓存、HiLog窗口缓存。

HiLog显示日志信息的流程为：

1. 应用输出日志信息至设备端日志缓存；
2. 日志组件将设备端日志缓存取出，保存在HiLog窗口缓存中；
3. HiLog窗口根据过滤条件，将HiLog窗口缓存中的消息显示在界面中。

点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/zWznH6h_TWKN3qd7EMK81A/zh-cn_image_0000002827031203.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=056F88A1AB9B0F785AAAE3D695F592191770CB66026B0CC5C03FBBEDD4C9333E)按钮，将弹出两个选项**：清除控制台日志**、**清除设备日志**。

* **清除控制台日志**：清除HiLog窗口日志缓存。日志组件将重新从设备端日志缓存读取日志消息，因而执行清除操作前已保存在设备端日志缓存的日志消息会显示到HiLog窗口中。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/M55i0DR9TiuZlpyygxlNEw/zh-cn_image_0000002827031207.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E3A4D9CA60CF197B169C05F5FD7FF7ECD67D4FD1436E3A44719D7A11AEBB30D)
* **清除设备日志**：清除设备端日志缓存。此操作将清除设备端日志缓存和HiLog窗口缓存。HiLog窗口将显示执行清除操作后，新输出至设备端缓存的日志信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/HOpitPJiRwGA5YVJeBasNQ/zh-cn_image_0000002827031205.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=09FCF79E464170235A55B6E61DB3806D7C50C2466EC12F11A42B1D5990D3793B)

## 设置HiLog窗口缓存

HiLog窗口显示的日志信息保存在此窗口的缓存中，缓存的大小决定了当前窗口能显示的日志信息的最大数量，当日志超出缓存上限时，窗口中最早的日志将会被清除，新日志在窗口底部输出。开发者可以自行设置窗口的缓存大小。

进入**文件 > 设置 > 扩展 > HiLog Console**面板，或点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/nheljcs1QReqkYzJR8vphg/zh-cn_image_0000002827191151.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD433F1B6356E9BC23FBE12FB96B01268D9C1D40066252741984CE95E1121DC9 "单击放大")图标，选择控制台设置 > 缓冲区，默认缓存大小为4096KB，变更缓存大小后实时生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/UhwiAvkCRpCWGnqh1GIbpA/zh-cn_image_0000002798591316.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C93A9B9173DBCD10DCBFF37A0EB48DC292AC304C2353A43B27BAF5B94CB8D43)

## 设置设备端日志缓存

使用hdc shell hilog -g命令可查看当前设备端设置的日志缓存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/9j5fEJflQG6XGw-6bZ1_gg/zh-cn_image_0000002798591310.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=000C6541ED2309BA5DE1276F58EE92DADC0415BE69A367AEAD94EB920F12624C)

使用hdc shell hilog -G命令可更改设备端日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/zAm1U0zwQdeq96DWSuC20Q/zh-cn_image_0000002798591314.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA728A7215CF1FDCB4BC79E87CDDC82DB2011536A3707CC729F5457AB84CA1C)

配合-t参数可单独设置某一类型的日志缓存大小。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/8tbnUo56QWGaacO4wYtjCA/zh-cn_image_0000002798751228.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=66235BD53E9270463570FE41C2440A2B69B79A3FBCCC4281BEE850F9D291F512)

超出设备端缓存日志将被落盘于设备data/log/hilog路径下，开发者可在此目录下载历史hilog日志并查看。
