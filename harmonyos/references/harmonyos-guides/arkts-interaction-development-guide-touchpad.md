---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-development-guide-touchpad
title: 支持触控板输入事件
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 添加交互响应 > 输入设备与事件 > 支持触控板输入事件
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:33+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:d1599a645c071e2c10c17b9b5eb04392d607c48ccb20d0fb64fd63655b68b534
---

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/-RtLtjavRWSezpjuF6afxQ/zh-cn_image_0000002829746725.png?HW-CC-KV=V1&HW-CC-Date=20261209T043733Z&HW-CC-Expire=31536000000&HW-CC-Sign=85F61EB20D53569177FF8263EA40FA79E61F6878182D7C011B7C78186C5AC41A)

当用户使用触控板时，会根据不同的操作方式生成相应的事件。单指点触会产生鼠标左键点击事件，单指轻触移动会产生不按键的鼠标移动事件；双指点触会产生鼠标右键点击事件，双指轻触移动会产生轴事件。

**说明** 

需要注意的是，与触屏不同，触控板上的多指操作并不会体现在上报的事件中，应用无法获取手指信息。

## 单指操作

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/bMFbPUiZSOGmwVKrOZD4BA/zh-cn_image_0000002801306872.png?HW-CC-KV=V1&HW-CC-Date=20261209T043733Z&HW-CC-Expire=31536000000&HW-CC-Sign=288668D1F3BCF6162B7C44C71DC8ECD32684E87208D21FBBFECB1B3451C24B05)

单指操作触控板与操作鼠标的方式相同。例如，轻触后滑动会产生鼠标移动事件，而重按则会产生鼠标左键按下事件。若需判断鼠标事件是来自触控板还是鼠标设备，可以通过[sourceType](../harmonyos-references/ts-gesture-settings.md#sourcetype枚举说明8)和[sourceTool](../harmonyos-references/ts-gesture-settings.md#sourcetool枚举说明9)信息进行区分。

对该种操作产生的事件的处理，请参考[处理鼠标移动](arkts-interaction-development-guide-mouse.md#处理鼠标移动)章节。

## 双指滑动

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/RfyZz2jGSLulq5_ubo30bA/zh-cn_image_0000002801146928.png?HW-CC-KV=V1&HW-CC-Date=20261209T043733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D55177D2D20972213CA5F67BE94A4377506A4C4313011ED60C0479DEF93706)

与鼠标滚轮不同，触控板上双指滑动产生的轴事件上报的数值单位并非角度，而是位移像素，为了区分该点，在处理轴值之前，可以通过sourceType及sourceTool来区分。

当用户使用双指横滑时，可从[BaseEvent](../harmonyos-references/ts-universal-events-click.md#baseevent8)的axisHorizontal属性中获取横向轴值（位移像素），向右滑动时，上报数值为负，向左滑动时，上报数值为正。使用双指竖滑时，可从[BaseEvent](../harmonyos-references/ts-universal-events-click.md#baseevent8)的axisVertical属性中获取到纵向轴值（位移像素），向上滑动时，上报数值为正，向下滑动时，上报数值为负。

同滚轮一样，产生的轴事件可以驱动滑动手势的触发。向右滑动时，上报offsetX数值为正，向左滑动时，上报offsetX数值为负。向上滑动时，上报offsetY数值为负，向下滑动时，上报offsetY数值为正。

**说明** 

只有在开始滚动操作的那一刻光标所在位置下的组件上的手势会被收集。

## 双指捏合

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/U6qxUq7_QzG5ZEK0pRvavQ/zh-cn_image_0000002829706783.png?HW-CC-KV=V1&HW-CC-Date=20261209T043733Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF317F3D77E523B44D3C153610BA13080EA47FB2CDF12B144250399FCEC7697A)

在触控板上通过双指捏合，可以产生捏合缩放值上报。该值表示一个相对缩放比例，可用于实现UI缩放效果。系统上报的数值为一个scale比例，其以双指开始捏合的那一刻（此时为1.0）为基准参考。当双指往外扩张时，scale逐渐从1.0增大；当双指往内合并时，scale逐渐减小。
