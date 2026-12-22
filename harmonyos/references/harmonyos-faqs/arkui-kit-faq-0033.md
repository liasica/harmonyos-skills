---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0033
title: Web组件加载富文本及列表场景常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > Web组件加载富文本及列表场景常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:f0f34c5b2af0c40f25835f9d67e498704f52a26ad26923449aed7b1b1668be6e
---

**Q：HarmonyOS组件如何实现加载富文本HTML文本？**

**A：**有以下三种解决方案可以实现HarmonyOS加载HTML文本。

RichText是HarmonyOS中的富文本组件，能够解析并显示HTML格式文本。示例代码如下：

```ts
@Entry
@Component
struct Solution3Page {
  data: string = '<p style="color:black;font-size:50px;font-weight:800">穿越时空回到过去我也是一个人才了</p>' +
    '<p style="color:black;font-size:50px;">神作大赏</p>' +
    '<span style="color:blue;font-size:50px;">#我重生在国庆放假的前一天</span>' + '</p><p>' +
    '<a style="color:blue;font-size:40px;" href="https://developer.huawei.com/consumer/cn/discover/" >《苏梅梅的超市》</a>' +
    '</p><p>' + '<br/>';
  controller: RichEditorController = new RichEditorController();
  options: RichEditorOptions = { controller: this.controller };

  build() {
    Flex({
      direction: FlexDirection.Column, alignItems: ItemAlign.Start,
      justifyContent: FlexAlign.Start
    }) {
      RichText(this.data)
        .onStart(() => {
          console.info('RichText onStart');
        })
        .onComplete(() => {
          console.info('RichText onComplete');
        })
        .width('100%')
        .height(300)
        .backgroundColor(0XBDDB69)
    }
  }
}
```

RichEditor可通过属性字符串的fromHtml将HTML转为属性字符串，再将得到属性字符串通过fromStyledString方法转换为span信息，最终将span信息添加到RichEditor中。参考代码如下：

