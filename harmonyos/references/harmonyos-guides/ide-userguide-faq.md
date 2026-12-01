---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-userguide-faq
title: 常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 常见问题
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:07+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3e3b116c10d163b1ae183c9c7f805707bfe92efb53f1b4e41df3f2e1daace099
---

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile\_commands.json”

**问题现象**

导入外部工程源码后，工程同步过程弹出“无效的JSON”报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/jfk0eox7Q0Wk1vroCiTIJA/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0737EEACA30D6DA495ADBAAECBD9C2015F6092E9477083583AD55BFCF6149A17)

**可能原因**

compile\_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build\_ohos下的compile\_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/m15UbvAqTSKRoIs5kzngQQ/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E96164D79340A78D54D9523E7531CEEED8FE8804EB91551B9F1C9883102C5DE)
