---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-attribute-modifier-faq
title: 动态属性设置常见问题
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发调试调优 > UI开发常见问题 > 动态属性设置常见问题
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:09+08:00
doc_updated_at: 2026-11-03
content_hash: sha256:1a1f66a2198cc9bc44523260fc98b596d7574a08fb0f4abe48f9b3cb8eecb22a
---

本文档介绍动态属性设置的常见问题并提供参考。

## 使用AttributeModifier设置组件动态属性，出现JS Crash

**问题现象**

使用AttributeModifier对组件进行[动态属性设置](../harmonyos-references/ts-universal-attributes-attribute-modifier.md)，设置某些属性后出现[JS Crash](jscrash-guidelines.md)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/X1KL23piTnGjHabRTGfqJQ/zh-cn_image_0000002806145402.png?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=2559198F1F1B3E303E7865EA2EAF519164AC1662E7C6EEEDA58BB0F51DDA2F93)

**解决措施**

根据提示跳转至报错日志，查看具体的报错原因，进行相应的修改，具体的跳转方法请参考下方示例代码。

**示例代码**

该示例通过Button绑定AttributeModifier，展示了AttributeModifier在设置不支持的属性时会抛出异常的场景，运行示例代码后会出现JS Crash报错，参考下方的动图，跳转至具体的报错场景。在本示例中，删除reuseId相关代码即可正常运行。

```ts
// xxx.ets
// 设置Button组件属性的自定义AttributeModifier
class MyButtonModifier implements AttributeModifier<ButtonAttribute> {

  applyNormalAttribute(instance: ButtonAttribute): void {
    instance.reuseId('String') // 删除本行可以让程序正常运行
    instance.backgroundColor(Color.Red)
  }
}

@Entry
@Component
struct AttributeDemo {
  @State modifier: MyButtonModifier = new MyButtonModifier();

  build() {
    Row() {
      Column() {
        Button('Button')
          .attributeModifier(this.modifier)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/2hKc526yTGed2ScON_Pghg/zh-cn_image_0000002834385159.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7FAA63D1F0997032B4C5B9553AA3E9601994D5F5387A0D7BAECCD4A7717042B)