```ts
@Entry
@Component
struct Solution2Page {
  private controller: RichEditorController = new RichEditorController();
  @State StyledString: StyledString | undefined = undefined;
  message: string =
    '<span style="font-size: 16.00px;font-style: normal;font-weight: normal;color: #000000E5;">啦啦啦</span><span style="font-size: 16.00px;font-style: normal;font-weight: normal;color: #FF0000FF;">啦</span><span style="font-size: 16.00px;font-style: normal;font-weight: normal;color: #000000E5;">啦啦</span><span style="font-size: 16.00px;font-style: normal;font-weight: bolder;color: #000000E5;">啦</span><span style="font-size: 16.00px;font-style: normal;font-weight: normal;color: #000000E5;">啦啦啦啦啦啦啦啦啦啦</span>';

  aboutToAppear(): void {
    StyledString.fromHtml(this.message).then((StyledString: StyledString) => {
      this.StyledString = StyledString; // 将html转属性字符串
    });
  }

  build() {
    Column() {
      RichEditor({ controller: this.controller })
        .height('35%')
        .border({ width: 1, color: Color.Blue })
        .onReady(() => {
          let t = this.controller.fromStyledString(this.StyledString); // 将属性字符串
          t.forEach(item => { // 编辑span并添加
            this.controller.addTextSpan((item as RichEditorTextSpanResult).value,
              { style: (item as RichEditorTextSpanResult).textStyle });
          });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

Web组件可以通过loadData()接口实现加载HTML格式的文本数据。当开发者不需要加载整个页面，只需要显示一些页面片段时，可通过此功能来快速加载页面，当加载大量HTML文件时，需设置第四个参数baseUrl为"data"。示例代码如下：

```ts
import { webview } from '@kit.ArkWeb';
import call from '@ohos.telephony.call';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();
  msg: string =
    '<!DOCTYPE html>' + '<html><body><header></header>' +
      '<p style="font-size:60px">登录遇到问题？请联系官方客服</p><a href=\'tel:021-60314450\'>021-60314450</a><br>服务时间：工作日9:00-19:00</body></html>';

  build() {
    Column() {
      Web({ src: '', controller: this.controller })
        .onControllerAttached(() => {
          this.controller.loadData(
            encodeURIComponent(this.msg),
            'text/html',
            'UTF-8',
            '',
            ''
          );
        })
        .onOverrideUrlLoading((webResourceRequest: WebResourceRequest) => {
          console.log(webResourceRequest.getRequestUrl().slice(4));
          call.makeCall(webResourceRequest.getRequestUrl().slice(4), (err: BusinessError) => {
            console.log(`callback: err->${JSON.stringify(err)}}`);
          });
          return true;
        })
        .fileAccess(false)
        .geolocationAccess(false)
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/VQWT_8wtRmSrCD1i5dMPHQ/zh-cn_image_0000002797008634.png?HW-CC-KV=V1&HW-CC-Date=20261222T020826Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE841FF08008D97E6266184AF0CD09848EE72015E75CE56290CE9212FFDAD11B "单击放大")

以上介绍了HarmonyOS中主流富文本方案和可运行示例代码，可以总结出以下差异点，在实际使用过程中，可以根据适用场景来选择合适的方案实现加载富文本HTML。

| 方案 | 适用场景 | 优势 | 局限 |
| --- | --- | --- | --- |
| RichText | 简单一段HTML渲染 | 轻量、性能好 | 样式支持有限 |
| RichEditor | 可编辑富文本 | 支持插入图片、链接、样式 | 不适合纯展示，有输入法干扰 |
| Web 组件 | 完整HTML/CSS/JS支持 | 功能最全，兼容Web标准 | 重量级、性能开销大 |

**Q：在一个List组件中，循环加载Web组件来显示富文本数据。在富文本数据数量未知的情况下，直接使用单个WebviewController只显示最后一个item的页面数据，需要解决办法。**

**A：**可以通过以下两种方式处理：

方法一：由于每个Web组件需要对应一个WebviewController，可以考虑把List中每条item抽出来作为子组件，把Web组件放到这个子组件中，这样就能做到每个Web组件对应一个WebviewController了，然后就可以通过WebviewController单独加载每条富文本数据。

当需要在长列表中用Web组件显示富文本内容时，可以通过两种方法来实现：

```ts
import web_webview from '@ohos.web.webview';

// 子组件
@Component
export struct RichTextItem {
  private src: string = '';
  controller: web_webview.WebviewController = new web_webview.WebviewController();

  build() {
    Column() {
      Web({ src: '', controller: this.controller })
        .width('100%')
        .javaScriptAccess(true)
        .domStorageAccess(true)
        .geolocationAccess(false)
        .mixedMode(MixedMode.None)
        .fileAccess(true)
        .imageAccess(true)
        .cacheMode(CacheMode.None)
        .onlineImageAccess(true)
        .layoutMode(WebLayoutMode.FIT_CONTENT) // 使得web高度自适应
        .onControllerAttached(() => {
          this.controller.loadData(this.src, 'text/html', 'utf-8', ' ', ' ');
        })
        .onSslErrorEvent(event => {
          event.handler.handleConfirm();
        })
    }
  }
}

@Entry
@Component
struct ListWebViewSolutionOne {
  @State richTextList: Array<string> = [
    `
      <span style="font-size:12.5px;"><span style="color:#666666;line-height:1.5;"><span style="font-size:12.5px;"><span style="color:#666666;"></span></span></span><span style="color:#666666;line-height:1.5;">【超级0卡糖*·低负担·0咖啡】</span><br />
      <br />
      <span style="color:#0A59F7;line-height:1.5;">不含咖啡的友好小铁</span><br />
      <span style="color:#0A59F7;line-height:1.5;">陪伴午后的闲暇时光</span><br />
      <br />
      <span style="color:#999;line-height:1.5;">「超级0卡糖*」原创定制</span><br />
      <span style="color:#666666;line-height:1.5;">果味清爽沁甜</span><br />
      <br />
      <span style="color:#444;line-height:1.5;">感受青提风味在奶香和椰香中游走</span><br />
      <span style="color:#555;line-height:1.5;">轻盈地，过夏天</span><br />
      <br />
      <span style="color:#777;line-height:1.5;">*本品使用0卡青提风味饮料浓浆（含赤藓糖醇）</span><br />
      </span>
    `,
    `
    <div>
      <p>我是 P1</p>
      <span><font color="#0A59F7">我是span1</font></span>
      <span>我是span2</span>
      <p>我是 P2</p>
      <span><font color="#0A59F7">我是span3</font></span>
      <span>我是span4</span>
    </div>
    `,
    `
    <div><font color="gray">兑换说明</font><br>赠送15.0%；<br></div>
    <div><font color="#0A59F7">兑换说明</font><br><font color="blue">赠送30.0%；</font><br></div>
    <font color="gray">兑换说明</font><br><font color="blue">赠送60.0%；</font><br>
    <font color="#0A59F7">兑换说明</font><font color="blue">赠送125.0%；</font><br>
    `,
    `
    <span style=\"color:#999999;\">手机的实名人需与我的信息为</span> <span style=\"color:#0A59F7;\">同一人</span> <span style=\"color:#999999;\">，否则请更换账户或手机号码</span>
    `,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>全场商品打6折</font>哟~错过时间会<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    `<font color='#0A59F7'>宝宝</font><font color='#0A59F7'>不爱吃饭</font>别怕！有它轻松拿捏挑食<font color='#0A59F7'>宝宝</font>！我家<font color='#0A59F7'>宝宝</font>不知是随...#<font color='#0A59F7'>宝宝</font>营养补充#`,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>打6折</font>哟~错过时间<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    '<p>欢迎来到松山湖华为溪流背坡村</p><table><tbody><tr class="firstRow"><td width="204" valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0404.jpg?w=500" style="width:100%;"/></td><td width="204" ' +
      'valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0406.jpg?w=500" style="width:100%;"/></td></tr><tr><td width="204" valign="top"><br/></td><td width="204" valign="top"><br/></td></tr></tbody></table><p><br/></p>',
    '<p><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2017/headquarter-dr-center.jpg?w=1000"/></p>',
  ];
  controller: web_webview.WebviewController = new web_webview.WebviewController();

  build() {
    Column() {
      List({ space: 8 }) {
        ForEach(this.richTextList, (item: string) => {
          ListItem() {
            RichTextItem({ src: this.getHtmlText(item) })
          }
          .borderRadius(8)
          .backgroundColor(Color.White)
          .padding({
            top: 8,
            right: 12,
            bottom: 8,
            left: 12
          })
        }, (item: string) => item)
      }
      .scrollBar(BarState.Off)
    }
    .backgroundColor(Color.Gray)
    .padding(8)
  }

  // 使用完整的html片段加载
  getHtmlText(src: string) {
    let msg = `
      <!DOCTYPE html>
      <html>
      <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1.0,minimum-scale=1.0,user-scalable=no"/>
      </head>
      <body>
      ${src}
      </body>
      </html>`;
    return msg;
  }
}
```

方法二：除了单独创建一个子组件实现外，还可以通过在合适的时机加载富文本进行展示，可以做到用一个WebviewController控制多个Web组件展示富文本。

* 在Web的[onControllerAttached](../harmonyos-references/arkts-basic-components-web-events.md#oncontrollerattached10)事件中去进行WebviewController.loadData(...)加载动作，也可以展示富文本数据，单个controller会依次绑定到每个Web组件上然后加载富文本数据。
* 但这种方式和官方建议的"同一页面的多个Web组件，必须绑定不同的WebviewController"相悖，可能会导致其他功能有异常，建议仅在纯显示不涉及编辑的场景中使用。

  但这种方式和官方建议的“同一页面的多个Web组件，必须绑定不同的WebviewController”相悖，可能会导致其他功能有异常，建议仅在纯显示不涉及编辑的场景中使用。

  将长列表中的每个项作为一个子组件开发，在子组件中放置Web组件并绑定唯一的WebviewController，然后通过WebviewController去加载即可。优点是每个Web对应一个WebviewController，符合官方开发建议，可以通过controller控制单个Web的功能；缺点是当只需要显示富文本的场景时，多个WebviewController会占用内存。

  不开发子组件，在列表项Web组件的onControllerAttached事件去加载富文本内容。优点是单个WebviewController即可完成多个Web组件的富文本显示；缺点是单个WebviewController去绑定多个Web组件不符合官方开发建议，不能再利用WebviewController去控制Web的功能。

```ts
import web_webview from '@ohos.web.webview';

