---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0012
title: 点击桌面图标跳转到设置界面
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > 点击桌面图标跳转到设置界面
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:9376491f27458cb0d7c1f029ef90f51448decbc2fc529f212561f77085aee813
---

## 问题现象

点击桌面应用图标，软件打不开，默认跳转到该应用的应用详情页。

## 定位过程

检查模块中module.json5文件中是否配置skills标签，标签下的entities是否配置或配置内容是否包括"entity.system.home"，并且actions是否配置或配置内容是否包括"ohos.want.action.home"。

## 分析结论

skills标签下的entities未配置或配置内容不包括"entity.system.home"，并且actions未配置或配置内容不包括"ohos.want.action.home"导致。

## 修改建议

在模块中module.json5中skills标签配置如下内容：将entities属性配置为"entity.system.home"，并将actions属性配置为"ohos.want.action.home"。
