---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-analyze-dump
title: 解析应用minidump/coredump文件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 解析应用minidump/coredump文件
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:18+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:1c1f9c7a80e353f0c6fa1b4cc119a140c087efb958819a163979442290e1e443
---

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH\_HiAppEvent\_SetEventConfig接口说明](hiappevent-watcher-crash-events.md#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW\_COREDUMP权限](permissions-for-all.md#ohospermissionallow_coredump)，配置方式请参考[声明权限](declare-permissions.md)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/CFFW63QsSSybXXU4SmVZOA/zh-cn_image_0000002793023912.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=469BAA67773F821E04F0C2169F07A68C84AF8BAF7E4DA87BB4014DF3E15AE023)
  3. 创建成功后，会提示coredump文件的保存位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/bRsFGCX4SDmhexWDO0Um8w/zh-cn_image_0000002793023910.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=878B0F06E80DFC5ACDBE686676E458BB1CAEE8C238EE736173A2DCC622B8C51B)

## 解析dump文件

1. 打开DevEco Studio的**Log**窗口，点击**AnalyzeDump**页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze**开始解析。

   **说明** 

   应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/zzaUjImVR2u2ssDQmSnXiQ/zh-cn_image_0000002821823857.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B8FA72ADD9CBF164073EF8805228F5F85A2EFDBF61C6D868A7808D99E0EFF76)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/8-v_o51ATLSCcY20wZopWQ/zh-cn_image_0000002821823863.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=8340F57EADF42906F3C3F757FD68CCF03ECA2D223AAECF17645DE32FF562DF5D)
3. 支持查看指定地址的内存，填写内存地址，点击**View**即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/RxLEZ5QsSO2dEqToVv0mbw/zh-cn_image_0000002821823859.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C776B1519AD2D0D76BF6D091BECC86BB0CD8894BDD079515AF9721EF2C34A82)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/vsGgZWupQICSFZRm33ICHg/zh-cn_image_0000002793023914.png?HW-CC-KV=V1&HW-CC-Date=20261201T092118Z&HW-CC-Expire=31536000000&HW-CC-Sign=D54F01781E5B0DF021671C6BF16895DD314D6DA752DD949FB22765B278A81E3E)
