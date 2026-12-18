---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-scene-experience
title: 场景体验
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 场景体验
category: harmonyos-guides
scraped_at: 2026-12-19T07:29:00+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:873e0316c30e36fe3560c47b6fe3f640254b4195ed283bf313402f237bcbf012
---

用户通过小艺对话进行自然语言输入实现服务闭环和内容查询。主要场景分为两大类：任务执行和功能一步达。其中任务执行体验又分为两种：功能服务类和信息交互类。

1. 任务执行：

   * 功能服务类：端侧意图调用直接进入应用或元服务对应意图功能服务页面，可携带业务参数。
   * 信息交互类：端侧或云侧意图调用进行内容查询后展示，用户点击进行端侧意图调用闭环。
2. 功能一步达：端侧意图调用直接进入应用功能页面，无需其他业务参数，开发者可自定义批量声明接入。

## 典型场景

### 功能服务类

* 跳转页面不带参数场景。例如查询交易明细：语音对话输入“查询XX银行卡交易明细”，即跳转至对应App落地页。
* 跳转页面带参数场景。例如用XX应用打车：语音对话输入“用xx应用打车去xx商场”，即可跳转对应打车页面并填入提取的地址信息。
* 功能执行并展示窗口化界面。例如操控蓝牙开关：语音对话输入“打开蓝牙”，即可弹窗蓝牙设置窗口，并执行打开蓝牙开关操作。

### 信息交互类

* 内容展示场景。例如查找菜谱：语音对话输入“鱼香肉丝怎么做”，即可搜索到对应的菜谱。
* 功能履约场景。例如订电影票：语音对话输入“买两张今天的电影票，xxx电影”，即可进行电影票购买选座。

### 功能一步达

开发者将应用内的功能声明接入意图框架后，用户可以通过小艺直接打开相应功能页面，比如“打开XX视频的会员中心”，可直接拉起对应页面，实现一步直达。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/UWE-qdWwTIekgKf0Iw4npQ/zh-cn_image_0000002838525217.png?HW-CC-KV=V1&HW-CC-Date=20261218T232900Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C45A2D0F02FC9390C7E766B64D57B3BF9BC36397E1D0A602DBD5848CBB0EED9)
