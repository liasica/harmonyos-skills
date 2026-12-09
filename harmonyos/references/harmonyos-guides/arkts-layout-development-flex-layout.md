---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-flex-layout
title: 弹性布局 (Flex)
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 组件布局 > 构建布局 > 弹性布局 (Flex)
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:31+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:cc7a96f56b856dd89eedc05adc347fd1b87636b162e270ff3e01996460b400b9
---

## 概述

弹性布局（[Flex](../harmonyos-references/ts-container-flex.md)）提供更加有效的方式对容器中的子元素进行排列、对齐和分配剩余空间。常用于页面头部导航栏的均匀分布、页面框架的搭建、多行数据的排列等。

容器默认存在主轴与交叉轴，子元素默认沿主轴排列，子元素在主轴方向的尺寸称为主轴尺寸，在交叉轴方向的尺寸称为交叉轴尺寸。

**图1** 主轴为水平方向的Flex容器示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/9qo5xB0bQGqjco7l0w0sug/zh-cn_image_0000002801306544.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AD4846F3A48552A80650D0253F50894D541A16BDFA1998F6072D40D84CAB627)

## 基本概念

* 主轴：Flex组件布局方向的轴线，子元素默认沿着主轴排列。主轴开始的位置称为主轴起始点，结束位置称为主轴结束点。
* 交叉轴：垂直于主轴方向的轴线。交叉轴开始的位置称为交叉轴起始点，结束位置称为交叉轴结束点。

## 布局方向

在弹性布局中，容器的子元素可以按照任意方向排列。通过设置[FlexOptions](../harmonyos-references/ts-container-flex.md#flexoptions对象说明)的参数direction，可以决定主轴的方向，从而控制子元素的排列方向。

**图2** 弹性布局方向图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/IwYt_fF4Q-GK30bZwOywvA/zh-cn_image_0000002801146602.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B416E4906EB0BCA2A2BB039F3514B8CA9E1F7789831824FDE85700C42D97010)

