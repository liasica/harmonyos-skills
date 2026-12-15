---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-faultlog-cppcrash
title: 查看Cpp Crash（进程崩溃）日志
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 查看Cpp Crash（进程崩溃）日志
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:47e2776bf311e8710072319e5a5b4a37cf52bd73a5489d160b04bca969f67668
---

从DevEco Studio 6.0.0 Beta1版本开始，支持对Cpp Crash类型的FaultLog，进行结构化展示和日志过滤。

1. 打开FaultLog窗口，双击cppcrash日志，**Fault Info**右侧会出现**Fault Analysis**页签。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/umDn7VEISZmJhIA9zVf5cA/zh-cn_image_0000002792862836.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0F1EE0A14C096469BF6EEBE492D51F4CFB969D7B6DF4E5CAC8DF5C18292474)
2. 点击**Fault Analysis**页签，会展示结构化的日志信息。
   * 页面上方的字段对应了FaultLog中的字段，具体对应关系请参考[字段说明](ide-faultlog-cppcrash.md#section4735122283511)。
   * 页面下方包含Stacks和Logs两个页签。
     + **Stacks**：展示线程的堆栈信息，具体请参考[查看堆栈信息](ide-faultlog-cppcrash.md#section145813141354)。
     + **Logs**：展示FaultLog中的HiLog日志，具体请参考[查看HiLog日志](ide-faultlog-cppcrash.md#section656352444818)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/X8FIjrHfRbifpyC64pgMIg/zh-cn_image_0000002792862832.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DFA677AC3AE8464E8BADBC84286A84F60DB62311FD85EE8718EE346DF88CE65 "单击放大")

## 字段说明

**Fault Analysis**页签中的字段和FaultLog的字段对应关系如下。

**表1**

| **Fault Analysis**的字段 | 说明 |
| --- | --- |
| Occurrence time | FaultLog发生的时间，对应FaultLog中的Timestamp字段。 |
| Analysis time | 触发日志结构化展示的时间，即双击日志文件的时间。 |
| Frontend | 是否是前台应用，对应FaultLog中的Foreground字段。 |
| Bundle name | 包名，对应FaultLog中的Module name字段。 |
| Device type | 设备类型。 |
| App build number | 应用构建号，对应FaultLog中的VersionCode字段。 |
| App version | 应用版本，对应FaultLog中的Version字段。 |
| Device model | 设备信息，对应FaultLog中的Device info字段。 |
| System version | 系统镜像版本，对应FaultLog中的Build info字段。 |
| Abnormal signal | 异常信号，对应FaultLog中的Reason字段。 |

## 查看堆栈信息

Stacks页面包含了FaultLog中的堆栈信息，并以线程为单元进行折叠，点击展开按钮，可以展开对应线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/ClqyjeV5TKq1yMUpdTg9YQ/zh-cn_image_0000002821822739.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=05D2CA55B4F36ABD66E343D77C20F9B4DCB55F6A2A14381030F7E0428DD0B391 "单击放大")

图中标注1的勾选框是展开应用堆栈，标注2的勾选框是展开系统堆栈，两个勾选框一共组成了四种状态，具体如下表。

**表2**

| 勾选框勾选状态 | 说明 |
| --- | --- |
| 1、2都不勾选 | 展示所有线程，线程处于折叠状态。 |
| 1、2都勾选 | 展示所有线程，线程处于展开状态。 |
| 只勾选1 | 只展示应用线程，线程处于展开状态。 |
| 只勾选2 | 只展示系统线程，线程处于展开状态。 |

## 查看HiLog日志

Logs页面展示了FaultLog中的HiLog日志，支持日志级别的过滤和搜索。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/LPxRAUNAQySGgqegKwBbfA/zh-cn_image_0000002821742743.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=81D3B2ADB77E70D526B406E079C6DFE3D14AFFCEDED1D7908E1157F510F57C57 "单击放大")
