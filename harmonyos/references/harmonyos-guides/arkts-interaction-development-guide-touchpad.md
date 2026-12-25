---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-development-guide-touchpad
title: 支持触控板输入事件
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 添加交互响应 > 输入设备与事件 > 支持触控板输入事件
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:23+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:2d81c1d3473b3f977ad9b7128c16af22f385f8083518789b11ba81aff3d6d9b8
---

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/VvdnTMRRR7y7ipoFrUp9jA/zh-cn_image_0000002840744673.png?HW-CC-KV=V1&HW-CC-Date=20261224T235923Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAACB18C095CFF80C01F58C526EF5DB501969D5A17111C3905779D0F14C76945)

当用户使用触控板时，会根据不同的操作方式生成相应的事件。单指点触会产生鼠标左键点击事件，单指轻触移动会产生不按键的鼠标移动事件；双指点触会产生鼠标右键点击事件，双指轻触移动会产生轴事件。

**说明** 

需要注意的是，与触屏不同，触控板上的多指操作并不会体现在上报的事件中，应用无法获取手指信息。

## 单指操作

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TsMdgmCXR_yJx1DewGGS3Q/zh-cn_image_0000002840624681.png?HW-CC-KV=V1&HW-CC-Date=20261224T235923Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CE270ACFA2F747B2A5AF041BD8FD8191512F5B3C0FF1AF16893240F31D65484)

单指操作触控板与操作鼠标的方式相同。例如，轻触后滑动会产生鼠标移动事件，而重按则会产生鼠标左键按下事件。若需判断鼠标事件是来自触控板还是鼠标设备，可以通过[sourceType](../harmonyos-references/ts-gesture-settings.md#sourcetype枚举说明8)和[sourceTool](../harmonyos-references/ts-gesture-settings.md#sourcetool枚举说明9)信息进行区分。

对该种操作产生的事件的处理，请参考[处理鼠标移动](arkts-interaction-development-guide-mouse.md#处理鼠标移动)章节。

## 双指滑动

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/YClvHhMYTXWBmd3DcZyHlw/zh-cn_image_0000002812584828.png?HW-CC-KV=V1&HW-CC-Date=20261224T235923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A88C2CD19E41233B5A250F535390239B28D00F5C69F9A8C171C415E5B8B420A6)

与鼠标滚轮不同，触控板上双指滑动产生的轴事件上报的数值单位并非角度，而是位移像素，为了区分该点，在处理轴值之前，可以通过sourceType及sourceTool来区分。

当用户使用双指横滑时，可从[BaseEvent](../harmonyos-references/ts-universal-events-click.md#baseevent8)的axisHorizontal属性中获取横向轴值（位移像素），向右滑动时，上报数值为负，向左滑动时，上报数值为正。使用双指竖滑时，可从[BaseEvent](../harmonyos-references/ts-universal-events-click.md#baseevent8)的axisVertical属性中获取到纵向轴值（位移像素），向上滑动时，上报数值为正，向下滑动时，上报数值为负。

同滚轮一样，产生的轴事件可以驱动滑动手势的触发。向右滑动时，上报offsetX数值为正，向左滑动时，上报offsetX数值为负。向上滑动时，上报offsetY数值为负，向下滑动时，上报offsetY数值为正。

**说明** 

只有在开始滚动操作的那一刻光标所在位置下的组件上的手势会被收集。

## 双指捏合

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/bnPX4Ke0QWWDqyB8MsicYg/zh-cn_image_0000002812744830.png?HW-CC-KV=V1&HW-CC-Date=20261224T235923Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AFE0EC1E2CA418D7C2CD23E1BADD284299BA995E911E4146BC25A7F00F4A588)

在触控板上通过双指捏合，可以产生捏合缩放值上报。该值表示一个相对缩放比例，可用于实现UI缩放效果。系统上报的数值为一个scale比例，其以双指开始捏合的那一刻（此时为1.0）为基准参考。当双指往外扩张时，scale逐渐从1.0增大；当双指往内合并时，scale逐渐减小。
