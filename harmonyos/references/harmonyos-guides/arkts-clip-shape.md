---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-clip-shape
title: 形状裁剪（clipShape）
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 几何图形绘制 > 形状裁剪（clipShape）
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:15+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:59e450cbaaade7b87f2edbe93eeb7e2a6f49297dc66a40a15d6e38ff053267ef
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/oxGnbJ9uRRagDx45rkPl7g/zh-cn_image_0000002838523563.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=1976A1DC96D87F71804192D2F7AED1DF775D111FC1ACB33026A7F98AC0FB961C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/HRk4HINBRxiSf64A_yfCWA/zh-cn_image_0000002810523660.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD34F5E05F998804B06F98170EEDE3C5F7A327A4E9DD8A2B8AED17D1C46E979C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/H2-t0KHvRdWTVclLDxBEiw/zh-cn_image_0000002838483595.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=683BFBFB90DC31F2A6218D2FF91C25F57E2EC45D4358CAD39721BD6570CA4EBA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/KwIfksm3Touc0FuFEK35yw/zh-cn_image_0000002810363668.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B7E24B0BCA3D05E45C7C2A223688556268D346426A2097C94A45BB1B522664F)
