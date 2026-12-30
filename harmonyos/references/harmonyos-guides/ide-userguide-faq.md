---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-userguide-faq
title: 常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 常见问题
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:28+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:23e34195304b83d10f87cff5c4bb660322c2f12678f0d0b4e5c4b7f52c905823
---

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile\_commands.json”

**问题现象**

导入外部工程源码后，工程同步过程弹出“无效的JSON”报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/pOGJB1jSTmaB-XZ7jvMpow/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=440CF7CBD47A6DB3F72034B16ECB0D79B7551258368CA9943B8ED8A050F6D2B2)

**可能原因**

compile\_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build\_ohos下的compile\_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/EDM85tvUTNWKsK3-7cqe-g/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFEBA9F71A02B8454AEF8DBB8EE45445A877287AAC863606FCB9DB40AC340423)
