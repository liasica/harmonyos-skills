---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:01+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:d2cc49c155604a046389d2490f47324a4daeca374a3b5a566a7ee7a883efd006
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/6oc47_Q9ScKoSCiQL0F5mA/zh-cn_image_0000002806144794.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF84CD76E95D74FFDE8DF046DA443E39C8FE6FF2895CA1A01D8CCC6BA873754B)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/gL0il0RwQlKSR4loROrGHQ/zh-cn_image_0000002834384553.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E37CC083B5037A8B58285AB09F56BCCFD463E585E5E4556E245B69B569E24CAB)

## 基本概念

* 布局容器：具有布局能力的容器组件，可以承载其他元素作为其子元素，布局容器会对其子元素进行尺寸计算和布局排列。
* 布局子元素：布局容器内部的元素。
* 主轴：线性布局容器在布局方向上的轴线，子元素默认沿主轴排列。Row容器主轴为水平方向，Column容器主轴为垂直方向（图示可参考弹性布局[基本概念](arkts-layout-development-flex-layout.md#基本概念)中的主轴）。
* 交叉轴：垂直于主轴方向的轴线。Row容器交叉轴为垂直方向，Column容器交叉轴为水平方向（图示可参考弹性布局[基本概念](arkts-layout-development-flex-layout.md#基本概念)中的交叉轴）。
* 间距：布局子元素的间距。

## 布局子元素在排列方向上的间距

在布局容器内，可以通过[Row](../harmonyos-references/ts-container-row.md)组件的[space](../harmonyos-references/ts-container-row.md#rowoptions18对象说明)属性或[Column](../harmonyos-references/ts-container-column.md)组件的[space](../harmonyos-references/ts-container-column.md#columnoptions18对象说明)属性设置排列方向上子元素的间距，使各子元素在排列方向上有等间距效果。

### Column容器内排列方向上的间距

**图3** Column容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/vR-j93NVR-yXv80G3ZU9-A/zh-cn_image_0000002805984860.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=C961F7543B4D967C9FBAC70E58BE2F825FFBB76E60499B15465792A2E0368448)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/7Yv6xGEWT2GRtKLsb7V_NA/zh-cn_image_0000002834464547.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED3824BEB8D9B5C5C9A2AC8D3829DDFA97BDA67314586F972EFF2BD7AC02E319)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/Sl5Wh8mKQo62NGzhGNgS5w/zh-cn_image_0000002806144798.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B47C3787062DFCADD363277D32AF5635D9DFBC0E972B102B5C2BDAE89FE42C4)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/4o3OYwioQ52ORSK_nQYY4g/zh-cn_image_0000002834384555.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D29046B9CF5F44062C3D1E37FCD2E9FD69DEE8EA0217C79DFB876DA0D542C39D)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/cZH4U6bqT2elt0m9syS3jw/zh-cn_image_0000002805984862.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD871AE0C56ACC9CCF3078909DB49FB3499C8632A2A31DC93E85D96D32B88246)

* justifyContent(FlexAlign.Start，默认值)：元素在垂直方向首端对齐，第一个元素与行首对齐，同时后续的元素与前一个对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Start)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/X8d4TaYcQza8bXGTH6Piaw/zh-cn_image_0000002834464549.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2930FC2E629C3C320BADCBD53222D91B11E92EFCC03CE9B80E247E050A7C776)
* justifyContent(FlexAlign.Center)：元素在垂直方向中心对齐，第一个元素与行首的距离与最后一个元素与行尾距离相同。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Center)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/s_7UVtSGTICIFoC_GMllgQ/zh-cn_image_0000002806144800.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=561A76B3B82C65CFE0908545826605FB9FD1266D240A304F7A11456BD322F5EE)
* justifyContent(FlexAlign.End)：元素在垂直方向尾部对齐，最后一个元素与行尾对齐，其他元素与后一个对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.End)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/VoNLcO1eTZWnbxW742G8iA/zh-cn_image_0000002834384557.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AF6DF19AFF01F248DD11720917555CEDE1E118446B406DE4DD379D01F61E599)
* justifyContent(FlexAlign.SpaceBetween)：垂直方向均匀分配元素，相邻元素之间距离相同。第一个元素与行首对齐，最后一个元素与行尾对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceBetween)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/AqPhCVWPTgKY2xtRtl8JVA/zh-cn_image_0000002805984864.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE7860DF6B3CCED37EEF5D5568085644F90AB74140B903BC946751F639C68560)
* justifyContent(FlexAlign.SpaceAround)：垂直方向均匀分配元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离是相邻元素之间距离的一半。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceAround)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/P0OTPTGYTG-sRJiLBwuvDQ/zh-cn_image_0000002834464551.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=823024FBF73D37C9BDA5955479AE4C3C5FE4703A0BCE6C55DD8DC895E6FFFCF6)
* justifyContent(FlexAlign.SpaceEvenly)：垂直方向均匀分配元素，相邻元素之间的距离、第一个元素与行首的间距、最后一个元素到行尾的间距都完全一样。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').height(300).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceEvenly)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/yCij-rEySmu-IAJAYiYQvQ/zh-cn_image_0000002806144802.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=8943EA87B3C12A92ED9DB95CC703FF75C75367A84563266C0D96FCC9DDD36CA6)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/x2TKxDRzS7-lwzRP_wGwnw/zh-cn_image_0000002834384559.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=5016A8531E444DC6A9BA73E1BA2E8F9890B73AFA660361A38D73468CCC36B291)

