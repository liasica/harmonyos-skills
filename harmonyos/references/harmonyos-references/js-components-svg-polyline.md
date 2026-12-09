---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg-polyline
title: polyline
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Full） > svg组件 > polyline
category: harmonyos-references
scraped_at: 2026-12-09T12:40:53+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:a986c8581c4b99f8d5d6c425a9c96c380ac1542fabc12104e35e945cb18f59b1
---

**说明** 

该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

绘制折线。

## 权限列表

无

## 子组件

支持[animate](js-components-svg-animate.md)、[animateMotion](js-components-svg-animatemotion.md)、[animateTransform](js-components-svg-animatetransform.md)。

## 属性

支持Svg组件[通用属性](js-components-svg-common-attributes.md)和以下属性。

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| id | string | - | 否 | 组件的唯一标识。 |
| points | string | - | 否 | 设置折线的多个坐标点。  格式为[x1,y1 x2,y2 x3,y3]。  支持属性动画，如果属性动画里设置的动效变化值的坐标个数与原始points的格式不一样，则无效。 |

## 示例

```html
<!-- xxx.hml -->
<div class="container">
  <svg fill="white" stroke="blue" width="400" height="400">
    <polyline points="10,110 60,35 60,85 110,10" fill="red"></polyline>
    <polyline points="10,200 60,125 60,175 110,100" stroke-dasharray="10 5" stroke-dashoffset="3"></polyline>
  </svg>
</div>
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/1I7IYMH_QI6z7aXVvlstqQ/zh-cn_image_0000002829749449.png?HW-CC-KV=V1&HW-CC-Date=20261209T044053Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EBA1D0675A00F7316E731DC5D9701AB73BDC2B9A15DB6E61080A28B2CE2C71D)
