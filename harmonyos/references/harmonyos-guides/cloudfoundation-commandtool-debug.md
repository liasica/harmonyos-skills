---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-commandtool-debug
title: 调试周期性预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > （可选）使用命令行工具调试周期性预加载 > 调试周期性预加载
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:32+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:366cf53f52d09a548bc45abc9f9ca7fb801a517e8cb31077c3b47f82cad14830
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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/lQRQzaJRQqeA4g9scUuyCQ/zh-cn_image_0000002826512613.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C04BA1953E010B17828334222D907773DD3F21CB61DD727DD1C1F913969FD52)

## 切换shell环境

prefetch\_test\_tool命令行工具基于hdc shell调试，需要切换到hdc shell命令环境。

1. PC连接调试设备。连接方式请根据实际情况选择，详情请参见[设备连接管理](hdc.md#设备连接管理)。
2. 打开DevEco Studio，菜单栏选择“View > Tool Windows > Terminal”进入Terminal窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/_8MKZTHpQHOVf8gOpP_yMw/zh-cn_image_0000002798152618.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FCDB61D1F8300377B10C4C28C63EB0A02BA781A2275B8E73D931D8B76A64502)
3. 输入hdc shell，切换到hdc shell命令环境。切换过程中如果出现报错，请参见[常见问题](hdc.md#常见问题)排查解决。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_YjipERWSeOAQXqjR8tpkQ/zh-cn_image_0000002797992688.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3335E61B645405F7DA2E50E7DCE7BFFBF152751CA928FAE7C9E4CFE90A0CCEF9)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/GWSEmLJiRrec6VvbjcBGEQ/zh-cn_image_0000002826632555.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBDA632AB76EA210028C9DDF2CDF4E50077F5888D4745D0BE9680C1291CF10D3)
* 输入cf\_prefetch getcache -h，获取getcache命令支持的参数信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/dADhHVPNQtO6-TFOx-EjzA/zh-cn_image_0000002826512615.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=E44F2A2D36D526639BF008358CAA2AD60A0DEDC3D52D4774181E677A8497F802)
* 输入cf\_prefetch getcache -m <bundlename>，立即向云侧请求获取一次周期性预加载数据。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/HQetXtX7QWyx6lZL-DxrOw/zh-cn_image_0000002798152620.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E1421EB2A2EB222D4D459B665F81525D942886C638E7989B3EC2EB0AF05684)

  **说明** 

  如果返回结果中的“fetch data timestamp”不是当前时间，则表示仍为上一次成功拉取数据的时间戳，此次数据拉取失败，请参见[异常场景](cloudfoundation-commandtool-debug.md#异常场景)排查。

### 异常场景

* 链路不通，例如无网络情况；或周期性预加载配置不正确。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/yS2UCy21RvWny03dIO3bxg/zh-cn_image_0000002797992692.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13E41B31419D32D69AA9CA57849A58362CC5CCE67337A235E457A98355FB8A8)
* 命令行工具内部错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/snXtmqWIRZa2U1ErhTH-2Q/zh-cn_image_0000002826632557.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=525F7BE6D63077E6BD6E31244D9972502F868FACCA89ED2EFF52C68E30CD5DC9)
* HAP包非debug调试模式。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/3ferYdn2TVye76QjFWAXMA/zh-cn_image_0000002826512617.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D15D06303526F46EE73FB7B62E2214B4FD364922671F509C23D7116BF1E8BD5)
* 应用包名输入错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/XUnlQoe9QlOsJCO-C40tDA/zh-cn_image_0000002798152622.png?HW-CC-KV=V1&HW-CC-Date=20261201T092031Z&HW-CC-Expire=31536000000&HW-CC-Sign=EECF8BEDC00E399237F9953327C41BDB520B8D6D46BE132843B17B7675147B9D)
