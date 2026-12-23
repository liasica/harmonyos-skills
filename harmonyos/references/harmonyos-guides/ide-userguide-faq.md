---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-userguide-faq
title: 常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 常见问题
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:37+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:811ae6148f2706c4b4827e4b2ce4f9dc551cd1fbb74d3c5e791874372ff285f7
---

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile\_commands.json”

**问题现象**

导入外部工程源码后，工程同步过程弹出“无效的JSON”报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/niW4xqygQPeNkiwQcQ450w/zh-cn_image_0000002810591334.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=B39BB3BA2D0EE980D48A5A1854EEFD83FFAAF4E4572339ECF22C27AE205924BF)

**可能原因**

compile\_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build\_ohos下的compile\_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/7GZdDeZ2SuCIYwAIjWkueA/zh-cn_image_0000002838711261.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1B4CB689A2EDEA5D6F3DFA885758B72AB26F518BE96E0ADEC8E9A071BC8835)
