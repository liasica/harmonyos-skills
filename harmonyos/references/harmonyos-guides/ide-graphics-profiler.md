---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-graphics-profiler
title: GPU帧捕获工具：Graphics Profiler抓帧入口
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 附录 > GPU帧捕获工具：Graphics Profiler抓帧入口
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:25+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7d9d9551c51758daf4377163412e733c71d03a25269457593b2f1df85ef3a6d1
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/9PNc5LGCQxi7GQNXDWQx4A/zh-cn_image_0000002821823837.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D83CE1E726B672DDB22F12C501B9A68186EB3B78C1002366E07D0E912FA0FC9)
4. 在帧捕获界面拉起应用，成功建立连接后，Capture按钮点亮。设置抓帧数量，点击Capture按钮，等待帧捕获完成。
   * Scope：不可修改，默认为Frame。
   * Count：抓帧数量设置，范围为1-10帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/YTdUbv48TSSdeNe4q4QMAQ/zh-cn_image_0000002792863928.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D567EABA74C54531390E6D5FACE9EB5D6BB9E42A2A3576188F4870962660AD6)
5. 抓帧完成后，在下方显示界面中选择一条捕获帧，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/0q5MAOT7QlC8v4wRWSf-NQ/zh-cn_image_0000002792863926.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=437642A0B68E380370168B7427808A3EC6814D13FE1125E2C3169ED776E5FBE8)按钮，可自动打开Graphics Profiler工具解析捕获帧信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ORLAEgYiR26b3k7BaAgiLw/zh-cn_image_0000002821743831.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2029BB4B341F709B90E224019BB24075C6FB9F63B8F7B19B6EB0B4E6253B463C "单击放大")

   **说明** 

   * 抓帧文件名格式为：[应用包名] \_ [抓帧时间] \_frame [帧号].rdc。
   * Graphics Profiler工具一次只能解析一个rdc文件。
6. 若首次使用，需根据界面提示下载Graphics Profiler执行工具，并在菜单栏**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> Tools > Graphics Profiler**中配置工具路径。默认路径为：工具安装路径/frame\_profiler/FrameProfiler.exe（macOS中为工具安装路径/Contents/MacOS/FrameProfiler）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/2cFQpg6HRLOvEi0onARbOg/zh-cn_image_0000002821743829.png?HW-CC-KV=V1&HW-CC-Date=20261209T043925Z&HW-CC-Expire=31536000000&HW-CC-Sign=8593B185336D581CF33022B8B15CD55F52C3EEE0FDFECCADA87D14720DFECBC8)
