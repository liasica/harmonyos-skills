---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-analyze-dump
title: 解析应用minidump/coredump文件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 解析应用minidump/coredump文件
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:38+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:a0d64521b1049fb713c43964559cd5f80d9561ea5ccd696d082a165843a0a363
---

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH\_HiAppEvent\_SetEventConfig接口说明](hiappevent-watcher-crash-events.md#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW\_COREDUMP权限](permissions-for-all.md#ohospermissionallow_coredump)，配置方式请参考[声明权限](declare-permissions.md)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/6HfA27mDQvqeWWcAV08zmA/zh-cn_image_0000002793023912.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B8E11BFCEB89900347797381F109CE092E9144C7C73F3742498CD7D75BDD09E)
  3. 创建成功后，会提示coredump文件的保存位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/hhK1WrcjQAiW3Rg186FCUA/zh-cn_image_0000002793023910.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E73F5EAD4F0E106CCE325F360425D6B127425B09C2767C85FCF5479AFB4199B)

## 解析dump文件

1. 打开DevEco Studio的**Log**窗口，点击**AnalyzeDump**页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze**开始解析。

   **说明** 

   应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/sL9OJqjjQ9-ef1uHemG5vQ/zh-cn_image_0000002821823857.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=A855AA5F1F7277B4446ADB9E3E5BEC0F3FFB25805C07C6C255791F8183D9D1A2)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/6oT7D_3mTS6IZ72sfinleQ/zh-cn_image_0000002821823863.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AEFBDD59398D5EAA0BA05BFF17AB45AF1ABD8BCA57AEB27D66D39B4703223CF)
3. 支持查看指定地址的内存，填写内存地址，点击**View**即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/aIOOfQOYQ4OtcLHnTcLZcA/zh-cn_image_0000002821823859.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=C76DEA9EA2A4FF9B7E6D8C39A57ECDFE0F98E4E9738AF19D8E3902D99EA3FF3F)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/Z_5ob22iSU2sE46pgP7RJw/zh-cn_image_0000002793023914.png?HW-CC-KV=V1&HW-CC-Date=20261230T011637Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F9EF3C9E6F9D1C7F58D72988838F9878FB971CBECE33856A76AF66B96DF59E0)
