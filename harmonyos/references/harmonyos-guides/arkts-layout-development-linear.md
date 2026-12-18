---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-linear
title: 线性布局 (Row/Column)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 线性布局 (Row/Column)
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:12+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f2fe1b2496862cd04f302162cd765b849fcceac3e37968971e4edc11a5569a8d
---

## 概述

线性布局（LinearLayout）是开发中最常用的布局，通过线性容器[Row](../harmonyos-references/ts-container-row.md)和[Column](../harmonyos-references/ts-container-column.md)构建。线性布局是其他布局的基础，其子元素在线性方向上（水平方向和垂直方向）依次排列。线性布局的排列方向由所选容器组件决定，Row容器内子元素按照水平方向排列，Column容器内子元素按照垂直方向排列。根据不同的排列方向，开发者可选择使用Row或Column容器创建线性布局。

**说明** 

在复杂界面中使用多组件嵌套时，若布局组件的嵌套层数过深或嵌套的组件数量过多，将会产生额外开销。建议通过移除冗余节点、利用布局边界减少布局计算、合理采用渲染控制语法及布局组件方法来优化性能。最佳实践请参考[布局优化指导](arkts-layout-optimization-guidance.md)。

**图1** Column容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/kKuvb3UuQ8qK0oFKgZTr9A/zh-cn_image_0000002810523330.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=72506E721665AA60AEAD7B183C1E52675E61B7F80237AD9A0B1CA74E8F465F04)

**图2** Row容器内子元素排列示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/plvLzk2uSvSaN7Kts60mIg/zh-cn_image_0000002838483263.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E067A59A2D817DCCB09AAE386DF96D52C11D9C523DCD467FED1BDB7852C0272C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/L0fPA7WaTQSxUDn1bfzccw/zh-cn_image_0000002810363336.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=95679D960B91545FF9FFCA27C9E585FCDFE5FC938B3CA222A3EA2B408A7A250F)

```typescript
Column({ space: 20 }) {
  Text('space: 20').fontSize(15).fontColor(Color.Gray).width('90%')
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
  Row().width('90%').height(50).backgroundColor(0xD2B48C)
  Row().width('90%').height(50).backgroundColor(0xF5DEB3)
}.width('100%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/NwtfNqBIR028v2yAC6cGoA/zh-cn_image_0000002838523235.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D96018BA04F130D7CD4C9C1AF4CE8234854D6693B0A59AED7625B5C9577C657)

### Row容器内排列方向上的间距

**图4** Row容器内排列方向的间距图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/qsLJi9YmTPyZEwFrPnMxcw/zh-cn_image_0000002810523332.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3840EDD984F4606BE6CE1F63C9158450AC2F8DBA345B9D9AFE65AACA1636707)

```typescript
Row({ space: 35 }) {
  Text('space: 35').fontSize(15).fontColor(Color.Gray)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
  Row().width('10%').height(150).backgroundColor(0xD2B48C)
  Row().width('10%').height(150).backgroundColor(0xF5DEB3)
}.width('90%')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/OQQ-0xsPT9qTe4NYLgdsLw/zh-cn_image_0000002838483265.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3DB2CA35E90021A382C4D165DF2BC699A3EB31CE3A24106E2871B211F2BB872)

## 布局子元素在主轴上的排列方式

在布局容器内，可以通过[justifyContent](../harmonyos-references/ts-container-column.md#justifycontent8)属性设置子元素在容器主轴上的排列方式。可以从主轴起始位置开始排布，也可以从主轴结束位置开始排布，或者均匀分割主轴的空间。

### Column容器内子元素在垂直方向上的排列

**图5** Column容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/F-lGB1bgR8K7g_QDN-oSqQ/zh-cn_image_0000002810363338.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A8AB00759C750FC03830442F4976F78F7D8547982ED4BDBCF94143394D6B9D6)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/7-xdYN5YS2-UKRMbxZEHsQ/zh-cn_image_0000002838523237.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBFBF87BC7CAB75E5830F0991484B8791D5D3CD259D77817DD7145338C07DEAC)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/L-lmRY6OR7mpPoE2qWa3nw/zh-cn_image_0000002810523334.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D14582BC740BB2EDA2C1214B7C8D5C2EDA1066BCABBFA7ED5E9E257963A6D150)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/tPgtRhxSQ32P3DWPX6BJ0w/zh-cn_image_0000002838483267.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=610755A4CFCD66761D95A44C7FB40C68C2ABE89F28B5D383DBA31452A5C90D42)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/gkHPLzzoRi2AUGSa4ymzfg/zh-cn_image_0000002810363340.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CAB6EA3EB541F6B0A89C5F89E827493AA1BE1F4EF0A0AF40DC2B7BE07AD96F9)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/P9zzjdhfTliEIDt25XVp4w/zh-cn_image_0000002838523239.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=97DF5150DBFB323C2D4108D614E8AB5D90A6F94B5132B9310CEE0A147BD99CCF)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2tvCzzdvQqOlaMzCQ-AWTw/zh-cn_image_0000002810523336.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C641465AC775422C96A2ECF16599827C7705AB6DEFC5E410AC2D8B6FC07FBAA9)

### Row容器内子元素在水平方向上的排列

