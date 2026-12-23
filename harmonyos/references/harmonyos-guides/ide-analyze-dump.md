---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-analyze-dump
title: 解析应用minidump/coredump文件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 解析应用minidump/coredump文件
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:45+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:87d17ab16f158181dfdf8b7645bf24827de3965b310448cc21a1e12aa12a74e2
---

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH\_HiAppEvent\_SetEventConfig接口说明](hiappevent-watcher-crash-events.md#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW\_COREDUMP权限](permissions-for-all.md#ohospermissionallow_coredump)，配置方式请参考[声明权限](declare-permissions.md)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/J9iCpuGuRee5gruuyTwVog/zh-cn_image_0000002838712185.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=C80F4ECCCB64F3A733EFD57EAA64641488ED46C6281E8051BD24F617E2F6ED64)
  3. 创建成功后，会提示coredump文件的保存位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/spAR8BX_S1KtKbTmlRDOwg/zh-cn_image_0000002838592163.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB211F0D5382A09D8429F8E6CB322A3FDE91829DA1AAEFFD2789E472C319B860)

## 解析dump文件

1. 打开DevEco Studio的**Log**窗口，点击**AnalyzeDump**页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze**开始解析。

   **说明** 

   应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/WS0n766dQNacLP_gOVrqlg/zh-cn_image_0000002810592252.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB9AD9A3751DE083F3B91159F9B72287E23AF3121E68E8544BE6E62989EA129)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Eircb9J2TbS2y8SgWLzFBw/zh-cn_image_0000002838712183.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=A039F968F29B9EF48148536BBB5A5AA2D4B367C4034FACAF97FFCA2E54C42C71)
3. 支持查看指定地址的内存，填写内存地址，点击**View**即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/x3S8G6S_Qmiuz-4Ms127Tw/zh-cn_image_0000002838712181.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE269BF8763013A7BC6807367D920FE24C49A36CA69FB56987118DC56CEA0643)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/MUNY2xveQ66fD3U_62GlDw/zh-cn_image_0000002838712187.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9210ABC1C770A70BD9C7854E28DE2BF8C16269F40A1631F76C938DFFA6A85418)
