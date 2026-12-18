---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/i18n-ui-design
title: 国际化界面设计
breadcrumb: 指南 > 应用框架 > Localization Kit（本地化开发服务） > 应用国际化 > 国际化界面设计
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:31+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:06dce3d8ef6f4672dd0cef08a98d2507b8bde95b8071d047752e4547a149abf9
---

一套有效的国际化界面布局设计规则，既能塑造产品在国际化设计中的调性，又能保证操作的一致性。遵循以下设计规则，可有效提升应用的全球化质量。

## 界面空间预留与灵活布局

不同语言的译文长度存在较大差异，翻译可能造成界面文本长度增加。为了确保界面字符串翻译成其他语言后不被截断，最佳做法是使用灵活的动态布局，即UI控件根据文本内容长度动态调整，重新排版。若无法保证灵活布局，则应预留足够的文本空间。以英文为基准，相对于原始英文字符串，翻译所需预留的空间可参考表1。

**表1** 界面预留空间参考表

| 英文字符数量（个） | 预留的空间比率 |
| --- | --- |
| 小于等于10 | 100%～200% |
| 大于等于11，小于等于20 | 80%～100% |
| 大于等于21，小于等于30 | 60%～80% |
| 大于等于31，小于等于50 | 40%～60% |
| 大于等于51，小于等于70 | 30%～40% |
| 大于等于71 | 30% |

## 界面镜像

不同国家对文本对齐方式和读取顺序有所不同，例如英语采用从左到右的顺序，阿拉伯语则采用从右到左（RTL）的顺序。为了使界面显示的内容符合当地用户语言习惯，需确保UI元素布局支持界面镜像，如图1和图2。UI元素界面镜像的设计要点如下：

* 用户界面（UI）布局镜像。用户界面排列允许从右到左的内容按其原始布局显示，满足双向市场体验。如“ABC”，按照从左到右的顺序应显示“ABC”，按照从右向左的顺序应显示为“CBA”。
* UI元素镜像。带有方向性的UI元素控件和图标，遵循镜像规则。如图3、图4、图5。某些图标没有方向性或者与现实中的物体相关，不需要镜像，例如时钟表盘。
* 触控与操作。界面各元素触控或操作符合从右至左的阅读顺序。例如，对于多页签，一般情况下往左划表示往后，而在RTL语言下，往右划表示往后。
* 支持混合文本。文本方向支持可实现出色的混合文本呈现（双向版本中有英语文本，反之亦然）。

**图1** 一般布局示例（英文）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/xbPICYPGS-iUUiYyoO2KyQ/zh-cn_image_0000002810524154.png?HW-CC-KV=V1&HW-CC-Date=20261218T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1D58DBC00D6D7EBA32BC100E06A4B79D2CBBC801A7E93C46E61C7F4963F389D)

**图2** 镜像布局示例（阿拉伯文）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/EscPOAODTkiWgV2In58W2Q/zh-cn_image_0000002838484087.png?HW-CC-KV=V1&HW-CC-Date=20261218T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=84E54AEEFE4195D8CDB2F26B34789EF0F8F2C838F01BBDE475818B29A257071E)

**图3** 一般图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/GoVMzAfvTruhj7MFRTjXPQ/zh-cn_image_0000002810364160.png?HW-CC-KV=V1&HW-CC-Date=20261218T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D31A0B0379EAC27BB5B4277443459E67FD9CD31B88C35DA05A65C338CACBD01)

**图4** RTL语言系统下提供的图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/BMXiXtBSQTS7su7pyZIvag/zh-cn_image_0000002838524057.png?HW-CC-KV=V1&HW-CC-Date=20261218T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=84ED4481C3B4FCCD2A6EC27D9A38C99C65475FBF89B94F226970080D0FDD9542)

**图5** RTL语言下提供的镜像控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/2pwNLGyUSIutgeu29uZWsA/zh-cn_image_0000002810524156.png?HW-CC-KV=V1&HW-CC-Date=20261218T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=871FF4B07ADE68853D0D6F871FF358C46A8FE00456D828D3117446EABC90DCEA)
