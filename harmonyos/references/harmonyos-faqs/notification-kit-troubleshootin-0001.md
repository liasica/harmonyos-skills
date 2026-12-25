---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/notification-kit-troubleshootin-0001
title: 应用通知点击跳转异常
breadcrumb: FAQ > 应用服务开发 > 用户通知服务（Notification Kit） > 故障排查 > 应用通知点击跳转异常
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:17+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:6ebf03f935159ece5194f56c22b1cec8ac5b10d4faf14e2f2cc06c6638e27e33
---

## 问题现象

当用户点击应用推送的通知时，目标页面未能成功跳转，具体表现为：

1. 无响应：点击通知后屏幕无任何反馈。
2. 跳转异常：虽然页面跳转，但跳转到非预期的位置（如跳转首页而非目标详情页）。

## 背景知识

应用通知点击跳转有两条实现路径：

1. 本地通知（Notification）：应用在本地构造NotificationRequest对象发布通知时，将由Ability Kit申请的WantAgent封装至通知消息中，为通知添加行为意图，用户点击通知后由系统根据WantAgent拉起目标Ability。
2. 云侧推送通知（Push）：应用服务端调用Push Kit服务端的REST API推送通知，云侧推送的通知中，clickAction携带跳转意图，用户点击通知后由系统将clickAction与module.json5中skills标签配置进行匹配，拉起目标Ability。

了解上述实现路径与原理，可为后续的问题定位和修改建议提供铺垫。

## 问题定位

