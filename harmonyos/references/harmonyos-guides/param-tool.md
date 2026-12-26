---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/param-tool
title: param工具
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > param工具
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:29+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:b2b3db95f792b118ffe1cde98a98d0f2fd4c7f616cb2733b358733a4cc364440
---

param是为开发人员提供用于操作系统参数的工具，该工具只支持标准系统。

## 环境要求

* 获取hdc工具，执行hdc shell。
* 正常连接设备。

## param工具命令列表

| 选项 | 说明 |
| --- | --- |
| -h | 获取param支持的命令。 |
| ls [-r] [name] | 显示匹配name的系统参数信息。带"-r"则根据参数权限获取信息，不带"-r"则直接获取参数信息。 |
| get [name] | 获取指定name系统参数的值；若不指定任何name，则返回所有系统参数。 |
| set name value | 设置指定name系统参数的值为value。 |
| wait name [value] [timeout] | 同步等待指定name系统参数与指定值value匹配。value支持模糊匹配，如"\*"表示任何值，"val\*"表示只匹配前三个val字符。timeout为等待时间（单位：s），不设置则默认为30s。 |
| save | 保存persist参数到工作空间。 |

## 获取param支持的命令

* 获取param支持的命令，命令格式如下：

  ```bash
  param -h
  ```

## 获取系统参数信息

* 显示匹配name的系统参数信息，命令格式如下：

  ```bash
  param ls [-r] [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/B5jUqfzKTeKGj8xW93HK2Q/zh-cn_image_0000002843778297.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=72E7628418913DF738AF06B060004D87D3B8E6278FD27B99377EAA5F1BC5EA94)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/VqcOvpfZQ7-_opnF5Aj2nw/zh-cn_image_0000002815738506.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED4A76B5D79FC1E9DEFD2C681AD714ABBFC966541E94785C2E91760341309CBD)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/qPOCMFNaSrmMWEi6kbNeZw/zh-cn_image_0000002815578536.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=B137E0F77F3D4E72A637F5F2D7B5AACF74F488F028748427EA01E59C1589EEC9)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/iwE1QWcrTT-TiOUe6YO81A/zh-cn_image_0000002843858279.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A79F36E737D76043E577421C35D1A602FA9CE46E1B4E7A1281609511BC7D3E6)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/h04FiccLTgm2Hy12YkFCfA/zh-cn_image_0000002843778299.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD33172F46F9999E81A5A3A210004A6AFDEA1DEF760515A76B0C9A096E525AA)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/IZst5i8nTNajsG3sWWskrw/zh-cn_image_0000002815738508.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=3114E0BE0C70E7EFA55FD7CDB9AC74F2053E90E0AC76E6B3383486A3D2A50444)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/AnzRCs0rRd2U2GWjFljlbA/zh-cn_image_0000002815578538.png?HW-CC-KV=V1&HW-CC-Date=20261226T232829Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA492466C05BFA5926B911F4FE39746CC724DBFC3B9953FDC56C78EF2160FFCC)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述
