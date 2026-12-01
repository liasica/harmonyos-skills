---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-import-so
title: 批量导入和批量移除so库
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 批量导入和批量移除so库
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:07+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:e4de2cdca872c53fdb42574c192b72e164451610f24411a09f40cb7710b5a5ae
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/5lcHPvnoStq2UKI7XFUYVA/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=899EAB61CAC643C3CDB55B5287CBB76569977F92048C3D08BCE6420F9B3D41FF)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/2Swm45rpSyu5yKrlDWamNw/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=765FA9BD1969FE7C3EECFB7F45001F4A9DFB85AEA012FF155B1696E1A2DF2206)
2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/cJ9p_PaoSYOlpnREc-0hiw/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE97AED7D73E49FECD14B2F4048FA6729DCAD66BAE1DF69058AF7EC129A7AAC6)
3. 在**External Libraries**上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ukg4lVWkRCaPYCmuJHe_iA/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C610B66C3B41662A034BE6FE12D928C5C765FD886A3C4ED32531F5CCE61495F)
4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/1Gl-sq7NSJWhQ1TvSNddAQ/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7A561393A8041D7997AD267959B4C40D40D956ADAC15E59ED626C5A5CDD4C3F)
5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/VqlDB1w8Rau7SPISPPY3EA/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=89628D992BF740B2C509B133D14CE9E6F137A2D98EF7FDAA11D441564E2B928F)
6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/1Vo1MiurSReWZtGrY-RyDw/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=C70C068125DDBCF6DFA60D07E3BFBAD7556BF376BBAC032DF8E98DA1A514F1ED)
7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/CCpMODoASlyXke9zEuGkIQ/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=800EAF06F88C3ECB5CAD9528EC6C2401B92BD391419F6E91FB0CB0775CD3B8DA)
8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/HY8m-bpeR8GoUSFYOTte_g/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=11A3C5695B7290105BA0C7D367CBA0497123B3472BFED3E57E224CE6E667A613)

## 批量移除so库

1. 点击左侧导航栏的****Project****展开工程目录，在****External Libraries****上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/UlIzcKEJS1OwusWp7j_W3Q/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C7F2BD432FBECAE40FC64E58F74E15F4C87B0F365C72FC246546DF7366881E)
2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/lLy-QbQ_QmeK2yzYnVw6cg/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25A92767267C44D0A891B8E6417440492417190843CA56BBED7F231C14FBD36)
3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/tiOXIUhZSqChr9GYH9hgDg/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7F7DDF63BFEF476D4094F3254626F72E6EC33E027215E27F43D6397A52CF929)
4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/TEzCfKgOR2u540jaerzndA/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261201T092107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2C99661DEFD061088BD68B17A6F44B8C6CAD84342CF1B83A2B9DE8B20CC5A45)
