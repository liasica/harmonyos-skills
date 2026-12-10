---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-analyze-dump
title: 解析应用minidump/coredump文件
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 日志与故障分析 > 故障分析 > 解析应用minidump/coredump文件
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:9c1875aafea6479678e87d2dca83ee69f299b534b415692ad07b157b22af7599
---

从26.0.0版本开始，DevEco Studio支持对应用minidump/coredump文件进行解析，展示堆栈信息，帮助开发者快速定位问题。

## 获取dump文件

* minidump文件：获取方式请参考[OH\_HiAppEvent\_SetEventConfig接口说明](hiappevent-watcher-crash-events.md#oh_hiappevent_seteventconfig接口说明)。
* coredump文件
  1. 应用需要在module.json5中配置[ohos.permission.ALLOW\_COREDUMP权限](permissions-for-all.md#ohospermissionallow_coredump)，配置方式请参考[声明权限](declare-permissions.md)。
  2. 在2in1设备的任务管理器中右键应用进程，选择**创建转储文件**。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/tRiDlLMzS3eYYWyPdiyI9Q/zh-cn_image_0000002793023912.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=541C4421B17B9611A3E76F03E8C7F23C122DB5FA8BB17986F0018D9CAA8EBE24)
  3. 创建成功后，会提示coredump文件的保存位置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/hW7dDC2SSC-FjusWo2FrvQ/zh-cn_image_0000002793023910.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D94C095CFD7761C5E2A42B025199274FF64F01EBA28C6C9271A269CF74794ABF)

## 解析dump文件

1. 打开DevEco Studio的**Log**窗口，点击**AnalyzeDump**页签打开界面，选择要解析的dump文件和带调试信息的so目录（默认是模块下的build/{product}/intermediates/libs/{target}/{abi}，其中product和target默认是default，{abi}是设备CPU架构类型，如arm64-v8a），点击**Start Analyze**开始解析。

   **说明** 

   应用产生的dump，需要借助同一次构建生成的so文件中的符号信息才能解析。若使用源码变更后重新构建生成的so目录，可能会因符号不一致导致解析结果不准确或解析失败。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/_ll6eGdkQLqcbD5Je6rP3A/zh-cn_image_0000002821823857.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6A34F74C75022551A4C87259795D7AA59F930BEF812E7FA298E2B356970C21D)
2. 等待解析成功后，默认会展示异常线程和对应的堆栈，展开堆栈可查看变量信息，支持切换查看不同线程的堆栈，点击堆栈中的超链接可以跳转到对应的源码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/74ovKb62TOuzMl_XumR-TQ/zh-cn_image_0000002821823863.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=613D8A13B90D6EA613577FA67D4D7D866569DB97201CA21A16CDBBE8112E929C)
3. 支持查看指定地址的内存，填写内存地址，点击**View**即可查看。也可以直接右键点击变量查看内存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/2IXYiaaqQ8SNAiEaZeQXBQ/zh-cn_image_0000002821823859.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CEAA9EDC5BF81D239E537407F842F6128B3F8E45F08514A913EBC680BB0C199)

   点击**Settings**，可设置进制、偏移量和展示的内存字节数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/FOZAgzUvSIiyO1H9EIu7dQ/zh-cn_image_0000002793023914.png?HW-CC-KV=V1&HW-CC-Date=20261210T084748Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB3E15937D4E1AEC46EF93B1FB218143A2C8A86CAC0F23055F5F3EA7CB37A2FF)
