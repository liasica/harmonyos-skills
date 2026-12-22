---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/calendar-kit-troubleshooting-0001
title: 系统日历无法同步应用的日程信息
breadcrumb: FAQ > 应用服务开发 > 日历服务（Calendar Kit） > 故障排查 > 系统日历无法同步应用的日程信息
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:01+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fd385b4a49f40e8004c966d9c1d73e689828937494002954263bae5386f6bf74
---

## 问题现象

系统的日历不能同步应用设置的会议等日程信息。

## 定位过程

1. 查看module.json5文件是否声明申请读写日历日程所需的权限：ohos.permission.READ\_CALENDAR和ohos.permission.WRITE\_CALENDAR。
2. 查看[calendarManager.getCalendar](../harmonyos-references/js-apis-calendarmanager.md#getcalendar)参数传递是否有效。

   ```ts
   mContext = this.context;
   calendarMgr = calendarManager.getCalendarManager(mContext);
   ```
3. 查看是否日历能力支持。参考日历[能力范围](../harmonyos-guides/calendarmanager-overview.md#能力范围)，确认业务类型是否为日历能力支持范围。

## 分析结论

未申请ohos.permission.READ\_CALENDAR和ohos.permission.WRITE\_CALENDAR权限或未实现日程管理功能。

## 修改建议

参考[日程管理](../harmonyos-guides/calendarmanager-event-developer.md)中的[开发步骤](../harmonyos-guides/calendarmanager-event-developer.md#开发步骤)示例代码，实现日程管理功能。
