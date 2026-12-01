---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/param-tool
title: param工具
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > param工具
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:04+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:4c39436cfcdb18a835dcdeaa5bc38e9eaf9e1ae56711b34f971e55d749e6416a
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/0J5T0wkKRviBOyyVe0BzPg/zh-cn_image_0000002826512175.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E54D8696E20C48BAF5792BAD1B12E8D6B37484F787CD85FFCB7D49F8190892)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/2BMAXXGLSWuHw1SC6xY3wQ/zh-cn_image_0000002798152176.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DD89791936FB57CCE8E2CF5DFC4D6E3B366A5596D3D775A4EF0DC3BB00CE235)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1IL3Q84qQSOqbqtsNKJ3Tg/zh-cn_image_0000002797992250.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E5C62F0A26E1BCA727E12E270EA54E4F4A5D470CE07C192965B2B0674A0A07F)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/LtpXRMe4ROKo-ranGHCkJQ/zh-cn_image_0000002826632117.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=559175FA3F83B41062384CC1276C03EDD1D4CF9D0A7F985D29047254F18D8431)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ePA31OIZRMeltExDvaaXDQ/zh-cn_image_0000002826512177.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=75B2E0ECA235E9C80E5435F0C37D0ECD36D5C28D1AD062AC56E5A1C12B56C18C)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/dycU3W9qRpW4vjyoVaQWfQ/zh-cn_image_0000002798152178.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=55877D0DE9D350A25456618E03412E86D7D3972322C3DBF0FD95D2B111B04B78)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/sNRrapgYRkypqz52OwJiTw/zh-cn_image_0000002797992252.png?HW-CC-KV=V1&HW-CC-Date=20261201T092004Z&HW-CC-Expire=31536000000&HW-CC-Sign=49B24F83D0E5631A16249E2431719A0A7BE826B2C1FD7C521A9ACA057D69F640)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述
