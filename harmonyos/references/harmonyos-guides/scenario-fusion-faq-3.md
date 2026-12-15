---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:21+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:5317e0f910f4938f7450fb8aae152d132a95f7dd66c2af4ea6c1264d971ecb14
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/K90KgggJQ4mFFK1mbo0PMg/zh-cn_image_0000002834386381.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T145821Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFA332A0C936FFF9FABFD320147AF8D05A29881FA36616FC53894203B4C998DF)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
