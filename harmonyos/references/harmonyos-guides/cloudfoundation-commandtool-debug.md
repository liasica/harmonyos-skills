---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-commandtool-debug
title: 调试周期性预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > （可选）使用命令行工具调试周期性预加载 > 调试周期性预加载
category: harmonyos-guides
scraped_at: 2026-12-19T07:28:33+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4ae0a08ceb6f189e823854fe61f12fd371e90fd3d26c229348e90708d134bdb7
---

prefetch\_test\_tool是为周期性预加载功能提供的一种命令行工具，开发者集成预加载服务后，使用该工具可以更方便、更高效地进行周期性预加载功能测试和调试，提高开发效率，同时确保预加载服务的平稳运行。

当前命令行工具支持的命令集如下：

| 命令名 | 描述 |
| --- | --- |
| [getcache](cloudfoundation-commandtool-debug.md#调试命令) | 提供获取周期性预加载数据的能力。 |

## 调试准备

使用命令行工具调试周期性预加载之前，需要完成以下准备工作：

* 您已在开发者联盟官网注册账号并通过实名认证，详情请参见[注册认证](../app/hdc-registration-verification-0000002722787594.md)。
* 您已在本地安装DevEco Studio 5.0.3 Release及以上版本。
* 手机/平板终端设备的ROM版本已升级至HarmonyOS 6.0.0 Beta5及以上版本。
* 设置HAP包的“Build Mode”为“debug”，且已[申请调试证书](../app/agc-help-debug-cert-0000002283256797.md)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/wV-sHpO6T9mgzCDbwamvgA/zh-cn_image_0000002838524743.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=880C899FE555392403561CE0228F7393B55F3205104BD9F210ACE32FF547FC10)

## 切换shell环境

prefetch\_test\_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](hdc.md#设备连接管理)。
2. 打开DevEco Studio，菜单栏选择“View > Tool Windows > Terminal”进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/a4DhzVkbR6SLXVKHDQH3dw/zh-cn_image_0000002810524842.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C241DEC8D224A783196EA2143E686C434A8CBDA7A2D27B7FA253E3A8AF857D)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](hdc.md#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/ujl2EZGCT2CVhGAFk8maiA/zh-cn_image_0000002838484775.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21595577AD28379FB7190336F4EA5C119966C2F4770230DEB5D23BC8F678BB4)

## 调试命令

命令名“getcache”，提供获取周期性预加载数据的能力。

### 命令格式

```shell
cf_prefetch getcache -m <bundlename>
```

### 命令选项

| 命令选项 | 必填(M)/选填(O) | 描述 | 示例 |
| --- | --- | --- | --- |
| -m | M | 应用包名。此处的包名需要与您在HarmonyOS 开发者中心创建应用时配置的包名保持一致。 | cf\_prefetch getcache -m com.huawei.hms.xs.test |

## 调用示例

### 正常场景

* 输入cf\_prefetch help，获取命令行工具的使用说明。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/1-RcZk_7Q4SFoJ3r8HCZGw/zh-cn_image_0000002810364848.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90EA9EBCB3C01C3920881DC5D4E5A5225833A3E532A8EAD716E90899D46DE02)
* 输入cf\_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/P_91olUGQEWnjE4kV5fOvQ/zh-cn_image_0000002838524745.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDFA10E52D0861FECCB57E3D722F5028D39A01B99ECCB6BB579CC705AF28F710)
* 输入cf\_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/F9OCd1ETQJqYvYIUdpDPRQ/zh-cn_image_0000002810524844.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=57C2C888C97144433EB65DCBADECD7A53BEECAB09440C230A7C0151CD0758862)

  **说明** 

  如果返回结果中的“fetch data timestamp”不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](cloudfoundation-commandtool-debug.md#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/7Hm4JRoKQ_6sFoNa2TWL6Q/zh-cn_image_0000002838484777.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=97BBA02E1FB034DCF0B6F40CBB5CF9175FF4642212CB67AF98817A20C779039A)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/K6sGGtorR7KKZTMKhxm6Yw/zh-cn_image_0000002810364850.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=967BD3F34721937F5A9C229E2E23781FD65044D36CF7B7D8479379CE9E79B0F6)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/6yNdokiaSx2QJWt-d6BAOg/zh-cn_image_0000002838524747.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB84CB2FDA00CF506D744D1F86BE8AE013C1A2E9D2A649F94FB88B3F33263F3)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/NzMhwhWpRlqzS0b8MOHV4w/zh-cn_image_0000002810524846.png?HW-CC-KV=V1&HW-CC-Date=20261218T232833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE45B9C55EDB0F3592B5F70CD47ACA7EC79D01D8B789BF84AD99C1FC4EFDB30B)
