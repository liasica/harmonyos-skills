---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hsp
title: 开发动态共享包
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 开发环境搭建 > 工程创建 > 模块管理 > 开发发布与管理共享包 > 开发动态共享包
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:30+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:8250bac90eee28d8fad701a6e5e0873d2b370ec0dbf0dbac740e267fa11b3d42
---

鸿蒙电脑DevEco Studio支持开发动态共享包[HSP（Harmony Shared Package）](in-app-hsp.md)。在应用/元服务开发过程中部分功能按需动态下载，或开发元服务场景时需要分包加载，可使用HSP实现相应功能。当有多个安装包需要资源共享时，也可利用HSP减少公共资源和代码重复打包。

**说明** 

HSP只支持在应用内共享，不支持跨应用共享。

HSP及其使用方都必须使用[模块化编译](ide-hmos-hvigor-esmodule-compile.md)模式。

## 创建HSP模块

1. 点击菜单栏选择**新建 > 模块**，在工程中添加模块。
2. 模板类型选择**Shared Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/qeqd2FwoTo-q9ieBW3YNRw/zh-cn_image_0000002820685367.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=A81E522FD3E358C68B4F28B90F39E215E3DEB03949E4E23A9E01DDA42DE7E027 "点击放大")
3. 在**模块信息**界面中，设置新添加的模块信息，设置完成后，单击**确认**完成创建。
   * **模块名**：新增模块的名称，如设置为sharedlibrary。
   * **设备类型**：支持的设备类型。
   * **Enable Native**：是否创建一个用于调用C++代码的模块，勾选表示创建，未勾选表示不创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/e-1t7jMURemULLPwjI5Kzw/zh-cn_image_0000002792005658.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=41A8ABDAB8FF8241A0FD6F2C0973D7C740AAD6F3EA80E87D8FA6A45D97BD7150 "点击放大")

   创建完成后，会在工程目录中生成库模块及相关文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/8W2feDYdTD-siroRCyI59g/zh-cn_image_0000002792000870.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=582B5860637212EC6AFB22D782401FBF3C95A41E7BD4380E1A7A277A572F8DDB "点击放大")

## 编译HSP模块

**说明** 

如果HSP未开启[混淆](ide-hmos-build-obfuscation.md)，则后续HSP被集成使用时，将不会再对HSP包进行混淆。

参考[应用内HSP开发指导](../doccenter-getting-started/in-app-hsp.md)开发完库模块后，选中模块名，然后通过鼠标右键点击**构建****模块**，进行编译构建，生成HSP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/bKNeIIqBT7ub0M99tZCPNw/zh-cn_image_0000002820680837.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=64B1C31776DEB75511AE3BBD060EFA93A36EAF2414BF81FCB7F7DC9E75C9ED85 "点击放大")

打包HSP时，会同时默认打包出HAR，在模块下build目录下可以看到\*.har和\*.hsp。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/NVTOKR9rQ_mN0N2MXjoJXg/zh-cn_image_0000002820720845.png?HW-CC-KV=V1&HW-CC-Date=20261201T092130Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ADD05CB5E17BE37D557C15C25512D0B054FF0C613E92D52407FD2E51EF7B407 "点击放大")