@Entry
@Component
struct ListWebViewSolutionTwo {
  @State richTextList: Array<string> = [
    `
      <span style="font-size:12.5px;"><span style="color:#666666;line-height:1.5;"><span style="font-size:12.5px;"><span style="color:#666666;"></span></span></span><span style="color:#666666;line-height:1.5;">【超级0卡糖*·低负担·0咖啡】</span><br />
      <br />
      <span style="color:#0A59F7;line-height:1.5;">不含咖啡的友好小铁</span><br />
      <span style="color:#0A59F7;line-height:1.5;">陪伴午后的闲暇时光</span><br />
      <br />
      <span style="color:#999;line-height:1.5;">「超级0卡糖*」原创定制</span><br />
      <span style="color:#666666;line-height:1.5;">果味清爽沁甜</span><br />
      <br />
      <span style="color:#444;line-height:1.5;">感受青提风味在奶香和椰香中游走</span><br />
      <span style="color:#555;line-height:1.5;">轻盈地，过夏天</span><br />
      <br />
      <span style="color:#777;line-height:1.5;">*本品使用0卡青提风味饮料浓浆（含赤藓糖醇）</span><br />
      </span>
    `,
    `
    <div>
      <p>我是 P1</p>
      <span><font color="#0A59F7">我是span1</font></span>
      <span>我是span2</span>
      <p>我是 P2</p>
      <span><font color="#0A59F7">我是span3</font></span>
      <span>我是span4</span>
    </div>
    `,
    `
    <div><font color="gray">兑换说明</font><br>赠送15.0%；<br></div>
    <div><font color="#0A59F7">兑换说明</font><br><font color="blue">赠送30.0%；</font><br></div>
    <font color="gray">兑换说明</font><br><font color="blue">赠送60.0%；</font><br>
    <font color="#0A59F7">兑换说明</font><font color="blue">赠送125.0%；</font><br>
    `,
    `
    <span style=\"color:#999999;\">手机的实名人需与我的信息为</span> <span style=\"color:#0A59F7;\">同一人</span> <span style=\"color:#999999;\">，否则请更换账户或手机号码</span>
    `,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>全场商品打6折</font>哟~错过时间会<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    `<font color='#0A59F7'>宝宝</font><font color='#0A59F7'>不爱吃饭</font>别怕！有它轻松拿捏挑食<font color='#0A59F7'>宝宝</font>！我家<font color='#0A59F7'>宝宝</font>不知是随...#<font color='#0A59F7'>宝宝</font>营养补充#`,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>打6折</font>哟~错过时间<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    '<p>欢迎来到松山湖华为溪流背坡村</p><table><tbody><tr class="firstRow"><td width="204" valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0404.jpg?w=500" style="width:100%;"/></td><td width="204" ' +
      'valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0406.jpg?w=500" style="width:100%;"/></td></tr><tr><td width="204" valign="top"><br/></td><td width="204" valign="top"><br/></td></tr></tbody></table><p><br/></p>',
    '<p><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2017/headquarter-dr-center.jpg?w=1000"/></p>',
  ];
  controller: web_webview.WebviewController = new web_webview.WebviewController();

