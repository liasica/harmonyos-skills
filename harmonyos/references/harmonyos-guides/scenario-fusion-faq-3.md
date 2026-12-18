---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:51+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:420545f0193b123062ea342db3e42c27db1c00820dce62da74061cbc48fc57f4
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Gyb_ixkuTkeqrJuL9PVgrA/zh-cn_image_0000002810365160.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T232851Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F004D9A41DB61A39325966F4341B45AE25ED55042CAE480A5DA13D36612E67F)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
