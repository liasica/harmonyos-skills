---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-navigation-split-mode
title: Navigation分栏开发
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 设置组件导航和页面路由 > 组件导航(Navigation) (推荐) > Navigation分栏开发
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:45+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:125006bb075cb187fe00ef6383769ca48e0876c4069972954ca0ffbc7954b8ef
---

[Navigation](../harmonyos-references/ts-basic-components-navigation.md)作为一个容器组件，提供了两种布局样式：单栏布局、分栏布局。分栏布局一般适用于宽屏设备，在分栏布局下，导航栏（navBar）会固定显示， 子页面（NavDestination）通过导航控制器（NavPathStack）切换显示， 在导航栏和子页面之间有一条分割线， 可以通过分割线拖拽控制左右显示的比例。架构图详见[Navigation基础架构介绍](arkts-navigation-architecture.md)。

## 分栏相关接口介绍

### mode

[mode](../harmonyos-references/ts-basic-components-navigation.md#mode9)属性用于控制Navigation的显示模式，有四种模式：单栏，分栏，自适应，根据高宽比自适应。

**图1** 单栏（NavigationMode.Stack）效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/KxJmr5KLQ8G8_JusaJUXBA/zh-cn_image_0000002815577456.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0257D38F6223624B0736FA0C34E4BC9C59114192570AB6A20C36EE56F6F1B0)

**图2** 分栏（NavigationMode.Split）效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/bNMKEhbyTkqDMiiHfYEc_Q/zh-cn_image_0000002843857199.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E9CB9786A05765AEF5DBC1537938C230C5EEF48B46185365309682D63FBB9E7)

**图3** 自适应（NavigationMode.Auto）效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/4QW0DgUWTUGbB6ZjsNUD4A/zh-cn_image_0000002843777217.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A9F2318D25F32BAC7E455A70FA566B52CA9A7DEFA205927BD2310CE302316F2)

**图4** 根据高宽比自适应（NavigationMode.AUTO\_WITH\_ASPECT\_RATIO）效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/93CEG6LnROqPUTRodmN2UA/zh-cn_image_0000002815737428.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=789ADE42D706548B7F25293E5AF48DD233002E9573BFD488B42F6532E9573DD2)

### navBarPosition

[navBarPosition](../harmonyos-references/ts-basic-components-navigation.md#navbarposition9)用于控制导航栏显示的位置，用navBarPosition控制导航栏显示位置时，会被系统语言所影响。比如，在以汉语、英语为代表的LTR语言体系下，NavBarPosition.Start指代的是导航栏出现在左侧，而在以阿拉伯语为代表的RTL语言体系下，NavBarPosition.Start则指代导航栏出现在右侧。类似的效果也出现在NavBarPosition.End上。

**NavBarPosition.Start**

**图5** 系统语言为LTR时NavBarPosition.Start效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/JAI2ibznQ3SyO0Jo0DpKMw/zh-cn_image_0000002815577458.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=051F90D54AC47EC75D5F331EDC10B622BD8D59544B3B665D1F2A9B44AAD19515)

**图6** 系统语言为RTL时NavBarPosition.Start效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/c8B5VcoVRd-hoUU2DOgXxw/zh-cn_image_0000002843857201.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4DB46181EE490606F6534DB50453BC8BBBB34078FB375C87A096291E28A642B)

**NavBarPosition.End**

**图7** 系统语言为LTR时NavBarPosition.End效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/IelZ-3RXTXm6rp8vb6VpBw/zh-cn_image_0000002843777219.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=A76B09215EBFEC93598D7F1ED2419B7B8354E724A890931E57BDA1721B4E48CF)

**图8** 系统语言为RTL时NavBarPosition.End效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/w_31VAsLTrSlJ4v8MZUcQw/zh-cn_image_0000002815737430.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C8624D00D17F96D5EFF13C62E3EA51C4F67E33CF9F2A63EE54FAE043A0674C2)

### enableDragBar

[enableDragBar](../harmonyos-references/ts-basic-components-navigation.md#enabledragbar14)用于控制是否显示分栏的拖动按钮。

**图9** enableDragBar为false效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/GuDcaCpiSSaQtpJJF8P58A/zh-cn_image_0000002815577460.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=62EC78A4AB4CDF7C9F974F5BEF595FB18DC4B07212D441A1AEE2B0D38CC6453C)

**图10** enableDragBar为true

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/5QB_w-6qQzGjLTkUTQhW-g/zh-cn_image_0000002843857203.png?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABCC5288FBB07E2E095E126424BEFA56CA5B68FF73D4CF7A49781022D9B42BA7)

### navBarWidth

