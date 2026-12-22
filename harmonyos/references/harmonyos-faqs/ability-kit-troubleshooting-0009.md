---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0009
title: 应用启动闪屏
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 应用启动闪屏
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:03355382a44ea3c6cdc3a01d02d3e88f86c327fd6c9c54d3276004b26b9ba48e
---

## 应用在冷启动时出现闪屏

### 问题现象

应用在冷启动时出现闪屏问题。

### 定位过程

1. 排查应用resources/base/profile下，是否有start\_window.json文件。
   * 有start\_window.json文件：查看文件中startWindowBackgroundColor是否设置为透明背景。
   * 没有start\_window.json文件：查看module.json5配置文件中startWindowBackground是否设置为透明背景。
2. 查看应用闪屏页面是否使用Image组件并启用syncLoad来同步加载图片。

### 分析结论

1. 启动页背景色没有设置为透明色，导致应用启动闪屏。
2. 闪屏页背景图片异步加载，导致应用启动闪屏。

### 修改建议

1. 在module.json5中设置透明背景。

   ```json
   "startWindowIcon": "$media:splash_icon",
   "startWindowBackground": "$color:transparent",
   ```
2. 使用syncLoad同步加载图片。

   ```ts
   @Entry
   @Component
   struct SplashPage {
     build() {
       Column() {
         Image($r('app.media.splash_bg'))
           .width('100%')
           .height('100%')
           .syncLoad(true) // 同步加载避免闪屏
       }
     }
   }
   ```

## 启动页图标缩放

### 问题现象

启动应用时，启动页展示的图标视觉上会有缩放效果，影响视觉体验。

### 定位过程

* 排查module.json5配置文件中配置的启动页图标startWindowIcon是否是发生缩放的图标资源。同时，进一步排查是否存在闪屏页。

  ```json
  // entry模块的module.json5配置文件
  {
    "module": {
      // ...
      "abilities": [
        {
          // ...
          "name": "EntryAbility",
          "startWindowIcon": "$media:ic_eshop",  // 启动页图标配置
          "startWindowBackground": "$color:start_window_background",
        }
      ],
    }
  }
  ```
* 若应用同时配置了启动页图标和开发了闪屏页，查看二者配置的图标资源是否一致，若闪屏页的图标和启动图标是同一个图标资源，但是开发的闪屏页无法与启动页图标的大小位置保持完全一致，就会导致启动应用的时候，视觉上启动图标缩放。

### 分析结论

开屏图标缩放的原因为启动页面重复出现，用户除配置启动页图标外还额外开发了闪屏页，启动页图标与闪屏页图标是同一个图标资源，但位置尺寸不一致，导致打开应用时，两个页面上的图标接连显示，启动页图标出现视觉上的缩放效果。

### 修改建议

建议根据应用的设计理念，取消闪屏页或配置启动页为透明图标。

* 取消闪屏页开发，EntryAbility中windowStage.loadContent直接加载首页。
* 配置启动页为透明图标：将配置的startWindowIcon替换为透明SVG图片，startWindowBackground配置为白色（深色模式的资源文件配置为黑色）。
