---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-so
title: 批量导入和批量移除so库
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 批量导入和批量移除so库
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:28+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:58b7fff0ffc5aac4fdeaa7975d8c7b16e6934e96a3df08a98189ea1b84ce41c1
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Y6R25rAWQO2IcjOle09wpw/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=925BC4DC7694703FDAA91BC41D76C0A834BDC2B24A6CBB36FD3129CDF3FC1E1B)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/uMFERhSqQxC-eX-PWEGTUg/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F1A7ABD721B7C770E80817454A63CEA40116A45F0929BCBC1729AE1332F5AF0)
2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/JsFra4RjT9CbPIjDSb0TLA/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=20B3540F19175FFB2FA0AA722FCD2A1A7281E9BD3A8F30BF208B9AB7EA00C52A)
3. 在**External Libraries**上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/2lDFE2k5TQ607lDL8r1Hww/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=A06EFE9AE37741A5C00E73D4FA5C55A4244F578717F093C7E879151AC9D4DDA0)
4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/7Yj23ypGRaWaHGbczPvOYw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7B927E6633B3B54FB8899199680714F1A573E27DEEC06DD7DB84C3BF47AB0C4)
5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Nb8opIACQYOJfqJEg7c5bw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=81EF9178BC0E6E9A706D092B411C3517FFF4237A89BD0B4AEF8F1741767019DA)
6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/s9OZSBIYQHuoY7nxcG2mfw/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B588BB358DDAAE7BCA526CB7488894DBBE453358CB2D1CF4F4949D690D4D035)
7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Ph0PF2AoTTuVrB32VAyT6A/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF644FD53FBC1F07FA841512112C9C3A044D032AFBEC864D75A5DDB59DFAA01B)
8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/qyIi2TdZSD-aZfG3uFfpeg/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D5F92C3F045E05D27AE16C97CB3D57F812CE05E4785717B25ED37041B868BC)

## 批量移除so库

1. 点击左侧导航栏的****Project****展开工程目录，在****External Libraries****上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/4MMYPqyYSz2Ukvgt4IxQ1Q/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E9B5118AF971C92BC6142AD94F2BD804C445794872D1707888BADCB533ED965)
2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/3YbTx3YNTWa0RIlMyFu6HQ/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EC7B0606CFD29482FE7AA52356B1A483B1E254B65F329A063D3FEB53BC8F392)
3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/G8QqH1sXRmSL2jzzetuw2w/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF634E97848998EB83E00F5B099A4B89D085D5AF21C0E88472A7A290BFD4A9E7)
4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/R6onfWMHSXSW2ZuPidI-_A/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261230T011628Z&HW-CC-Expire=31536000000&HW-CC-Sign=A57BF250F18FB36AAFCD4A882EB621F44ECBE033E289A2B123AAF49D3C0026E8)