* justifyContent(FlexAlign.Start，默认值)：元素在水平方向首端对齐，第一个元素与行首对齐，同时后续的元素与前一个对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Start)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/oRiEsBFTSHqiRkpQAIEQ7Q/zh-cn_image_0000002805984866.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=4717A8C86D9A14D1DF54BA8401EFFF7F2562E43D977AA64810EA8BA4BB920DA0)
* justifyContent(FlexAlign.Center)：元素在水平方向中心对齐，第一个元素与行首的距离与最后一个元素与行尾距离相同。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.Center)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/aJSZwrnBQkyIec-l7zc67Q/zh-cn_image_0000002834464553.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=78AD9DE33AB573D8098176BA9C5578E0914AF83736D3FF8C2DEFB0FAED71A65E)
* justifyContent(FlexAlign.End)：元素在水平方向尾部对齐，最后一个元素与行尾对齐，其他元素与后一个对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.End)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/f2tFMS3jQJCeEDcBuJq5_A/zh-cn_image_0000002806144804.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8F5ECB726B4CBD46EA7519B5A17433A6E19F1559C1B000344B348FB4D1FFF0)
* justifyContent(FlexAlign.SpaceBetween)：水平方向均匀分配元素，相邻元素之间距离相同。第一个元素与行首对齐，最后一个元素与行尾对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceBetween)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/jLRs1d74SS2ErO2I-zmuzA/zh-cn_image_0000002834384561.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=640D5D59A8214477CE72F05FE0A6A4B1E4FEA0E99ECE2A226C0CAA8C4B37DADD)
* justifyContent(FlexAlign.SpaceAround)：水平方向均匀分配元素，相邻元素之间距离相同。第一个元素到行首的距离和最后一个元素到行尾的距离是相邻元素之间距离的一半。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceAround)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/FJde8emOQnGxDrWYrF1HEQ/zh-cn_image_0000002805984868.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF558DDE51F87967E15B2FA2202B349F52541422636612819F4A8A1C50D6845C)
* justifyContent(FlexAlign.SpaceEvenly)：水平方向均匀分配元素，相邻元素之间的距离、第一个元素与行首的间距、最后一个元素到行尾的间距都完全一样。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).backgroundColor('rgb(242,242,242)').justifyContent(FlexAlign.SpaceEvenly)
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/mWLc1PC5S4GNvgLYP84mYA/zh-cn_image_0000002834464555.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A339D3C1CFE278E538D20CD99159A2E4B4D1EA7EC2B669EFCACF37892301C2A)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Tk4gt1L5QzqkRdXpCv01Cg/zh-cn_image_0000002806144806.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A2C1BF6EB82E41D42AD10FA80642F9B2371446ADAED87D92651651084E0E40C)

