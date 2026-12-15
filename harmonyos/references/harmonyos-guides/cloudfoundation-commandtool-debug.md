---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-commandtool-debug
title: 调试周期性预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > （可选）使用命令行工具调试周期性预加载 > 调试周期性预加载
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:07+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:0b9526ea85966c2ffa2a80ee2daabb4cd496849077f67adfb0f9cb338f1efb81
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/A04xUKvHTsy2XVA3GNtasQ/zh-cn_image_0000002805986378.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD7734D80FE58FADF8DBA507CB7FF8EEB2A4172F4C24ADC621F362A66CF36FE2)

## 切换shell环境

prefetch\_test\_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](hdc.md#设备连接管理)。
2. 打开DevEco Studio，菜单栏选择“View > Tool Windows > Terminal”进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/_t24Qj5SSpWRuYLaj2ue0Q/zh-cn_image_0000002834466059.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=783941767A81F393758CA8DE968AA2744DD63F7902BEF06042367E24C66E5CCD)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](hdc.md#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/nIJcuFEzS2uGoqQMWRiPlQ/zh-cn_image_0000002806146308.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD38F7A79D85244A6B474ABE7EE8D6B23A45FCCA718DF704289EB825695A2290)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/deuYUARKR2CvNRdGzJ1IUg/zh-cn_image_0000002834386067.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E46B550FD3F2D31C874558343C45D06E9134BC4FAAC5D9C610F6AAA6AE850203)
* 输入cf\_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Q5OjfP5AR3a_0tnfXZVK8A/zh-cn_image_0000002805986380.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3DF0562CFF9FB543157D73968209BC454360D56FE5B011B7E14C3714459FD0B)
* 输入cf\_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Gs6w3-X5SgeFnjh2tCfsew/zh-cn_image_0000002834466061.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E03AECDA4EB67D62C62EFB94A647598F5BE4970683B5462DB82AF86F4D1E3A3C)

  **说明** 

  如果返回结果中的“fetch data timestamp”不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](cloudfoundation-commandtool-debug.md#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/xYcPqjPjTrO6TPmIMIH03g/zh-cn_image_0000002806146310.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E0E89A50429E09E0B5EEEE4E4B58235D39B3CC2F6D93E0D16892CACB5D925E8)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/ou2Tu0P4Ttm-1fD1eYoJwg/zh-cn_image_0000002834386069.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=B078FE08EC22C37325E0A5497E28F6820E92BCC3060A9088D822C9FF7C986530)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/cbI3oqHeSnWgycCv8oLuZA/zh-cn_image_0000002805986382.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C91215CA49BBDB6DAF765100DA21B3C665527E4088286EDB25CAD7DB14F01B4)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/NeN2EKJDSKa1gyvv2WyBXQ/zh-cn_image_0000002834466063.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A8659C08EA945A4F07CE1E1E7A0E9F480BE1510CE54FAE217485B3DF1347119)
