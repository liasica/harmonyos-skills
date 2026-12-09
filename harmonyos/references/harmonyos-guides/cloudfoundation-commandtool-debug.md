---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-commandtool-debug
title: 调试周期性预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > （可选）使用命令行工具调试周期性预加载 > 调试周期性预加载
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:38+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:77a2b412379bffde1dbd1eeb16e1832fb9ce3a860277eaa77260df4c3e3937af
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/bGhKctDCTMOo-OvPcBuudQ/zh-cn_image_0000002829747901.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=457B6441E83918A31E2CA15446F46D346668E73833EEEC9701462C3513D99579)

## 切换shell环境

prefetch\_test\_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](hdc.md#设备连接管理)。
2. 打开DevEco Studio，菜单栏选择“View > Tool Windows > Terminal”进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/i0_iD8XSQzm56wqur0rnqg/zh-cn_image_0000002801308048.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=C577504F4A8B6AE7F17ED72E8C07098D29F86047299956A80574BF33691A3436)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](hdc.md#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/-ve1rNt4R3mZnNyAHUr6XA/zh-cn_image_0000002801148106.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3CFF6B380A0180B525566AEBE3FED80A7E5A25EB3E5D3B377204ECF4FA360C4)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qyry2hcyTSG9sLqcarmD_g/zh-cn_image_0000002829707961.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=86AF1FA29495223FEF9BC60106FD7A0E5CC8AAA068B23D359B0BF66469315701)
* 输入cf\_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/c4qhDjSVTdeOqsTUUYwV5g/zh-cn_image_0000002829747903.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=890FD0EF62747A22D315CD4027D2A57A2219F6341B5C6AAC80E3B8E387CF75BC)
* 输入cf\_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/vnnXWHx0T5258hMWxVTLxw/zh-cn_image_0000002801308050.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EFE097118C3820CCF10F4AB8B3B1CF2EEA1DE60C75C532F4ACA09CCE278397D)

  **说明** 

  如果返回结果中的“fetch data timestamp”不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](cloudfoundation-commandtool-debug.md#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/YEO9dJz2SmegZVI3ZT9XKw/zh-cn_image_0000002801148108.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77F5CDF38E115340E5F9ECAD29994D887D75FBC8904724990B7E344B556F8A8)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/Gpmrlq90SkasFYvyZYI9Sg/zh-cn_image_0000002829707963.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=93DD670530B4DEF98BD4210D9F07E212CDA73B393D75A664E41ABFA1BCAEF057)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/mshpHprERr2B6WV30rFjKA/zh-cn_image_0000002829747905.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3A302902C7D446B08C2BC2D7ACA3B8902F89E80DB63019578C79D3A063394D9)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/3CumiKswTJC8kq-VDmE5SA/zh-cn_image_0000002801308052.png?HW-CC-KV=V1&HW-CC-Date=20261209T043838Z&HW-CC-Expire=31536000000&HW-CC-Sign=241EA70BCA3954FB7AAC79D70546E1D37587465C756FDDDEC7A9956AD99F19CB)
