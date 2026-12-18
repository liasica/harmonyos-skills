---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/l10n-hard-coding-concatenate
title: 避免硬编码与拼接
breadcrumb: 指南 > 应用框架 > Localization Kit（本地化开发服务） > 应用本地化 > 提升可翻译性 > 避免硬编码与拼接
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:32+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:4e4c2a9528405574d58d4b477900554a114891e6191f23b61fae4bf4247254f1
---

## 使用场景

本地化的关键操作是资源文件的翻译，为提升翻译可行性在开发过程中应避免硬编码与拼接。

例如，下图中将“Rain tomorrow”和“Bring an umbrella”两句直接拼接在一起，造成语句大小写问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ZgLc2EUsTsKzv_68MkMNfw/zh-cn_image_0000002810364162.png?HW-CC-KV=V1&HW-CC-Date=20261218T232732Z&HW-CC-Expire=31536000000&HW-CC-Sign=60D37C7CD49E05EA642E12D2047D124A09EB23004B9CFAC3A026B25036D7E188)

## 约束与限制

1. 避免使用硬编码，将需要翻译的字符串提取到资源文件中，与代码分离，然后使用相关的接口加载，具体请参考[提供多语言资源](l10n-multilingual-resources.md)。
2. 避免字符串直接拼接，若语句存在变化部分（如“打开视频”和“打开浏览器”，变化部分是“视频”和“浏览器”），对应变量应使用占位标识，呈现完整的语句表达。

   资源占位符示例：

   ```ts
   {
     "name": "string1",
     "value": "打开%s"
   }
   ```
