---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:42+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:a7548beaf2420f4325babc02872b93ae24392b493d0a0b79e6cebe317c158ba6
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/rOxurmvhRS6ohrvas3Qeqg/zh-cn_image_0000002840626161.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T000042Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FB54FAD681B006C9414E146BF96644C9266EB714DB27B2DD0E63D085AE71003)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
