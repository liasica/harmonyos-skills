---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:15+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:a40426617c8412cd9bc45ba325b834afbb3eee6572fe7fe9481ff2895211bc41
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/k1kH39sqTPON5izOkGqGjQ/zh-cn_image_0000002826631043.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEC2F2827223F3A8FE21869DDC6BEAD36715AEF9A442A698274F9493C484BEA3)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/dXVuQS8gR8Wb-MjUspjxQg/zh-cn_image_0000002826511101.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=8550B403526A8F08D124D23B61561CAAC9DE51D4C6C5C664DDC559DC1C0DBA77)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/bK_2cmmdTOCBBNTW0b83IA/zh-cn_image_0000002798151104.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81E5E7D738E0F67F6DFCFDBBD48523C2C85419E93A475014C41E0B2AC8819AA)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/QyDcMkKfQySBdZ5CJA4ZlQ/zh-cn_image_0000002797991174.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=B86CFBFD6279360489015C34AE3E6A1606B4E482395CE49DA14EFC7ABDEBD814)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/dvVL-5ZCSlqhq3AXLOcpmA/zh-cn_image_0000002826631045.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=65164E1435BCCE1DD788E516703A8EB182B430C3BA8D5566A7CC06AFD758018E)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/IIR1aRx_Tv6rIuJlbIJ_2g/zh-cn_image_0000002826511103.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C3242DBC2EBE212F99F68EE98CC35F5306D45AA817CE6332378E339447B415)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/XuSIgOBIS0SKEqO5LmN4Ww/zh-cn_image_0000002798151106.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=285E674359C64A9586ACBB87EC28AA1A0532BA79D618B360AE87890EE987A1E2)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ggkwiYfUTXqtaDQnACl-OQ/zh-cn_image_0000002797991176.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=A89A65C09A7776BE274C7DF2B709446E2322AF60834DE05381B3359061448C83)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/qDvJ21HCQnC5eFKrkkKfKw/zh-cn_image_0000002826631047.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CF0CF2386D8B0A0D27A3721F29D0DCFC18929D5BB2273A468F650D1AD7BAA55)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/RmxLegR6TcWmS4TDw22crA/zh-cn_image_0000002826511105.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=45545867AC6391B007A956BDEC6E07EF87BF1AD2F1F8EA0AC86D728A90FB8BA5)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/n7xe3t4eT4qa3_ojU8v25g/zh-cn_image_0000002798151108.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE917B089E8DABD7735D4DFEF697F424E0C66C8650C3AF1137DA3C18B8F2225D)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Ak6sbrIoRP-oHeTF_0Nmrw/zh-cn_image_0000002797991178.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CB317B184CE4AFF7B054D95D59EF7755FD70EC7CC0E5320947640748367E439)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Gu_IN68VRM6dkyH3EzygZA/zh-cn_image_0000002826631049.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=88FA7D10125D9413A2BCEA18763962299B5DB41B7774BD64D46390B494496850)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/S_QR57lkQgCxun2-9hSOdA/zh-cn_image_0000002826511107.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7BD2D85CD8C3554C6E8C7D839C2C78F85607FE9D0FE9E1FE90C92350B2DD94F)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/80ywzlhNT9y5v0DFBKUAcA/zh-cn_image_0000002798151110.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=C92DDDFD9ECD8ABFC9161DF35B40C7E83A58EB5FB52B5A39C3CA9413BEA7BCA1)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/n56ZHYN6Q_-8YEDjJv4Kyg/zh-cn_image_0000002797991180.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=154C93C407A858A334F31FA559D9115B5E37077B7A57640A29B41BADEEC2A5CF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/YrXQ-IqQRwWd9_iTO1LRqw/zh-cn_image_0000002826631051.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E527AB436DF5F02B336BAC0B1CF7B56C2CBB29D2D53140A9481F0EFA4FB9D50)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/EzeYRbFYSUSPES_IV9u8eg/zh-cn_image_0000002826511109.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=95092654651899715EBFE411ADE8A5FD11505D350DE00B76BFD01C5B04642D72)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/lBZLKRLBQ5WlX1_66EqpMQ/zh-cn_image_0000002798151112.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE7FD01C03C86B2ECDB35889AE6E456D6D5A0C220288F936FCBCB83504F09E83)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/dUMKNQkyRV2SR17tEbXYTg/zh-cn_image_0000002797991182.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=047F86319B355F8D4AA97F0B431C6C7129E46339FC640912CC615A7332906684)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/aRF1xlaUSkmxLaYnxOQciA/zh-cn_image_0000002826631053.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3A4155ECBEA9B78A5EC1D02191DBFFFE3C7220AD2E3DCDFE972BC17017CF03B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/mLsIejeLQ7iLfo0Ozs8jiQ/zh-cn_image_0000002826511111.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D01184F6C799CFAE6D22AC26CA0D03E5F278F965E5B57730694CF67AE548BDC)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/3dl1kbh6Rrejl2BT1PzBZw/zh-cn_image_0000002798151114.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE1EC1BB897A395FE8B4252228411FA8DA667268C0EA1F3186ACF5F2AC13A27F)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/vl94cIBJQXeqgcLeDkBr4g/zh-cn_image_0000002797991184.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=B97501479E7A620D74F6FBB42A65695915A59CEE41CBAC15539EED1AF38B70BA)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/VvS0jmBrSOKUvNnb5nRT5g/zh-cn_image_0000002826631055.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9D4AEA8EA389EEEDFF2F8568C78891ECED740A32C28B2BBBBFACA29365640E4)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/cdJC5JEoRMy4vjPWAlf1JA/zh-cn_image_0000002826511113.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB96D54A1E13593F02CEDD5ED57F4B0E68116E89749EC2364AE6F76D69AE27E)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/wNRW30WhR3aqy7WocPpQgA/zh-cn_image_0000002798151116.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=290530637668E8C629418F0357D2551AFA4379DD27A68E2007F5F59B724BF952)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/HTMPslS_TP2UkwPa7Jpztg/zh-cn_image_0000002797991186.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E37F1F2589C5077169FC87111CF46628B5C6440D85439BE315710DC3BF032CC)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/e13ACTUARvqyjAGz31E5EA/zh-cn_image_0000002826631057.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=010AD2083351EBC0B81782D378D334578BC5B5A7CD7E657165D2F1E241AD9F08)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/puS710XcS1aqI6z0FUW0jA/zh-cn_image_0000002826511115.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC15076116BFC360CC5CA054B1B6AF7E34891BEA00552036BF5CDAEB13664609)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/51BW2PgdSnONMuAH5ieQzQ/zh-cn_image_0000002798151118.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A46B16F5E9F81C6604C9D60690CC6D085B8E7ACFA4688B36D98AAD84C1A20A5)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/EUWUQ3CGRfGKyfeIfz2MWg/zh-cn_image_0000002797991188.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=37368D2A958F33C28DA9BE7F9ACAB9588828D5921DE0CB61B8A3ADF6267E4FD8)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/rutNxsARTwKJWwwoZ4C-fA/zh-cn_image_0000002826631059.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=F92490F98302D6F68E47048F7E6D8FAA5E38E6944CEC45ED5D194D5E0435C429)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/q82fd1baSEeyPx9onN8--w/zh-cn_image_0000002826511117.png?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F4B314B092EF07A104A0661B1B53ECDFABC382A611643FF4B0B147FBEDA286B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/1UktCQnVQSqyZNrJwQHh5A/zh-cn_image_0000002798151120.gif?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=2534F267F81272362DEEB5E353C299B42EEF51F16C9BDCBEE43FB569201A903A)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/M7ffJd_dQCW235aPiXPWVw/zh-cn_image_0000002797991190.gif?HW-CC-KV=V1&HW-CC-Date=20261201T091914Z&HW-CC-Expire=31536000000&HW-CC-Sign=03541D9C1B4EEEAD8C2558317858008CD854C37C895C3F2E606191FD874B50BC)
