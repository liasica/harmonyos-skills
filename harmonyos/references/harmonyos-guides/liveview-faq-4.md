---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-faq-4
title: 关于实况窗模板使用的问题
breadcrumb: 指南 > 应用服务 > Live View Kit（实况窗服务） > Live View Kit常见问题 > 关于实况窗模板使用的问题
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:39+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:466d5ef6ee5a0a2cf5cbed27f7f6dd7011fe4e80b6b3e3d9bfc5e6d8dd92f2d3
---

## 采用进度可视化模板并且indicatorType为INDICATOR\_TYPE\_OVERLAY时，图片较宽，无法完全覆盖进度条

当indicatorType=INDICATOR\_TYPE\_OVERLAY时，图标区域为64\*56vp，图片较宽时会按比例进行缩放。应用需要自己修改图片大小和样式来达到想要的效果。

理想效果图 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/pV9tG_n2TpeiMtX4yZqT2A/zh-cn_image_0000002826512737.png?HW-CC-KV=V1&HW-CC-Date=20261201T092039Z&HW-CC-Expire=31536000000&HW-CC-Sign=A289A6B50B8AC2F062A4F983C4FCA1073804E8C8288F4613EF3C254FE2EEF8DC)

## 如何修改 "实况窗左上角图标"

除导航模板通过[currentNavigationIcon](../harmonyos-references/liveview-liveviewmanager.md#navigationlayout)设置左上角图标外，其他模板不支持修改实况窗左上角图标，默认展示为应用Logo图标。
