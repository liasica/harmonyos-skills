---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:09+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:f09b54607d807c64f6f34a9e29430169f0e5c4a3dc64eec1e09e903361086cd7
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/72w6uAq3QQCYVEp_PMekag/zh-cn_image_0000002815739258.jpg?HW-CC-KV=V1&HW-CC-Date=20261226T232908Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCD75989B8098F57947E93ACB34BB2310151FE42CC425D386CFE9014DB2AFB24)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
