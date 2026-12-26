---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:65fbb424f65068a13d68a845fcc6ed4cafd054947760519b7f3d90e7c687a632
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/frRSnDQTSSWiZUize21x7Q/zh-cn_image_0000002815737436.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3961F56252E9342706D6BE3EC48EF20D9ECB620290DC359208B5143C7F83EB)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/zW1lkzrgRM-YkEB_29I3gQ/zh-cn_image_0000002815577466.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=81399B670A3E9FF4440897ED3F5843F0CEFA8F56F16676515D6873103A27FE14)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/8Y-zv4WUQdqilnt-SxZ9YQ/zh-cn_image_0000002843857209.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=90CD62CCEFF619911776C01EF4152D4040E49EA6EEA3A5E85ACC16743EC3FC25)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/5nRTvs3mREa0Q5VPEqRs7g/zh-cn_image_0000002843777227.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=A93BD09C1AEF1519A82E758EF642FB3817CA8B36534406263A572535F83C997A)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/abdi5V38QBWUAn6BT9QTsA/zh-cn_image_0000002815737438.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=58520AD3742203759390C50952DEEFD8AB34B6C6F74FEACBAE96C4CB01962D94)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/AVqMyfkAQS2r7YpV9MmoUQ/zh-cn_image_0000002815577468.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=7054CE0AB226D41360B39A4C1751AFB4ACA6BB3A97EA3AEBD558404E3000EB73)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/xTSPozyrRsinq4OYcY2qeQ/zh-cn_image_0000002843857211.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CCBA689B2D2709C665E9DD348E9D3C86DABC93C261B4641529997C318EA49BA)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/_8ZKzYNjTdCrfPAHW6z1Pg/zh-cn_image_0000002843777229.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ED1067C32D6E0C37617D499D584034D4EA0F33E41A993C58828D4939DFB700D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/gsuLhAXYRtOlc2Ug5BgFmQ/zh-cn_image_0000002815737440.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F54AC5A1EA75C912BBE3E02F7EAB50D1CAE49C85BE0E14BB77671F1DB325356)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/GauvqALVTTWKucR2yIwckQ/zh-cn_image_0000002815577470.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=12947DC9F2BCAF8E04F668039072AD846A8E40F3CB0FF9B89B201C4792916D32)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/i7WKmCepSRSNopXDxc3Xgw/zh-cn_image_0000002843857213.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=720ACE64E5D49377525E723F6924C6FAAB4A480ED89B53601E243F0236C1775E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/-iMtO81CQzq8TuI1q5GBiQ/zh-cn_image_0000002843777231.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=533AA93827FC665C2E2DEF9820C625E530A423DE732822772DF88F52961FE8BB)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/Gc-ZeK6dRw69tNqLi50knw/zh-cn_image_0000002815737442.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=653C3A132E96E9AF69484935F147711F09B0D7F52BCD98402BCA68C0F2AF0A6E)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/8JZVacumRQSxtqTa5wZxCw/zh-cn_image_0000002815577472.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCB407EBC8429EDF59D3B7E093FDF034E7972798B4826F4736344C427E611C61)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ihm683wUT0ifauqHvqFQJw/zh-cn_image_0000002843857215.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BB6C49DE65C6D49CDFDDE1A4C94A1CD7193C57EB5060C381338662F3AE2A8B2)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/6limvizrS86iz-BLNfbJ-A/zh-cn_image_0000002843777233.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47F7DB39C068F143C2A30232DDE1764E0FFC186A2E370667487DED9E9BCF3C0)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/k9IrFxg_ToSZmiIUuXG_iQ/zh-cn_image_0000002815737444.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=970099A5DCC3080B54FBD569B6F42A81EB1FA8C885BED2A4246C3A9E807F678A)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/5xE57KiMTu-ra4x2Uifhpg/zh-cn_image_0000002815577474.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED8BBA10F239799E02C95716171F9F1E57DF02953A288403A1B15015C01BE9AE)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/1Sd-l4w_Q2Wnl7EMeigvgA/zh-cn_image_0000002843857217.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0063041E0B73E94434EDD0AFAC4B33493E473387B7461DA930550492481531A)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/MiW29gNjRS2aoM5Knz0pCw/zh-cn_image_0000002843777235.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=1582329D417D97B67A1A6C67D2270BEA3FCC2FD176506F51DA3FB64FB381F0E4)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/toCCasqUR8mAeIQSSeIQDA/zh-cn_image_0000002815737446.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=00622637137815E993269C0A69E953A5C26A793B946D9C14C39702173FB60585)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/Y5oF9amIT9uWvU-x2Gq77g/zh-cn_image_0000002815577476.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=A50C11785314766E0D4B0B4B92A0429BAEB5566AC2BC151B954C39C21440F518)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/dEEXi7VgRXyhZkUTZoQEpA/zh-cn_image_0000002843857219.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D4491BE0087B22030AA6490B2F0D71768B1C68A80AE9D85A952B1DEF2D16785)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/_RhOLgkqRH2FGdWskSXsTw/zh-cn_image_0000002843777237.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=8339110385AA2574429A47E138E36172081F21A688B68249AFD98FB6E4419B4E)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/aDgWp4_XQZ2x1-GuxSxLTQ/zh-cn_image_0000002815737448.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=91E900862AB7DDDEE734EFD74E60957CE882CD52E2EE18E691C33D5BAD03DE73)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/nkm2_9TxT2G_aIKcIlfsjQ/zh-cn_image_0000002815577478.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6B027C3EFC5A76BF0A0C3EBBE50FB454098349A36071604422A0E59F307CD42)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/MKqtYNPNTny4BDbgCAYpNw/zh-cn_image_0000002843857221.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=58BEB6A544CFF0D7DE032C46108E23F763345A0AC543AF28A11D6408851DE465)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ub1s9HDyT2ms6ByiprpQoQ/zh-cn_image_0000002843777239.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=95E35B5BD2189E32AC171F7D378FB92180F75257347D5D5E13CD948BB3A3180E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/WcyksIGvRkqdHlJ3kARlug/zh-cn_image_0000002815737450.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=888AC2A9FA152871ED492B32548FC3AF53DC5CD811EC3CA95C728664099FF0BA)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Xh5AwgMcS0uUyQCzurzF3g/zh-cn_image_0000002815577480.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3DEC78AD96A242EDDEFD7385D4D8329301C71547E983BCD4834DC7C92F41CB2)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/AP7VC54uQJiuRe9a7S0OGQ/zh-cn_image_0000002843857223.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC271B60C1DAE5244D81CF1A5334A46A47BC5D0F2C514CF55870948B7464ADCC)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/LvfhmzX4S_Gzyu5l5hWGoQ/zh-cn_image_0000002843777241.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC5670D88EB273077375EB30CFEB529B67B43A494E13C8F47087C37D33B3778F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/7I_a3hutR-eN2V1SiEo-GQ/zh-cn_image_0000002815737452.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD8E8310A6E45B1AA2519329813809A388696022F25324ED42D7E3977054302B)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/ZDmUEmScSYOPTOjz22HFrQ/zh-cn_image_0000002815577482.png?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=83F9435D0276AEB9475F6EBE037A778D7E5CDEAB078A5196B38AC9CC017F2EF9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/2gHcopb2TCGh1uYT7SYSoQ/zh-cn_image_0000002843857225.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=607AEE7EF12806821F85D5C55CBD6B7371CF447E87C4FFF23B4DEB5312C17E04)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/0C4WjfzkQ7-QQ7gSaLqA0w/zh-cn_image_0000002843777243.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232745Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AFAA0D71EAA63D720033127189195641A6BAA324CC2DA2B78672BF7F5E99FD0)
