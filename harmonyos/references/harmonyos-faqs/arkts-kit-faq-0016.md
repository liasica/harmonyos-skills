---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkts-kit-faq-0016
title: 异步接口如何以同步的方式进行调用
breadcrumb: FAQ > 应用框架开发 > ArkTS语言 > 方舟编程语言（ArkTS） > 常见问题 > 异步接口如何以同步的方式进行调用
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:18+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:cc637e64ca970e9573d6bc1b8996ef492bd1d5d199f74b7e496eb030611d8905
---

**Q：在API文档中，setSpecificSystemBarEnabled接口只有Promise异步回调的方法，如何以同步的方式进行调用？**

**A：**目前HarmonyOS未提供setSpecificSystemBarEnabled的同步设置方法，可以使用async/await让异步代码的写法更接近同步逻辑。示例代码如下：

```ts
import { window } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct SpecificSystemBarEnabledSample {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  @State flag: boolean = true;

  /**
   * setSpecificSystemBarEnabled的同步设置方法
   */
  set() {
    window.getLastWindow(this.context, async (err: BusinessError, topWindow) => {
      const errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the main window. Cause code: ${err.code}, message: ${err.message}`);
        return;
      }
      try {
        await topWindow.setSpecificSystemBarEnabled('status', this.flag);
      } catch (exception) {
        console.error(`Failed to set the system bar to be invisible. Cause code: ${exception.code}, message: ${exception.message}`);
      }
    });
  }

  build() {
    RelativeContainer() {
      Text('点击测试')
        .id('SpecificSystemBarEnabledSample')
        .fontSize($r('app.float.page_text_font_size'))
        .fontWeight(FontWeight.Bold)
        .alignRules({
          center: { anchor: '__container__', align: VerticalAlign.Center },
          middle: { anchor: '__container__', align: HorizontalAlign.Center }
        })
        .onClick(() => {
          this.set();
          this.flag = !this.flag;
        })
    }
    .height('100%')
    .width('100%')
  }
}
```
