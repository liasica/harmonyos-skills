---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-database-add-object
title: 新增对象类型
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 云数据库 > 新增对象类型
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:62f549c89d33e8abddde2088a60e42e481156fff6d163c8939824b6adf2ccf53
---

开发者需要基于HarmonyOS 开发者中心创建对象类型。

## 前提条件

已[开通云数据库服务](cloudfoundation-enable-database.md)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 点击左上角切换至项目控制台，在项目列表中点击需要配置云数据库的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/q7ZUszouSYG4E8bMLw2e1A/zh-cn_image_0000002840625815.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B0FEA5ADA51604AB5D52D18E6DD9A281BFCB12B990B2F6A8D40268EFF662ED)
3. 左侧导航栏选择“开放能力配置 > 云数据库”，进入云数据库页面。
4. 点击“新增”，创建新的对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/FZuF9UHdT8mAyxQ5X6d3Zw/zh-cn_image_0000002840625837.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=D648E32EB030AF2E6EFE0CDC9072FA4C4EBD6CFEBA6EAD0A8BC71664F8FC1CE9)
5. 输入“对象类型名”为“BookInfo”后，点击“下一步”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/lcAtAF_vQtiKuQxIZkL8nA/zh-cn_image_0000002812585982.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD1088DAF9FC60BE4E859237D1A474ED7B475CF4BC51E8EA946537ECA2C682E1)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/wFTti2dHQjuCXilcDGmu4w/zh-cn_image_0000002812745986.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=693A32D86A22430BAC72AA9003313CC7956E1452F965FAA0E91557C73BB584A5)
8. 按照如下要求设置各角色权限后，点击“确定”。

   | 角色 | query | upsert | delete | 说明 |
   | --- | --- | --- | --- | --- |
   | 所有人 | ✓ | ✓ | ✓ | 代表所有用户，包含认证和非认证用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  但是，不建议将upsert和delete权限配置给所有人角色。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**所有人**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 认证用户 | ✓ | ✓ | ✓ | 经过登录认证的用户。  该角色默认拥有query权限，可自定义配置upsert和delete权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  当对象类型中设置了加密字段之后，表示开启全程加密功能，此时**认证用户**角色将不会拥有query、upsert和delete权限，且不允许修改。 |
   | 数据创建者 | ✓ | ✓ | ✓ | 经过认证的数据创建用户。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  每条数据都有其对应的数据创建人（即应用用户），每个数据创建者仅可以upsert或者delete自己创建的数据，不能upsert或者delete他人创建的数据。  数据创建者的信息保存在数据记录的系统表中。 |
   | 管理员 | ✓ | ✓ | ✓ | 应用开发者，主要是指通过HarmonyOS 开发者中心或FaaS（Function as a Service，函数即服务）侧访问云数据库的角色。  该角色默认拥有所有权限，且可自定义配置所有权限。如：角色勾选了upsert权限，该角色可在本对象类型中写入数据。  管理员可以管理并配置其他角色的权限。 |
9. 创建完成后返回对象类型列表，可以查看已创建的对象类型。
10. 勾选创建的BookInfo对象类型，点击“导出”。若不勾选对象类型，默认导出所有对象类型。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/iFAx_B8STsy-aK5lZveCbw/zh-cn_image_0000002840745829.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1DC636E7853706197402FC5D2B05F02F4FD663B8C29F658DF927C632E050488)
11. 导出“json格式”文件，点击“确定”。后续[引入对象类型文件](cloudfoundation-database-add-file.md)时，需要使用此文件。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/hJHqh8qrS9-Hllw__c6JPw/zh-cn_image_0000002840625839.png?HW-CC-KV=V1&HW-CC-Date=20261225T000026Z&HW-CC-Expire=31536000000&HW-CC-Sign=429B66EEF46AED233998A3E25DB75BFC5C936A6E7B32ADC10FC2B44FA33BC0ED)
