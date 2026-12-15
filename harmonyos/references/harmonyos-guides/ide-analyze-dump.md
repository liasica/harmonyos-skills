---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-analyze-dump
title: 解析应用minidump/coredump文件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 解析应用minidump/coredump文件
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:1c4f2c7376e800030f080f7003daa1a105f358d68fa522d453a4c31d5c98af71
---

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH\_HiAppEvent\_SetEventConfig接口说明](hiappevent-watcher-crash-events.md#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW\_COREDUMP权限](permissions-for-all.md#ohospermissionallow_coredump)，配置方式请参考[声明权限](declare-permissions.md)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/rBTcFlBwSU2VtDf7EiGaVA/zh-cn_image_0000002793023912.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DEFDBE8904BED15F606C76DE75F6D4CF55BA21931D5A8EDA577B7F3F5272012)
  3. 创建成功后，会提示coredump文件的保存位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/n8EoIDj6RO-fGSIoD9gPvQ/zh-cn_image_0000002793023910.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9348F0CAE8F47D532879D0E9461AF566EA8E7B547F2358294BEB34ED03B780)

## 解析dump文件

1. 打开DevEco Studio的**Log**窗口，点击**AnalyzeDump**页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze**开始解析。

   **说明** 

   应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/rPPdo_c8R3WmDNK7X94pfA/zh-cn_image_0000002821823857.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C243814DF00C6CE50635E90957210D8B89386F2EB7D3A94E368FA30F2F9740)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/2plbOTtiTY2N7Nr5HlAQwg/zh-cn_image_0000002821823863.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8F8C22B1DDA853075BE5AF368D4D9816020FA70489E8EA0FB572C9622962EAC)
3. 支持查看指定地址的内存，填写内存地址，点击**View**即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/-CnMWyc_TNunZ3ZAWqVAlQ/zh-cn_image_0000002821823859.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D8538FA78F2A90E38DBD2BE52B167809577DC76D3FBEE085C63B0ED68D8872)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/l6g24HeKRQ2AkubsHS9oEQ/zh-cn_image_0000002793023914.png?HW-CC-KV=V1&HW-CC-Date=20261215T145847Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DD2517C886F72DAD6573D4749030754AB8FB45637491097DA3FF22FE779CBEE)
