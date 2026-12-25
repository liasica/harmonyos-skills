---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-commandtool-debug
title: 调试周期性预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > （可选）使用命令行工具调试周期性预加载 > 调试周期性预加载
category: harmonyos-guides
scraped_at: 2026-12-25T08:00:27+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:27f0e468e5a88846891f6e9b33dfac179015657c71637ef5ca959cd7fbb221a7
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/B3ublXKwQWedd4WYuXpU8Q/zh-cn_image_0000002812585992.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B1E8EAB592541CDE01D5CC0E0D2A5CD06BD0F020E88DB95DC5AD24D05EB864)

## 切换shell环境

prefetch\_test\_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](hdc.md#设备连接管理)。
2. 打开DevEco Studio，菜单栏选择“View > Tool Windows > Terminal”进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/9y6MvhT6Qqeda8ARIFdH1w/zh-cn_image_0000002812745996.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=9948B04D6AC45E10BB2782201B9427FA4C2C8DC8D0B96F231410F65377A2189C)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](hdc.md#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/KmAPy0x7QMiYixq14Bvmwg/zh-cn_image_0000002840745839.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE140A132B5EEC5C3CE41B4B67813D89788DCBFF38D20456A4DF9BA42C94253B)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/63-auUxtSAm0jGSZCIYTuA/zh-cn_image_0000002840625849.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=70BDB7A62CD2A126C9E39D8CD523296E18918EA4B2C66EA2FD4A7727F3848EB7)
* 输入cf\_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/37-1xGSTSA22BcJzzKGMng/zh-cn_image_0000002812585994.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=0974F581685BD118AA78DAE81F9250607806DA922553FEF6C4F317AAE4D1C8C1)
* 输入cf\_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5KaetFNXQsmp_s5o4os6Gw/zh-cn_image_0000002812745998.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B9256EB18414379C78E7AD75DFF0F9B2A43E4C606737A8BBCB0CA1431FDEF02)

  **说明** 

  如果返回结果中的“fetch data timestamp”不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](cloudfoundation-commandtool-debug.md#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/7wq3jkwuTKS8p0i9i7WcgA/zh-cn_image_0000002840745841.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9B0A5D97AA35CCA5839ECC08516A5162AF9FD293855703530888A868C702CB6)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/zt5JGi4ZTam2f5SjmLXXvw/zh-cn_image_0000002840625851.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EDCC32149D7EE6A254DF7A8B54C6A4C1FF8740DE9CCA8DCD56E183FCB3D779B)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/V1nqIe8JRG6ASvuAOaG6mw/zh-cn_image_0000002812585996.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1392756693B90E16212083540F869D0C9004E7C637B3650088351F8BF100373)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/WaPuFrUXQFGN0p_EguJChw/zh-cn_image_0000002812746000.png?HW-CC-KV=V1&HW-CC-Date=20261225T000027Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFEAC2136AF8CB7EACA20833A21262865484EFD64A7CA233D63927D7E6BAE4A3)
