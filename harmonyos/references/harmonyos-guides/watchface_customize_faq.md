---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/watchface_customize_faq
title: 自定义的表盘功能未在表盘指定的卡片中显示
breadcrumb: 指南 > 系统 > 硬件 > Wear Engine Kit（穿戴服务） > Wear Engine常见问题 > 自定义的表盘功能未在表盘指定的卡片中显示
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:09+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:2e379132c57f39d3ccc66db2971e2021defd4fdf80ad4a252ed1ba37132d582f
---

## 可能原因

1. 应用侧绑定的卡片不是2x2规格。
2. 添加表盘时的卡片FormInfo字段与应用卡片配置不一致。
3. 应用被卸载，无法加载卡片信息。

## 解决措施

1. 请确保应用已定义2x2服务卡片。
2. 检查添加时的FormInfo中的字段是否与卡片配置一致。
3. 请确保添加侧应用已安装。