* FlexDirection.Row（默认值）：主轴为水平方向，子元素从起始端沿着水平方向开始排布。

  ```typescript
  Flex({ direction: FlexDirection.Row }) {
    Text('1').width('33%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(50).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/0p3TM1HrTjOoM_UHxzVIKQ/zh-cn_image_0000002829706459.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=02270115DE8384E12E4D1DBED2116AC6DE8978EEEBF69A8524B70108ED18BBDF)
* FlexDirection.RowReverse：主轴为水平方向，子元素从终点端沿着FlexDirection.Row相反的方向开始排布。

  ```typescript
  Flex({ direction: FlexDirection.RowReverse }) {
    Text('1').width('33%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(50).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/CqS0oZPQTz6YX_beN4xaZQ/zh-cn_image_0000002829746403.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4F3F90EF7DB1260876A30568450C9ED13BACD66937E2C8C5C605C8F546F5013)
* FlexDirection.Column：主轴为垂直方向，子元素从起始端沿着垂直方向开始排布。

  ```typescript
  Flex({ direction: FlexDirection.Column }) {
    Text('1').width('100%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('100%').height(50).backgroundColor('#D2B48C')
    Text('3').width('100%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/guFArWbRTi6QgXtDvcEiFA/zh-cn_image_0000002801306546.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1841C4FB8C36DA5283011820F9461613FDBEEB08FD405A81F3D26468682F4A89)
* FlexDirection.ColumnReverse：主轴为垂直方向，子元素从终点端沿着FlexDirection.Column相反的方向开始排布。

  ```typescript
  Flex({ direction: FlexDirection.ColumnReverse }) {
    Text('1').width('100%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('100%').height(50).backgroundColor('#D2B48C')
    Text('3').width('100%').height(50).backgroundColor('#F5DEB3')
  }
  .height(70)
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/HFJt8zpjQyWLiBgiK9WQZw/zh-cn_image_0000002801146604.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=88CA92D38886A6A154BC83F2F712FBB241BECD64A223E69CCFA351B5A62D7CDE)

## 布局换行

弹性布局分为单行布局和多行布局。默认情况下，Flex容器中的子元素都排在一条线（又称“轴线”）上。wrap属性控制当子元素主轴尺寸之和大于容器主轴尺寸时，Flex是单行布局还是多行布局。在多行布局时，通过交叉轴方向，确认新行排列方向。

* FlexWrap.NoWrap（默认值）：不换行。如果子元素的宽度总和大于父元素的宽度，则子元素会被压缩宽度。

  ```typescript
  Flex({ wrap: FlexWrap.NoWrap }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/e2MUvmlnT52snmGA15lg_Q/zh-cn_image_0000002829706461.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E408E947E815156A9CB76CE8B0C7BE3CD377AD4CE8B2375F9C531AF5E6DB01F6)
* FlexWrap.Wrap：换行，每一行子元素按照主轴方向排列。

  ```typescript
  Flex({ wrap: FlexWrap.Wrap }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#D2B48C')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/hrv9FYWqRnynZJkbstrdUQ/zh-cn_image_0000002829746405.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0FB82164282B49B1FFC636B2B420F8AE723E786DB703E3120E0BBAB0C9BB756)
* FlexWrap.WrapReverse：换行，每一行子元素按照主轴反方向排列。

  ```typescript
  Flex({ wrap: FlexWrap.WrapReverse }) {
    Text('1').width('50%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('50%').height(50).backgroundColor('#D2B48C')
    Text('3').width('50%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/tXTAUmhqTca6ioiS5KlGVA/zh-cn_image_0000002801306548.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3F8736F42693353DB993498047DBD4536AD97FF828481406B0D7A1B20CDEA0)

## 主轴对齐方式

通过[justifyContent](../harmonyos-references/ts-container-flex.md#flexoptions对象说明)参数设置子元素在主轴方向的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/b1t_olLHSl2yYU3Bi3NOvQ/zh-cn_image_0000002801146606.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CD7C06D616DCB12955436E848DEB5D09938832A37EEC2D9D480AE27C269292B)

* FlexAlign.Start（默认值）：子元素在主轴方向起始端对齐， 第一个子元素与父元素边沿对齐，其他元素与前一个元素对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.Start }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/8LK6CQb3SumS4KtOa83DhQ/zh-cn_image_0000002829706463.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB008F62A568BDFC10DBF178B6B41BE774D29E4877D85D07A5C2289CB372F11D)
* FlexAlign.Center：子元素在主轴方向居中对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.Center }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ph3hVZXAT_GeKAGpmif76A/zh-cn_image_0000002829746407.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6E072BA807F88E8F071DA0CD1EDA11F87E63A0586E4A8C70CDF982F64611EC2)
* FlexAlign.End：子元素在主轴方向终点端对齐，最后一个子元素与父元素边沿对齐，其他元素与后一个元素对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.End }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rVX1IOTCQq2ERJMK7yDCtw/zh-cn_image_0000002801306550.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=86A97DC8B5D14FF7E7E213139BE7D19858FD0FA8984D6678D31A1619619679A3)
* FlexAlign.SpaceBetween：Flex主轴方向均匀分配弹性元素，相邻子元素之间距离相同。第一个子元素和最后一个子元素与父元素边沿对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/1PVPvK3FTiarO63-vyBePw/zh-cn_image_0000002801146608.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=883081D73FA6FE5AB57F3E877EA13343F16B22D4753F4846B36442F70B07BC1B)
* FlexAlign.SpaceAround：Flex主轴方向均匀分配弹性元素，相邻子元素之间距离相同。第一个子元素到主轴起始端的距离和最后一个子元素到主轴终点端的距离是相邻元素之间距离的一半。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceAround }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/-W6nt78yQqOvXlCU6yHZIg/zh-cn_image_0000002829706465.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F31AFC87792D9B85C50CC503AB315CBB4E50BB2EE013949BFD3F0A09C978C6C)
* FlexAlign.SpaceEvenly：Flex主轴方向元素等间距布局，相邻子元素之间的间距、第一个子元素与主轴起始端的间距、最后一个子元素到主轴终点端的间距均相等。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceEvenly }) {
    Text('1').width('20%').height(50).backgroundColor('#F5DEB3')
    Text('2').width('20%').height(50).backgroundColor('#D2B48C')
    Text('3').width('20%').height(50).backgroundColor('#F5DEB3')
  }
  .width('90%')
  .padding({ top: 10, bottom: 10 })
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/dBqNDETeTf-DoBQM8IsMLA/zh-cn_image_0000002829746409.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3D78E588AA3F33FEDB9D383A33F91E4007E9E588D02731D58CA537690007C10)

## 交叉轴对齐方式

容器和子元素都可以设置交叉轴对齐方式，且子元素设置的对齐方式优先级较高。

### 容器组件设置交叉轴对齐

可以通过设置[FlexOptions](../harmonyos-references/ts-container-flex.md#flexoptions对象说明)的参数alignItems，设置子元素在交叉轴的对齐方式。

* ItemAlign.Auto：使用Flex容器中默认配置。

  ```typescript
  Flex({ alignItems: ItemAlign.Auto }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/eyKWeb1ORMu4rqwlTsjtGQ/zh-cn_image_0000002801306552.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=88477A593BFA171B4810EC21522AC682489B48CAC72E7FA4128B8675A59EF1A4)
* ItemAlign.Start：交叉轴方向首部对齐。

  ```typescript
  Flex({ alignItems: ItemAlign.Start }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/gwD10nonQLSEf-hlVxkAJw/zh-cn_image_0000002801146610.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFC607C9C6EE80122921A2FAA8FB82480A8112D16EBEC7F2D589277A809C8F3A)
* ItemAlign.Center：交叉轴方向居中对齐。

  ```typescript
  Flex({ alignItems: ItemAlign.Center }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/3R9QykZQRoWHpO9BiyJZSw/zh-cn_image_0000002829706467.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E46400BEE7186A8C3B185734ED331102841BBF13F2C3006F0FF596E3F74AA8)
* ItemAlign.End：交叉轴方向底部对齐。

  ```typescript
  Flex({ alignItems: ItemAlign.End }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/5sBiyPv6Q1Ch_zVRFRaFwA/zh-cn_image_0000002829746411.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=E27CC4531CF1DDB14C147EAAAD1D3D06322BC265679304579E886DBCAF72F677)
* ItemAlign.Stretch：交叉轴方向拉伸填充，在未设置尺寸时，拉伸到容器尺寸。元素在Flex容器中，沿交叉轴方向拉伸填充。容器为Flex且设置[FlexWrap](../harmonyos-references/ts-appendix-enums.md#flexwrap)为FlexWrap.Wrap或FlexWrap.WrapReverse时，元素拉伸到与当前行或列交叉轴长度最长的元素尺寸。其余情况下，无论元素尺寸是否设置，均拉伸到容器尺寸。

  ```typescript
  Flex({ alignItems: ItemAlign.Stretch }) {
    Text('1').width('33%').backgroundColor('#F5DEB3')
    Text('2').width('33%').backgroundColor('#D2B48C')
    Text('3').width('33%').backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/RE6o0PoUT2erX5r6c5AFig/zh-cn_image_0000002801306554.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F1C0738895DB7F95AD1A2FA8712E0056A0999BC4886113D0410FD051774EFF)
* ItemAlign.Baseline：交叉轴方向文本基线对齐。

  ```typescript
  Flex({ alignItems: ItemAlign.Baseline }) {
    Text('1').width('33%').height(30).backgroundColor('#F5DEB3')
    Text('2').width('33%').height(40).backgroundColor('#D2B48C')
    Text('3').width('33%').height(50).backgroundColor('#F5DEB3')
  }
  .size({ width: '90%', height: 80 })
  .padding(10)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Xw-G2R5GTGOvfXCquClDiA/zh-cn_image_0000002801146612.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A53247C46A3899065E2318056E3C05A5CA41444452148606A91C6538316D1F70)

### 子元素设置交叉轴对齐

子元素的[alignSelf](../harmonyos-references/ts-universal-attributes-flex-layout.md#alignself)属性也可以设置子元素在父容器交叉轴的对齐方式，且会覆盖Flex布局容器中alignItems配置。如下例所示：

```typescript
Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center }) { // 容器组件设置子元素居中
  Text('alignSelf Start').width('25%').height(80)
    .alignSelf(ItemAlign.Start)
    .backgroundColor('#F5DEB3')
  Text('alignSelf Baseline')
    .alignSelf(ItemAlign.Baseline)
    .width('25%')
    .height(80)
    .backgroundColor('#D2B48C')
  Text('alignSelf Baseline').width('25%').height(100)
    .backgroundColor('#F5DEB3')
    .alignSelf(ItemAlign.Baseline)
  Text('no alignSelf').width('25%').height(100)
    .backgroundColor('#D2B48C')
  Text('no alignSelf').width('25%').height(100)
    .backgroundColor('#F5DEB3')

}.width('90%').height(220).backgroundColor('#AFEEEE')
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/RbzhFll2Qe-EdaYteX-fTA/zh-cn_image_0000002829706469.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A003AD5AE5FB9F0BB2C568485C0A47D8AB34D8151B7E84B3D871C7849CD0335C)

