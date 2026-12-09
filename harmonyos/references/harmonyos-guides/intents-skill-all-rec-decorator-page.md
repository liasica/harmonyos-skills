---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-skill-all-rec-decorator-page
title: 基于Page的装饰器方案
breadcrumb: 指南 > AI > Intents Kit（意图框架服务） > 技能调用方案 > 接入方案 > 任务执行类场景方案（装饰器接入方式） > 基于Page的装饰器方案
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:00+08:00
doc_updated_at: 2026-11-18
content_hash: sha256:432e5d118ededcb512f2f2511bde96382ce09feaaa59c72a50e83a2bf5c513f7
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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/lVQZfKIUT2WklvZvg2CFGQ/zh-cn_image_0000002801148584.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=B14E5D913D59D56ECA2420708DE7BD527EDD7C3E10FAFF9BF8828FA911DEEDC1)
   2. 框选想要接入意图框架功能的代码。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-Q3qL3yESae7MOsB3YqE_w/zh-cn_image_0000002829708439.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D243E2F06498BF6A8433CB8A75E1675EA6DA600768B4F31AF09DCAE340A97BE)
   3. 在选中的代码块上右键CodeGenie > Insight Intent，选择适合的装饰器。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/CKSm2h0_ScmaGWkCSxKfcw/zh-cn_image_0000002829748383.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0AEB108FF11900556D53BE546AB2B70E4FCF7E048BC5C2FC47CF528EA4D7D45)
   4. 在DevEco CodeGenie对话框中对意图定义，功能，参数等进行描述。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/nA2o4sIdS9WhsHIi-4cLrg/zh-cn_image_0000002801308528.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=16FD29D8008A22BA07127A839CC741D6CB964B99CA9A744ABAFE23E78715D44C)
   5. 回车或者点击发送按钮，即可生成对应的装饰器内容。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/dfZVlsTXR7GYLcUJVYCAug/zh-cn_image_0000002801148586.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC9B0D435AC05CF57993E0E64D9AC55962B9EBE9E91200B758DB7ED84A38C236)
   6. 将光标放置于要插入装饰器的位置，点击插入图标，即可在对应位置插入装饰器。

      插入前：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Y5LXjluzSsq_rY6372y8DA/zh-cn_image_0000002829708441.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DB8445448D263AFB591755D89C44DAE3B7BA7A9B27F4A6FBBCE45E187652410)

      插入后：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/tfSyxBUYSRaWMrKzKzu4_A/zh-cn_image_0000002829748385.png?HW-CC-KV=V1&HW-CC-Date=20261209T043900Z&HW-CC-Expire=31536000000&HW-CC-Sign=21E7FA8DA0FB4A3D2C1353A8308DEA12D00E39C961DB5363B61323909C370557)