1. 查看对应通知的实现原理，可结合消息内容和通知触发方式初步判断是本地通知还是云侧推送通知。
2. 由Notification实现的通知，可根据有无[notificationManager.publish](../harmonyos-references/js-apis-notificationmanager.md#notificationmanagerpublish)（发布通知）来确定。再检查构造的[NotificationRequest](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)对象是否有[Ability Kit（程序框架服务）](../harmonyos-guides/abilitykit-overview.md)申请的[WantAgent](../harmonyos-references/js-apis-app-ability-wantagent.md)封装至通知消息中，为通知添加行为意图。同时检查WantAgent创建的[WantAgentInfo](../harmonyos-references/js-apis-inner-wantagent-wantagentinfo.md)信息是否正确。
3. 由云侧Push实现的通知，可根据有无[获取Push Token](../harmonyos-guides/push-get-token.md)的行为（[pushService.getToken](../doccenter-references/api/push-pushservice.md#pushservicegettoken)）来确定。再检查项目模块级别下的src/main/module.json5中的[skills标签](../harmonyos-guides/module-configuration-file.md#skills标签)配置是否正确，也可以查看是否有应用服务端调用Push Kit服务端的REST API推送的Request Body日志打印（关键词“payload”），并检查其中clickAction信息。

## 分析结论

* 场景一

  应用通知是通过[Notification Kit（用户通知服务）](../harmonyos-guides/notification-kit.md)实现的，由于未配置WantAgent或创建WantAgentInfo信息不正确导致跳转异常。若接收侧仅在单一生命周期回调中解析Want，未同时覆盖冷启动和热启动两条路径，也会出现点击通知仅拉起应用而未跳转页面的现象。
* 场景二

  应用通知是通过[Push Kit（推送服务）](../harmonyos-guides/push-kit-guide.md)实现的，由于云侧推送的消息中[clickAction](../doccenter-references/api/push-scenariozed-api-request-param.md#clickaction)中携带data字段和actionType字段设置不正确或在module.json5中的[skills标签](../harmonyos-guides/module-configuration-file.md#skills标签)配置不正确导致跳转异常。

## 修改建议

* 场景一

  Notification本地消息实现点击跳转，详情请参考[开发步骤](../harmonyos-guides/notification-with-wantagent.md#开发步骤)。

  1. 创建[WantAgentInfo](../harmonyos-references/js-apis-inner-wantagent-wantagentinfo.md)信息。
     + 创建拉起[UIAbility](../harmonyos-guides/uiability.md)的WantAgent的WantAgentInfo信息。
     + 创建发布[公共事件](../harmonyos-guides/common-event-overview.md)的WantAgent的WantAgentInfo信息。
  2. 调用[getWantAgent()](../harmonyos-references/js-apis-app-ability-wantagent.md#wantagentgetwantagent)方法进行创建WantAgent。
  3. 构造[NotificationRequest](../harmonyos-references/js-apis-inner-notification-notificationrequest.md)对象，并发布WantAgent通知。

  若需按通知类型路由到对应页面，发送侧通过[WantAgent](../harmonyos-references/js-apis-app-ability-wantagent.md)把目标页面标识和业务参数封装进通知。接收侧在[UIAbility](../harmonyos-guides/uiability.md)的[onCreate()](../harmonyos-references/js-apis-app-ability-uiability.md#oncreate)（冷启动）和[onNewWant()](../harmonyos-references/js-apis-app-ability-uiability.md#onnewwant)（热启动）两个回调中统一解析[Want](../harmonyos-guides/want-overview.md)，查询统一路由表按通知类型映射目标页面，再通过[UIContext](../harmonyos-references/arkts-apis-uicontext.md)执行页面跳转。冷启动和热启动是两条不同的路径，接收代码必须两处都写，只写一处就会出现“点击通知只是拉起了应用、没有跳转页面”的问题。建议把路由决策收敛到一张统一的路由表中，通知里只携带类型标识和参数，后续新增通知类型只需在路由表中加一行，不用改动通知发送逻辑。以下代码基于API Version 12及以上版本，适用于Stage模型。

  1. 第一步，定义统一路由表和路由器，建议放在单独文件中便于维护：

     ```ts
     // common/NotificationRouter.ets
     import { Want } from '@kit.AbilityKit';

     // 通知携带参数的模型，字段与发送侧保持一致
     export interface NotifyRouteInfo {
       targetPage: string; // 通知类型对应的目标页面标识
       bizId: string; // 业务参数，如订单号、消息ID等
     }

     // 统一路由表：通知类型->页面路径
     // 使用Navigation时可将路径替换为NavDestination的路由名
     export const ROUTE_TABLE: Record<string, string> = {
       'order': 'pages/OrderDetail', // 订单通知->订单详情页
       'message': 'pages/ChatDetail', // 私信通知->会话页
       'activity': 'pages/ActivityPage', // 活动通知->活动页
       'default': 'pages/Index' // 兜底页面，防止类型缺失时跳转失败
     };

     export function resolveRoute(want: Want): NotifyRouteInfo {
       // want.parameters类型为Record<string, Object>，取值需做类型收窄
       const params = want.parameters ?? {};
       const targetPage = typeof params.targetPage === 'string' ? params.targetPage : 'default';
       const bizId = typeof params.bizId === 'string' ? params.bizId : '';
       return { targetPage: targetPage, bizId: bizId };
     }
     ```
  2. 第二步，发送侧按通知类型构造WantAgent并发布通知：

     ```ts
     // pages/Index.ets
     import { notificationManager } from '@kit.NotificationKit';
     import { wantAgent, WantAgent } from '@kit.AbilityKit';
     import { BusinessError } from '@kit.BasicServicesKit';
     import { hilog } from '@kit.PerformanceAnalysisKit';

     const DOMAIN: number = 0x0000;
     const TAG: string = 'NotifyDemo';

     @Entry
     @Component
     struct Index {
       // 按通知类型发布通知，路由信息全部通过parameters传递
       publishNotify(notifyType: string, bizId: string): void {
         let wantAgentObj: WantAgent;
         const wantAgentInfo: wantAgent.WantAgentInfo = {
           wants: [
             {
               deviceId: '',
               bundleName: 'com.example.myapplication', // 替换为自己应用的包名
               abilityName: 'EntryAbility',
               parameters: {
                 targetPage: notifyType, // 通知类型标识，接收侧据此路由
                 bizId: bizId // 业务参数
               }
             }
           ],
           actionType: wantAgent.OperationType.START_ABILITY,
           requestCode: 0,
           wantAgentFlags: [wantAgent.WantAgentFlags.CONSTANT_FLAG]
         };
         wantAgent.getWantAgent(wantAgentInfo).then((data: WantAgent) => {
           wantAgentObj = data;
           const request: notificationManager.NotificationRequest = {
             id: 1,
             content: {
               notificationContentType: notificationManager.ContentType.NOTIFICATION_CONTENT_BASIC_TEXT,
               normal: { title: '您有一条新消息', text: '点击查看详情' }
             },
             wantAgent: wantAgentObj // 点击通知时触发该WantAgent
           };
           notificationManager.publish(request).catch((err: BusinessError) => {
             hilog.error(DOMAIN, TAG, `publish failed, code: ${err.code}`);
           });
         });
       }

       build() {
         Column({ space: 12 }) {
           Button('发送订单通知').onClick(() => this.publishNotify('order', '10001'))
           Button('发送私信通知').onClick(() => this.publishNotify('message', '20001'))
         }
         .justifyContent(FlexAlign.Center)
         .width('100%')
         .height('100%')
       }
     }
     ```
  3. 第三步，接收侧在EntryAbility中同时处理冷启动和热启动两条路径：

     ```ts
     // entryability/EntryAbility.ets
     import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
     import { window } from '@kit.ArkUI';
     import { ROUTE_TABLE, resolveRoute, NotifyRouteInfo } from '../common/NotificationRouter';

     export default class EntryAbility extends UIAbility {
       private pendingRoute: NotifyRouteInfo | null = null;

       // 路径一：冷启动，应用未运行时点击通知走这里
       onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
         if (want.parameters && want.parameters.targetPage !== undefined) {
           this.pendingRoute = resolveRoute(want);
         }
       }

       // 路径二：热启动，应用在后台时点击通知走这里
       onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
         this.applyRoute(resolveRoute(want));
       }

       onWindowStageCreate(windowStage: window.WindowStage): void {
         windowStage.loadContent('pages/Index', () => {
           // 冷启动场景：页面加载完成后再消费路由，避免页面栈尚未就绪
           if (this.pendingRoute !== null) {
             this.applyRoute(this.pendingRoute);
             this.pendingRoute = null;
           }
         });
       }

       // 统一执行跳转：查路由表，找不到则落到default页
       private applyRoute(info: NotifyRouteInfo): void {
         const url: string = ROUTE_TABLE[info.targetPage] ?? ROUTE_TABLE['default'];
         const mainWindow = this.context.windowStage?.getMainWindowSync();
         const uiContext = mainWindow?.getUIContext();
         uiContext?.getRouter().pushUrl({ url: url, params: { bizId: info.bizId } as Record<string, string> });
       }
     }
     ```
  4. 第四步，目标页面通过路由参数接收业务数据：

     ```ts
     // pages/OrderDetail.ets
     @Entry
     @Component
     struct OrderDetail {
       @State bizId: string = '';

       aboutToAppear(): void {
         const params = this.getUIContext().getRouter().getParams() as Record<string, string>;
         this.bizId = params?.bizId ?? '';
       }

       build() {
         Column() {
           Text(`订单详情页，订单号：${this.bizId}`).fontSize(20)
         }
         .justifyContent(FlexAlign.Center)
         .width('100%')
         .height('100%')
       }
     }
     ```

  示例中使用的是router跳转，更推荐使用[Navigation](../harmonyos-guides/arkts-navigation-introduction.md)组件导航。如果项目采用Navigation，可将路由表中的值改为[NavPathStack](../harmonyos-guides/arkts-navigation-architecture.md#navpathstack导航控制器)的路由名，在applyRoute中通过页面持有的NavPathStack调用pushPathByName完成跳转，冷启动场景可借助[AppStorage](../harmonyos-guides/arkts-appstorage.md)或单例把路由信息传递给首页的Navigation再统一分发。

  实现过程中遵守以下约束：

  1. WantAgent中只能填自己应用的bundleName和abilityName，填其他应用会失败。
  2. want.parameters的取值类型是Object，使用前必须做字符串收窄判断，直接当string使用会出错。
  3. 热启动时如果UIAbility的启动模式是singleton（默认），点击通知会复用已有实例并触发onNewWant；如果配置为multiton，则会新建实例走onCreate，路由逻辑要与launchType配置匹配。
  4. 建议始终保留default兜底路由，避免通知携带的页面标识失效时用户点击无响应。
* 场景二

  Push推送消息实现点击跳转，以进入应用内页并传递数据为例，详情请参考[点击消息进入应用内页](../doccenter-capabilities/push-send-alert.md#点击消息进入应用内页)。

  1. 在项目模块级别下的**src/main/module.json5**中设置待跳转Ability的[skills标签](../harmonyos-guides/module-configuration-file.md#skills标签)中的actions或uris值，两种方式如下：
     + 在skills标签中新增一个独立的skill对象，配置actions参数用于点击消息进入应用内页。
     + 在skills标签中新增一个独立的skill对象，配置uris参数用于点击消息进入应用内页（必须同时配置actions参数和uris参数，actions参数为空）。
  2. 应用服务端调用Push Kit服务端的REST API推送通知消息时，clickAction中携带data字段并设置actionType字段为1，详情请参考[请求体参数说明](../doccenter-references/api/push-scenariozed-api-request-param.md)。
  3. 在待跳转页面（下以TestAbility为例）中接收消息中传递的data数据：
     + [冷启动](../harmonyos-guides/uiability-intra-device-interaction.md#目标uiability冷启动)时进入[onCreate()](../harmonyos-references/js-apis-app-ability-uiability.md#oncreate)生命周期回调。
     + [热启动](../harmonyos-guides/uiability-intra-device-interaction.md#目标uiability热启动)时进入[onNewWant()](../harmonyos-references/js-apis-app-ability-uiability.md#onnewwant)生命周期回调。注意：onNewWant()方法仅在单例模式下可用。
