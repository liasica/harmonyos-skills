---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-faq-4
title: 关于实况窗模板使用的问题
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > Live View Kit常见问题 > 关于实况窗模板使用的问题
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:42+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:79fc3ae2ce49923dadde33786a75a7bd00f7c3e5fcb251dbb60064c3ae372f25
---

## 采用进度可视化模板并且indicatorType为INDICATOR\_TYPE\_OVERLAY时，图片较宽，无法完全覆盖进度条

当indicatorType=INDICATOR\_TYPE\_OVERLAY时，图标区域为64\*56vp，图片较宽时会按比例进行缩放。应用需要自己修改图片大小和样式来达到想要的效果。

理想效果图 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/nSCOC5g3SUexp4VJ4tGIkw/zh-cn_image_0000002838524869.png?HW-CC-KV=V1&HW-CC-Date=20261218T232841Z&HW-CC-Expire=31536000000&HW-CC-Sign=A28D14DD7BD6A18AD2A130F13B5626D41FFE515DAA751A7BAE90376EE55E5B7C)

## 如何修改 "实况窗左上角图标"

除导航模板通过[currentNavigationIcon](../harmonyos-references/liveview-liveviewmanager.md#navigationlayout)设置左上角图标外，其他模板不支持修改实况窗左上角图标，默认展示为应用Logo图标。
