---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-object
title: 新增对象类型
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云数据库 > 新增对象类型
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:06+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:f2bc0d3b9e6272deaebda9c25ba80306e8d34e66d2af908cbab0adf43fe7b9d6
---

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](cloudfoundation-enable-database.md)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/0AYuep63RR27j-yJalC1RQ/zh-cn_image_0000002834386033.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=F80CA853677E7575D25FC29253C42D3AB7CC9F29065C0887D85ECAA627DA602E)
3. 左侧导航栏选择“开放能力配置 > 云数据库”，进入云数据库页面。
4. 点击“新增”，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/ktKgZQg7SaSud5WWQxoL-Q/zh-cn_image_0000002834386055.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD604FEFE16F9E9D2E1F18F19985520CB32F3CC94B61FDAA981D2763AC6F83BE)
5. 输入“对象类型名”为“BookInfo”后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/uioZFYVGR4mj37J6CmLRyg/zh-cn_image_0000002805986368.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=465DBDFBB41CC89D936E1EF737F108C30CB299CA7B724DF0396EDEF796605A2C)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/3wratltuR2udTumuP3nnvg/zh-cn_image_0000002834466049.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=81FAF829D4F9137AF220EA3302CF48F01430A9575D3202D680C6F85D29CFF887)
8. 按照如下要求设置各角色权限后，点击“确定”。

   | 角色 | query | upsert | delete | 说明 |
   | --- | --- | --- | --- | --- |
   | 所有人 | ✓ | ✓ | ✓ | 代表所有用户，包含认证和非认证用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  但是，不建议将upsert和delete权限配置给所有人角色。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 认证用户 | ✓ | ✓ | ✓ | 经过登录认证的用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 数据创建者 | ✓ | ✓ | ✓ | 经过认证的数据创建用户。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。  数据创建者的信息保存在数据记录的系统表中。 |
   | 管理员 | ✓ | ✓ | ✓ | 应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  管理员可以管理并配置其他角色的权限。 |
9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。
10. 勾选创建的BookInfo对象类型，点击“导出”。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/tSR9n85nSxSqPXAVRDQqtA/zh-cn_image_0000002806146298.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E53D956BC71413E688D5EC16534235DC232A2BB1198B9259C61C3B249F9F4ECA)
11. 导出“json格式”文件，点击“确定”。后续[引入对象类型文件](cloudfoundation-database-add-file.md)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/OGY1vw6xT72z9p-zWt5Jog/zh-cn_image_0000002834386057.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=9663583F9CC2F66A46422CE0CA1090C0C37A88CE3508E89AFE331497ED17C43C)
