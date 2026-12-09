---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-code-editing
title: 跨语言代码编辑
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 代码编辑 > 跨语言代码编辑
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:16+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:fae6abe30047e1fd309191d2d2330401c5129d05cf1e34720212350e91f85975
---

## 生成胶水代码函数框架

DevEco Studio提供跨语言代码编辑功能。当开发者需要使用NAPI封装暴露给ArkTS/JS的接口时，在C++头文件内，通过右键Generate > NAPI，快速生成当前函数或类的胶水代码函数框架。

1. 检查当前C++的entry > src > main > cpp路径下，是否已包含napi\_init.cpp文件。如不存在该文件，请在头文件（头文件支持类型：.hpp，.hxx，.hh，.h）中，将光标放置在任意函数名/类名处（当前支持bool，int，string，void，float，double，std::array，std::vector等参数类型），单击右键选择Generate > NAPI，生成胶水代码框架文件napi\_init.cpp。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/M9JFfDyjT1Gwr7RwxMy49g/zh-cn_image_0000002792862914.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CD9CCD03A69E1F73E63F646EFED4742D4CE5CE8741B35EBEF3A248E65833E68 "单击放大")
2. 若工程中已存在或创建完成napi\_init.cpp文件，请在头文件中需要被调用的函数/类名处，单击右键选择Generate > NAPI，将在napi\_init.cpp文件napi\_property\_descriptor字段中分别注册对应的函数/类的信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/qnd2WYuDRrOjwYf1Uw96Tg/zh-cn_image_0000002821742821.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5CEF67942A3A54B9698B9A333A98FA9D230D4C2F41D6AC0ACEC0FD09EEB91B1)
3. 在napi\_init.cpp文件中TODO位置，补充相应的功能实现代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/fV_k_6nmQ02zSCoiQWPOhA/zh-cn_image_0000002821822827.png?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDECBB3F723602DA40D97EAED3907017AEED2D45467E406CBA85E68351EAD5BC)

## 跨语言快速生成函数定义

当前支持在跨语言的d.ts文件中，通过Generate native implementation功能，一键生成C++文件中对应函数定义。

将光标悬浮在未定义的函数名处，在悬浮窗中点击**Generate native implementation**，或点击页面上出现的红色灯泡图标，选择**Generate native implementation**，生成函数定义。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/G0X4MshoTai_u1NNiRYJIw/zh-cn_image_0000002792862912.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043916Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F1BD808E3EBA2D5CAB5F087DECC0DB068CFB1935806377988A978EBF8D2CE5)