* HorizontalAlign.Start：子元素在水平方向左对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.Start).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/FWbrv7tZR2eLgZQDSnQdwA/zh-cn_image_0000002834384563.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC1B6D8E58F04EA242E991F5F2D527C4209079411F36E994E19A4B4D4EA3390D)
* HorizontalAlign.Center（默认值）：子元素在水平方向居中对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.Center).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/6iyGmUQjQyeCR3Eoaxe_ew/zh-cn_image_0000002805984870.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=1778DDF5082E991C8DFAEC2218398F169B11C865F65C485AAE89D04A05572214)
* HorizontalAlign.End：子元素在水平方向右对齐。

  ```typescript
  Column({}) {
    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)

    Column() {
    }.width('80%').height(50).backgroundColor(0xD2B48C)

    Column() {
    }.width('80%').height(50).backgroundColor(0xF5DEB3)
  }.width('100%').alignItems(HorizontalAlign.End).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/PzN9QHogQbG6XCGK6KjRpg/zh-cn_image_0000002834464557.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF3C50191E8C503C8AF38C90ADB3CC549730800DEE32D3EBD6939D021FFE9C3)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/ep94UEdKTiei342e0BxG6A/zh-cn_image_0000002806144808.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=570715FA647D3660A2FD9B1C07BB2A011259B97A08C41458D5821FB38525DA51)

* VerticalAlign.Top：子元素在垂直方向顶部对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Top).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/WwsYLkCTQXugy3IYiBnSyA/zh-cn_image_0000002834384565.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=907F244848870863561B19119D2554B97B17028274EA6AA3CAA90906E87A2B7C)
* VerticalAlign.Center（默认值）：子元素在垂直方向居中对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Center).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/AkCNvaA2TyiMHL7LXsl0Ng/zh-cn_image_0000002805984872.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=40E20ADAE3C2CAD8FC895E241B2AB269EC74C3514E37361C05FC7B51B666407E)
* VerticalAlign.Bottom：子元素在垂直方向底部对齐。

  ```typescript
  Row({}) {
    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)

    Column() {
    }.width('20%').height(30).backgroundColor(0xD2B48C)

    Column() {
    }.width('20%').height(30).backgroundColor(0xF5DEB3)
  }.width('100%').height(200).alignItems(VerticalAlign.Bottom).backgroundColor('rgb(242,242,242)')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/OEEgzpbKSAek4LQHumI5uw/zh-cn_image_0000002834464559.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=683831BDFA50BBF0D711F3FD054D87FCD99A90DF03C6760A8BFFDD2FEEC88DEA)

## 自适应拉伸

在线性布局下，常用空白填充组件[Blank](../harmonyos-references/ts-basic-components-blank.md)，在容器主轴方向自动填充空白空间，达到自适应拉伸效果。Row和Column作为容器，只需要添加宽高为百分比，当屏幕宽高发生变化时，会产生自适应效果。

```typescript
@Entry
@Component
struct BlankExample {
  build() {
    Column() {
      Row() {
        Text('Bluetooth').fontSize(18)
        Blank()
        Toggle({ type: ToggleType.Switch, isOn: true })
      }.backgroundColor(0xFFFFFF).borderRadius(15).padding({ left: 12 }).width('100%')
    }.backgroundColor(0xEFEFEF).padding(20).width('100%')
  }
}
```

**图9** 竖屏（自适应屏幕窄边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ef7Qvf7ZRAWwhCj2QULj5A/zh-cn_image_0000002806144810.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=502D5B723726EF266E859E6B898540F9EC8CD9E0C184ADD108C1EA56FF51C9C9)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/gj3rcTYQTiGNStcEY04YuA/zh-cn_image_0000002834384567.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F035F0BD768383D900E865A061896A07EEA1659749DAC5A5383F565EADF7417)

## 自适应缩放

自适应缩放是指子元素随容器尺寸的变化而按照预设的比例自动调整尺寸，适应各种不同大小的设备。在线性布局中，可以使用以下两种方法实现自适应缩放。

* 父容器尺寸确定时，使用[layoutWeight](../harmonyos-references/ts-universal-attributes-size.md#layoutweight)属性设置子元素和兄弟元素在主轴上的权重，忽略元素本身尺寸设置，使它们在任意尺寸的设备下自适应占满剩余空间。

  ```typescript
  @Entry
  @Component
  struct LayoutWeightExample {
    build() {
      Column() {
        Text('1:2:3').width('100%')
        Row() {
          Column() {
            Text('layoutWeight(1)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(1).backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('layoutWeight(2)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(2).backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('layoutWeight(3)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(3).backgroundColor(0xF5DEB3).height('100%')

        }.backgroundColor(0xffd306).height('30%')

        Text('2:5:3').width('100%')
        Row() {
          Column() {
            Text('layoutWeight(2)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(2).backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('layoutWeight(5)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(5).backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('layoutWeight(3)')
              .textAlign(TextAlign.Center)
          }.layoutWeight(3).backgroundColor(0xF5DEB3).height('100%')
        }.backgroundColor(0xffd306).height('30%')
      }
    }
  }
  ```

  **图11** 横屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/AuYJt8odTHi27NbRdyYQEg/zh-cn_image_0000002805984874.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=281F5940D19DD7BCDB99A31C4464E5D469A13CD1997B4F6C5A63D2E710890BD8)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/O2utQQpWQvWCLr3UgRFKXQ/zh-cn_image_0000002834464561.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=9230AD10FFFE7832C4E841E1C073D53D3D8016C256EE5194C86156538765AE18)