  build() {
    Column() {
      List({ space: 8 }) {
        ForEach(this.richTextList, (item: string) => {
          ListItem() {
            Web({ src: '', controller: this.controller })
              .width('100%')
              .javaScriptAccess(true)
              .domStorageAccess(true)
              .mixedMode(MixedMode.None)
              .geolocationAccess(false)
              .fileAccess(true)
              .imageAccess(true)
              .cacheMode(CacheMode.None)
              .onlineImageAccess(true)
              .layoutMode(WebLayoutMode.FIT_CONTENT) // 使得web高度自适应
              .onControllerAttached(() => {
                this.controller.loadData(this.getHtmlText(item), 'text/html', 'utf-8', ' ', ' ');
              })
              .onSslErrorEvent(event => {
                event.handler.handleConfirm();
              })
          }
          .borderRadius(8)
          .backgroundColor(Color.White)
          .padding({
            top: 8,
            right: 12,
            bottom: 8,
            left: 12
          })
        }, (item: string) => item)
      }
      .scrollBar(BarState.Off)
    }
    .backgroundColor(Color.Gray)
    .padding(8)
  }

  // 使用完整的html片段加载
  getHtmlText(src: string) {
    let msg = `
      <!DOCTYPE html>
      <html>
      <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1.0,minimum-scale=1.0,user-scalable=no"/>
      </head>
      <body>
      ${src}
      </body>
      </html>`;
    return msg;
  }
}
```

```ts
import web_webview from '@ohos.web.webview';

