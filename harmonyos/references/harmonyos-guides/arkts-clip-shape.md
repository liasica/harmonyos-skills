---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-clip-shape
title: 形状裁剪（clipShape）
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 几何图形绘制 > 形状裁剪（clipShape）
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:18+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5ce49f72fc4e75d8b38b2c1af43a726ed4e50c809a9df61df8e364be19d4deb2
---

可利用[clipShape](../harmonyos-references/ts-universal-attributes-sharp-clipping.md#clipshape12)接口将组件裁剪为所需的形状。调用该接口后，可以保留该形状覆盖的组件部分，同时移除组件的其余部分。裁剪形状本身是不可见的。

**说明** 

不同的形状支持的属性范围不同，路径是一种形状，除此之外还有椭圆、矩形等形状。

路径的形状不支持设置宽度和高度，具体形状支持的属性参考具体[形状](../harmonyos-references/js-apis-arkui-shape.md)的文档。

形状中的[fill](../harmonyos-references/js-apis-arkui-shape.md#fill)属性对clipShape接口不生效。

## 裁剪圆形

通过设置CircleShape，将图片裁剪为圆形。

```typescript
// xxx.ets
import { CircleShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // 用一个280px直径的圆对图片进行裁剪
      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new CircleShape({ width: '280px', height: '280px' }))
        .width('500px').height('280px')

      // 用一个350px直径的圆对图片进行裁剪
      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new CircleShape({ width: '350px', height: '350px' }))
        .width('500px').height('370px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/HS9RBLmGQ0iMKVMP7R8U3A/zh-cn_image_0000002797991504.png?HW-CC-KV=V1&HW-CC-Date=20261201T091918Z&HW-CC-Expire=31536000000&HW-CC-Sign=319A4492AD0D197D0FC7975E3B584A8813481143B5973A9C634519025352FC51)

## 裁剪椭圆形

通过设置EllipseShape，将图片裁剪为椭圆形。

```typescript
// xxx.ets
import { EllipseShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new EllipseShape({ width: '280px', height: '200px' }))
        .width('500px').height('400px')

      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new EllipseShape({ width: '380px', height: '280px' }))
        .width('500px').height('400px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/bsE0kbfOQP2VwaXHZniuHA/zh-cn_image_0000002826631375.png?HW-CC-KV=V1&HW-CC-Date=20261201T091918Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32DA8B103ED35593F05FDA0BFF15BBDBE7AF9468F508D5526E37B7F5740606D)

## 裁剪矩形

通过设置RectShape，将图片裁剪为矩形。

```typescript
// xxx.ets
import { RectShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new RectShape({ width: '200px', height: '200px' }))
        .width('500px').height('400px')

      // 请将$r('app.media.background')替换为实际资源文件
      Image($r('app.media.background'))
        .clipShape(new RectShape({ width: '380px', height: '280px' }))
        .width('500px').height('400px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/q7QZAZWiRjqPGenv2rIMZQ/zh-cn_image_0000002826511431.png?HW-CC-KV=V1&HW-CC-Date=20261201T091918Z&HW-CC-Expire=31536000000&HW-CC-Sign=D05D318F0E1AC76BFFCDC7A521D41663977FA51F1BD4023C0D8F361F3FE7A84F)

## 裁剪不规则形状

通过设置PathShape，将图片裁剪为不规则形状。

```typescript
// xxx.ets
import { PathShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      Row() {
        // 请将$r('app.media.background')替换为实际资源文件
        Image($r('app.media.background'))
          .clipShape(new PathShape({ commands: 'M0 0 H400 V200 H0 Z' }))
          .width('500px').height('300px')
      }
      .clip(true)
      .borderRadius(20)
    }
    .width('100%')
    .margin({ top: 15 })
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/GnLuXLS-QwyD_-DyrfZ0nw/zh-cn_image_0000002798151436.png?HW-CC-KV=V1&HW-CC-Date=20261201T091918Z&HW-CC-Expire=31536000000&HW-CC-Sign=9326BE0E95B7FF52EB4F01D0F53ED548B2F69E95C1369C571C81909919594A11)
