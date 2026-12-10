---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-database-inspector
title: 数据库调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 数据库调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:28ba490cfb645b97c01708ebc32f0119d6b6c570f9463b1f8c8e33ef870231be
---

从DevEco Studio 6.0.2 Beta1版本开始，新增Database Inspector，支持在DevEco Studio上执行SQL语句查看、修改应用数据库，无需将应用数据库先导出到本地，提升开发调试效率，当前支持SQLite和向量数据库。

开发者也可以通过命令行工具调试数据库，具体操作方式请参考[vector-store数据库调试工具指导](vector-store-debug-tool.md)、[SQLite调试工具指导](sqlite-database-debug-tool.md)。

## 使用场景

* 应用某个操作会修改数据库内容，可以实时查看修改后的内容是否符合预期。
* 可以实时修改数据库内数据，构造测试场景，提升测试效率。

## 使用约束

* 设备系统需要不低于API 22。低于API 22时，SQLite数据库仅支持查看，不支持修改，向量数据库无法使用。
* 不支持使用release签名的应用。
* 仅支持调试database目录下的数据库。
* 不支持调试加密数据库，建议使用非加密库。
* 不支持调试隐私用户、多用户数据库，建议使用默认用户。
* 不支持导入导出数据库。
* 执行SQL时，存在以下约束：
  + SQL执行不支持历史记录。
  + SQL执行不支持事务。
* 从26.0.0版本开始，支持SQLite数据库语法高亮和关键词、表字段的自动联想补全。
* 从26.0.0版本开始，SQL编辑窗口支持执行多条SQL（以分号分隔），或者选中单条或者多条SQL后点击右键执行。

## 操作步骤

1. 点击菜单栏**View > Tool Windows > Database Inspector**，打开Database Inspector。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/nKgCcIxZQu6KzDuxWSdBQw/zh-cn_image_0000002821742973.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=346A7D5560AD594A6EE4E4B2D401CAB635ECC7648D50EAAF1F92F9FCF760E6A1)

   Database Inspector打开后，页面各区域作用如下：①选择设备，②选择应用包名，③数据库和表信息展示，④SQL执行和数据查看。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/AdH4afwcQ8eVgPoVHypR-Q/zh-cn_image_0000002821742975.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=05FE098AC52A97EA8B8C29CAFC15298C4987DB1CF244CCA1D22F0289EA69F669)
2. 从设备下拉列表中选择设备（设备需已连接）。
3. 选择包名，点击右侧的**Connect to Databases**按钮，即可查看数据库相关信息。

   **说明** 

   设备系统版本低于API 22时，Database Inspector会将数据库下载到本地计算机，界面上显示的是本地计算机路径，设备系统为API 22及以上版本时，界面上显示的是设备上的数据库路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/bqpIBjnXSDGIRaJBMWm_yw/zh-cn_image_0000002792863064.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=370A8AD35B8BAACAC14882D580E0F36F86C34EFA9DFC7167B491C0326F360076)
4. 双击数据库表名，右侧区域展示表数据，默认按照20条/页展示。

   从26.0.0版本开始，支持可视化修改表中的数据（仅支持常规基础数据类型：字符串、数值、布尔等，不支持二进制数据类型）。双击单元格，输入数据后，按Enter键或点击其他区域提交。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/nFj5MOa0T3uRk2Ztue25pQ/zh-cn_image_0000002792863056.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F33366016ADD24D435B31309AB3CE64CF3EA61B651849AE560FDA30C95A6DF4D)
5. 左侧区域点击**New Query**后，右侧会出现**SQL Editor**页签，根据需要选择数据库，并输入SQL后，点击**Execute**按钮即可查看或修改数据。

   修改数据后，点击SQL输入框下方的**Refresh Table**刷新页面上的数据。

   **说明** 

   * 通过SQL修改数据或应用更新数据后，数据展示页面不支持自动刷新，需要重新执行查询语句或者点击刷新按钮。
   * 数据展示页面不支持可视化修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/9NKwjyT5RwSKuxOZcz12Rw/zh-cn_image_0000002821822975.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F726DE64C73D668D4DFB26C46FB020C43FBE7AA4963027CC2B74020C49AB825A)
