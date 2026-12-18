---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-object
title: 新增对象类型
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云数据库 > 新增对象类型
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:b37ece424bc2851541a071f7b0a390b6a01b1f23c65e6ad3ce5899fa82a3fdce
---

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](cloudfoundation-enable-database.md)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/1Ad-nbXTRziMddya4lzf0A/zh-cn_image_0000002810364814.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E93B480AD31D43B2689F077F7CC13812155BE36D984A117DBBE391319FD86F5F)
3. 左侧导航栏选择“开放能力配置 > 云数据库”，进入云数据库页面。
4. 点击“新增”，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/63YQDho_QTymKmPJmJPTTA/zh-cn_image_0000002810364836.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFB4AB8034F84D64F0CDB89BDEDAD55B0E02AF129437906EFD809D3C3AB33754)
5. 输入“对象类型名”为“BookInfo”后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Lz4n8-hXTNGl5G45DPpcgQ/zh-cn_image_0000002838524733.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=42467B725A06563512EE9358B7B7BD6461C16430DB5EE80D126BECB8A5A3A4BB)
6. 点击“+新增字段”，新增如下表字段后，点击“下一步”。

   | 字段名称 | 类型 | 主键 | 非空 | 加密 | 默认值 |
   | --- | --- | --- | --- | --- | --- |
   | id | Integer | ✓ | ✓ | – | – |
   | bookName | String | – | ✓ | – | – |
   | author | String | – | – | – | – |
   | price | Double | – | – | – | – |
   | borrowerId | Integer | – | – | – | – |
   | borrowerName | String | – | – | – | – |
   | borrowerTime | Date | – | – | – | – |
7. 点击“+”新增索引，设置“索引名”为“bookName”，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/chCU5XB4SbuwAggT_R4twQ/zh-cn_image_0000002810524832.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=44781AB52A77C5D59E88420540AD5195708A212EC611A6391312B92ABDEAD089)
8. 按照如下要求设置各角色权限后，点击“确定”。

   | 角色 | query | upsert | delete | 说明 |
   | --- | --- | --- | --- | --- |
   | 所有人 | ✓ | ✓ | ✓ | 代表所有用户，包含认证和非认证用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  但是，不建议将upsert和delete权限配置给所有人角色。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 认证用户 | ✓ | ✓ | ✓ | 经过登录认证的用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 数据创建者 | ✓ | ✓ | ✓ | 经过认证的数据创建用户。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。  数据创建者的信息保存在数据记录的系统表中。 |
   | 管理员 | ✓ | ✓ | ✓ | 应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  管理员可以管理并配置其他角色的权限。 |
9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。
10. 勾选创建的BookInfo对象类型，点击“导出”。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/zfOlh8oVRautAz_glLfQKw/zh-cn_image_0000002838484765.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC070DE6E4B800A6D886DC82D2B1EB13A3D58C8DB8657CD58368E8FE6288E97)
11. 导出“json格式”文件，点击“确定”。后续[引入对象类型文件](cloudfoundation-database-add-file.md)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/_Ql_thpcSUi8d6J0ZLI2yw/zh-cn_image_0000002810364838.png?HW-CC-KV=V1&HW-CC-Date=20261218T232832Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B173A839B2FA3C2D13DC0F9845C8F796202978EF1DE9D7EDCB611E4C1CC58D1)
