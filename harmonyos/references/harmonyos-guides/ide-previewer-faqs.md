---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-faqs
title: 界面预览常见问题
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > 界面预览常见问题
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:17+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f31048648a2683550f3a4702df063dcaf7512cace317d8c464eb77d42238551f
---

## 预览告警“@Consume/@Link decorated property <propertyName> not initialized”

**问题现象**

启动预览后，预览窗口出现如下白屏，并在上方出现“Preview failed. View details in the PreviewerLog window.”的错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/T8XdlpF8RVOzoFT4_wEsww/zh-cn_image_0000002792863762.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C99094B51C1B9E6A4238F81AD80F71B3755D09967B34D42EA87EBAB03B2FB2 "单击放大")

此时下方PreviewerLog窗口出现如下告警信息“@Consume/@Link decorated property *<propertyName>* not initialized.”

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/dEnuVrZYR1unvBFuyiLffA/zh-cn_image_0000002793023722.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF4313DDDE50CF9DF51E7ACF3B92FBDCC4C37C73AEB366C6AE9C231624C2611)

**可能原因**

如果预览页面/组件内含有@Consume或@Link装饰的成员，预览时可能会出现白屏。

**解决措施**

不要直接预览含有@Consume或@Link装饰成员的子组件，建议通过预览父组件的形式来查看子组件的预览效果。

示例代码：

```ts
// 建议通过在ParentComp上添加@Preview，预览ParentComp来查看ChildComp的预览效果
@Preview // 组件预览
@Component
struct ParentComp {
  // @Provide装饰的变量reviewVotes由入口组件ParentComp提供其后代组件
  @Provide reviewVotes: number = 10;

  build() {
    Column() {
      Button(`reviewVotes(${this.reviewVotes}), give +1`)
        .onClick(() => this.reviewVotes += 1)
      ChildComp()
    }
  }
}

// @Preview不建议直接预览ChildComp
@Component
struct ChildComp {
  // @Consume装饰的变量通过相同的属性名绑定其祖先组件ParentComp内的@Provide装饰的变量
  @Consume reviewVotes: number;
  build() {
    Column() {
      Text(`reviewVotes(${this.reviewVotes})`)
      Button(`reviewVotes(${this.reviewVotes}), give +1`)
        .onClick(() => this.reviewVotes += 1)
    }
    .width('50%')
  }
}
```

## 预览告警“There are properties not initialized”

**问题现象**

启动预览后，预览窗口出现如下白屏，并在上方出现“Preview failed. View details in the PreviewerLog window.”的错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/y6PZqAjyQWmWh10cq70APg/zh-cn_image_0000002821823671.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D223C970870DE5279971C64BC83FE9EA96148C3BF5EBF99666D88386A3E1BBC "单击放大")

此时下方PreviewerLog窗口出现如下告警信息“There are properties not initialized.”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/V-bY-wpJQ8WnA1fYRD10tg/zh-cn_image_0000002821743665.png?HW-CC-KV=V1&HW-CC-Date=20261209T043917Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAAD0CB51A8635D3F4F67F232A50A4F25634A88F4678E2BA5EDFA458676B13E9)**可能原因**

预览页面/组件含有未初始化成功的成员变量，调用这些成员变量的属性/方法时会报错，预览白屏。可能导致该问题的典型原因有：

* 场景一：使用了AppStorage等方式设置的全局变量。
* 场景二：使用了router.getParams()获取路由参数。

**解决措施**

请使用[自定义Mock](ide-previewer-mock.md)。

* 场景一：使用了AppStorage等方式设置的全局变量，修改后的示例代码如下：

  ```ts
  import { MockSetup } from '@ohos/hamock';

  export default class Fruit{
    public name: string;

    getName(): string{
      return this.name;
    }

    constructor(name: string) {
      this.name = name;
    }

  }
  @Entry
  @Component
  struct GlobalData {
    @State fruit:Fruit = AppStorage.get("fruit") as Fruit;

    @MockSetup
    mock(){
      this.fruit = new Fruit("apple");
    }

    build() {
      Row() {
        Column() {
          Text(this.fruit.name)
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
        .width('100%')
      }
      .height('100%')
    }
  }
  ```
* 场景二：使用了路由参数，修改后的示例代码如下：

  ```ts
  import { MockSetup } from '@ohos/hamock';
  import { router } from '@kit.ArkUI';

  @Entry
  @Component
  struct Page {
    @State params: object = router.getParams();

    @MockSetup
    mock(){
      this.params = [];
      this.params["path"] = "path";
    }

    build() {
      Row() {
        Column() {
          Text(this.params['path'])
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
        .width('100%')
      }
      .height('100%')
    }
  }
  ```
