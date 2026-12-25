---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/i18n-ui-design
title: 国际化界面设计
breadcrumb: 指南 > 应用框架 > Localization Kit（本地化开发服务） > 应用国际化 > 国际化界面设计
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:36+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:ee650e935602509efd0a1f45569eabf5788d9782668dd1ec83f7bf1ee108dfa7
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/rYsIg_ysRtSb3U2FUN3zcg/zh-cn_image_0000002812745304.png?HW-CC-KV=V1&HW-CC-Date=20261224T235936Z&HW-CC-Expire=31536000000&HW-CC-Sign=8587D31E0AB1DA2F538C2F9A3CBE4CE3CCE7581936BBCA24F1FD08EE8D71F48B)

**图2** 镜像布局示例（阿拉伯文）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/DwUd4mDSTXuS_ONoTS7cqA/zh-cn_image_0000002840745149.png?HW-CC-KV=V1&HW-CC-Date=20261224T235936Z&HW-CC-Expire=31536000000&HW-CC-Sign=681A8410A55713C0266B6D819237E3BABEC0601701FD27E5B5C994A65D524C2D)

**图3** 一般图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/imcyauHjTvybu2a2L0Z8iQ/zh-cn_image_0000002840625159.png?HW-CC-KV=V1&HW-CC-Date=20261224T235936Z&HW-CC-Expire=31536000000&HW-CC-Sign=C20ECB7FC01E8DC143862E7D876F03EEA0F3953A7D704B206EBF7F1C7B0B5CB3)

**图4** RTL语言系统下提供的图标资源

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/fdBqzmedSwed8WtIFiq7Qg/zh-cn_image_0000002812585304.png?HW-CC-KV=V1&HW-CC-Date=20261224T235936Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE8DDB0C56F6482B0BE228EE9518B18B5418DF647215514080E9AD1C7BFC74F1)

**图5** RTL语言下提供的镜像控件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/mrTp16YrS2--njTEPVnk4g/zh-cn_image_0000002812745306.png?HW-CC-KV=V1&HW-CC-Date=20261224T235936Z&HW-CC-Expire=31536000000&HW-CC-Sign=7028CA85E3FE22FA11753C73D15CFF1EE71FF3252B8AE23C0E9E5408AD23FE50)
