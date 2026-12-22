---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-faq-0031
title: 导航Web组件侧边返回与侧栏手势常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 常见问题 > 导航Web组件侧边返回与侧栏手势常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:88b09bc9f89f00d4b1a455db87a11ac4cf408a18cf1d0776294e527d1de7c044
---

**Q：在Navigation导航的页面中使用Web组件加载H5页面时，如何实现以下功能：**

1. Web组件和Navigation导航共用一个返回按钮。
2. 侧边返回H5页面的上一页。

**A：**在默认的返回按钮accessBackward中添加Web组件的onBackPressed判断，即判断当前Web页面内容是否可后退。如果可以后退，则调用Web的backward()返回上一个Web页面内容；如果不可后退，则调用Navigation的pop()返回Navigation的上一个页面。请参考[开发准备](../harmonyos-guides/graphics-accelerate-assetdownload-prepare.md)配置网络权限。示例代码如下：

首页：

```ts
@Entry
@Component
struct NavigationExample {
  pageInfos: NavPathStack = new NavPathStack();
  isUseInterception: boolean = false;

  build() {
    Navigation(this.pageInfos) {
      Column() {
        Button('pageOne', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.pageInfos.pushPath({ name: 'pageOne' }); // 将name指定的NavDestination页面信息入栈
          });
      };
    }
    .title('Home');
  }
}
```

PageOne页面：

```ts
import { webview } from '@kit.ArkWeb';

@Builder
export function PageOneBuilder() {
  PageOne();
}

@Component
export struct PageOne {
  pageInfos: NavPathStack = new NavPathStack();
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    NavDestination() {
      Column() {
        // 'www.xxx.com'更换为目标网址
        Web({ src: 'www.xxx.com', controller: this.controller });
      }
      .width('100%')
      .height('100%');
    }
    .title('pageOne')
    .onBackPressed(() => {
      if (this.controller.accessBackward()) { // 判断web页面是否可以后退
        this.controller.backward(); // web页面后退
        return true;
      } else {
        this.pageInfos.pop();
        return true;
      }
    })
    .onReady((context: NavDestinationContext) => {
      this.pageInfos = context.pathStack;
    });
  }
}
```

router\_map.json文件配置如下：

```json
{
  "routerMap": [
    {
      "name": "pageOne",
      "pageSourceFile": "src/main/ets/pages/PageOne.ets",
      "buildFunction": "PageOneBuilder",
      "data": {}
    }
  ]
}
```

**Q：弹窗如何拦截侧边返回？**

**A：**通过配置[CustomDialogControllerOptions](../harmonyos-references/ts-methods-custom-dialog-box.md#customdialogcontrolleroptions对象说明)中的onWillDismiss参数进行拦截。

**Q：如何通过侧滑返回手势关闭侧边栏，而不是直接退出应用？**

**A：**如果使用的是页面路由，在@Entry修饰的页面中，通过[onBackPress](../harmonyos-references/ts-custom-component-lifecycle.md#onbackpress)回调返回true来自行处理返回逻辑。如果使用的是Navigation路由，在NavDestination中使用[onBackPressed](../harmonyos-references/ts-basic-components-navdestination.md#onbackpressed10)属性来自定义回调逻辑。
