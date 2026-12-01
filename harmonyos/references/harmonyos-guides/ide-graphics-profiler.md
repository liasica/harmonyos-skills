---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-graphics-profiler
title: GPU帧捕获工具：Graphics Profiler抓帧入口
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > GPU帧捕获工具：Graphics Profiler抓帧入口
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:25+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4b38a3cf7311cf418b60860a1a8c80fb4eb6c5073861e7999a3f09e8c5d594f9
---

Graphics Profiler（图形性能调优）是专为GPU分析和优化提供的一种调试分析解决方案，可帮助OpenGL ES游戏或Vulkan游戏提升性能，分析绘制和计算问题。从DevEco Studio 6.0.0 Beta1版本开始，提供Graphics Profiler工具的抓帧入口，该工具用于对HarmonyOS手机设备进行调试，需使用调试证书。

## 约束与限制

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 将需要分析的使用OpenGL ES或Vulkan API接口开发的应用推送到设备，并确认应用完成安装。
2. 在DevEco Studio顶部菜单栏中点击View > Tool Windows > Graphics Profiler进入帧捕获页面。
3. 在帧捕获页面，可配置Ref All Resources和Verify Buffer Access两个参数，配置完成后点击Launch APP拉起应用。
   * Ref All Resources：默认关闭，在打开此选项后，抓帧时捕获所有活动资源，无论抓取的这一帧是否使用活动资源，都保存在Trace中。
   * Verify Buffer Access：默认关闭，设置校验Buffer是否可以访问。

   此处为可选配置，配置与否均可直接点击Launch APP拉起应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/6mxbM4RAQQig7D4vdk36qQ/zh-cn_image_0000002821823837.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C8EF5AB9792390C23F208E20B770793B1CB7F4923DA1F696983BD104C4E58C1)
4. 在帧捕获界面拉起应用，成功建立连接后，Capture按钮点亮。设置抓帧数量，点击Capture按钮，等待帧捕获完成。
   * Scope：不可修改，默认为Frame。
   * Count：抓帧数量设置，范围为1-10帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/-whjdK9TToWYVrnvYgR3IA/zh-cn_image_0000002792863928.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=19D782B700D6989B6100620536831B67387EB27FE4488949AFB127025F76B5FB)
5. 抓帧完成后，在下方显示界面中选择一条捕获帧，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/qWj1fUGjSHaWHE_LBMbAyA/zh-cn_image_0000002792863926.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3365E33BA1ABEE53E1035CDCD15CC0A34DB8AF41C2D6D7BEBC91496AD19482D9)按钮，可自动打开Graphics Profiler工具解析捕获帧信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/-lt73wRxTAunwG06kA7hzw/zh-cn_image_0000002821743831.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD606FE88090E7D2A617AE73855A279BD15B33D4194B59402198AC37FD72EE35 "点击放大")

   **说明** 

   * 抓帧文件名格式为：[应用包名] \_ [抓帧时间] \_frame [帧号].rdc。
   * Graphics Profiler工具一次只能解析一个rdc文件。
6. 若首次使用，需根据界面提示下载Graphics Profiler执行工具，并在菜单栏**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Tools > Graphics Profiler**中配置工具路径。默认路径为：工具安装路径/frame\_profiler/FrameProfiler.exe（macOS中为工具安装路径/Contents/MacOS/FrameProfiler）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/njpokUibROu7okeHtIwwHg/zh-cn_image_0000002821743829.png?HW-CC-KV=V1&HW-CC-Date=20261201T092125Z&HW-CC-Expire=31536000000&HW-CC-Sign=C868BDC01DD17F98F55AC67FA42703F3D0CBEDEF889C805734F28D73F5238834)
