---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/i18n-ui-design
title: 国际化界面设计
breadcrumb: 指南 > 应用框架 > Localization Kit（本地化开发服务） > 应用国际化 > 国际化界面设计
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:17+08:00
doc_updated_at: 2026-09-04
content_hash: sha256:275410731eac1ccdd06a83cdf9fa39915535e0efcff6f1351f469d9a88d77915
---

一套有效的国际化界面布局设计规则，既可以树立产品在国际化设计中产品调性，还可以保证操作的一致性，遵循以下设计规则可有效提升应用全球化质量。

## 界面空间预留与灵活布局

不同语言的译文长度存在较大差异，翻译可能造成界面文本长度增加。为了确保界面字符串翻译成其他语言后不被截断，最佳做法是使用灵活的动态布局，即UI控件根据文本内容长度动态调整，重新排版。若无法保证灵活布局，则应预留足够的文本空间。以英文为基础，相对于原始英语字符串，翻译需要预留的空间参考如表1。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/Mj-18l-4TTiekTmAdg4duQ/zh-cn_image_0000002834465365.png?HW-CC-KV=V1&HW-CC-Date=20261215T145717Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F5038C011C110D577D8F11F2004105DAFC838DAB1D5DE670A384359334D629E)

**图2** 镜像布局示例（阿拉伯文）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/J0DHQ-2KQ1WidAg_VT2LvA/zh-cn_image_0000002806145616.png?HW-CC-KV=V1&HW-CC-Date=20261215T145717Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FE2284B6BD4A5BCF06AFB23BF2BBE9BFE8A619AFF64E3E52C6E0105B86BA8CB)

**图3** 一般图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/vZtTwqF7Q6utGU5x-3uKaQ/zh-cn_image_0000002834385373.png?HW-CC-KV=V1&HW-CC-Date=20261215T145717Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE784CD0AC7D7F4CF9B817CB37A1BB87A77FFBC84AEFEAC4364EAEAEE64A7E10)

**图4** RTL语言系统下提供的图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/k2YnyQNLT0uOjXt9wI6LpA/zh-cn_image_0000002805985684.png?HW-CC-KV=V1&HW-CC-Date=20261215T145717Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CF512DC84B66A26F738241617B9B5910303765BF3533B157864068E0E4D63C9)

**图5** RTL语言下提供的镜像控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/x-9UMptpTxuZytxML9ADxA/zh-cn_image_0000002834465367.png?HW-CC-KV=V1&HW-CC-Date=20261215T145717Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDED2534EF671105FF47F89E4F7197C3FC84F4D3D83A7A9955A0C0705FD97D57)
