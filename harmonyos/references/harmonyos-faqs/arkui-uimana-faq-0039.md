---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-faq-0039
title: Tabs预加载与切换生命周期常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 常见问题 > Tabs预加载与切换生命周期常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:b6943634200b999db985939b515e4ad18f6401bf835b6ddd042ea1cd6030e477
---

**Q：Tabs组件预加载生效之后会调用aboutToAppear方法吗？**

**A：**被预加载的TabContent中的对应控件的aboutToAppear方法会被调用，可以添加日志来验证。

**Q：有没有办法能够在aboutToAppear回调里进行预加载？**

**A：**确认TabContent创建完成后再进行Tabs组件的预加载，可以通过同步获取数据再进行预加载。

**Q：为什么页面组件在TabContent加载的时候只调用aboutToAppear，不调用onPageShow？**

**A：**onPageShow是页面级的生命周期，Tabs切换触发的应该是子组件组件级的生命周期aboutToAppear。

由于aboutToAppear回调会在执行其build()函数之前执行，此时preloadItems方法让未完成渲染的Tabs组件去预加载子组件会失败，本文主要提供了两种方案，onPageShow回调和onAppear回调都能够在Tabs渲染完成之后调用。

**Q：Tabs组件中TabContent切换时，onWillShow，onWillHide均会回调两次，该如何解决？**

问题代码如下：

```ts
@Entry
@Component
struct Index {
  private controller: TabsController = new TabsController();
  @State currentPageId: number = 0;

  build() {
    Column() {
      Tabs({ controller: this.controller }) {
        // Home
        TabContent() {
          Text('首页');
        }.tabBar('首页')
        .onWillShow(() => {
          console.info('MinePage onWillShow');
        })
        .onWillHide(() => {
          console.info('MinePage onPause');
        });

        // mine
        TabContent() {
          Text('我的');
        }.tabBar('我的');
      }
      .onTabBarClick((index: number) => {
        this.currentPageId = index;
        this.controller.changeIndex(index);
      })
      .animationMode(AnimationMode.NO_ANIMATION) // 关闭切换动画
      .edgeEffect(EdgeEffect.None)
      .scrollable(false);
    }.height('100%').width('100%');
  }
}
```

重复回调日志：

```txt
11-21 16:28:13.573   2054-2054     A03d00/JSAPP                    com.example.tmp_demo  I     MinePage onWillShow
11-21 16:28:20.028   2054-2054     A03d00/JSAPP                    com.example.tmp_demo  I     MinePage onPause
11-21 16:28:20.028   2054-2054     A03d00/JSAPP                    com.example.tmp_demo  I     MinePage onPause
11-21 16:28:21.000   2054-2054     A03d00/JSAPP                    com.example.tmp_demo  I     MinePage onWillShow
11-21 16:28:21.000   2054-2054     A03d00/JSAPP                    com.example.tmp_demo  I     MinePage onWillShow
```

**A：**Tabs组件点击页签后即可切换TabContent并触发对应的onWillShow，onWillHide，在[onTabBarClick](../harmonyos-references/ts-container-tabs.md#ontabbarclick10)中使用[changeIndex](../harmonyos-references/ts-container-tabs.md#changeindex)方法后使得TabContent跳转了两次，因而触发了两次onWillShow或onWillHide方法。

在onTabBarClick方法中删去语句this.controller.changeIndex(index)即可。使用自定义TabBar的情况下才需要点击后使用TabsController控制Tabs切换。
