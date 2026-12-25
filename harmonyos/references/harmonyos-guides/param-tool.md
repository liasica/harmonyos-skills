---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/param-tool
title: param工具
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > param工具
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:03+08:00
doc_updated_at: 2026-06-12
content_hash: sha256:b1457d996ed0db69d5064d22591136fbbf96f2f669640c295f32a23b40b3ccdd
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/e5dFqjlSSWGcxbanbxKbjA/zh-cn_image_0000002812585552.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECABD879BC1202B021011AC31F4B510B46B66CEBB4BBFFE778D8D9717AA47587)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/iFFKnZJISliXeR1T1CUAgg/zh-cn_image_0000002812745556.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA31E6AEB63D1C7602F92AD812F9BCAA061BD26081ECB243C8FE09F8E58DBF0C)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/AOsoJAgbTVyIV40OtlvQ9A/zh-cn_image_0000002840745399.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BABB7495C6C0ECE3BC5C02A5FAEFEC84A5841A5574E2315DFEAC2B61186F796)

## 获取系统参数的值

* 获取指定name系统参数的值，命令格式如下：

  ```bash
  param get [name]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Uzj2CUdyRM-mcuDMd8PP4g/zh-cn_image_0000002840625411.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEB7D27B830CC62B17EFB4029F7501BD8DFC86B1C5D7FC58B3F679E7E553CE7B)

## 设置系统参数的值

* 设置指定name系统参数的值为value，命令格式如下：

  ```bash
  param set name value
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/_GX4L8ylSAiytLU1YGh8ww/zh-cn_image_0000002812585554.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4F9DBED11770B78A6FE47568FF14CBF9BC08D622CEB2254DC27A353ABEF0C26)

## 等待系统参数值匹配

* 同步等待指定name系统参数与指定值value匹配，命令格式如下：

  ```bash
  param wait name [value] [timeout]
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/WIFDWVtMTB2cvF87YOiTzA/zh-cn_image_0000002812745558.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A625F3AC5BB649BB0FA6B2D15936FFA20ADFB55858EB961DE072724823EE679)

## 保存persist(可持久化)参数

* 保存persist(可持久化)参数到工作空间，命令格式如下：

  ```bash
  param save
  ```

  **示例**

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ytKou_3lQkaJ-d3-PVybbQ/zh-cn_image_0000002840745401.png?HW-CC-KV=V1&HW-CC-Date=20261225T000003Z&HW-CC-Expire=31536000000&HW-CC-Sign=290945AF7F4824447B9D6EE998196DDBBA78D3C9894B03BB6756D27E895CEE15)

## 系统参数错误码说明

**错误码说明**

错误码详情参考[系统参数](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/subsystems/subsys-boot-init-sysparam.md#系统参数错误码说明)文档描述
