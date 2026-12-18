---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-lazyforeach-optimization
title: 懒加载优化性能
breadcrumb: 最佳实践 > 性能 > 性能场景优化案例 > 界面渲染性能优化 > 懒加载优化性能
category: best-practices
scraped_at: 2026-12-19T07:35:34+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:9dd5728f8077d0453f6c22402db0962b78ff8b8942dde4a41986b784f0566114
---

## 概述

懒加载LazyForEach是一种延迟加载的技术，它是在需要的时候才加载数据或资源，并在每次迭代过程中创建相应的组件，而不是一次性将所有内容都加载出来。懒加载通常应用于长列表、网格、瀑布流等数据量较大、子组件可重复使用的场景，当用户滚动页面到相应位置时，才会触发资源的加载，以减少组件的加载时间，提高应用性能，提升用户体验。

## 懒加载原理介绍

### 渲染过程

在声明式描述语句中，有两种方式控制列表、网格等容器类组件的渲染，分别为[ForEach：循环渲染](../harmonyos-guides/arkts-rendering-control-foreach.md)和[LazyForEach：数据懒加载](../harmonyos-guides/arkts-rendering-control-lazyforeach.md)。

* 循环渲染

  ForEach循环渲染的过程如下：

  1. 从列表数据源一次性加载全量数据。
  2. 为列表数据的每一个元素都创建对应的组件，并全部挂载在组件树上。即，ForEach遍历多少个列表元素，就创建多少个ListItem组件节点并依次挂载在List组件树根节点上。
  3. 列表内容显示时，只渲染屏幕可视区内的ListItem组件，可视区外的ListItem组件滑动进入屏幕内时，因为已经完成了数据加载和组件创建挂载，直接渲染即可。

  其数据加载、组件树挂载、页面渲染的示意图如下所示：

  **图1** ForEach渲染过程示意图

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/zegoPFDHTmuQ1-pSMOURzw/zh-cn_image_0000002810551462.png?HW-CC-KV=V1&HW-CC-Date=20261218T233533Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BF629A17A84B8875AF6109F2B64CED6F013B011F1780A222B8166F7C83E1D4A)

  如果列表数据较少，数据一次性全量加载不是性能瓶颈时，可以直接使用ForEach；但是当数据量大、组件结构复杂的情况下ForEach会出现性能瓶颈。这是因为要一次性加载所有的列表数据，创建所有组件节点并完成组件树的构建，在数据量大时会非常耗时，从而导致页面启动时间过长。另外，屏幕可视区外的组件虽然不会显示在屏幕上，但是仍然会占用内存。在系统处于高负载的情况下，更容易出现性能问题，极限情况下甚至会导致应用异常退出。
* 数据懒加载

  LazyForEach懒加载的原理和渲染过程如下：

  1. LazyForEach会根据屏幕可视区能够容纳显示的组件数量，按需加载数据。
  2. 根据加载的数据量创建组件，挂载在组件树上，构建出一棵短小的组件树。即，屏幕可以展示多少列表项组件，就按需创建多少个ListItem组件节点挂载在List组件树根节点上。
  3. 屏幕可视区只展示部分组件。当可视区外的组件需要在屏幕内显示时，需要从头完成数据加载、组件创建、挂载组件树这一过程，直至渲染到屏幕上。

  其数据加载、组件树挂载、页面渲染的示意图如下所示：

  **图2** LazyForEach渲染过程示意图

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/Dk12q4apSwSaC6TrObSV0g/zh-cn_image_0000002838551385.png?HW-CC-KV=V1&HW-CC-Date=20261218T233533Z&HW-CC-Expire=31536000000&HW-CC-Sign=83AF5862A34117274413DFB4465CF294FC0ED2B547E91C0A04AE61A24395C083)

LazyForEach实现了按需加载，针对列表数据量大、列表组件复杂的场景，减少了页面首次启动时一次性加载数据的时间消耗，减少了内存峰值。不过在长列表滑动的过程中，因为需要根据用户的滑动行为不断地加载新的内容，这需要进行额外的数据请求和处理，会增加滑动时的计算量，从而对性能产生一定的影响。然而，合理使用LazyForEach的按需加载能力，通过在滑动停止或达到某个阈值时才进行加载，可以减少不必要的计算和请求，从而提高性能，给用户带来更好的体验。总之，在实现按需加载的场景中，需要综合考虑性能和用户体验的平衡，合理地优化加载逻辑和渲染方式，以提升整体的性能表现。

