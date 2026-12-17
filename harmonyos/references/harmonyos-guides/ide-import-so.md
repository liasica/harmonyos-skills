---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-so
title: 批量导入和批量移除so库
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 批量导入和批量移除so库
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:25+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7b340f7bc4411c35e5514b464afd1684797b46e713a7fd13a9a4b0c6ff5713e8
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/ak-P2X5mRreedlrzN-LHPQ/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AD85D49D2BAD0490C00D9DAC8D857134C155161D56E6D559DA60B335373F84A)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/tpHeRxQERTqbeyse-Arw6A/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B4BA6DF20832D2348B6089532E0F875BC1CEB5DAA80EE39EDF4FA23553CE8CD)
2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/RC5hM2UOQp6L1H0yMdeQqg/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAB344F9D46B66BA9F00FAED65A3227AB33E163982125ED51338EB7EBCCDA1BE)
3. 在**External Libraries**上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/mJwqkDPETIubM5mSmKxHYQ/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=958F858A3592D68EBB9ADF7C7E2B55A249E1E332874F2B2B90FCD4AA4EFDDA93)
4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/MmAMeV_qQmevuqsdcdebuw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=2862F5F2D64B3F4475D056FC899DC63893BA2EF9BB3AE7F65FC69F80AA6B59B4)
5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/G4RlfaOrSEC5-RLt4O8eRw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3B9754369D367CDAE527F9C1E7AAF78329043D98C968413023F58AC14573A33)
6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/BgJ-r85KRtqKsGxJ1Np3xQ/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=B47A5BB9AA66DBBA8639B075BBF8B36ABA761B654C540C4F25E2ADB804E17F56)
7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/sT3sAIcNSWiNcwonfPTO6Q/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=A75830B7ADE450950E5C7CE6D731A9010F8A4D75CD79B675B5459F15D5488482)
8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/7vXRuaHoQ6KG3ABQQ8o1Kg/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=900336A8EEBFFC75C387B6D3C29844532E62E653A21C5C80EC2F5BCCAE99FB7D)

## 批量移除so库

1. 点击左侧导航栏的****Project****展开工程目录，在****External Libraries****上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/oXx7dRZMQOyhOeu1yCUFCg/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=6793B227C287FF42C67D8D5AAE7C6B29CBB7D84B8487A2BD97B43173A6628D28)
2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/HRGqXGHPSlCfQ5w2azvHYg/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EF9536EE63278AA29684EF6C3FF9454E856BC570DB6F7CA2AA372021674F1AC)
3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/imUah7NbT9efTIFPb55MxQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F0FAF3069FB4DC060BBEF3A75DE5081EBEC7DF924CC414FC1B6EB1B3B877BD)
4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/95VNVFWySmqkJ9_OUir97w/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261217T232725Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD5D03722D22B8CAE79B6D8AF4CEF312CBFE28A1908F711E73BC699D0D8A22F)
