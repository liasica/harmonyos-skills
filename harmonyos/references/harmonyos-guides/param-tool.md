---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/param-tool
title: param工具
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > param工具
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:13+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:cc5206e2b5fda309b6f9ce290eaf8c1ebfc5c28b0be44c2a82e3af867db6774b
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/dJBGbTf5Q_a4_DHd7Gc2WQ/zh-cn_image_0000002829747453.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=7781FEA58AF05A4E51A69E0BFFAEDD62115C408C4B530FB15C5427956B1003A7)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vG3DuRPbSQSvX9bzUqaQuw/zh-cn_image_0000002801307604.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB1B3F53BE43A5C1BBE180D0A1FD978CF8EC5EADFBE238EE57FD5929BA0724A)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/Q-SJc1yqSu6zmxJq0-3rOA/zh-cn_image_0000002801147656.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=18B0D34447FDC665A2DF42B68BDAD9082109618C56DE40A3788B2B158E32EA66)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Q8kK13wYTiuKB_K0OUqMNw/zh-cn_image_0000002829707515.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8796A728DAACB6625739153C86199515AF57793295DE77166508A6DD89E7D6A)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/os9MY9FdTTihQEww2Ef4vw/zh-cn_image_0000002829747455.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=E145FD861700A0D646E476D217509C3D3DED4C298EB869A5E123631800CD88F0)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/c12Kzx80QqiHiOT896Oi2Q/zh-cn_image_0000002801307606.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC8B94BF43B1083033F5BF50AB76B95B218B5782E1FC0923972697E3D7284093)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/nf9Sc31VTBKiB-mt5cvlqQ/zh-cn_image_0000002801147658.png?HW-CC-KV=V1&HW-CC-Date=20261209T043813Z&HW-CC-Expire=31536000000&HW-CC-Sign=A89B909CE171E6F65C3A1FC7536A2A7083375060169E3F623A83996E1B48593C)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述
