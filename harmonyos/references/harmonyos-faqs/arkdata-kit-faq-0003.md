---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkdata-kit-faq-0003
title: 数据持久化存储方案的区别及适用场景
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 本地数据库管理 > 常见问题 > 数据持久化存储方案的区别及适用场景
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:18+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:c37c90d34f7e6501189fa36b05b377795b0a644098ecb72f07cd068ab08d5c7b
---

**Q：PersistentStorage、用户首选项（Preferences）、键值型数据库（KV-Store）、关系型数据库、分布式数据对象都是用于数据存储和同步的机制，但适用场景和特点有所不同，用户在使用时该如何选择？例如：**

问题一：表单草稿这类“临时但不能丢”的数据应放Preferences还是关系型数据库？

问题二：多设备协同场景下状态同步的粒度如何把握？

问题三：PersistentStorage的持久化时机是否为异步，应用被系统回收时能否保证数据落盘？

问题四：用户登录态、主题设置这类数据应如何在AppStorage、PersistentStorage、Preferences之间选择存储方案，以保证应用重启后数据不丢失？

A：[PersistentStorage](../harmonyos-guides/arkts-persiststorage.md#从appstorage中访问persistentstorage初始化的属性)、[用户首选项（Preferences）](../harmonyos-guides/data-persistence-by-preferences.md)、[键值型数据库（KV-Store）](../harmonyos-guides/data-persistence-by-kv-store.md)、[关系型数据库](../harmonyos-guides/data-persistence-by-rdb-store.md)适用场景如下：

|  | PersistentStorage | 用户首选项（Preferences） | 键值型数据库（KV-Store） | 关系型数据库 |
| --- | --- | --- | --- | --- |
| 介绍 | PersistentStorage持久化存储UI状态，通常和AppStorage配合使用，选择AppStorage存储的数据写入磁盘，以确保这些属性在应用程序重新启动时的值与应用程序关闭时的值相同。 | Preferences是用于存储应用程序设置的轻量级数据库。它提供了一种简单的机制来存储和检索应用程序的配置信息，数据通常以键值对的形式存储。Preferences的数据是同步存储的，适用于存储少量的结构化数据。 | 一种非关系型数据库，其数据以"键值"对的形式进行组织、索引和存储，其中"键"作为唯一标识符。 | 关系型数据库基于SQLite组件，适用于存储包含复杂关系数据的场景。 |
| 适用场景 | ①需要持久化存储UI状态的应用程序。②需要在UI实例初始化后进行持久化操作。③希望在应用程序关闭后重新启动时恢复上次的状态。 | ①需要存储应用程序的配置信息。②需要支持数据的快速读取和写入。③希望在应用程序的不同部分共享数据。④应用保存用户的个性化设置（字体大小，是否开启夜间模式）。 | 存储的数据没有复杂的关系模型，比如存储商品名称及对应价格、员工工号及今日是否已出勤等。 | 数据之间有较强的对应关系场景，比如一个班级的学生信息，需要包括姓名、学号、各科成绩等；公司的雇员信息，需要包括姓名、工号、职位等。 |
| 是否支持加密 | —— | 不支持。 | 支持，[参考数据库加密文档](../harmonyos-guides/data-encryption.md)。 | 支持，[参考数据库加密文档](../harmonyos-guides/data-encryption.md)。 |
| 限制条件 | ①不支持嵌套对象（对象数组，对象的属性是对象等）。②PersistentStorage适用于存储<2KB的轻量数据，其同步写入磁盘机制会影响UI线程性能。需存储大量数据时，应改用数据库API以避免界面渲染卡顿。[更多详细参考官方文档](../harmonyos-guides/arkts-persiststorage.md#限制条件)。 | ①首选项无法保证多进程并发安全，易导致数据损坏，不支持多进程使用。②Key键为string类型，非空且长度≤1024字节。③字符串类型的Value使用UTF-8编码，可为空，非空时长度不超过16MB。④内存随数据量增加而增长，建议存储≤50MB轻量数据，大数据的同步持久化操作易引发主线程卡顿，可能出现App freeze问题。[更多详细参考官方文档](../harmonyos-guides/data-persistence-by-preferences.md#约束限制)。 | ①设备协同数据库，针对每条记录，Key的长度≤896 Byte，Value的长度<4 MB。②单版本数据库，针对每条记录，Key的长度≤1 KB，Value的长度<4 MB。③每个应用程序最多支持同时打开16个键值型分布式数据库。④键值型数据库事件回调方法中不允许进行阻塞操作，例如修改UI组件。[更多详细参考官方文档](../harmonyos-guides/data-persistence-by-kv-store.md#约束限制)。 | ①为保证数据的准确性，数据库同一时间只能支持一个写操作。②为保证插入并读取数据成功，建议一条数据不要超过2M。超出该大小，插入成功，读取失败。③当应用被卸载完成后，设备上的相关数据库文件及临时文件会被自动清除。[更多详细参考官方文档](../harmonyos-guides/data-persistence-by-rdb-store.md#约束限制)。 |

选择存储方式时应优先考虑数据形态和后续操作方式，而非仅按当前数据量来判断。适合Preferences的典型场景：数据天然是少量key-value（如主题、开关、排序方式、是否完成引导），通常按key整体读取或覆盖，不需要条件查询、排序、分页、唯一约束或事务，且写入频率不高。Preferences提供get、put、delete、getAll等接口，数据操作先发生在内存中，需要调用[flush()](../harmonyos-references/js-apis-data-preferences.md#flush)持久化。不建议把不断增长的任务列表或笔记列表序列化成一个大对象塞进同一个key，因为每次局部修改都可能变成整块读写，查询、迁移和异常恢复也会越来越麻烦。

适合RelationalStore的典型场景：数据是一条条业务记录（如任务、笔记、账目、收藏、历史记录、标签），需要按条件筛选、排序、分页或结构化查询，需要唯一约束、批量修改、事务或多表关联，且数据会持续增长。RelationalStore提供[RdbStore](../harmonyos-references/arkts-apis-data-relationalstore-rdbstore.md)、insert、update、delete、query、[RdbPredicates](../harmonyos-references/arkts-apis-data-relationalstore-rdbpredicates.md)和事务能力。初期需要建表和处理数据库版本，但数据结构一旦开始增长，维护成本通常比"一个key里保存整份JSON"更低。

RelationalStore底层基于SQLite，但在其上做了一层封装，与直接使用SQLite的主要区别：不暴露原始SQLite API，通过[RdbPredicates](../harmonyos-references/arkts-apis-data-relationalstore-rdbpredicates.md)构造查询条件，也支持[execute](../harmonyos-references/arkts-apis-data-relationalstore-rdbstore.md)直接执行SQL；所有增删改查接口均为异步接口（Promise回调），无需自行开启子线程；[getRdbStore](../harmonyos-references/arkts-apis-data-relationalstore-f.md)以相同参数调用多次返回同一个数据库对象，天然单例，无需自行封装；接口线程安全，但不支持Worker线程跨上下文共享实例。使用时建议：大数据量查询单次不超过5000条，耗时操作放到[TaskPool](../harmonyos-guides/taskpool-introduction.md)中执行，SQL拼接尽量简洁，合理分批查询。

对常见的本地工具类应用，推荐混合使用：Preferences保存设置项和少量运行状态，RelationalStore保存用户真正创建的业务数据。例如待办工具中，主题模式、默认排序和是否显示已完成项放Preferences，每条待办的id、标题、完成状态、创建时间和标签放RelationalStore。

混合使用时两者底层读写各自的存储文件，互不干扰，但需注意两点：一是首选项的XML模式不支持多进程并发安全，存在文件损坏风险，若卡片进程等其他进程也需要读取设置项，可使用[GSKV存储模式](../harmonyos-guides/data-persistence-by-preferences.md)（API Version 18起提供，支持多进程并发读写）或改用RelationalStore；二是首选项写入后必须调用[flush()](../harmonyos-references/js-apis-data-preferences.md#flush)才会落盘，否则应用退出后修改的数据可能丢失。混合使用的最小示例如下，设置项存Preferences、业务数据存RelationalStore：

```ts
import { preferences, relationalStore } from '@kit.ArkData';
import { common } from '@kit.AbilityKit';

// Preferences存设置项
let settingStore: preferences.Preferences | null = null;
function initPreferences(context: common.UIAbilityContext): void {
  settingStore = preferences.getPreferencesSync(context, { name: 'app_settings' });
  settingStore.putSync('night_mode', false);
  settingStore.putSync('font_size', 14);
  settingStore.flush(); // 写入后必须调用flush才会落盘
}

// RelationalStore存业务数据
let rdbStore: relationalStore.RdbStore | undefined = undefined;
const STORE_CONFIG: relationalStore.StoreConfig = {
  name: 'app_data.db',
  securityLevel: relationalStore.SecurityLevel.S3,
};
async function initRdb(context: common.UIAbilityContext): Promise<void> {
  rdbStore = await relationalStore.getRdbStore(context, STORE_CONFIG);
  // 建表
  await rdbStore.execute(
    'CREATE TABLE IF NOT EXISTS wrong_questions ' +
    '(id INTEGER PRIMARY KEY AUTOINCREMENT, subject TEXT, question TEXT, ' +
    'wrong_time INTEGER, score INTEGER)'
  );
  await rdbStore.execute(
    'CREATE TABLE IF NOT EXISTS lesson_progress ' +
    '(id INTEGER PRIMARY KEY AUTOINCREMENT, lesson_id TEXT, ' +
    'completed BOOLEAN, score INTEGER, updated_at INTEGER)'
  );
}

// 按科目和时间查询错题记录
async function queryWrongQuestions(subject: string, startTime: number): Promise<relationalStore.ResultSet> {
  let predicates = new relationalStore.RdbPredicates('wrong_questions');
  predicates.equalTo('subject', subject).greaterThanOrEqualTo('wrong_time', startTime);
  return rdbStore!.query(predicates);
}
```

快速判断方法：

1. 只是"某个名称对应一个值"，且不需要按字段检索，选Preferences。
2. 已经出现"列表中的多条记录"，并预计会筛选、排序或统计，直接选RelationalStore。

问题一：表单草稿、填写进度这类“临时但不能丢”且字段较多的数据，建议存入RelationalStore并按字段存取，避免将整份草稿序列化成一个JSON字符串存入Preferences；列表滚动位置等单一数值，用Preferences存一个offset值即可。

补充说明：PersistentStorage和Preferences属于两套完全独立的数据持久化机制，底层读写不同的存储文件，且作用域不同，因此不存在Key冲突的问题，也不存在谁先读谁后读的依赖关系。

问题二：分布式数据对象的同步粒度是“属性”而非整个对象，单对象跨端迁移时数据量需≤150KB，多端协同时需≤500KB。它不是数据库，进程退出后数据即丢失，若需持久化可调用[save()](../harmonyos-references/js-apis-data-distributedobject.md)接口。分布式数据对象不支持自定义冲突解决策略：组网时，后加入session的对象数据被视为最新，会覆盖先加入的数据；如果新对象某属性值为undefined，则保留旧对象对应属性值，因此可在加入session前把不需要覆盖的属性设为undefined，以控制“哪些字段同步、哪些保留”。若需要持久化的跨设备同步，通常使用分布式键值数据库（[distributedKVStore](../harmonyos-references/js-apis-data-distributedkvstore.md)）而非分布式数据对象：单版本数据库按“最新时间戳覆盖”解决冲突，不支持自定义冲突策略；多设备协同数据库按DeviceID隔离数据，各设备只能写自己的数据，不存在冲突。若业务上需要更精细的冲突策略（如手动选择保留哪一端的数据），需在应用层自行实现：先订阅on('dataChange')监听远端变更，提示用户选择后再写回本地。

问题三：PersistentStorage写入磁盘是同步的（在UI线程执行），AppStorage属性变化时自动触发写盘，写完才继续渲染下一帧，不存在“异步还未落盘应用就被系统回收”的问题。使用时须注意：必须在UI实例初始化后调用（loadContent回调内），早于该时机调用会静默失败；嵌套对象的深层属性变化不会被AppStorage检测到，也就不会触发写盘。若对持久化时机有强诉求（如必须在某个时刻保证落盘），建议改用Preferences并手动调用[flush()](../harmonyos-references/js-apis-data-preferences.md)，由开发者自行控制落盘时机。新项目推荐使用[PersistenceV2](../harmonyos-guides/arkts-new-persistencev2.md)，它是V2状态管理下的UI状态持久化方案，同样不宜持久化大量数据，支持配合[@Trace](../harmonyos-guides/arkts-new-observedv2-and-trace.md)装饰器在类属性变化时自动触发写入，且推荐使用[globalConnect](../harmonyos-guides/arkts-new-persistencev2.md#使用globalconnect存储数据)接口替代旧的persistProp方式。

分布式数据对象（[distributedDataObject](../harmonyos-references/js-apis-data-distributedobject.md)）通过import { distributedDataObject } from '@kit.ArkData'导入，为每个分布式数据对象实例创建一个内存数据库，通过sessionId标识，应用间相互隔离。对象属性支持基本类型和复杂类型（数组、嵌套），读写操作自动映射到数据库的put/get操作，属于临时数据级别的跨设备同步方案。适用于跨设备协作中的临时数据同步（如多端编辑同一文档的临时状态）、对象级别的跨设备数据共享、不需要持久化存储的临时协同数据。

问题四：[AppStorage](../harmonyos-guides/arkts-appstorage.md)不能单独用来持久化，必须搭配磁盘存储，可按数据类型选择如下组合方案：

主题设置：AppStorage + [PersistentStorage](../harmonyos-guides/arkts-persiststorage.md)。主题（如'light'/'dark'）是典型的UI状态，需要直接驱动界面刷新。用PersistentStorage.persistProp('theme', 'light')建立持久化管道后，页面通过[@StorageLink](../harmonyos-guides/arkts-appstorage.md)('theme')绑定即可：修改时UI自动刷新，应用重启后自动恢复。

登录态：AppStorage（运行时状态）+[Preferences](../harmonyos-guides/data-persistence-by-preferences.md)（持久化）。不建议将Token直接存入PersistentStorage。PersistentStorage是明文落盘的UI状态管道，而Token属于应用凭据。更稳妥的做法是：运行时用AppStorage保存isLoggedIn等状态供页面使用；需要跨重启保留的Token或会话标识，用Preferences读写，并在启动时由管理类读取后回填到AppStorage。敏感Token建议进一步使用[关键资产存储](../harmonyos-references/js-apis-asset.md)。

更多关于数据持久化方案的介绍，可参考[应用数据持久化概述](../harmonyos-guides/app-data-persistence-overview.md)。