**图6** Row容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/3hyz35a7Q1iD6iUQbrusLg/zh-cn_image_0000002838483269.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F327845932993F482A13FFB2582BFF6AF911EBB6F65A8733428166A78D0A9D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/03R7iGTkSoSk_YPVcLtSMA/zh-cn_image_0000002810363342.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C877FC6FD2EC47BB54B30C1295C06D75D653D3C38928C4E6E90B44D413E5F456)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/BNYLKnJ5SDKbToh8cb2XSg/zh-cn_image_0000002838523241.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=702B3DBE3B2B9BFE7C3FE201940ACCED50A7F5E1A72374A322DBBDBEE75D7E52)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/VCdXd3z9Sq6uyVUbZD8mhQ/zh-cn_image_0000002810523338.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E267175DE38CBB26270E919084283B6A3E52D26246C12FD546539F0E17CB1F6B)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Se-eaj7XRuiZ8e7ysG_fgQ/zh-cn_image_0000002838483271.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=64EA855510548C2EAC026123F43E7D48A08D0130A80324BFF5919F8ADBC3F283)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/04JsMXhbRiK3ZdOK3PuIyA/zh-cn_image_0000002810363344.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0DBA5DAC9E207C0B1AD35262C683B6D811C42E71B6281F8518318198454816B)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/zsD91nhNQe6d6pFZmnUqOQ/zh-cn_image_0000002838523243.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9B4D9635A8CC1816D9E8F6314BAABC098302E86C012488026ED803E123ADFF6)

## 布局子元素在交叉轴上的对齐方式

在布局容器内，可以通过[alignItems](../harmonyos-references/ts-container-column.md#alignitems)属性设置子元素在交叉轴（排列方向的垂直方向）上的对齐方式，且在各类尺寸屏幕中表现一致。其中，交叉轴为垂直方向时，取值为[VerticalAlign](../harmonyos-references/ts-appendix-enums.md#verticalalign)类型，水平方向取值为[HorizontalAlign](../harmonyos-references/ts-appendix-enums.md#horizontalalign)类型。

[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性用于控制单个子元素在容器交叉轴上的对齐方式，其优先级高于alignItems属性，如果设置了alignSelf属性，则在单个子元素上会覆盖alignItems属性。

### Column容器内子元素在水平方向上的排列

**图7** Column容器内子元素在水平方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/fOzKW34NS-69m7jK800-bw/zh-cn_image_0000002810523340.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1CEE025FFE91C0BF7257FC3268E3165353542E1787BDE2C90510289026355DD)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/jxgxAxJjR1eV7v_7t3Kj_w/zh-cn_image_0000002838483273.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6546D6DB807C3E4EA7F7339DB33496BC87F9C9469D42247A26EEBE2DA523ED)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/yAfk92R2RkK8zG4IVzI5mQ/zh-cn_image_0000002810363346.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DBC147FC2A331EB94E861FDBE251AC2B6C02D45BA16B4AF2337FA8E105E9682)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/G6m6EdN3RFO1bLemWRALxQ/zh-cn_image_0000002838523245.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=63D2C88D790480989CA210D262B2FEB71B14F1A3EC8B385E6C9F72474D2BC60F)

### Row容器内子元素在垂直方向上的排列

**图8** Row容器内子元素在垂直方向上的排列图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/jDUF6hZ8TG-GbJFGmrQNqg/zh-cn_image_0000002810523342.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F29E3669A9ED1CBA179543BFF18BA6E54BEF00DA6613CED115E55BA0D737F2)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/qz80Y849QP6yO7h048mN6A/zh-cn_image_0000002838483275.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=2380A595C3A1CC3E5EF710C3F1B7C97235E8BB40A2F9B44B4993B8023AB033EC)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_TLEJM2LSsmxY_CQlyPCCg/zh-cn_image_0000002810363348.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6361767CC5A04D902BB4658DC9E0D50D1DCEFA1EF44B300975CF56C78D6BEA1)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Z7WQ1wzvSY6JFJAxc0rkHg/zh-cn_image_0000002838523247.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D7500BD27B158E8DF5DDC665E5E95E16EEA4555F50FA4279B8BEECB20173CD1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/ysWJCC3XQ0SzXIK88ZJ_Lw/zh-cn_image_0000002810523344.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5C1125497795AA8E7886C40FFB32528A939B9D60EF9FBA318145D7609626981)

**图10** 横屏（自适应屏幕宽边）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ifHtpYpnRGar4-AT3n_69g/zh-cn_image_0000002838483277.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0CF0B6CBC27551484148D03684F2D5EB01318E514AC2743DE69C1111E57F33C)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/sg70_CjvScCZi8LZryq_tg/zh-cn_image_0000002810363350.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF2DA97ED7A3242BC5F7541C6A8F4508116233B604EAD99D2231FAA096A65462)

  **图12** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/aWSJdI0RQFyajR6ufZEROw/zh-cn_image_0000002838523249.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD0695DDF011C994CA0E98AA982A9E915FCB71495549A9139B03C19DBEEA0346)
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/bnVztAU2RoKuFOftER9Q7A/zh-cn_image_0000002810523346.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C14EE4F4AEDE51C0D27E30224D47C0D07FFE4A85AD94206EB4AE0177F30077C)

  **图14** 竖屏

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Rl_97nobQQ-4s8m6kaAtPg/zh-cn_image_0000002838483279.png?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D394ED9BA0210B2E5BFF3596124AFFABEBA1C04B62AA22407B1B66AA993309)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/YeH3p7JmSmWOSzPZksJDjQ/zh-cn_image_0000002810363352.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C6EC9CA1553DDE0B1B825F2488229E8AA68BB901CA1775050E12DDF173DC26)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/gyqT2L6HSo2o9Cj9jCZxfA/zh-cn_image_0000002838523251.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232712Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5D012730C862B5919C197A65AAED3916710E42C9A139AC8FA7C901273CA4D3B)
