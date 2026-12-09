---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:30+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3e5462fdca67fcaf927469f68516a24309c1c1ee5c09f4d788b749be809e629f
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/qAt9gH8iRXevPffkNwpGBg/zh-cn_image_0000002829706437.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BCE21264F42D69531B57B92B584BC0BE043C93B3D8389C18B0A17686EE32730)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/wfrFtd6LSfOFrw5FaMPb7A/zh-cn_image_0000002829746381.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D8664BDED0543E775EE50CF29C815028DC6B56505CC8CF227382750353EC79)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/yQt8DHDcTLOp6VSAGCQX5w/zh-cn_image_0000002801306524.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8DE2FDFE7665EBFF8C67517F88350E650292FB469970A729156A103B8A704EB)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/c1pYlADfQWS35Sa13moXEg/zh-cn_image_0000002801146582.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=69A9AFC0737F0A22DB780D7453474FEB38DC23D17CFECFD01853E2C12F066110)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/7-lxtI11SW6_-yGWBZC5mg/zh-cn_image_0000002829706439.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC0EF9B5230428296B939436172DA91A636FCE4B4348451C523876E4E92F76C0)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/5qpHV9gPQgeElJDgb2BVQw/zh-cn_image_0000002829746383.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBA19AD06C6E7A16F20010C7665F9B5670EB72EC419D4087EB20AB91CD9F4E9C)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/LH-WKG9rQ1OOIIriLUQRig/zh-cn_image_0000002801306526.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=48F103667792342C88CC506D776AA6E9BFB2D055CFE46ADF9FD6EE2929441E04)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/COVzcoHmQrihMksqQK_RAw/zh-cn_image_0000002801146584.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA85550AB93D4D3CB99868D019EE38AA96B2EE5A49B681B93BAA319EFCBA3248)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/QkFtVqtXQm2_S_8gs-jmfg/zh-cn_image_0000002829706441.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6A03A72577BE97A490852EB2DC8C07014FF40096515DC9320AE99EAFBFD4195)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/cWXzfeuiRP6lZX9r5TZPzw/zh-cn_image_0000002829746385.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5522D17C8A7496F90DF66E5AA1A0FD6C245C7C36F539F480A3BAE3865028E6F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/NJRxzpAJQ66Zz5etJPg7ow/zh-cn_image_0000002801306528.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E8080A04077F8A54A82996551AF46F017259CEFFD7EA9FD68DFD7365E12A42D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/BBVogtexT669D39oXriffw/zh-cn_image_0000002801146586.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FD4BAB7C283AB7EE36D72ECE048D5B3AA1C25B5C3413FAC8B0A976B4F218E95)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/zAx7v6fbRayuEAqATJEB9g/zh-cn_image_0000002829706443.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA3E535FC861CCD700897288E953015336EC4F6E9BCD5DFD8C02E579884B40B7)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/pmBrhcIRR4mNiE3UPbNN8Q/zh-cn_image_0000002829746387.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7E81AE3369A427A361CF819DAED20A1FF14B1EEDC521EB5C57257FF2B3BC43A)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/-e-d9iq5QQCuLVlBiequFg/zh-cn_image_0000002801306530.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FF344D2FFA3A56A957457027C2D92DEB5596D2F0D0281D5AD26B45366FA869D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/mDFWIM25RdO2IbNB_43pOw/zh-cn_image_0000002801146588.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB9DB6E179201D40926755E33AAF978E9BFD2B091AF002FA27E75201167077F5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/2beXnWTsQ6WbkfQST25LEw/zh-cn_image_0000002829706445.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C75E0556607ABA3B48BDAC0DE3FD0C98A4E8C76F4BE949A7828B1A9EDD3517A1)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/whGhQmUkR_Waf3csgf-0qg/zh-cn_image_0000002829746389.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E89DE34A7C95C03CCF667E9323F9AF0A0163C4A38E815ECAB85BB6C559D1D61D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/p4l8p_ibQLqaT2c-Ke2N7A/zh-cn_image_0000002801306532.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFC1D10A2DB437E7661AA1FC130B9F074F0EF3D38C68428DDCDCCBB53E22BD86)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/e3jCp6TkTOCVi6tqQSE-yA/zh-cn_image_0000002801146590.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A5FF76311E577141F44CEF42CB4EE89C770E5EB52BEB5E39519750A845B5E57)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/nPV0hH09Tk-Zxu8qrL_sFg/zh-cn_image_0000002829706447.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D996AC7794038452F2A906EFAEB2DAC16618093DE8747E2E2909E50450E18B41)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/AMeL8L1fSZWx2urWwRIbqg/zh-cn_image_0000002829746391.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=235EDFDB75C63439E418BA7A472CA2705A35B63E6A7B719C5C01D0E0E4AB668C)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/6F9_-26ISHuP41-HYJLfyg/zh-cn_image_0000002801306534.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=607AC1E6605B448977828C6D2B6894A5D7A6E0D8D29238682D822958C9C3C78A)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/rNBiMk20TgWucciX0uB4OA/zh-cn_image_0000002801146592.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=454AB24B862D56863F20400677FB2DC0E3CF8992FB5D97AAD4AAD37F44268ECD)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/BuZ4Ua3bTqSGgbDwRcbPfQ/zh-cn_image_0000002829706449.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B631BAFF7750EE43AC06E8CA2025E807ECD59114C760B22462388C26170E75E)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/Nsa4HPkdTOWyErC57IF82g/zh-cn_image_0000002829746393.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C57855ED2635CFF65B77973395C34060612AAA67CC854B55CD2679DBEDD8B5E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/kUU-kkWqSkCIlvSjURzYxA/zh-cn_image_0000002801306536.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=70C1916ADDE47990F8F1CC394E0ACCBF04214CA7ED154EF903749FCA6571190F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/YxEZx0CATmahltHHbjZDeA/zh-cn_image_0000002801146594.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF61BDAB1514ABD9D5476577DB458BFDE9D1ED4F99943FA77BE9E8F141503A60)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/KT4GLvlbTFWZNBR4KZPqJQ/zh-cn_image_0000002829706451.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F908D9FFD7C3626D4790B4BC16D1C12E2A67378CAF2A189C256554C65265ADBF)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/yizn6KTURcqu0Jb53Jr2TA/zh-cn_image_0000002829746395.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A062670752DE5168C18DEBE8063E55C1EF03F9431EF7150419DEB64B5F1AA79)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/b1EaowXfTIiutH_6fKK90A/zh-cn_image_0000002801306538.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A175D91F23BDE710260E80C38980E17CEFF848A3B427ABB9C5C5965E91581B2E)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/vPodrGZKS1-ftZQzualOEw/zh-cn_image_0000002801146596.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A37C16A8033BDAD7B2087C2D16D0843839BDEB3352F2674B68501FE97182610)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/Xx8cuHNPQ8KmOMoG8PtyXQ/zh-cn_image_0000002829706453.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4BDEBF0147E506925857E396DB1B3292C78A6A990D00C89E8D9C3AB8EEDDD4E)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/4AUHU31WS7u328CmDWbVDg/zh-cn_image_0000002829746397.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=71E001B1DD22AC489DDE0E28E07A04EE4ADE485C205AA8B66BA1D2B7F8DAAE16)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/kuVW3qjqSeiGp-sjlq2ocw/zh-cn_image_0000002801306540.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ACC610745AC607D4EF1B5F864748E222A08EA020828A9C4ABADF687DEF26C53)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/6RDdYNTHTLemJIpVhM9vAA/zh-cn_image_0000002801146598.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE927EBE1E7CE4D77280FF1FB973DDABE2C9459D8BC4C404F5E108EC0A04AB72)
