---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0041
title: 如何解决启动页背景和startWindowIcon属性设置为同一张图时出现的闪屏问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > 如何解决启动页背景和startWindowIcon属性设置为同一张图时出现的闪屏问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:13760c463b2848fcfc2cf137db642eef5d7c9a9856496e2e1e492c1b0949795f
---

**Q：启动页背景和module.json中startWindowIcon属性设置为同一张图时，APP启动时相当于需要加载两张图，不能平滑过渡，会有闪屏现象，该如何解决？**

**A**：使用Image组件代替Column组件背景的方案，并设置图片加载方式为同步。

参考示例代码如下：

```ts
@Entry
@Component
struct WhitePage {
  aboutToAppear(): void {
    setTimeout(() => {
    }, 10 * 1000);
  }

  build() {
    Stack() {
      Image($r('app.media.startIcon')) // 此图片仅作示例参考
        .width('50%')
        .height('50%')
        .opacity(0.2)
        .syncLoad(true); // 设置图片为同步加载
      Text('Hello World');
    }
    .width('100%')
    .height('100%');
  }
}
```
