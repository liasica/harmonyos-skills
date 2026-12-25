---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:21+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:bbf6033ffbc35c93f1a6fd392cbfde08732b201a784f7877c8cb11586c4c7606
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/CIZGyOcoR7C5UIrbQ2blGA/zh-cn_image_0000002812744484.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=101DB24F1829E1D85AF0E3B72D6A9C1E8D14648167995DE8680B7A8DF8B3309C)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ApCuQ7EaR-OmX6ynSRCK8w/zh-cn_image_0000002840744329.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=877A5AFEFE3329254E8A934A0282C3CF470BB4C43D419E3E95839DFD850120AF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/964l0aPCTC2pF2ewn7sutA/zh-cn_image_0000002840624335.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FAAAC171DA7E6A945928AF778839016FB014DD77705BD4A213E0234DD8A8334)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/ZWuHbl0sTA2iUo9AKF7n0g/zh-cn_image_0000002812584484.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=49D42ABF215C722760EFEBB92B3672442D9A1105E559F04850F1A2E77EE31ADA)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/eZJL6CJtQ6G8pqvVByBQJA/zh-cn_image_0000002812744486.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD77013F5BDEBDBD0913E1DACDDC69DC1C32CF7AC22876E3968570FC8DCAA9C4)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/tDwDaQZrSJSpVzgr47Qukg/zh-cn_image_0000002840744331.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB1045BDE9B543286AD32FE23AD6F84075CC7180CFD1E2FA380F7FD640EE605)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/2ngtDyGRRsylZ77yBHA94w/zh-cn_image_0000002840624337.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1A8B9B885A30C9E6A009344CA9F6DF1F86C1933213863EF3D46906B2C1348DA)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/aOlI7qVtR5qvnAx5Z1TfNQ/zh-cn_image_0000002812584486.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CAB2389AD84D427CDCE94F1AEEEBC91DB0D61665361A669BCAFA2CEA50F557C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/LzPqP92vR7ydkCyuTf0Vjw/zh-cn_image_0000002812744488.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=796E27EC407202D0BF67468AC4FCF02B2389B1DDAC5CFE7E7E5C79FA34E0DFA2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/FEfa5uioQP60HzCEc3qo4g/zh-cn_image_0000002840744333.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCAD8D8D6645BFDD2A1ABD6F3CEB428D9F2D84C2079FC6348A326F4C68BE2B54)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/BCZpgWBPSUOV1NhI8V_AxQ/zh-cn_image_0000002840624339.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=1260D275D566A609DA306509CBC663AC21930BEA92F8A6545E123DBB27CF89A4)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/FqKICCNeSRqUwpbqtCjfJA/zh-cn_image_0000002812584488.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=60111BC14F85A9E83729CE790A8CAFDDAD996473DFC722B66C977E2076F9CA92)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/HnLVMJf3RwW2ZLOZNCHLEQ/zh-cn_image_0000002812744490.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=791A424A19DA498D17555FF05BA1BA0B278150CCD906CF89023BB5860BAF0487)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/2OiBtLniR6iRUydkEuAnxQ/zh-cn_image_0000002840744335.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A31ADC7BCBDE8281EF09E18447654F2E8348A5E3DB0B028A95BCB819AB1DCF1)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/e5blC6FqQVSRk63LJM4sQA/zh-cn_image_0000002840624341.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1ABB304C8E0E26D862301B4CED0FE3D32FBE53AF71C9CBBC1A280A427E9CB2C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Tnie_mE6TtuIR_zmBnwjTQ/zh-cn_image_0000002812584490.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=F95A25E11454B46808E68209C2C62F3039B90B3FAADB5457F1FA08B7F3FA00A9)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/peRgc0OYQZGgnzM6ZL7PNQ/zh-cn_image_0000002812744492.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=D028445995AEB38227017EF3E24AA78D09BC1D9C7F6CAD39C753F0D2CFE7AA7E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/jDXrMrNMQTuWjLReNkJABg/zh-cn_image_0000002840744337.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E689D3F20BB0CD62C9297AA41417CC221DF3AB36859FF6BA7C5F6AC25DC2A7)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/TwvfJ96gQzKDueTM3KWD3g/zh-cn_image_0000002840624343.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=F244CF7612C5673E434E3041957DB1C73CE6DEACECA997AE472812379F7D383D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/tnl2k9qxSqyEi_DWo1HkRQ/zh-cn_image_0000002812584492.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D4289E78D0F68007075F14BFDCB961501CF9D1B96F1FA72464056ACB7966D47)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/fSwsvepLQKuQpD62Z3BxKA/zh-cn_image_0000002812744494.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6AB3107412909DB441ADADFB09325F9811CD18306DC01294BE05776555DB0F1)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/jfAztmXKQxyoRo1dnu7AIQ/zh-cn_image_0000002840744339.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A9C9F4DBF67E1E0491966987641FE9594D81996BF3F94FA1CF88D102F61BF41)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/1ALBMPvjQam-utiy86nYuw/zh-cn_image_0000002840624345.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4B3EBDDA26D0E576F6936412FEC37ACAD8FC344AA030D7285FB7D92D0CFE5C5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Hjrw4-ydRBCwB1Ps7cdNdg/zh-cn_image_0000002812584494.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E42813DBE381AC6D838F6F2E5ADAAC43B316D8024C21A687F1973E395047D07)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/hSHbkszjSKSuen4MHW6f_w/zh-cn_image_0000002812744496.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C836A2A0FD480FE50AB6FDD5A7C64B0EBAA12705A3FB7BAB968A47512EE469B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/OOcm8UkxSKWUKUaq3ediqA/zh-cn_image_0000002840744341.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=A805C52FA9CD307E134E755BECB665F9448B989732307B92C63F354423C63882)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/j6huTT1sSJSeRvSN7oaHxg/zh-cn_image_0000002840624347.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=B665BD12C3F236A3631CAA459FF5AA616A6A8F513063D321F80384C77074D4F6)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/y9Qdt5jXQhSy5wnLXLScFg/zh-cn_image_0000002812584496.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B1CD059DD63ED2C95592ACA1B6E854B95984FBD09D8EF6C4A2DB0D5C53D3140)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/3lTKHst3Rfe8TlFnYS4ucA/zh-cn_image_0000002812744498.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D3DD12C97CEAE7E53E0A3F496653CF2614D2D0945629FA017118A32D56E72D9)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/yOw0C6TaQsiD3fWfxxfAtw/zh-cn_image_0000002840744343.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=79D13426A2A50D4829864ADEE79F523ED2EAB9C53402B912249D824DE7BCC1F9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/mBXGyT7vSeGeTypsbUZOVA/zh-cn_image_0000002840624349.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=0689506EFF51C0BA8882703C4A467435E2B159FC126D2B62201E02EF0338178B)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/pJgIf_TMSXSwwGRj_awrNw/zh-cn_image_0000002812584498.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=8ECD5DC9A0A2503D70130CA873938484A7DE2F6D76004A27E90B3AB0E6DCDEC2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/yIplZDEUQU29ymItMOqGDQ/zh-cn_image_0000002812744500.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=96CD7FB4F38D6EAD873FA98C535EDE30EFE02BED5071AB56A61728378E3EED15)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/WUPnMm0QScq57Z1Pl-VGwA/zh-cn_image_0000002840744345.png?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=1787E6EC5296E19AEEE31323ACA117469742DBAEC43754B8F69EAD418893170B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/2KGtnoGXRWOTVCJBau3I1w/zh-cn_image_0000002840624351.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB78D38BFB88084B553E796570BF9EA9B3F17603F8491C5BD445678927DDD4A)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/UVVa-qoRTcKHPJ8_xo7J6A/zh-cn_image_0000002812584500.gif?HW-CC-KV=V1&HW-CC-Date=20261224T235920Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DB5CD001C4B5B7705006E3323B9D4E4D4F6EF61A423E112A6A3D10A5D72460)
