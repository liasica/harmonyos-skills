---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:bcc36b7209b8e348813f8a9080f7731cbf26e7e419e7a7c090b913e3186d54b0
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/l2HNlUvZQ7Sro2PGX9U-QQ/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE279FFF1829F6F45850C641DB3792E78F964580016A600EC014476F9A44255 "单击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/p4YgqbQ2S0mDI7-en6VnOA/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8B41B7C09851CC3C4DC389377A316B709E56B0963E5DD2B7C43B949DD9A0AE0)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ni5gba-vRmaIkBBdncW2gQ/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC701B814A45B55F4CAFCA0D64BCE0701485E206D1C0633B245E9B2CB4599EB1)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/vIPPhorJTZio9eyCOz91yA/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011635Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B07299768FF843A2B580C2E7AB9FCF41AFE5C70940A3B47571C9D4D48E323FF)
