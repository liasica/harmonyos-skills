---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0005
title: 应用内字体未跟随系统设置变化
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 应用内字体未跟随系统设置变化
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:85530d6402ebc4885321d5633275c3ad691b21e49641f921c512c8555bdeff00
---

## 问题现象

改变系统字体大小、粗细，应用内字体未同步/部分发生变化。

## 定位过程

1. 排查应用AppScope/app.json5文件的configuration标签中是否将fontSizeScale属性配置为followSystem。
2. 排查组件是否在fontSize属性中设置了px来定义字体大小。
3. 排查应用是否使用setFontSizeScale设置了应用字体大小缩放比例。设置后，应用字体将不跟随系统变化，不再支持订阅系统字体大小变化。

## 分析结论

* 应用configuration标签中未将fontSizeScale属性配置为followSystem。
* 组件在fontSize属性中设置了px来定义字体大小，导致改变系统字体大小，应用内字体未同步/部分发生变化。
* 应用使用setFontSizeScale设置了应用字体大小缩放比例，导致改变系统字体大小、粗细，应用内字体未同步/部分发生变化。

## 修改建议

* 请参考[configuration标签](../harmonyos-guides/app-configuration-file.md#configuration标签)调整全局配置文件。
* 若需部分组件内容跟随系统字体变化，优先使用fp/vp单位。
* 不使用setFontSizeScale设置应用字体大小缩放比例。
