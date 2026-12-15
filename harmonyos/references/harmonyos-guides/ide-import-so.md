---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-so
title: 批量导入和批量移除so库
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 批量导入和批量移除so库
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:38+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:22d3ec59a559eecf577517f16a465247ecb93fb236759f4d7af302109d6c8d77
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/a0mzrvv7Rz2-L0iw4XMOBw/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=0426E42FAF40984A6DB0998A637DF682B1832C08F3EAED5FC1B668A55E78D8E5)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/6shi3_6MRGSBZAEZ_XrgWQ/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=C59B8FECB665E904AC31D93ABC426FAD67A5C296C07231405A77291BCDCFA128)
2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/4F3HZIgcTse6EmE_YAX5dw/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EBB534F6731CA8F5FA8D5A448BAE98E3955836C8335F51F073947E0AB6CECA2)
3. 在**External Libraries**上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/hPxA0O8wST6TGqrOH8QTFg/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB098E0FFB51DE94D346E72EFA3816B5D3FCE992436350001AFE085410C55FF6)
4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/davrFIkgSTWVPRCvfT1-bw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB8470ABB655F27F0B3F63EBC8D45C4F6A7DB8C1F7F2703A09F5B2D8488827E0)
5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/gdWWWrdzRgC-wlbO_4SQWw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=80ABA06FD3332896161DAD063D36725951A68DAF0C5B8DD005737AD9D94866A2)
6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/NxELzO_2SKekqD24C0c1fg/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D8C4F61DA36F514C9F5EBA68336FFABC2E377FC8704C3C014AB9537C22E9048)
7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/xAsFGjnNSJaSg3E5jguOLQ/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=58069A2A4FC58216354163D1662D722DDB55F3BAC8E944001B0AAE13EB96E023)
8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/gf5GvrDoTraZCEyMRVM5AQ/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=48141811358E5D5028845287D1A1EBAC753B46D7C7FF0BEA05079FD2A5470B1B)

## 批量移除so库

1. 点击左侧导航栏的****Project****展开工程目录，在****External Libraries****上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ErlJhbncT-y90x_wMe5p_w/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=B763DA89BC08692DBB8E14EAC419DAEC71D47AFF54F29B52BBEA7FFF74FD10D2)
2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/VgtltVggQtG0vwB5VUrKXA/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4443ADEADCDB57D5BCFFD036319B39D2BE0C5B4B8AC922F845E46E2DA7AD9F7)
3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/14dyBcquR6KC1wPJsijKsQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD566101F20797EE9D72C708C78EBAEC33908D16A5F4AB60621FFD9A94E25488)
4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JEPxBmw0RouuXPoltJzc4w/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261215T145838Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4DBE6B8A466055DAAC48DB758E1E20C2D89F032B43E00E2B92CDBF6A5166377)
