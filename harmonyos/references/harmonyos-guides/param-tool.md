---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/param-tool
title: param工具
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > param工具
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:04+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:7361fe2d1310b290dc30f1630bf70d17dc327941e1325c8df1d801a1095a53c3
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/6tB5KeJ6Stiw5Jnsn1BEbA/zh-cn_image_0000002838524305.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B89A7CC7A4611EB2D95B0E02E279A85C482013AA76C7A668BE6C72573857401)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/dp6WPVTXSJaqmLXtET8LOg/zh-cn_image_0000002810524404.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A8C662632C37E1D8FB34EB747273A1EBB4B8175AD6FF9CF2C1491316530DD1E)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/u1kI9UIBQH-3FIBY211-eg/zh-cn_image_0000002838484337.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=42DC1EC056213A02248665EEE55974390AE0F6C259AD546F3D1326DFD2380C7A)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/heI0VHkmSEWeK4ndKcqIAg/zh-cn_image_0000002810364410.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6412A25CEECA4B071755C17CE523A46080D5E2E2EB6C82B8DBD5A6E8EBCED0C)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/5LHDR8QTTkqHG7l0mBxkaQ/zh-cn_image_0000002838524307.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F1459DDB0460547EEEB331360D060B01A6CEFA725CC5FACA18F76986AC5108D)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/p-GjuOZzTGGGaflxFTCT2g/zh-cn_image_0000002810524406.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C3FECFB43C49B7A202F384C1D3520CA4C4ACB037A8F08D5809D10A0DC2CCEBB)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/yJ-Pdl95QtqbIRt8ReLSeQ/zh-cn_image_0000002838484339.png?HW-CC-KV=V1&HW-CC-Date=20261218T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=8025D0306039D8882DA1B87D26EE79BC6E64169EC3C84FC8CA4EEE798933E1E7)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述
