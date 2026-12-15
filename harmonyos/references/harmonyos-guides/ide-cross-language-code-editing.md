---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:45+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:783df55859e6992f3951a4121e97f6754dd6e9b53b4128189fc727cf82e14bd1
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/3jy1wM8AQ-m4jVcn2M0iCA/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=E786ECC2EE3BFCEE00CA19B6EC5A2F817198E94FEDDC423C982FD615308FF872 "单击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/xoBS7JynTHGJ4H_OEfyZGg/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DBB9ABFF67A2BF25D7C73D6F3C5FD198A5A930F41A688267135E48340A5F67C)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/yfaU8MSEShSfCnFOtasmBQ/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=657C27D77C4A824ECBC2AE2C3F37ECF43423FA3AC130D86D6525B0F3D379BD48)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/Lbil7Ao8Squh2eJ1bo7lQw/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145844Z&HW-CC-Expire=31536000000&HW-CC-Sign=84876582D6C32623F5672E092238A5774122A885C4BD2D43EB5F9F98520A043C)
