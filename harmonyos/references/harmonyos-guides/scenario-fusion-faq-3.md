---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:52+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:051121551acc329e5d4efdaba1d4dde7b6d5563de05f4a703ec41ef007d9e266
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/np5-IXZDSS-hh5huHeBdYA/zh-cn_image_0000002829708275.jpg?HW-CC-KV=V1&HW-CC-Date=20261209T043852Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7CB6C1EA33EA76CA60D2A66A42AF2616CC2340507C0B86D79F931AD3E904E0)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