上例中，Flex容器中alignItems设置交叉轴子元素的对齐方式为居中，子元素自身设置了alignSelf属性的情况，覆盖父组件的alignItems值，表现为alignSelf的定义。

### 内容对齐

可以通过[alignContent](../harmonyos-references/ts-container-flex.md#flexoptions对象说明)参数设置子元素各行在交叉轴剩余空间内的对齐方式，只在多行的Flex布局中生效，可选值有：

* FlexAlign.Start：子元素各行与交叉轴起点对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.Start }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/bIICf-oiSIq2-B85amuFeg/zh-cn_image_0000002829746413.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=78F1BCC1989635FF0CAFD030A1F2921E45FD8C9C3569A6D2A8FC005C7B87AD2A)
* FlexAlign.Center：子元素各行在交叉轴方向居中对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.Center }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/e1rw5wnTQKSFoKvz3Qmv6g/zh-cn_image_0000002801306556.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A7B99BCA56ABB959862D751E5B5D243C36D07D06EB1BAAC01F9F48C0302E2C7)
* FlexAlign.End：子元素各行与交叉轴终点对齐。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.End }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ckQ_rLDoTuOxwFKpLJMloQ/zh-cn_image_0000002801146614.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=6324F3C4B9F01C6B3DD3041FA018DE45206E67D8947A21F6FF9D45081FC46D91)
* FlexAlign.SpaceBetween：子元素各行与交叉轴两端对齐，各行间垂直间距平均分布。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceBetween }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/pKFFuRoLRUWMPNma5qcEbQ/zh-cn_image_0000002829706471.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=5533BDB7F32488F3B94783FA2915546DDBFF38A53DD5D6EBD4E57AFA22562393)
* FlexAlign.SpaceAround：子元素各行间距相等，是元素首尾行与交叉轴两端距离的两倍。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceAround }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/_Odm9qfkSEeelvBvOZEyIg/zh-cn_image_0000002829746415.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2C1AD27CFDEE27C35B8CA96CF685B2325E10082180C08F3FA584213EE34F09E)
* FlexAlign.SpaceEvenly：子元素各行间距，子元素首尾行与交叉轴两端距离都相等。

  ```typescript
  Flex({ justifyContent: FlexAlign.SpaceBetween, wrap: FlexWrap.Wrap, alignContent: FlexAlign.SpaceEvenly }) {
    Text('1').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('2').width('60%').height(20).backgroundColor('#D2B48C')
    Text('3').width('40%').height(20).backgroundColor('#D2B48C')
    Text('4').width('30%').height(20).backgroundColor('#F5DEB3')
    Text('5').width('20%').height(20).backgroundColor('#D2B48C')
  }
  .width('90%')
  .height(100)
  .backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/RnEv_wINQ4-H2uXHfzIc4Q/zh-cn_image_0000002801306558.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A034B0AE1589CADF4A5DF053931FA779704BA2E06B678F61F1F0F9CC0DD4C784)

## 自适应拉伸

在弹性布局父组件尺寸过小时，通过子元素的以下属性设置其在父容器的占比，达到自适应布局。

* [flexBasis](../harmonyos-references/ts-universal-attributes-flex-layout.md#flexbasis)：设置子元素在父容器主轴方向上的基准尺寸。如果设置了该属性，则子项占用的空间为该属性所设置的值；如果没设置该属性，那子项的空间为width/height的值。

  ```typescript
  Flex() {
    Text('flexBasis("auto")')
      .flexBasis('auto')// 未设置width以及flexBasis值为auto，内容自身宽度
      .height(100)
      .backgroundColor('#F5DEB3')
    Text('flexBasis("auto")'+' width("40%")')
      .width('40%')
      .flexBasis('auto')// 设置width以及flexBasis值auto，使用width的值
      .height(100)
      .backgroundColor('#D2B48C')

    Text('flexBasis(100)') // 未设置width以及flexBasis值为100，宽度为100vp
      .flexBasis(100)
      .height(100)
      .backgroundColor('#F5DEB3')

    Text('flexBasis(100)')
      .flexBasis(100)
      .width(200)// flexBasis值为100，覆盖width的设置值，宽度为100vp
      .height(100)
      .backgroundColor('#D2B48C')
  }.width('90%').height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/WAddbcRoSbmG7wiWAVExhA/zh-cn_image_0000002801146616.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=721A3BBD26F1DC238E47EC579A98C5C982CAA8000376EF43FAF8763E8B24AD02)
