---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0042
title: 列表渲染更新复用与性能常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > 列表渲染更新复用与性能常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:8529a153e113534a08966480482d5f81920734bb849d8d13868a399e2fb1c5e4
---

**Q：通过LazyForEach渲染列表，其中包含文字与图片，当修改了其中一条数据项的文字内容，或仅仅是进行了列表的上下滑动、列表拖拽等操作时，图片会发生闪烁现象，如何解决？**

使用List + Repeat + virtualScroll进行下拉前插加载更多数据时，已加载的列表项中的图片会重新拉取并发生闪烁，如何解决？

**A**：处理方式如下：

* **场景一：使用错误键值触发组件重建（必要检查场景）**。
  + **原因：** 若LazyForEach使用了错误的键值（键值重复、键值跟随UI变化），当键值变化时，ArkUI框架将视为该数组元素已被替换或修改，触发组件重建。
  + **典型场景：** 交换列表项后，列表项中的图片短暂消失并重新加载，出现闪烁。
  + **修改方式：** 改用唯一的标识符作为键值。为每个数据项定义唯一ID，作为keyGenerator的返回值，确保组件复用稳定性。可以参考[键值使用建议](../harmonyos-guides/arkts-rendering-control-foreach.md#使用建议)。
* **场景二：组件重建触发图片重载**。
  + **原因：** 当数据源变更时，LazyForEach默认会销毁旧组件并重建新组件，导致图片重新加载。
  + **典型场景：**
    - 增删改列表图文项，所有已有图片短暂消失再重新加载，出现闪烁；
    - 仅修改列表中图文项的文字信息，图片会出现闪烁。（直接更改列表项中的文本部分，并通过notifyDataChange或notifyDataReload进行通知，都仍然会造成同行图片闪烁问题，因为该方式会直接修改数据源，造成组件重新加载。）
  + **修改方式：** 对数据类添加@Observed装饰器，子组件通过@ObjectLink绑定需响应的属性，仅更新变化部分。详细请见：[重渲染时图片闪烁](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#重渲染时图片闪烁)。
* **场景三：图片加载未缓存导致短暂空白**。
  + **原因：** 图片加载需从资源或网络获取，若未启用缓存机制，重复加载会导致短暂空白或闪烁。
  + **典型场景：** 列表实时加载网络图片，来回滚动列表时，图片出现闪烁。
  + **修改方式：** 使用[ImageKnife](https://gitcode.com/openharmony-tpc/ImageKnife/blob/master/README_zh.md)预加载图片时，这张图片会被缓存到内存当中，只要在它还没从内存中被清除之前，下次再加载这张图片都会直接从内存中读取，而不用重新从网络或硬盘上读取，大幅度提升图片的加载效率，确保图片展示时不会出现因加载导致的短暂空白。除此之外，若自动的内存缓存不能满足处理图片的需求，开发者还可以在RequestOption类中配置相应的参数，包括图片路径、图片大小、占位图及缓存策略等。
* **场景四：数据量大时内存占用过大，渲染卡顿**。
  + **原因：** 数据量极大，滑出可视区的数据不断重建，造成渲染卡顿、滑动丢帧。
  + **典型场景：** 长列表滚动卡顿，图片闪烁。
  + **修改方式：** 启用组件复用与缓存，通过@Reusable装饰器标记可复用列表项组件，滑出可视区后存入复用池，减少重建开销，详细原理请见：[组件复用](../doccenter-app-quality/bpta-best-practices-long-list.md#组件复用)；同时配置缓冲区，预加载可视区前后N个项，降低滑动时的白屏概率，详细原理请见：[缓存列表项](../doccenter-app-quality/bpta-best-practices-long-list.md#缓存列表项)。在缓存列表项的基础上增加组件复用，参考[场景案例](../doccenter-app-quality/bpta-best-practices-long-list.md#场景案例-3)。
* **场景五：前插数据导致节点销毁重建引发图片闪烁**。
  + **原因：** 使用List+Repeat+[virtualScroll](../harmonyos-references/ts-rendering-control-repeat.md)进行前插数据时，virtualScroll的虚拟滚动机制会根据数据源变化重新计算有效加载范围。前插数据导致数据源数组索引整体偏移，即使[maintainVisibleContentPosition](../harmonyos-references/ts-container-list.md)(true)保持了视觉滚动位置不变，Repeat内部仍会因索引偏移触发已创建节点的销毁与重建。节点销毁重建后，Image组件被重新创建，重新发起网络请求拉取图片URL，由于缺少图片缓存层，导致图片闪烁。
  + **典型场景：** 列表下拉加载更多历史数据，新数据插入到数组头部，已加载的列表项图片短暂消失再重新加载。
  + **修改方式：**
    - 引入图片缓存层，即使节点销毁重建，图片也能从缓存返回，消除闪烁。使用[ImageKnife](https://gitcode.com/openharmony-tpc/ImageKnife)图像加载缓存库替代Image组件，安装命令为ohpm install @ohos/imageknifepro。
    - 使用[@ReusableV2](../harmonyos-guides/arkts-new-reusablev2.md)装饰器提升节点复用率。Repeat在懒加载模式下支持@ReusableV2装饰的自定义组件，通过将ListItem内容封装为@ReusableV2组件，即使节点被回收，重新创建时也能从复用池中获取已有实例，避免完全销毁重建。
    - 增大[cachedCount](../harmonyos-references/ts-container-list.md)，扩大预加载区域，让更多离屏item保留在渲染窗口内，降低前插时被销毁的概率。

  示例代码如下，主页面使用List + Repeat + virtualScroll配置前插加载：

  ```ts
  import { ArticleItem, ImageListItemView } from './ImageListItemView';

  @Entry
  @ComponentV2
  struct ListPage {
    @Local dataArray: ArticleItem[] = [];
    @Local isLoading: boolean = false;
    @Local hasMore: boolean = true;
    private nextId: number = 0;

    aboutToAppear(): void {
      this.loadInitialData();
    }

    private loadInitialData(): void {
      const items: ArticleItem[] = [];
      for (let i = 0; i < 20; i++) {
        items.push(this.createItem(this.nextId++));
      }
      this.dataArray = items;
    }

    private async loadMoreHistory(): Promise<void> {
      if (this.isLoading || !this.hasMore) {
        return;
      }
      this.isLoading = true;
      await this.mockNetworkDelay();
      const newItems: ArticleItem[] = [];
      for (let i = 0; i < 10; i++) {
        newItems.push(this.createItem(this.nextId++));
      }
      // 前插数据到数组头部，maintainVisibleContentPosition(true)会保持视觉位置不变
      this.dataArray = [...newItems, ...this.dataArray];
      if (this.nextId > 100) {
        this.hasMore = false;
      }
      this.isLoading = false;
    }

    private createItem(id: number): ArticleItem {
      return new ArticleItem(
        `item_${id}`,
        `文章标题 #${id}`,
        `https://www.example.com/image.jpg`,
        `这是文章摘要内容，用于展示列表项的描述信息。ID: ${id}`
      );
    }

    private mockNetworkDelay(): Promise<void> {
      return new Promise((resolve) => setTimeout(resolve, 800));
    }

    build() {
      Column() {
        Row() {
          Text('下拉加载更多（前插）')
            .fontSize(18)
            .fontWeight(FontWeight.Bold);
        }
        .width('100%')
        .height(56)
        .padding({ left: 16, right: 16 })
        .justifyContent(FlexAlign.Start);

        List() {
          Repeat<ArticleItem>(this.dataArray)
            .each((ri: RepeatItem<ArticleItem>) => {
              ListItem() {
                ImageListItemView({ item: ri.item })
                  .reuse({ reuseId: () => 'ImageListItemView' });
              };
            })
            .virtualScroll({
              totalCount: this.dataArray.length,
              reusable: true,
            })
            .key((item: ArticleItem) => item.id);
        }
        .width('100%')
        .layoutWeight(1)
        .cachedCount(5)
        .maintainVisibleContentPosition(true)
        .divider({
          strokeWidth: 0.5,
          color: '#E5E5E5',
          startMargin: 12,
          endMargin: 12
        })
        .edgeEffect(EdgeEffect.None)
        .onScrollIndex((start: number, end: number) => {
          if (start <= 2 && this.hasMore && !this.isLoading) {
            this.loadMoreHistory();
          }
        });

        if (this.isLoading) {
          Row() {
            LoadingProgress()
              .width(20)
              .height(20)
              .color('#007DFF');
            Text('正在加载更多...')
              .fontSize(14)
              .fontColor('#999999')
              .margin({ left: 8 });
          }
          .width('100%')
          .height(44)
          .justifyContent(FlexAlign.Center);
        }

        if (!this.hasMore) {
          Text('没有更多数据了')
            .width('100%')
            .height(44)
            .fontSize(14)
            .fontColor('#999999')
            .textAlign(TextAlign.Center);
        }
      }
      .width('100%')
      .height('100%')
      .backgroundColor('#F5F5F5');
    }
  }
  ```

  列表项组件使用@ReusableV2装饰器和ImageKnifeComponent替代Image：

  ```ts
  import { ImageKnifeComponent, ImageKnifeOption } from '@ohos/imageknifepro';

  @ObservedV2
  export class ArticleItem {
    id: string;
    title: string;
    imageUrl: string;
    summary: string;

    constructor(id: string, title: string, imageUrl: string, summary: string) {
      this.id = id;
      this.title = title;
      this.imageUrl = imageUrl;
      this.summary = summary;
    }
  }

  // @ReusableV2装饰器使组件在virtualScroll回收后可被复用，避免前插时节点完全销毁重建
  @ReusableV2
  @ComponentV2
  export struct ImageListItemView {
    @Param item: ArticleItem = new ArticleItem('', '', '', '');

    build() {
      Column() {
        // 使用ImageKnife替代Image，提供内存和磁盘缓存
        // 即使组件被销毁重建，图片也能从缓存秒级返回，消除闪烁
        ImageKnifeComponent({
          imageKnifeOption: {
            loadSrc: this.item.imageUrl,
            placeholderSrc: $r('app.media.startIcon'),
            errorholderSrc: $r('app.media.test'),
            onlyRetrieveFromCache: false,
          } as ImageKnifeOption
        })
          .width('100%')
          .height(200)
          .borderRadius(8);

        Text(this.item.title)
          .fontSize(16)
          .fontWeight(FontWeight.Medium)
          .margin({ top: 8 })
          .maxLines(1)
          .textOverflow({ overflow: TextOverflow.Ellipsis });

        Text(this.item.summary)
          .fontSize(13)
          .fontColor('#666666')
          .margin({ top: 4 })
          .maxLines(2)
          .textOverflow({ overflow: TextOverflow.Ellipsis });
      }
      .width('100%')
      .padding(12);
    }
  }
  ```

**Q：@ObjectLink和@Observed装饰的数据更新后界面并未刷新。**

**A**：请参考[@ObjectLink与@Observed的详细使用方法和限制条件](../harmonyos-guides/arkts-observed-and-objectlink.md)。

**Q：列表滚动配合LazyForEach中如何使用组件复用？**

**A**：请参考指南：[列表滚动配合LazyForEach使用](../harmonyos-guides/arkts-reusable.md#列表滚动配合lazyforeach使用)。

**Q：在使用@Reusable降低渲染卡顿、滑动丢帧的问题时，随着数据的增加，内存也在一直增长，直到触发到回收。**

**A**：可以通过提高组件的复用率，来降低内存的增长速度：使用[aboutToRecycle](../harmonyos-references/ts-custom-component-lifecycle.md#abouttorecycle10)回调实现节点的复用，或者设置[freezeWhenInactive](../harmonyos-guides/arkts-custom-components-freeze.md)属性为true，启用自定义组件冻结功能。

**Q：使用Swiper和LazyForEach展示列表数据，使用notifyDatasetChange动态添加数据时item会闪烁，如何解决？**

**A**：notifyDatasetChange会直接修改数据源，造成组件重新加载，可以使用notifyDataAdd通知控制器数据增加。

**Q：使用被@ObjectLink和@Observed装饰的数据发生变动时，图片刷新后仍然出现闪烁现象，其原因是什么？**

**A**：@Observed类装饰器，需要放在class的定义前，使用new创建类对象，参考链接：[@Observed类装饰器](../harmonyos-guides/arkts-observed-and-objectlink.md)。不使用new创建类也会导致刷新时出现闪烁。
