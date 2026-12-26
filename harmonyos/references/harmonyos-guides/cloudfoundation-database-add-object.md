---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-object
title: 新增对象类型
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云数据库 > 新增对象类型
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:53+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:cc85191993557e590dac4eca22c8072a872fb59ed5f57e4ece8d60d443659ded
---

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](cloudfoundation-enable-database.md)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/elJscagnRFScjO5HSQO8YA/zh-cn_image_0000002843858683.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D04E684E5B36C126AC33A225593D1654994CF7CF65532238E812675418BB6BB)
3. 左侧导航栏选择“开放能力配置 > 云数据库”，进入云数据库页面。
4. 点击“新增”，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/AcR6o3Z5RfmdCHm11KIMXw/zh-cn_image_0000002843858705.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=C91DD0E8D814EC25694D3617848B9FFCD52DFBFF4885ED08958BFE757535E0D7)
5. 输入“对象类型名”为“BookInfo”后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/verojnQKSViK1SKKQ0lrFQ/zh-cn_image_0000002843778725.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2100F6F9446E19934DFB5461B7C0358D8E317746240E195324D9994A9F4BFB2)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/0kriTw0nTw653NV_wT6gJg/zh-cn_image_0000002815738934.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=801C2F631D2F63AA0C591277834DFE8985D64E8D79CAE30C8BD7E9D340E5EE32)
8. 按照如下要求设置各角色权限后，点击“确定”。

   | 角色 | query | upsert | delete | 说明 |
   | --- | --- | --- | --- | --- |
   | 所有人 | ✓ | ✓ | ✓ | 代表所有用户，包含认证和非认证用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  但是，不建议将upsert和delete权限配置给所有人角色。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 认证用户 | ✓ | ✓ | ✓ | 经过登录认证的用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 数据创建者 | ✓ | ✓ | ✓ | 经过认证的数据创建用户。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。  数据创建者的信息保存在数据记录的系统表中。 |
   | 管理员 | ✓ | ✓ | ✓ | 应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  管理员可以管理并配置其他角色的权限。 |
9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。
10. 勾选创建的BookInfo对象类型，点击“导出”。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/-fPsCh0jS4CfbcP-7QhqTw/zh-cn_image_0000002815578964.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=E40AC15DBA10BA59C8F4D42D5379A7EE20C5AA2171C80BCF399DB47E3F1F247B)
11. 导出“json格式”文件，点击“确定”。后续[引入对象类型文件](cloudfoundation-database-add-file.md)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/6pHj_xpnQBWc6qOiFlv0Qw/zh-cn_image_0000002843858707.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C47C1D898DA698E2198CC7BF62385C076E597E211FD9C25B9936037BA2D7173)
