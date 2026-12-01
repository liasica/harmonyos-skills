---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:15+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:a23e4e5f15b85985e8878632f8391ee58911bfe6021026e5faaaa4eef74f3c0e
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/8-XnJduEQ_KQgJqSx1-cnQ/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=61B70CF5F79B6E3BE4107A8334D9F813A1ABE3734679809C1E12B15E5381AD49 "点击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/3qE2yw_ITb6kbwz6rz0v5g/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=757C72ED617DF9C7E851404616D6BC281C9236843F93F99434C855A47BAFD077)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/yRJ6ko79Tf2XCVikEwJNeA/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CDE63DC0555DE6AAED9A49A33A003260AA28F912FEE3C726033217B0F531D5A)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Fm-ENc-CSteHP3d8a9cYXQ/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=83BC541F77787CA1B877EA1DD1D378B66DB5E909675513C43DC0AFE492DDE242)
