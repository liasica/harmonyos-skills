---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/push-kit-troubleshooting-0003
title: 设备收不到服务端手动推送的离线消息
breadcrumb: FAQ > 应用服务开发 > 消息推送服务（Push Kit） > 故障排查 > 设备收不到服务端手动推送的离线消息
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:04+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:401d11fcd101c7b8806a9552d9be11288fa2b34b00353acddf26b0a529c2e3dc
---

## 离线消息收不到

### 问题现象

服务端推送离线消息，手机端应用进程不存在时，消息收不到，启动应用，进程存在，依旧收不到消息，该问题如何定位处理？

场景：

* 推送时选择的category选择是MARKETING。
* Token已获取。

### 定位过程

按以下步骤进行排查：

* [通知授权](../harmonyos-guides/notification-enable.md)：

  可通过requestEnableNotification的错误码判断用户是否授权。若返回的错误码为1600004，即为拒绝授权。示例代码参考：[开发步骤](../harmonyos-guides/notification-enable.md#开发步骤)。
* [消息类型和配置](../harmonyos-guides/push-send-alert.md)：

  确认发送的消息类型和配置是否正确。例如，需要设置合适的category和push-type来确保消息被正确处理。同时，检查[testMessage](../harmonyos-references/push-scenariozed-api-request-param.md#pushoptions)是否被设置为true，这是因为测试消息有特定的发送限制：

  当testMessage为true时，单个项目最多可推送1000条测试消息，每次推送携带Token数不超过10个。推送授权订阅消息与卡片刷新消息时，每次仅能携带一个Token。

  若未申请通知消息自分类权益，则推送的通知消息默认为资讯营销类（category取值为MARKETING）消息；若仅需发送资讯营销类消息，则无需申请通知消息自分类权益。
* [Push Token](../harmonyos-guides/push-get-token.md)：

  确认应用已经成功获取并上传了Push Token。

  Push Token标识了每台设备上每个应用，开发者调用[getToken()](../harmonyos-references/push-pushservice.md#pushservicegettoken)接口向Push Kit服务端请求Push Token，获取到之后使用Push Token来推送消息。

  Push Token一般情况不会变化，仅下列场景Push Token会发生变化：

  + 卸载应用后重新安装。
  + 设备恢复出厂设置。
  + 应用显式调用[deleteToken()](../doccenter-capabilities/api/push-pushservice.md#pushservicedeletetoken)接口后重新调用getToken()接口。
  + 应用显式调用[deleteAAID()](../doccenter-capabilities/api/push-aaid-api.md#aaiddeleteaaid)接口后重新调用getToken()接口。
  + 将设备（仅涉及Wearable设备）拿到海外其他国家或者地区后，系统会更新设备的Token。更新后的Token通过pushService.on('tokenUpdate')接口的回调返回。

  因此，建议在应用启动时调用getToken()接口，若设备的Push Token发生变化，及时上报到应用服务器更新Push Token。

  示例代码参考：[Push Token更新回调](../harmonyos-guides/push-get-token.md#push-token更新回调)。
* [点击消息动作](../harmonyos-guides/push-send-alert.md#点击消息动作)module.json5文件的配置问题：

  module.json5文件中的skills标签下可以同时存在多个skill对象，每个对象对应一种能力。如果需要同时设置推送消息跳转能力和其他跳转能力（如NFC跳转、浏览器跳转等），需要在skills数组中创建不同的skill对象，分别映射对应的能力。一个skill中不建议配置多个action，否则会导致无法匹配预期场景。

### 分析结论

module.json5文件的配置问题，需要在skills数组中创建不同的skill对象。

### 修改建议

* 如果要同时设置推送消息跳转能力和其他跳转能力（如NFC跳转、浏览器跳转等），需要在skills数组中创建不同的skill对象，分别映射对应的能力。
* 一个skill中不建议配置多个action，否则会导致无法匹配预期场景。

## AppLinking与推送通知配置冲突

### 问题现象

AppLinking配置与推送通知配置存在冲突问题，如果在skill中配置了uris会导致消息推送失败，如果不配置uris会导致AppLinking跳转无法使用，module.json5配置如下:

```json
{
  "name": "TestAbility",
  "srcEntry": "./ets/abilities/TestAbility.ets",
  "exported": false,
  "startWindowIcon": "$media:icon",
  "startWindowBackground": "$color:start_window_background",
  "skills": [
    {
      "actions": [
        "action.system.home",
        // 极光推送需要此字段
        "ohos.want.action.viewData"
        // 微博跳转配置
      ],
      // 目前推送和AppLinking配置存在互斥，如果在skill中配置了uris会导致接入的第三方库【极光推送】无法正常接收到通知，如果不配置uris会导致AppLinking配置失效
      "uris": [
        // appLink的配置
        {
          "scheme": "https",
          // scheme须配置为https
          "host": "xxx.xxx.com",
          // host须配置为关联的域名
          "path": "open"
          // path可选，为了避免匹配到多个应用，建议配置该字段【可选字段】
        }
      ]
    }
  ]
}
```

### 定位过程

AppLinking跳转需要配置uri，推送消息跳转用于标识应用首页的skill不能配置uris。

### 分析结论

开发者将推送消息跳转和AppLinking跳转配置在同一个skill对象中，导致冲突。

### 修改建议

可以在skills数组中创建不同的skill对象，分别映射对应的能力，参考[点击消息进入应用内页](../harmonyos-guides/push-send-alert.md#点击消息进入应用内页)

如果需要同时设置推送消息跳转能力和其他跳转能力（如NFC跳转、浏览器跳转等），module.json5文件中的skills标签下可以同时配置多个skill对象，每个对象对应一种能力。
