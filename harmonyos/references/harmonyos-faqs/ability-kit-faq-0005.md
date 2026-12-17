---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-faq-0005
title: 事件通信使用与订阅注册常见问题
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 常见问题 > 事件通信使用与订阅注册常见问题
category: harmonyos-faqs
scraped_at: 2026-12-17T09:26:17+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:3c3416ced5b02d9cf65743dfb53a5c91025d62b8b0530f78aeff51dd102b2391
---

**Q：emitter和eventHub有哪些使用场景？**

**A**：Emitter提供跨线程事件的发送和处理功能，包括事件的持续订阅、单次订阅、取消订阅及事件队列的发送。

1. 订阅事件：

   ```ts
   import { emitter } from '@kit.BasicServicesKit'; 

   const TAG: string = 'ThreadModel';
   ```

   ```ts
   // Define an event with an eventId of 1
   let event: emitter.InnerEvent = {
     eventId: 1
   };

   // Execute the callback after receiving an event with eventId 1
   let callback = (eventData: emitter.EventData): void => {
     this.getUIContext().getPromptAction().showToast({
       message: JSON.stringify(eventData)
     });
   };

   // Subscribe to events with eventId 1
   emitter.on(event,callback);
   this.getUIContext().getPromptAction().showToast({
     message: 'subscribe_success'
   });
   ```
2. 发送事件：

   ```ts
   import { emitter } from '@kit.BasicServicesKit';
   ```

   ```ts
   // Define an event with an eventId of 1 and a priority of Low 
   let event: emitter.InnerEvent = {
     eventId: 1,
     priority: emitter.EventPriority.LOW
   };

   let eventData: emitter.EventData = {
     data: {
       content: 'c',
       id: 1,
       isEmpty: false
     }
   };

   // Send an event with eventId 1 and the event content is eventData
   emitter.emit(event,eventData);
   ```

   EventHub提供同线程内事件的发送与处理功能，包括事件订阅、取消订阅及触发。以UIAbility组件与UI的数据同步为例，具体使用方法请参考相关文档。

   参考链接：[UIAbility组件与UI的数据同步](../harmonyos-guides/uiability-data-sync-with-ui.md)。

**Q：emitter.off取消订阅某个事件后，是不是所有订阅该事件的地方都不会再收到该事件的消息？**

**A**：是的，emitter.off取消订阅某个事件后，所有订阅这个事件的地方都不会再收到这个事件的消息。

**Q：eventId一样时，emitter多次调用on是否能注册多个回调？**

**A**：针对同一个eventId多次注册订阅时，若关联的回调对象为同一个，则只会生效第一次注册的回调对象，若关联的回调对象不同，则多个回调对象均生效，由on的顺序决定回调顺序，同时off注销时，eventId与回调对象需配对，否则回调注销失败。

* 事件监听需与组件生命周期强绑定：组件的订阅行为必须与清理函数严格关联，确保“订阅即绑定，卸载即清理”，避免监听器残留。
* 一次性事件优先使用once模式：对于仅需触发一次的场景（如页面初始化），使用emitter.once()并配合手动清理，双重保障避免冗余。
* 性能问题需预防性编码：在事件设计初期就考虑监听器的生命周期管理，而非问题出现后补救。例如：
  + 默认在组件销毁时清理监听。
  + 为每个监听器添加日志标识，便于追踪来源。
