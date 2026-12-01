---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/js-apidiff-contactskit-26012
title: Contacts Kit
breadcrumb: 版本说明 > 最新版本(26.0.1) > 26.0.1 > OS平台能力 > API变更清单 > 26.0.1 Release引入的API > Contacts Kit
category: harmonyos-releases
scraped_at: 2026-12-01T17:17:40+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4469e25a66440331f0d006425afb1410e82702a7997b834a721cf446d7cfc29f
---

| 操作 | 旧版本 | 新版本 | d.ts文件 |
| --- | --- | --- | --- |
| API废弃版本变更 | 类名：Contact；  API声明：events?: Event[];  差异内容：NA | 类名：Contact；  API声明：events?: Event[];  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：contact；  API声明：class Event  差异内容：NA | 类名：contact；  API声明：class Event  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：static readonly CUSTOM\_LABEL: 0;  差异内容：NA | 类名：Event；  API声明：static readonly CUSTOM\_LABEL: 0;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：static readonly EVENT\_ANNIVERSARY: 1;  差异内容：NA | 类名：Event；  API声明：static readonly EVENT\_ANNIVERSARY: 1;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：static readonly EVENT\_OTHER: 2;  差异内容：NA | 类名：Event；  API声明：static readonly EVENT\_OTHER: 2;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：static readonly EVENT\_BIRTHDAY: 3;  差异内容：NA | 类名：Event；  API声明：static readonly EVENT\_BIRTHDAY: 3;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：static readonly INVALID\_LABEL\_ID: -1;  差异内容：NA | 类名：Event；  API声明：static readonly INVALID\_LABEL\_ID: -1;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：eventDate: string;  差异内容：NA | 类名：Event；  API声明：eventDate: string;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：labelName?: string;  差异内容：NA | 类名：Event；  API声明：labelName?: string;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| API废弃版本变更 | 类名：Event；  API声明：labelId?: number;  差异内容：NA | 类名：Event；  API声明：labelId?: number;  差异内容：26.0.1 | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：Contact；  API声明：significantDates?: SignificantDate[];  差异内容：significantDates?: SignificantDate[]; | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：contact；  API声明：class SignificantDate  差异内容：class SignificantDate | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDate；  API声明：dateType: SignificantDateType;  差异内容：dateType: SignificantDateType; | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDate；  API声明：dateValue: string;  差异内容：dateValue: string; | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDate；  API声明：dateName?: string;  差异内容：dateName?: string; | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：contact；  API声明：enum SignificantDateType  差异内容：enum SignificantDateType | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDateType；  API声明：DATE\_TYPE\_OTHER = 0  差异内容：DATE\_TYPE\_OTHER = 0 | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDateType；  API声明：DATE\_TYPE\_BIRTHDAY = 1  差异内容：DATE\_TYPE\_BIRTHDAY = 1 | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDateType；  API声明：DATE\_TYPE\_LUNAR\_BIRTHDAY = 2  差异内容：DATE\_TYPE\_LUNAR\_BIRTHDAY = 2 | api/@ohos.contact.d.ts |
| 新增API | NA | 类名：SignificantDateType；  API声明：DATE\_TYPE\_ANNIVERSARY = 3  差异内容：DATE\_TYPE\_ANNIVERSARY = 3 | api/@ohos.contact.d.ts |
