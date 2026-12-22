---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/notification-kit-faq-0003
title: 应用上架审核驳回常见问题排查
breadcrumb: FAQ > 应用服务开发 > 用户通知服务（Notification Kit） > 常见问题 > 应用上架审核驳回常见问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:08+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:451c8df7b20314a45b4aef492bdddd9d20b4afd7973ad15ee754c6c8765a5bee
---

**Q：应用接收到消息或通知后会有通知角标提示，当点击阅读后，桌面的应用通知角标依然存在。如何设置应用通知角标，实现角标的累加和清零？**

A：

* 场景一：Notification通知角标。

  角标设置方式支持如下两种方式：

  + 发布通知时，在[NotificationRequest](../harmonyos-references/js-apis-inner-notification-notificationrequest.md#notificationrequest-1)的badgeNumber字段里携带：

    桌面收到通知后，在原角标数上累加、呈现。
  + 调用接口[setBadgeNumber()](../harmonyos-references/js-apis-notificationmanager.md#notificationmanagersetbadgenumber10)设置，桌面按设置的角标数呈现：

    使用此方法首先需要获取当前未读通知数量，在后续通知发布成功或阅读通知内容后，使用setBadgeNumber管理增减逻辑。可通过setBadgeNumber设置为0，实现清理角标数量。

  **说明** 

  setBadgeNumber为异步接口，使用setBadgeNumber连续设置角标时，为了确保执行顺序符合预期，需要确保上一次设置完成后才能进行下一次设置。使用async/await控制角标设置，可以参考[示例代码](https://gitcode.com/HarmonyOS_Samples/custom-notification-badge/blob/master/notification/src/main/ets/notification/NotificationManagementUtil.ets)。

  badgeNumber字段与setBadgeNumber()接口语义不同，禁止混用。badgeNumber字段为累加语义，setBadgeNumber()为绝对设置语义，同时使用两种方式可能导致角标数字异常（如显示为36、34或清零后又恢复）。建议以服务端未读总数为唯一数据源，统一通过setBadgeNumber()更新，并从通知请求中移除badgeNumber字段。
* 场景二：Push通知角标设置。

  发送[AlertPayload 通知消息](../harmonyos-references/push-scenariozed-api-request-param.md#alertpayload-通知消息)时携带Badge字段来设置应用收到通知消息后以数字的形式展示角标，提醒用户查看消息，具体参考Push Kit[通知角标](../harmonyos-guides/push-send-alert.md#通知角标)实现。

  角标设置方式支持如下两种方式：

  + 自增长累加效果，可以在Badge字段设置addNum为应用角标需要累加数字即可。
  + Badge字段设置setNum，设置的值为角标实际显示数字，且setNum优先级高于addNum。

  **说明** 

  打开应用或者点击、清理通知消息并不会清理角标数字，可通过[setBadgeNumber()](../harmonyos-references/js-apis-notificationmanager.md#notificationmanagersetbadgenumber10)方法清理角标。

**Q：[notificationManager.setBadgeNumber](../harmonyos-references/js-apis-notificationmanager.md#notificationmanagersetbadgenumber10)调用成功，但是看不到通知角标。**

**A**：角标显示应用需要完成[请求通知授权](../harmonyos-guides/notification-enable.md)，确认"桌面角标"选项已开启。如果在通知管理中关闭"桌面角标"，则无法显示角标数，可在应用中通过[notificationManager.openNotificationSettings](../harmonyos-references/js-apis-notificationmanager.md#notificationmanageropennotificationsettings13)完成二次申请授权。

**Q：badgeNumber字段和setBadgeNumber()接口混用后角标数字异常如何处理？**

**A**：两种方式语义不同，badgeNumber字段为累加，setBadgeNumber()为绝对设置，混用会导致角标数字异常。建议统一使用[setBadgeNumber()](../harmonyos-references/js-apis-notificationmanager.md#notificationmanagersetbadgenumber10)管理角标，从通知请求中移除badgeNumber字段，并确保所有setBadgeNumber()调用串行执行。
