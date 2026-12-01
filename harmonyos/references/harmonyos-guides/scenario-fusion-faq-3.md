---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-faq-3
title: 剪贴板粘贴框遮挡智能填充选择框
breadcrumb: 指南 > 应用服务 > Scenario Fusion Kit（融合场景服务） > Scenario Fusion Kit常见问题 > 剪贴板粘贴框遮挡智能填充选择框
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:48+08:00
doc_updated_at: 2026-09-01
content_hash: sha256:a7f1ed623970a3edf72946b89dda6eeae989b34987af757bb1a337c3d4faff77
---

**现象描述**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/pEkAM79aQxSG3X4zSArrzg/zh-cn_image_0000002826632869.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092048Z&HW-CC-Expire=31536000000&HW-CC-Sign=043722EB8A6035FAE55FBA6D204EFC11874921521B11EF60C30EDD0948ECBB22)

**解决措施**

在代码文件中设置.selectionMenuHidden(true)，使剪贴板粘贴框隐藏。

```typescript
Row() {
  Text('姓名：').textAlign(TextAlign.End).width('25%')
  TextInput().width('75%').contentType(ContentType.PERSON_FULL_NAME).selectionMenuHidden(true)
}
```
