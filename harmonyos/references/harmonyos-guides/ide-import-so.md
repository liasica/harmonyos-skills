---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-so
title: 批量导入和批量移除so库
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 批量导入和批量移除so库
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:bcae6e41a07efb599a1e7cb31daf7682b7f70efeec210d47d7cba4da6a87088e
---

从26.0.1版本开始，DevEco Studio支持批量导入和批量移除基于CMake工程构建生成的so库。若当前工程引用了其他工程模块构建的so库，开发者在当前工程中批量导入so库后，可直接查看so库的源码，实现代码阅读、断点调试与问题定位等功能，避免在多个工程间来回切换，提升开发效率。

## 使用说明

导入其他工程模块so库时，DevEco Studio根据so库的CMake工程的构建信息，将so库的源码关联到当前工程。

CMake工程的构建目录中需包含compile\_commands.json文件、CMake File API的请求文件、CMake File API的响应文件，具体说明如下：

| 文件 | 说明 |
| --- | --- |
| compile\_commands.json | 编译数据库文件，用于记录每个源文件的编译命令、头文件路径和宏定义。  存放路径：构建目录/compile\_commands.json。 |
| CMake File API的请求文件 | 用来通知CMake在配置阶段所需的构建信息。  存放路径：构建目录/.cmake/api/v1/query/codemodel-v2。 |
| CMake File API的响应文件 | 由CMake在配置阶段自动生成，以.json格式文件描述构建系统的结构信息，提供给DevEco Studio解析，实现代码阅读、断点调试与问题定位等功能。  存放路径：构建目录/.cmake/api/v1/reply/。 |

执行如下命令生成compile\_commands.json文件和codemodel的相关文件：

1. 在工程目录内创建构建目录，如build\_ohos。

   ```screen
   mkdir build_ohos
   ```
2. 创建CMake File API的请求文件。

   ```screen
   cmake -E make_directory build_ohos/.cmake/api/v1/query
   cmake -E touch build_ohos/.cmake/api/v1/query/codemodel-v2
   ```
3. CMake配置。

   ```screen
   cmake -S entry/src/main/cpp -B build_ohos -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_TOOLCHAIN_FILE="deveco安装目录/deveco-studio/sdk/default/openharmony/native/build/cmake/ohos.toolchain.cmake" -G Ninja
   ```
4. 编译。

   ```screen
   cmake --build build_ohos
   ```
5. 构建目录结构如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/14DCwNg9S669ZX4FbCg_8g/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1AB5C46F38B1468230EBE891484583E7789CAE1D92A3F0A242AD91EFBC3B77F)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/2owR071uQJy35_S_qWi5GA/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=E81D4242A7728135C37FD8B7E52E860386CAE0EF0088C86CD074BFF1CF7A9A6F)
2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/69tVtL3FQaeLFHRgIz623g/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB98734CE31E861CE39D6179A6A7AC4A2E6D87BB6110723D16016BBC4F26670D)
3. 在**External Libraries**上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Vn2-LoBKT32gaObtV3mXOQ/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=C046286B8FEC10995069C39BBF65F8CD993EDE6F4EBBEF2C1009D03C3B11B71E)
4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/hX5O9bLaRx-cCDR7wQH2GA/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=442589E475B11D56EED6442C9A94252205ED1EC7E2E478AC744AADCC47053C37)
5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/XdiRcHeMTwGO0v2BijUmYA/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A3E829B005CEC8F87C5B31574DA26C3BBF41AB10DEBEBB9A9305161688CB8C)
6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vZPQ97z_RaqnUgttYRpyDw/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B7C6C0A688F00692BEC62C67C2EA38C9F4698589606E46B878ACFD417DB70F3)
7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/RBdZHsK0QGOcXaWppsWaWg/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=A90332070BB4D81750080E73F9FE1F5B10BF743A243E5EE7BEF993F80BECCB7B)
8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/z8QTY4p-TIi0m72SuiiNgQ/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBBC5BFC2C9A058CEB94A92164C9EEEFA27DABA367E5CB795915D65517CFB2ED)

## 批量移除so库

1. 点击左侧导航栏的****Project****展开工程目录，在****External Libraries****上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/pJcCcADqSI6mqvGbAWpZNA/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC531B7DEF8A9CBE1C3A0924EC23D948727E743AAEC0DFEC72EF26718E3722D5)
2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/DRWBX3_TQcaiPb45fg_5jw/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A4615B160DE416C8FE8059D159A3BCBB25D0EE48979E3A4F9606D087D90F1EE)
3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/WYHUfMWiTTmay6GTBUvWrQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=63BAE8C20C876C2BAA43642112AC813151D4DBFF7536335E43C3A2001FE65A22)
4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/e8rGDj9VS6e2iLKlLif4rA/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCC53A4EB8CFB89EA0D35F72E9BB7AC3661DFD417DDB9518040CB4322B8F8F50)
