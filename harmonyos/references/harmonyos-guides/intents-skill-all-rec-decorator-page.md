---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-decorator-page
title: 基于Page的装饰器方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 接入方案 > 任务执行类场景方案（装饰器接入方式） > 基于Page的装饰器方案
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:16+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:0b4140d00b76cb649a14fe5adb92500b6b2218b5f3860e88db0ebee43c479cc6
---

## 概述

开发者使用@InsightIntentPage装饰器进行基于Page的意图声明，可快速将已有的Navigation页面接入意图框架，实现功能页面的拉起。

## 约束说明

* 仅支持Navigation页面架构跳转。
* 该跳转不能有自定义上下文依赖，比如必须打开前置页面才能跳转，开发者需要进行验证，确认兜底策略。
* 跳转页面时，默认使用Navigation页面栈进行push，如果开发者需要实现其他跳转逻辑，则需要自行适配。

## 开发示例

以购买电影票的意图为例，详细说明如下：

1. 装饰器添加位置：基于Page的装饰器需要添加在Entry页面组件上，建议在目标页面中进行声明。

   ```typescript
   import { InsightIntentPage } from '@kit.AbilityKit';

   class PurchaseMovieTicketsParam {
     public cinema?: string = '';
     public film?: string = '';
     public time?: string = '';
   }

   @Builder
   export function purchaseMovieTicketsIntentPageBuilder(pageName: string, param: object) {
     PurchaseMovieTicketsIntentPage({ param: param });
   }

   @InsightIntentPage({
     intentName: 'PurchaseMovieTickets',
     domain: 'PurchaseTickets',
     intentVersion: '1.0.1',
     displayName: '购买电影票',
     llmDescription: '用于在线购买电影票，允许用户选择指定影院、电影和场次时间进行购票。在用户明确表达购票需求，且已提供所有必要信息（cinema, film, time）时使用。如果信息不全或者用户只是查询电影信息、放映时间或票价，不应调用此工具。',
     uiAbility: 'EntryAbility',
     pagePath: './ets/pages/MainPage',
     navDestinationName: 'PurchaseMovieTicketsIntentPage',
     parameters: {
       'type': 'object',
       'properties': {
         'cinema': {
           'type': 'string',
           'description': '目标影院名称，仅支持平台合作的影院'
         },
         'film': {
           'type': 'string',
           'description': '目标电影名称，需为当前上映或即将上映且在影院排片列表中的电影'
         },
         'time': {
           'type': 'string',
           'description': '放映时间，必须为未来的场次，且需为影院当天有效排片时间；时间格式应为\'YYYY-MM-DD HH:MM\'（例如\'2025-07-01 19:30\'）'
         }
       },
       'required': ['cinema', 'film', 'time']
     }
   })
   @Entry
   @Component
   struct PurchaseMovieTicketsIntentPage {
     param: PurchaseMovieTicketsParam = new PurchaseMovieTicketsParam();
     cinema: string = '';
     film: string = '';
     time: string = '';
     aboutToAppear(): void {
       this.cinema = this.param?.cinema ?? '';
       this.film = this.param?.film ?? '';
       this.time = this.param?.time ?? '';
     }
     build() {
       NavDestination(){
         Text(`${this.cinema} ${this.film} ${this.time}`)
           .fontSize(30)
           .fontWeight(FontWeight.Bolder)
       }
       .title('IntentPage')
       .width('100%')
     }
   }
   ```
2. 装饰器的字段说明以及示例：@InsightIntentPage字段以及具体说明如下。

   | 字段名称 | 类型 | 必选 | 说明 |
   | --- | --- | --- | --- |
   | intentName | string | 是 | 意图名称，最大长度：64。 |
   | domain | string | 是 | 意图所属的功能垂域。 |
   | intentVersion | string | 是 | 意图的版本号，用于兼容性管理。 |
   | displayName | string | 是 | 意图的展示名称，用于界面显示，最大长度：64。 |
   | llmDescription | string | 否 | 意图的描述，详细描述该意图可实现的能力，便于大模型理解并调用。 |
   | parameters | Record<string, object> | 否 | 意图参数定义，描述参数类型以及含义。 |
   | uiAbility | string | 否 | 页面依赖的UiAbility名，如果不传递默认使用EntryAbility。 |
   | pagePath | string | 是 | Navigation组件所在页面的路径，路径基于Module的根目录的相对路径。 |
   | navDestinationName | string | 否 | Navigation子页面名称，如果不填写，则跳转到pagePath指定的页面。 |

   为便于大模型理解和调用，相关参数定义需要遵照[自定义意图相关信息定义规范](intents-skill-all-rec-specification.md)。
3. 装饰器的添加方式：装饰器可以直接手动添加，同时也支持一键生成装饰器，建议使用后者，此方式需要安装相应插件，详细步骤如下。

   1. 打开CodeGenie插件：在DevEco Studio右侧边栏点击CodeGenie或输入快捷键Alt/Option+U，可以进入DevEco CodeGenie。若使用非最新版本的DevEco Studio，可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-codegenie)获取并使用相关功能，具体请参考[插件获取及安装](ide-codegenie.md#section18337533718)。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/7DsZScQ6S1yP68Dl1RKYYA/zh-cn_image_0000002843779213.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DD0B9144975C5D8D0453BE7039684EE5588F27C98755446F3D9BB3FA773390)
   2. 框选想要接入意图框架功能的代码。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/YsVCzGX9TlKSLJYteXG6LQ/zh-cn_image_0000002815739422.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8CED1931E0ED25E47597D6DD894EC3EBDB714B0235E645BD7B63E2FFC44E426)
   3. 在选中的代码块上右键CodeGenie > Insight Intent，选择适合的装饰器。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/V7EZkhjEQPulLzgfqWMQMA/zh-cn_image_0000002815579452.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D0288018EED082F65902774119B73CABF6601B4CDEA9CACAC67DFB4785CE55)
   4. 在DevEco CodeGenie对话框中对意图定义，功能，参数等进行描述。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/9FmglGCnRzeUB5nEdy__gQ/zh-cn_image_0000002843859195.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D0FA01C5071744F93C3598E15946A7E050996B8139B11698762B56FA41032D)
   5. 回车或者点击发送按钮，即可生成对应的装饰器内容。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/7cYqqmk6SLWshcbsQZGDNw/zh-cn_image_0000002843779215.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=281C69BDB3880E3466CB0779D55E92A88DA0C4D96BB1D57A91F56B26715EB231)
   6. 将光标放置于要插入装饰器的位置，点击插入图标，即可在对应位置插入装饰器。

      插入前：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/-s9LvrsaSFqmn4MqM45F4g/zh-cn_image_0000002815739424.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABFF738C98BEDA14298C121F5BA8EEC6C4B9BC0D23676E64C71CFBB68AB8C04E)

      插入后：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/aUlhMAaPTZyJtlrBa6M7fw/zh-cn_image_0000002815579454.png?HW-CC-KV=V1&HW-CC-Date=20261226T232916Z&HW-CC-Expire=31536000000&HW-CC-Sign=299F23400E0CA5F5CD8FE59594FDDD8074A197A88BFBF10628B987F3629C8470)
