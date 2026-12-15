---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:58+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:98117823e9261bd33655f843bf22d4fb2581077b89c0d075f8fa52c70c511279
---

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

HSP只支持在应用内共享，不支持跨应用共享。

HSP及其使用方都必须使用[模块化编译](ide-hmos-hvigor-esmodule-compile.md)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/n3jBSlmKReGzVdJWBCHvhA/zh-cn_image_0000002798591128.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC039A155261DC817631DB2CB1360B66FBEB597F4F2013082AFF11EE283120E6 "单击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/p8Bhbwl5Q5-PGtBb0mgbyw/zh-cn_image_0000002827190967.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=8675372CB81AC1DA25A79AF9EC95F0CBFBFDEC3829167F922455241E41E59BE3 "单击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/7xOZpfXfRzav8JzVRCgy7A/zh-cn_image_0000002827031017.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5439BB631CEA9E5B6BFB2AA8C705090DABC303530E23F296F5B408DCCAC133F "单击放大")

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-hmos-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](../doccenter-getting-started/in-app-hsp.md)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建****模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/lJ_xU01iSnOP6vYWOdqnmQ/zh-cn_image_0000002827031015.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=853BC66A1408C14F0C94173DBF5296586354E5D914BE1CFC9EBE0C387B9345C6 "单击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/Kwxp_FKmQcmklQ79_ZHwBA/zh-cn_image_0000002798591126.png?HW-CC-KV=V1&HW-CC-Date=20261215T145858Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCC31C21A800A34BAA570F77E3F91DE16B1800213E057D5D6CED9E97D9E2A847 "单击放大")