* 父容器尺寸确定时，使用百分比设置子元素和兄弟元素的宽度，使它们在任意尺寸的设备下保持固定的自适应占比。

  ```typescript
  @Entry
  @Component
  struct WidthExample {
    build() {
      Column() {
        Row() {
          Column() {
            Text('left width 20%')
              .textAlign(TextAlign.Center)
          }.width('20%').backgroundColor(0xF5DEB3).height('100%')

          Column() {
            Text('center width 50%')
              .textAlign(TextAlign.Center)
          }.width('50%').backgroundColor(0xD2B48C).height('100%')

          Column() {
            Text('right width 30%')
              .textAlign(TextAlign.Center)
          }.width('30%').backgroundColor(0xF5DEB3).height('100%')
        }.backgroundColor(0xffd306).height('30%')
      }
    }
  }
  ```

  **图13** 横屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/H27-ZMXVQO2pUNufqNEnEw/zh-cn_image_0000002806144812.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C81929D8B0A2C9979958D46D02DC0DF7FA52A1586AA462B6833CB9A32981C9A)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/rMDkWo0DQwK7TLqs5Fe9Lw/zh-cn_image_0000002834384569.png?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B2B50F16B04B1EBD2B3A02560BC9686064D3F1CD4BC00A0D57BE66ABBD5F7DF)

## 自适应延伸

自适应延伸是指在不同尺寸设备下，当页面的内容超出屏幕大小而无法完全显示时，可以通过滚动条进行拖动展示。对于线性布局，这种方法适用于容器中内容无法一屏展示的场景。通常有以下两种实现方式。

* [在List中添加滚动条](arkts-layout-development-create-list.md#添加滚动条)：当List子项过多一屏放不下时，可以将每一项子元素放置在不同的组件中，通过滚动条进行拖动展示。可以通过[scrollBar](../harmonyos-references/ts-container-scroll.md#scrollbar)属性设置滚动条的常驻状态，[edgeEffect](../harmonyos-references/ts-container-scroll.md#edgeeffect)属性设置拖动到内容最末端的回弹效果。
* 使用[Scroll](../harmonyos-references/ts-container-scroll.md)组件：在线性布局中，开发者可以进行垂直方向或者水平方向的布局。当一屏无法完全显示时，可以在Column或Row组件的外层包裹一个可滚动的容器组件Scroll来实现可滑动的线性布局。

  垂直方向布局中使用Scroll组件：

  ```typescript
  @Entry
  @Component
  struct ScrollVerticalExample {
    scroller: Scroller = new Scroller();
    private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

    build() {
      Scroll(this.scroller) {
        Column() {
          ForEach(this.arr, (item?:number|undefined) => {
            if(item != undefined){
              Text(item.toString())
                .width('90%')
                .height(150)
                .backgroundColor(0xFFFFFF)
                .borderRadius(15)
                .fontSize(16)
                .textAlign(TextAlign.Center)
                .margin({ top: 10 })
            }
          }, (item:number) => item.toString())
        }.width('100%')
      }
      .backgroundColor(0xDCDCDC)
      .scrollable(ScrollDirection.Vertical) // 滚动方向为垂直方向
      .scrollBar(BarState.On) // 滚动条常驻显示
      .scrollBarColor(Color.Gray) // 滚动条颜色
      .scrollBarWidth(10) // 滚动条宽度
      .edgeEffect(EdgeEffect.Spring) // 滚动到边沿后回弹
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/nFhL_nCJTUOW12quiEdE_A/zh-cn_image_0000002805984876.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=49D2F758B85A32553FA536653021ED00AC594620FA3D69058852A22FFCDA49D5)

  水平方向布局中使用Scroll组件：

  ```typescript
  @Entry
  @Component
  struct ScrollHorizontalExample {
    scroller: Scroller = new Scroller();
    private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

    build() {
      Scroll(this.scroller) {
        Row() {
          ForEach(this.arr, (item?:number|undefined) => {
            if(item != undefined){
              Text(item.toString())
                .height('90%')
                .width(150)
                .backgroundColor(0xFFFFFF)
                .borderRadius(15)
                .fontSize(16)
                .textAlign(TextAlign.Center)
                .margin({ left: 10 })
            }
          })
        }.height('100%')
      }
      .backgroundColor(0xDCDCDC)
      .scrollable(ScrollDirection.Horizontal) // 滚动方向为水平方向
      .scrollBar(BarState.On) // 滚动条常驻显示
      .scrollBarColor(Color.Gray) // 滚动条颜色
      .scrollBarWidth(10) // 滚动条宽度
      .edgeEffect(EdgeEffect.Spring) // 滚动到边沿后回弹
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/peSR8kMRTWins0wF49oDvA/zh-cn_image_0000002834464563.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1D59BA9529EDA0151B1B4A91E779B6E55758BE80FA8DA997627905AE15E6FCB)
