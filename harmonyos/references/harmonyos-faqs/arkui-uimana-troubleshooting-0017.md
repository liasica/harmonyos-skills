---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0017
title: 点击进入页面后，页面内的单个组件异常闪动
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 点击进入页面后，页面内的单个组件异常闪动
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:d2a33d9df1f3ccef983d9bff084119c3efa4e1ac10a0f858decf8654ad2ff9d3
---

## 问题现象

点击进入页面后，页面内的单个组件突然出现，存在闪动问题。

## 定位过程

* 排查是否有使用linearGradient属性，设置骨架屏的渐变背景色。
* 排查是否使用translate属性、animation属性以及onAppear事件，实现骨架屏的加载动画。

若上述功能均未实现，则判断未使用骨架屏功能。

## 分析结论

应用没有使用骨架屏占位，部分组件需要在获取数据后才会出现。如果组件突然出现，会导致闪动。

## 修改建议

页面建议使用骨架屏功能，避免组件突然出现造成闪动。

```ts
@Entry
@Component
struct SkeletonScreen {
  @State translageX: string = '-100%';
  widthValue: number = 100;
  heightValue: number = 28;

  build() {
    Stack() {
      // 背景
      Text()
        .height(this.heightValue)
        .width(this.widthValue)
        .backgroundColor('rgba(220,220,220,1)');
      // 动画
      Text()
        .height(this.heightValue)
        .width(this.widthValue)
        .translate({ x: this.translageX })
        .onAppear(() => {
          this.translageX = '100%';
        })
        .animation({
          duration: 1500,
          iterations: -1,
        })
        .linearGradient({
          angle: 90,
          colors: [
            ['rgba(255,255,255,0)', 0],
            ['rgba(255,255,255,1)', 0.5],
            ['rgba(255,255,255,0)', 1]
          ]
        });
    };
  }
}
```
