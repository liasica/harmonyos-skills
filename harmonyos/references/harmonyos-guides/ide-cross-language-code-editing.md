---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:32+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:5d7b13f37514d96449d91b4941cd160c444c728f03dfa442f91b0cabe6e4e7b9
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/Ws2LKV17TY20Uw3GQh484g/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D8426C9C1D119B1CB441EA38C82847EEC588D3C60D1C9D45683060AEE4CE277 "单击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/g44IXv38TcyJM0Xsvv-Fig/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=06FD65F84FD9FCFF40222985700ACBB4AFC2A3001E5BB744AEC27B41BB8C3D0A)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/amQ-DkJXT8qBDYnuTVJ89Q/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF414B1B88DDDCBCF332B04C1BA782670DBC8D422672C88C608400757C5DB6B4)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/mwZvb8UMRcKDHXmfzMQzgQ/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261217T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBD5BEDA4D2CA94BAAC87EEB42C432CCF8A2C82F9D62E3B441AC355285E97837)