### 键值生成规则和组件创建规则

**说明** 

建议开发者优先使用[Code Linter代码检查（ArkTS/TS）](../harmonyos-guides/ide-code-linter.md)进行代码检查，重点关注[@performance/hp-arkui-no-stringify-in-lazyforeach-key-generator](../harmonyos-guides/ide_hp-arkui-no-stringify-lazyforeach-key.md)规则。若扫描结果中出现该规则相关问题，可参考本章节提供的优化建议进行调整。

在使用LazyForEach时，我们需要分别实现数据源dataSource、键值生成函数keyGenerator、子组件生成函数itemGenerator。其中，数据源为[IDataSource](../harmonyos-references/ts-rendering-control-lazyforeach.md#idatasource)类型，需要开发者实现该接口。keyGenerator是一个函数，用于为每个item生成一个唯一且持久的键值以标识对应的组件，开发者可以通过它自定义键值的生成规则，关于键值生成规则，详情可参考[键值生成规则](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#键值生成规则)。LazyForEach的itemGenerator函数会根据键值生成规则为数据源的每个数组项创建组件，组件的创建分为首次渲染和非首次渲染两种情况，详情可参考[组件创建规则](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#组件创建规则)。

**说明** 

在使用LazyForEach进行组件复用时，键值生成函数keyGenerator中不推荐使用stringify。在复杂的业务场景中，使用stringify会对item对象进行序列化，最终把item转换成字符串，这过程需要消耗大量的时间和计算资源，从而导致页面性能降低。

## 常见使用场景

LazyForEach作为常见的渲染控制的方式之一，常用的使用场景有长列表加载、无限瀑布流等。

### 长列表加载

长列表作为应用开发中最常见的开发场景之一，通常会包含成千上万个列表项，在此场景下，直接使用循环渲染ForEach一次性加载所有的列表项，会导致渲染时间过长，影响用户体验。而使用数据懒加载LazyForEach替换循环渲染ForEach，可以按需加载列表项，从而提升列表性能。数据懒加载的示例代码可以参考[LazyForEach：数据懒加载](../harmonyos-guides/arkts-rendering-control-lazyforeach.md)。

虽然，按需加载列表项可以优化长列表性能，但在快速滑动长列表的场景下，可能会来不及加载需要显示的列表项，导致出现白块的现象，从而影响用户体验。而在ArkUI中，List、Grid、Swiper以及WaterFlow等容器组件提供了[cachedCount](../harmonyos-references/ts-container-list.md#cachedcount)属性，可以设置列表项的预加载数量，避免白块现象。

cachedCount可与以下数据渲染方式配合使用：

* LazyForEach: cachedCount控制可视区域外预加载的列表项数量，只在LazyForEach中生效。
* Repeat: cachedCount同样生效，且存在两层含义——容器级cachedCount控制可视区域外预加载数量，模板级cachedCount（在.template()的TemplateOptions中设置）控制模板节点复用缓存池大小。

cachedCount的使用方法如下所示。

```typescript
// Used in conjunction with LazyForEach
List() {
  LazyForEach(this.data, (item: string) => {
    ListItem() {
      Text(item)
    }
  }, (item: string) => item)
}.cachedCount(3)

// Use in conjunction with Repeat
List() {
  Repeat<string>(this.dataArr)
    .each((ri: RepeatItem<string>) => {
      ListItem() {
        Text(ri.item)
      }
    })
}.cachedCount(3)

// Repeat is used in conjunction with the template-level cachedCount
List() {
  Repeat<string>(this.dataArr)
    .each((ri: RepeatItem<string>) => {
      ListItem() {
        Text(ri.item)
      }
    })
    .template('A', (ri: RepeatItem<string>) => { // 'A' template
      ListItem() {
        Text('A_' + ri.item)
      }
    }, { cachedCount: 3 }) // The cache list capacity of the 'A' template is 3
}.cachedCount(3)
```

此外，HarmonyOS应用框架提供了组件复用能力，可以结合LazyForEach一起使用，进一步优化长列表的性能。组件复用会把组件树上将要移除的组件进行回收，回收的组件会进入到一个回收缓存区。后续创建新组件节点时，会复用缓存区中的节点，节约组件重新创建的时间。关于组件复用的详细原理可以参考[自定义组件复用开发实践](../harmonyos-guides/arkts-component_reuse.md)。针对长列表加载的性能优化，可以参考[长列表加载丢帧优化](bpta-best-practices-long-list.md)。

### 无限瀑布流

瀑布流的内容呈现方式类似瀑布流一样，从上往下依次排列，每一列的高度不一定相同，整体呈现出瀑布流的视觉效果。在瀑布流中，经常使用LazyForEach实现数据按需加载，同时，结合onReachEnd、onScrollIndex方法实现无限瀑布流，关于瀑布流的优化详情可以参考[瀑布流加载丢帧优化](bpta-waterflow-performance-optimization.md)。

### 混合布局列表

在混合布局中，容器内部包含不同的组件树。这种场景常见于电商首页、社交媒体等复杂应用，其中可能同时存在图片卡片、视频卡片、文本列表等多种异构组件类型。它们的渲染逻辑、数据结构和交互方式各不相同，对性能优化提出了更高要求。

1.针对多组件的快速滑动的场景，滑动过程中可能出现上一次渲染内容的“残影”问题。建议在自定义组件上标记@Reusable（参考：[@ReusableV2装饰器：V2组件复用](../doccenter-capabilities/arkts-new-reusablev2.md)）以启用组件复用机制，同时需要在[aboutToReuse](../doccenter-references/api/ts-custom-component-new-lifecycle.md#abouttoreuse)生命周期回调中妥善处理组件状态的重置逻辑，确保组件在被复用时能够正确展示新数据。

2.针对不同类型的组件，建议为其分配不同的reuseId标识。当新数据需要渲染时，复用机制会优先在对应reuseId的缓存池中查找空闲组件实例。这样可以确保复用的组件与待渲染数据的类型相匹配，避免因组件结构不一致而触发不必要的销毁与重建流程，从而减少性能开销和潜在的界面卡顿。

3.针对白块问题，通过预加载机制，LazyForEach结合cachedCount属性一起使用，在渲染线程空闲时段提前构建和缓存即将进入视口的复杂嵌套组件实例，从而有效避免高速滚动场景下因组件创建耗时导致的视觉空白问题。

## 常见失效场景

### 使用限制

在LazyForEach的使用上，有一些限制条件和限制场景，详细的限制条件请参考[使用限制](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#使用限制)，常见的限制场景总结如下：

* 键值相同导致渲染错乱
* ListItem过于复杂导致丢帧
* Scroll嵌套List导致按需加载失效
* GridItem未设置高度导致按需加载失效

### 检查失效方法

当LazyForEach失效时，可能出现渲染错误、卡顿等现象，开发者可以使用日志、Profiler调优工具等方法来定位具体的问题。常见检查LazyForEach的失效方法有如下几种方式：

1. 通过日志观察键值、子组件创建的情况，参考如下所示。开发者需要留意日志中是否出现相同的键值、子组件出现的次数与实际不符等情况。

   ```typescript
   LazyForEach(this.data, (lazyForEachItem: string) => {
     ListItem() {
       Row() {
         Text(lazyForEachItem).fontSize(50)
       }.margin({ left: 10, right: 10 })
     }.onAppear(() => {
       // Record the number of times the component is created through onAppear
       console.info('appear:' + lazyForEachItem);
     })
   }, (item: string) => {
     // Print the key value in the keyGenerator function
     console.info('key:' + item);
     return item;
   })
   ```
2. 通过Profiler调优工具抓取Trace，可以判断子组件创建的次数。如下图所示，在该帧中出现大量的BuildLazyItem切片，每一次BuildLazyItem对应一次子组件的创建，对比数量可知LazyForEach按需加载失效。关于调优的内容可参考[性能分析](bpta-optimization-tool-practice.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7osbXcrYRQ6bE6N7wdN1ag/zh-cn_image_0000002810391456.png?HW-CC-KV=V1&HW-CC-Date=20261218T233533Z&HW-CC-Expire=31536000000&HW-CC-Sign=E396D935C5BFBC77CABEB879822A561EE57646129F8B8CEC570CF59C4EDF48E8)
3. 通过HiDumper查看组件信息，判断组件的渲染情况。关于HiDumper的内容可参考[hidumper](../harmonyos-guides/hidumper.md)。

### 混合布局中懒加载失效场景

当父容器未设置明确的布局约束时，子容器会尝试计算并实例化所有列表项以完成自身的布局测量。在这种情况下，即使开发者使用了LazyForEach进行按需加载，系统仍会在瞬间创建数千个组件实例，导致懒加载机制完全失效。

场景：具备无限滚动能力的容器嵌套按需加载容器时，若未显式约束子容器的纵向布局空间，将使懒加载失效。

根因：父容器默认在主轴（垂直方向）提供无限的测绘空间，导致内部子容器无法界定视口边界。

结果：LazyForEach的按需实例化逻辑强依赖于视口裁剪，在无边界约束下，在单个布局帧内会瞬时实例化数据源中的数千个组件。导致懒加载机制瘫痪、严重的UI线程阻塞、内存瞬时溢出（OOM）以及首屏渲染耗时（TTI）的指数级增长。

解决方案：

给内部子容器设置明确的height()或使用百分比、layoutWeight(1)限制视口边界。

使用[LazyVGridLayout](../harmonyos-references/ts-container-lazyvgridlayout.md)作为[WaterFlow](../harmonyos-references/ts-container-waterflow.md)或[FlowItem](../harmonyos-references/ts-container-flowitem.md)的子组件，通过[columnsTemplate](../harmonyos-references/ts-container-lazyvgridlayout.md#columnstemplate)和[rowsGap](../harmonyos-references/ts-container-lazyvgridlayout.md#rowsgap)、[columnsGap](../harmonyos-references/ts-container-lazyvgridlayout.md#columnsgap)等属性，来实现复杂嵌套布局，避免懒加载失效。

### 键值相同导致渲染错乱

在LazyForEach的键值生成规则中，每个item对应着一个唯一且持久的键值，用于标识对应的组件。当不同的数据项有相同的键值时，框架可能找不到正确的数据项，导致子组件渲染错误。关于键值错误导致渲染错乱的案例，详情可以参考[首次渲染](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#首次渲染)中的示例。

### ListItem过于复杂导致丢帧

当使用LazyForEach时，如果子组件ListItem过于复杂，在子组件创建时，将产生大量的布局计算耗时，最终导致该帧丢帧。关键代码如下所示。

```typescript
@Entry
@Component
struct Index {
  private data: MyDataSource = new MyDataSource();

  aboutToAppear() {
    for (let i = 0; i <= 30; i++) {
      this.data.pushData(`Hello ${i}`)
    }
  }

  build() {
    List({ space: 3 }) {
      LazyForEach(this.data, (lazyForEachItem: string) => {
        ListItem() {
          Column() {
            ForEach(this.data.getAllData(), (forEachItem: string) => {
              ListItem() {
                Row() {
                  Text(lazyForEachItem + forEachItem).fontSize(50)
                    .onAppear(() => {
                      console.info("appear:" + lazyForEachItem)
                    })
                }.margin({ left: 10, right: 10 })
              }
            }, (item: string) => item)
          }
        }
      }, (item: string) => item)
    }.cachedCount(5)
  }
}
```

### Scroll嵌套List导致按需加载失效

当Scroll容器嵌套List组件加载长列表时，若不指定List的宽高尺寸，则默认加载全部ListItem，导致按需加载失效，甚至会导致应用卡顿、崩溃，详细案例可参考[Scroll嵌套List场景下，给定List组件宽高](../doccenter-capabilities/arkts-layout-optimization-guidance.md#scroll嵌套list场景下给定list组件宽高)。

### GridItem未设置高度导致按需加载失效

当使用Grid容器时，如果GridItem没有设置高度，会加载所有子组件，设置了GridItem的宽高，会加载Grid显示区域内的子组件。参考案例代码如下：

```typescript
@Entry
@Component
struct Index {
  private data: MyDataSource = new MyDataSource();
  private scroller: Scroller = new Scroller();

  aboutToAppear() {
    for (let i = 0; i <= 30; i++) {
      this.data.pushData(`Hello ${i}`)
    }
  }

  build() {
    Column() {
      Grid(this.scroller) {
        LazyForEach(this.data, (lazyForEachItem: string) => {
          GridItem() {
            Text(lazyForEachItem)
              .fontSize(50)
              .width('100%')
          }
          .onAppear(() => {
            console.info("appear:" + lazyForEachItem)
          })
        }, (item: string) => {
          return item;
        })
      }
      .columnsTemplate('1fr')
      .enableScrollInteraction(true)
      .width('100%')
      .height(800)
      .cachedCount(5)
    }
    .width('100%')
    .height(700)
  }
}
```

## 示例代码

* [布局优化指导](https://gitcode.com/harmonyos_samples/BestPracticeSnippets/tree/master/ArkUI/Lazy_Loading_Optimizes_Performance)
