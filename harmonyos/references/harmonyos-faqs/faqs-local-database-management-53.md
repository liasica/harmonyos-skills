---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-local-database-management-53
title: 数据持久化存储方案的区别及适用场景
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 本地数据库管理 > 数据持久化存储方案的区别及适用场景
category: harmonyos-faqs
scraped_at: 2027-01-01T09:24:06+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:443cc6de4ca9f76f59873552733d946f98abeb4acdcfcbdee2aa0f062b4a1009
---

## 问题现象

PersistentStorage、用户首选项（Preferences）、键值型数据库（KV-Store）、关系型数据库、分布式数据对象都是用于数据存储和同步的机制，但适用场景和特点有所不同，用户在使用时该如何选择？

## 解决方案

[PersistentStorage](../harmonyos-guides/arkts-persiststorage.md#从appstorage中访问persistentstorage初始化的属性)、[用户首选项（Preferences）](../harmonyos-guides/data-persistence-by-preferences.md)、[键值型数据库（KV-Store）](../harmonyos-guides/data-persistence-by-kv-store.md)、[关系型数据库](../harmonyos-guides/data-persistence-by-rdb-store.md)适用场景如下：

|  | PersistentStorage | 用户首选项（Preferences） | 键值型数据库（KV-Store） | 关系型数据库 |
| --- | --- | --- | --- | --- |
| 介绍 | PersistentStorage持久化存储UI状态，通常和AppStorage配合使用，选择AppStorage存储的数据写入磁盘，以确保这些属性在应用程序重新启动时的值与应用程序关闭时的值相同。 | Preferences是用于存储应用程序设置的轻量级数据库。它提供了一种简单的机制来存储和检索应用程序的配置信息，数据通常以键值对的形式存储。Preferences的数据是同步存储的，适用于存储少量的结构化数据。 | 一种非关系型数据库，其数据以"键值"对的形式进行组织、索引和存储，其中"键"作为唯一标识符。 | 关系型数据库基于SQLite组件，适用于存储包含复杂关系数据的场景。 |
| 适用场景 | 1. 需要持久化存储UI状态的应用程序。 2. 需要在UI实例初始化后进行持久化操作。 3. 希望在应用程序关闭后重新启动时恢复上次的状态。 | 1. 需要存储应用程序的配置信息。 2. 需要支持数据的快速读取和写入。 3. 希望在应用程序的不同部分共享数据。 4. 应用保存用户的个性化设置（字体大小，是否开启夜间模式）。 | 存储的数据没有复杂的关系模型，比如存储商品名称及对应价格、员工工号及今日是否已出勤等。 | 数据之间有较强的对应关系场景，比如一个班级的学生信息，需要包括姓名、学号、各科成绩等；公司的雇员信息，需要包括姓名、工号、职位等。 |
| 是否支持加密 | 不涉及。 | 不支持。 | 支持，[参考数据库加密文档](../harmonyos-guides/data-encryption.md)。 | 支持，[参考数据库加密文档](../harmonyos-guides/data-encryption.md)。 |
| 限制条件 | 1. 不支持嵌套对象（对象数组，对象的属性是对象等）。 2. PersistentStorage适用于存储<2KB的轻量数据，其同步写入磁盘机制会影响UI线程性能。需存储大量数据时，应改用数据库API以避免界面渲染卡顿。   [更多详细参考官方文档](../harmonyos-guides/arkts-persiststorage.md#限制条件)。 | 1. 首选项无法保证多进程并发安全，易导致数据损坏，不支持多进程使用。 2. Key键为string类型，非空且长度≤1024字节。 3. 字符串类型的Value使用UTF-8编码，可为空，非空时长度不超过16MB。 4. 内存随数据量增加而增长，建议存储≤50MB轻量数据，大数据的同步持久化操作易引发主线程卡顿，可能出现App freeze问题。   [更多详细参考官方文档](../harmonyos-guides/data-persistence-by-preferences.md#约束限制)。 | 1. 设备协同数据库，针对每条记录，Key的长度≤896 Byte，Value的长度<4 MB。 2. 单版本数据库，针对每条记录，Key的长度≤1 KB，Value的长度<4 MB。 3. 每个应用程序最多支持同时打开16个键值型分布式数据库。 4. 键值型数据库事件回调方法中不允许进行阻塞操作，例如修改UI组件。   [更多详细参考官方文档](../harmonyos-guides/data-persistence-by-kv-store.md#约束限制)。 | 1. 为保证数据的准确性，数据库同一时间只能支持一个写操作。 2. 为保证插入并读取数据成功，建议一条数据不要超过2M。超出该大小，插入成功，读取失败。 3. 当应用被卸载完成后，设备上的相关数据库文件及临时文件会被自动清除。   [更多详细参考官方文档](../harmonyos-guides/data-persistence-by-rdb-store.md#约束限制) 。 |

选择存储方式时应优先考虑数据形态和后续操作方式，而非仅按当前数据量来判断。适合Preferences的典型场景：数据天然是少量key-value（如主题、开关、排序方式、是否完成引导），通常按key整体读取或覆盖，不需要条件查询、排序、分页、唯一约束或事务，且写入频率不高。Preferences提供get、put、delete、getAll等接口，数据操作先发生在内存中，需要调用[flush()](../harmonyos-references/js-apis-data-preferences.md#flush)持久化。不建议把不断增长的任务列表或笔记列表序列化成一个大对象塞进同一个key，因为每次局部修改都可能变成整块读写，查询、迁移和异常恢复也会越来越麻烦。

适合RelationalStore的典型场景：数据是一条条业务记录（如任务、笔记、账目、收藏、历史记录、标签），需要按条件筛选、排序、分页或结构化查询，需要唯一约束、批量修改、事务或多表关联，且数据会持续增长。RelationalStore提供[RdbStore](../harmonyos-references/arkts-apis-data-relationalstore-rdbstore.md)、insert、update、delete、query、[RdbPredicates](../harmonyos-references/arkts-apis-data-relationalstore-rdbpredicates.md)和事务能力。初期需要建表和处理数据库版本，但数据结构一旦开始增长，维护成本通常比"一个key里保存整份JSON"更低。

对常见的本地工具类应用，推荐混合使用：Preferences保存设置项和少量运行状态，RelationalStore保存用户真正创建的业务数据。例如待办工具中，主题模式、默认排序和是否显示已完成项放Preferences，每条待办的id、标题、完成状态、创建时间和标签放RelationalStore。

快速判断方法：

1. 只是"某个名称对应一个值"，且不需要按字段检索，选Preferences。
2. 已经出现"列表中的多条记录"，并预计会筛选、排序或统计，直接选RelationalStore。

补充说明：PersistentStorage和Preferences属于两套完全独立的数据持久化机制，底层读写不同的存储文件，且作用域不同，因此不存在Key冲突的问题，也不存在谁先读谁后读的依赖关系。

分布式数据对象（[distributedDataObject](../harmonyos-references/js-apis-data-distributedobject.md)）通过import { distributedDataObject } from '@kit.ArkData'导入，为每个分布式数据对象实例创建一个内存数据库，通过sessionId标识，应用间相互隔离。对象属性支持基本类型和复杂类型（数组、嵌套），读写操作自动映射到数据库的put/get操作，属于临时数据级别的跨设备同步方案。适用于跨设备协作中的临时数据同步（如多端编辑同一文档的临时状态）、对象级别的跨设备数据共享、不需要持久化存储的临时协同数据。

更多关于数据持久化方案的介绍，可参考[应用数据持久化概述](../harmonyos-guides/app-data-persistence-overview.md)。