[navBarWidth](../harmonyos-references/ts-basic-components-navigation.md#navbarwidth9)用于控制导航栏的宽度。

### navBarWidthRange

[navBarWidthRange](../harmonyos-references/ts-basic-components-navigation.md#navbarwidthrange10)用于设置导航栏宽度可调整的范围。

### minContentWidth

[minContentWidth](../harmonyos-references/ts-basic-components-navigation.md#mincontentwidth10)用于控制分栏子页的最小宽度；分栏模式导航栏和子页中间会有一个分割线，在可调范围内，用户可以通过拖动分割线来调整导航栏和子页的显示大小。

### hideNavBar

[hideNavBar](../harmonyos-references/ts-basic-components-navigation.md#hidenavbar9)用于控制导航栏的显示状态，默认值为false。如果同时将mode配置为NavigationMode.Split且hideNavBar设置为true，则实际效果会显示为单栏。

### enableModeChangeAnimation

[enableModeChangeAnimation](../harmonyos-references/ts-basic-components-navigation.md#enablemodechangeanimation15)用于控制是否开启单双栏切换的动画，默认开启。

### splitPlaceholder

[splitPlaceholder](../harmonyos-references/ts-basic-components-navigation.md#splitplaceholder20)用于设置分栏模式下内容区的默认占位页。分栏模式在默认情况下，栈中没有页面时内容区展示空白，可使用此接口设置此区域的UI布局。

需要注意的是，占位页仅作为UI展示页，仅分栏模式空栈的情况下才展示，不受路由栈管理也不可获焦和响应事件。

## 分栏开发示例

以开发一个新闻app的demo来演示如何使用Navigation分栏相关接口。

1. 新闻主页内容会放到左侧NavBar中，其中内容是一个新闻列表，用户点击每一条新闻标题时，右边会push一个详情页，用来展示新闻的信息。
2. 给左侧NavBar设置一个宽度范围，右侧子页区域也设置一个最小宽度。

配置的路由表：

```json
{
  "routerMap": [
    {
      "name": "NewsDetail",
      "pageSourceFile": "src/main/ets/pages/navigation/splitmode/NewsDetail.ets",
      "buildFunction": "NewsDetailPageBuilder",
      "data": {
        "description": "this is NewsDetail"
      }
    }
  ]
}
```

子页代码：

```typescript
// 自定义的参数类型，用于在push页面时给子页传递参数
export class NewsItem {
  public title: string;
  public overview: string;
  public content: string;

  constructor(title: string, overview: string, content: string) {
    this.title = title;
    this.overview = overview;
    this.content = content;
  }
}

@Builder
export function NewsDetailPageBuilder() {
  NewsDetail()
}

@Component
struct NewsDetail {
  @State title: string = '';
  @State content: string = '';

  build() {
    NavDestination() {
      Column() {
        Text(this.content)
      }
    }
    .title(this.title)
    .backgroundColor('#fff6e3c8')
    .onReady((ctx: NavDestinationContext) => {
      // 在onReady生命周期拿到传来的页面参数
      let param = ctx.pathInfo.param as NewsItem;
      this.title = param?.title;
      this.content = param?.content;
    })
  }
}
```

主页代码：

```typescript
import { NewsItem } from './NewsDetail'

@Component
struct NewsHome {
  private newsItemArray: Array<NewsItem> = [];
  private stack: NavPathStack | undefined = undefined;

  aboutToAppear(): void {
    // 这里省略了从网络获取新闻信息的过程
    for (let i = 0; i < 50; i++) {
      this.newsItemArray.push(new NewsItem(`新闻标题${i + 1}`, `新闻概述${i + 1}`, `新闻详情${i + 1}`))
    }
    let info = this.queryNavigationInfo();
    this.stack = info?.pathStack;
  }

  build() {
    List() {
      ForEach(this.newsItemArray, (item: NewsItem, index: number) => {
        ListItem() {
          Column() {
            Text(`${item.title}`).margin(15).fontSize(25).fontColor(Color.Black)
            Text(`${item.overview}`).fontSize(13).fontColor(Color.Gray)
          }.margin({bottom: 15}).backgroundColor('#eeeeee').width('100%')
          .borderRadius(15).height(120).onClick(() => {
            // 用户点击某一个新闻标签时，就在右侧子页区域push一个NavDestination页面，用来展示新闻详情
            this.stack?.pushPath({name: 'NewsDetail', param: item})
          })
        }.width('100%')
      }, (item: NewsItem, index: number) => {
        return item.title;
      })
    }.width('100%').height('100%').padding(15)
  }
}

@Entry
@Component
struct Index {
  private stack: NavPathStack = new NavPathStack();
  @State navWidth: number = 100;

  build() {
    RelativeContainer() {
      Navigation(this.stack) {
        NewsHome().width('100%').height('100%')
      }
      .mode(NavigationMode.Split)
      .enableDragBar(true)
      .hideNavBar(false)
      .navBarWidthRange([100, 700]) // 指定NavBar区域的宽度范围
      .minContentWidth(100) // 指定子页区域的最小宽度
      .hideTitleBar(true)
      .hideToolBar(true)
      .height('100%')
      .width(`${this.navWidth}%`)
      .alignRules({
        top: { anchor: '__container__', align: VerticalAlign.Top },
        left: { anchor: '__container__', align: HorizontalAlign.Start }
      })
    }
  }
}
```

**图11** 运行效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/LZ0YZwcYRzyz0yQU-Y_H8Q/zh-cn_image_0000002843777221.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232744Z&HW-CC-Expire=31536000000&HW-CC-Sign=C711FB33E69EA3FE14BADE9C25A1A8E87A1199BA9349124BD25BA19C8F80AC71)