@Entry
@Component
struct ListWebViewSolutionTwo {
  @State richTextList: Array<string> = [
    `
      <span style="font-size:12.5px;"><span style="color:#666666;line-height:1.5;"><span style="font-size:12.5px;"><span style="color:#666666;"></span></span></span><span style="color:#666666;line-height:1.5;">【超级0卡糖*·低负担·0咖啡】</span><br />
      <br />
      <span style="color:#0A59F7;line-height:1.5;">不含咖啡的友好小铁</span><br />
      <span style="color:#0A59F7;line-height:1.5;">陪伴午后的闲暇时光</span><br />
      <br />
      <span style="color:#999;line-height:1.5;">「超级0卡糖*」原创定制</span><br />
      <span style="color:#666666;line-height:1.5;">果味清爽沁甜</span><br />
      <br />
      <span style="color:#444;line-height:1.5;">感受青提风味在奶香和椰香中游走</span><br />
      <span style="color:#555;line-height:1.5;">轻盈地，过夏天</span><br />
      <br />
      <span style="color:#777;line-height:1.5;">*本品使用0卡青提风味饮料浓浆（含赤藓糖醇）</span><br />
      </span>
    `,
    `
    <div>
      <p>我是 P1</p>
      <span><font color="#0A59F7">我是span1</font></span>
      <span>我是span2</span>
      <p>我是 P2</p>
      <span><font color="#0A59F7">我是span3</font></span>
      <span>我是span4</span>
    </div>
    `,
    `
    <div><font color="gray">兑换说明</font><br>赠送15.0%；<br></div>
    <div><font color="#0A59F7">兑换说明</font><br><font color="blue">赠送30.0%；</font><br></div>
    <font color="gray">兑换说明</font><br><font color="blue">赠送60.0%；</font><br>
    <font color="#0A59F7">兑换说明</font><font color="blue">赠送125.0%；</font><br>
    `,
    `
    <span style=\"color:#999999;\">手机的实名人需与我的信息为</span> <span style=\"color:#0A59F7;\">同一人</span> <span style=\"color:#999999;\">，否则请更换账户或手机号码</span>
    `,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>全场商品打6折</font>哟~错过时间会<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    `<font color='#0A59F7'>宝宝</font><font color='#0A59F7'>不爱吃饭</font>别怕！有它轻松拿捏挑食<font color='#0A59F7'>宝宝</font>！我家<font color='#0A59F7'>宝宝</font>不知是随...#<font color='#0A59F7'>宝宝</font>营养补充#`,
    `
    <span style='text-align:center;'>您好, 现在会员促销期间<font color='#0A59F7'>打6折</font>哟~错过时间<font color='#0A59F7'>恢复原价</font>哈!</span>
    `,
    '<p>欢迎来到松山湖华为溪流背坡村</p><table><tbody><tr class="firstRow"><td width="204" valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0404.jpg?w=500" style="width:100%;"/></td><td width="204" ' +
      'valign="top"><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2019/xcun-0406.jpg?w=500" style="width:100%;"/></td></tr><tr><td width="204" valign="top"><br/></td><td width="204" valign="top"><br/></td></tr></tbody></table><p><br/></p>',
    '<p><img src="https://www-file.huawei.com/-/media/corporate/images/press%20center/facilities%20around%20the%20world/2017/headquarter-dr-center.jpg?w=1000"/></p>',
  ];
  controller: web_webview.WebviewController = new web_webview.WebviewController();

  build() {
    Column() {
      List({ space: 8 }) {
        ForEach(this.richTextList, (item: string) => {
          ListItem() {
            Web({ src: '', controller: this.controller })
              .width('100%')
              .javaScriptAccess(true)
              .domStorageAccess(true)
              .mixedMode(MixedMode.None)
              .geolocationAccess(false)
              .fileAccess(true)
              .imageAccess(true)
              .cacheMode(CacheMode.None)
              .onlineImageAccess(true)
              .layoutMode(WebLayoutMode.FIT_CONTENT) // 使得web高度自适应
              .onControllerAttached(() => {
                this.controller.loadData(this.getHtmlText(item), 'text/html', 'utf-8', ' ', ' ');
              })
              .onSslErrorEvent(event => {
                event.handler.handleConfirm();
              })
          }
          .borderRadius(8)
          .backgroundColor(Color.White)
          .padding({
            top: 8,
            right: 12,
            bottom: 8,
            left: 12
          })
        }, (item: string) => item)
      }
      .scrollBar(BarState.Off)
    }
    .backgroundColor(Color.Gray)
    .padding(8)
  }

  // 使用完整的html片段加载
  getHtmlText(src: string) {
    let msg = `
      <!DOCTYPE html>
      <html>
      <head>
          <meta charset="utf-8">
          <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1.0,minimum-scale=1.0,user-scalable=no"/>
      </head>
      <body>
      ${src}
      </body>
      </html>`;
    return msg;
  }
}
```
