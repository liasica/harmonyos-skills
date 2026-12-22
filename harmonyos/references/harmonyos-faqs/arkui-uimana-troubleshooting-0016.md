---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0016
title: 应用启动页图片截断
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 应用启动页图片截断
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5e6d7a10a60c9ed7ec82979468951e8c50e281ec4543c886fd3d46354a1c78c6
---

## 启动页图片显示截断

### 问题现象

应用系统默认启动页图片截断，无法显示完整大小，只展示部分内容。

### 定位过程

1. 使用图片查看工具(如系统自带的图片属性)获取精确尺寸。
2. 比较图片尺寸与屏幕的尺寸比例，比较两者差异。

### 分析结论

module.json5中设置的startWindowIcon无法完全展示不符合屏幕比例的图片，如果超过屏幕显示极限，则截断显示。

### 修改建议

目前启动页展示整页图片只能使用与屏幕大小相同的图片，可以依照屏幕尺寸设置一个相同尺寸的图片，尺寸可以使用代码获取参数。具体代码见下：

```ts
import { display} from '@kit.ArkUI';

@Entry
@Component
struct Splash {
  @State screenWidth: number = 0;
  @State screenHeight: number = 0;
  @State screenWidth2: number = 0;
  @State imageResource: Resource = $r('app.media.startIcon');

  aboutToAppear(): void {
    let displayClass: display.Display | null = null;

    displayClass = display.getDefaultDisplaySync();
    this.screenWidth = displayClass.width;
    this.screenHeight = displayClass.height;
    console.log('width = ' + this.screenWidth + 'height = ' + this.screenHeight);
  }

  build() {
    Column() {
      Image(this.imageResource) // 启动图路径需替换成自定义的资源路径
        .width('100%')
        .height('100%')
        .syncLoad(true); // 设置图片为同步加载
    }
    .width('100%')
    .height('100%')
    .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP, SafeAreaEdge.BOTTOM])
    .backgroundColor(Color.White)
    .justifyContent(FlexAlign.Center)
    .alignItems(HorizontalAlign.Center);
  }
}
```

## 平板启动页图标显示不全

### 问题现象

平板上应用启动时，启动页底部图标显示不全，有截断现象。

### 定位过程

排查代码module.json5文件中的abilities标签，配置的启动页资源，是配置的startWindowIcon字段还是startWindow字段。

### 分析结论

代码中module.json5文件中abilities标签配置的是startWindowIcon，且未配置startWindow；

这时应用启动页的图标，会采用startWindowIcon索引指向的图标资源，该图标不会随窗口尺寸进行缩放，导致平板上启动页的图标未能很好的适配，出现显示不全的问题。

### 修改建议

1. 应用配置简易启动页，应用图标不会随窗口尺寸进行缩放，为避免在其他尺寸设备上的显示效果无法自动适配，建议开发者避免设计针对单个产品的图标资源，可以使用具备普适性的图标资源（比如设计成SVG矢量图）。
2. 应用配置增强启动页，应用图标具备根据窗口尺寸进行缩放的能力，平板上启动应用时，启动页图标会根据当前窗口尺寸自动进行缩放，避免启动页显示不全的问题。
