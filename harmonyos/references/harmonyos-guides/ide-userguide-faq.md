---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-userguide-faq
title: 常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 常见问题
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:8abdd1c6bbdc86cf5a3e34ec9cd01e652178eb883a1fcfc7e90db04c24fd5b1f
---

## 批量导入和批量移除so库后，工程同步时提示"Unable to load external compile\_commands.json”

**问题现象**

导入外部工程源码后，工程同步过程弹出“无效的JSON”报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/r04vCCTTSna3Rjom3PL9Gg/zh-cn_image_0000002793022712.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=137CAE535A8ADC6B42F77095D56F0009578C753179ABDFC580A76F0DC63A0468)

**可能原因**

compile\_commands.json文件内容格式不正确，不是有效的json文件。

**解决措施**

检查build\_ohos下的compile\_commands.json，确保其内容符合JSON数组格式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/ROjcIH4qS4WdkbPEQPMApg/zh-cn_image_0000002821822655.png?HW-CC-KV=V1&HW-CC-Date=20261210T084738Z&HW-CC-Expire=31536000000&HW-CC-Sign=B50B683E4B17384A4CC13A4AC41772AED9FAB0075B3F920DEE799C4AF42EDCAE)