* [flexGrow](../harmonyos-references/ts-universal-attributes-flex-layout.md#flexgrow)：设置父容器的剩余空间分配给此属性所在组件的比例，用于分配父组件的剩余空间。

  ```typescript
  Flex() {
    Text('flexGrow(1)')
      .flexGrow(1)
      .width(100)
      .height(100)
      .backgroundColor('#F5DEB3')
    Text('flexGrow(4)')
      .flexGrow(4)
      .width(100)
      .height(100)
      .backgroundColor('#D2B48C')

    Text('no flexGrow')
      .width(100)
      .height(100)
      .backgroundColor('#F5DEB3')
  }.width(360).height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/zO9So2mjR7Ku5jpwS4OU6w/zh-cn_image_0000002829706473.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3931901DA53D1618BE56D8E7BA62A3C8692964A18D958052337A4AE998E283CD)

  父容器宽度360vp，三个子元素原始宽度均为100vp，左右padding为20vp，总和320vp，剩余空间40vp根据flexGrow值的占比分配给子元素，未设置flexGrow的子元素不参与分配。

  第一个元素以及第二个元素以1:4分配剩下的40vp。第一个元素为100vp+40vp \* 1/5=108vp，第二个元素为100vp+40vp \* 4/5=132vp。
* [flexShrink](../harmonyos-references/ts-universal-attributes-flex-layout.md#flexshrink)：当父容器空间不足时，子元素的压缩比例。

  ```typescript
  Flex({ direction: FlexDirection.Row }) {
    Text('flexShrink(3)')
      .flexShrink(3)
      .width(200)
      .height(100)
      .backgroundColor('#F5DEB3')

    Text('no flexShrink')
      .flexShrink(0)
      .width(200)
      .height(100)
      .backgroundColor('#D2B48C')

    Text('flexShrink(2)')
      .flexShrink(2)
      .width(200)
      .height(100)
      .backgroundColor('#F5DEB3')
  }.width(400).height(120).padding(10).backgroundColor('#AFEEEE')
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/PGnFKtyXS3qR6ch_9GqcZA/zh-cn_image_0000002829746417.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=544BD4D95977DC4C1DB908DFE8755913F7AC0A8041CFF6C57A473902EB6501AF)

  父容器宽度400vp，三个子元素原始宽度为200vp，左右padding为20vp，父容器给子元素的布局空间为380vp，超出父容器空间220vp。

  将第一个元素和第三个元素以3:2的压缩比例进行压缩，直至不再超出父容器提供的布局空间。第一个元素为200vp - (220vp / 5) \* 3=68vp，第三个元素为200vp - (220vp / 5) \* 2=112vp。

## 场景示例

使用弹性布局，可以实现子元素沿水平方向排列，两端对齐，子元素间距平分，垂直方向上子元素居中的效果。

```typescript
@Entry
@Component
struct FlexExample {
  build() {
    Column() {
      Column({ space: 5 }) {
        Flex({
          direction: FlexDirection.Row,
          wrap: FlexWrap.NoWrap,
          justifyContent: FlexAlign.SpaceBetween,
          alignItems: ItemAlign.Center
        }) {
          Text('1').width('30%').height(50).backgroundColor('#F5DEB3')
          Text('2').width('30%').height(50).backgroundColor('#D2B48C')
          Text('3').width('30%').height(50).backgroundColor('#F5DEB3')
        }
        .height(70)
        .width('90%')
        .backgroundColor('#AFEEEE')
      }.width('100%').margin({ top: 5 })
    }.width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/P8tqVOIRQHyNg1zCeAesJA/zh-cn_image_0000002801306560.png?HW-CC-KV=V1&HW-CC-Date=20261209T043730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E27CE1B461C4D37330BA581E347613763740D35357620BD319855C059C887D)
