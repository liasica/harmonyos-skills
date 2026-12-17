---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-userguide-faq
title: 常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 常见问题
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:26+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e903e4cd75ca5df114954f3f28928d5ea89c93e8f19b02e96604f167c7af902c
---

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile\_commands.json”

**问题现象**

导入外部工程源码后，工程同步过程弹出“无效的JSON”报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/HOshFFIeSl2aHl0KuWzoeA/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B41E73711D611DE2669A76810234548970BD3C431ED4AAB44E65349C0E88D21)

**可能原因**

compile\_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build\_ohos下的compile\_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/oJuicVM9RI2HyNLvGOso3Q/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8628642016A86752C106E31446E4BB51D742A1A4F75582AF88FDB8B28F3977)
