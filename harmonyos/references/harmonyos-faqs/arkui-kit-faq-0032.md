---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0032
title: 如何监听手机音量键动作
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > 如何监听手机音量键动作
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:21e5a2d546bdb646600bde1b8ca393563f23e66612030e561d4884e4698ff9e3
---

**Q：在小说阅读等场景，时常用到手机音量键实现上下页翻动，如何监听手机音量键动作？**

**A**：参考[KeyCode](../harmonyos-references/js-apis-keycode.md#keycode)枚举表可知，音量键增减的键码值分别为KEYCODE\_VOLUME\_UP以及KEYCODE\_VOLUME\_DOWN。获取需要监听的键码值后，使用[onKeyEvent](../harmonyos-references/ts-universal-events-key.md#onkeyevent15)或[onKeyPreIme](../harmonyos-references/ts-universal-events-key.md#onkeypreime12)触发回调事件。

监听音量键变化的完整代码参考如下：

```ts
@Entry
@Component
struct KeyEventExample {
  build() {
    Column() {
      // 监听音量键的增加或减小
      Button('KeyEvent')
        .defaultFocus(true)
        .onKeyPreIme((event?: KeyEvent) => {
          if (event) {
            console.info('触发onKeyPreIme');
            if (event.keyCode === 16) {
              console.info('UP');
            } else if (event.keyCode === 17) {
              console.info('DOWN');
            }
            return false; // 返回true事件被消费不会执行下面的onKeyEvent，false则会触发onKeyEvent
          }
          return false;
        })
        .onKeyEvent((event) => {
          if (event) {
            console.info('触发onKeyEvent');
            if (event.keyCode === 16) {
              console.info('UP');
            } else if (event.keyCode === 17) {
              console.info('DOWN');
            }
          }
        });
    }.height(300).width('100%').padding(35);
  }
}
```
