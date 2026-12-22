---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkweb-kit-faq-0017
title: Webview中如何使用自定义字体
breadcrumb: FAQ > 应用框架开发 > Web框架 > Web开发（ArkWeb） > 常见问题 > Webview中如何使用自定义字体
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:24+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:ff4784eeed8f75d2cd1bb0b5bcd23385c4cc5c88b7454de243db8785ca23e9dc
---

**Q：Webview中h5侧如何使用自定义字体？**

**A**：

* 场景一：使用本地自定义字体。

  实现思路参考如下：

  1. 将字体文件放在resources/rawfile/font文件夹里。
  2. h5侧直接通过font-face引用字体。

     ```css
     @font-face {
       font-family: 'KaiTi';
       src: url('./font/kaiti.ttf');
     }
     .kai-font {
       font-family: 'KaiTi', serif;
     }
     ```

  完整代码示例参考如下：

  + src/main/ets/pages/webPage页面。

    ```ts
    import { webview } from '@kit.ArkWeb';

    @Entry
    @Component
    struct WebFont {
      controller: webview.WebviewController = new webview.WebviewController();

      build() {
        Column() {
          Web({
            src: $rawfile('index.html'), controller: this.controller
          })
            .fileAccess(true)
            .javaScriptAccess(true)
            .domStorageAccess(true)
            .onlineImageAccess(true)
            .geolocationAccess(false);
        };
      }
    }
    ```
  + resources/rawfile/Index.html页面。

    ```html
    <!DOCTYPE html>
    <html lang="zh-CN">
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
        <title>自定义字体</title>

        <style>
            body {
              font-size: 20px;
            }
            @font-face {
              font-family: 'KaiTi';
              src: url('./font/kaiti.ttf');
            }
            .kai-font {
              font-family: 'KaiTi', serif;
            }
        </style>

    </head>
    <body>
    <div>默认字体：Innation in china</div>
    <div class="kai-font">楷体字体：Innation in china</div>
    </body>
    </html>
    ```
* 场景二：使用loadData加载html字符串时加载本地字体。

  实现思路参考如下：

  1. 将字体文件放在resources/rawfile/font文件夹里。
  2. 需注意调用loadData时设置第四个参数baseUrl为'resource://rawfile/'，否则无法访问本地资源。

  ```ts
  import { webview } from '@kit.ArkWeb';

  @Entry
  @Component
  struct WebLoadDataDemo {
    controller: webview.WebviewController = new webview.WebviewController();

    build() {
      Column() {
        Web({ src: '', controller: this.controller })
          .fileAccess(true)
          .geolocationAccess(false)
          .onControllerAttached(() => {
            this.controller.loadData(
              '<style>@font-face{font-family:KaiTi;src:url("resource://rawfile/font/kaiti.ttf")}body{font-family:KaiTi;font-size:80px;text-align:center;padding-top:50px}</style><body>床前明月光<br>疑是地上霜<br>举头望明月<br>低头思故乡</body>',
              'text/html',
              'UTF-8',
              'resource://rawfile/font/kaiti.ttf' // 注释第四个参数则无法正常加载字体
            );
          })
          .layoutWeight(1)
          .width('100%');
      }
      .width('100%')
      .height('100%');
    }
  }
  ```
