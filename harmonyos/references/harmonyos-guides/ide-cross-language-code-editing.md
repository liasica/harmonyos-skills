---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:43+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:68371d8e9809bc29863e2fb369a5d61de31b454bd699f1d42f8bc54d0b255a9e
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/6iKr3zt9R1SG7qKCjePFmw/zh-cn_image_0000002838591059.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=58F6C24FD9E972139A82DC6ABE90D4A4884F1574B5429A536FEEBDAF0484A89D "单击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/EldPCYKYTf2At8JgxjzPfQ/zh-cn_image_0000002838711075.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB84D0E5F1B73922C0694CB7AD6E0EF500EE43F6CFAF827DBB62667945169C8E)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/29iYpsbyRbSqpRCqop70lQ/zh-cn_image_0000002810431148.png?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=388A6790EA0130DE07EFAF4EAC79850688642121EDD8842318E2C126F7B6701B)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Qwm7fErqTT6JO-RM8Zz4EA/zh-cn_image_0000002810591146.gif?HW-CC-KV=V1&HW-CC-Date=20261223T001542Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE4B50474D42B849AB9A0AD6CD6851AB0F0D1A6DE9F285F291FD47EA49930449)
