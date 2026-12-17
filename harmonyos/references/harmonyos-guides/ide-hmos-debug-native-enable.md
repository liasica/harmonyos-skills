---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-enable
title: 启动调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 启动调试
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:f4810e7b76c2e65026bb7ac49e94f7ef8ec2be4fc80c4822f2e8d1f938722dec
---

支持debug模式启动调试，启动调试前选择对应的设备进行调试，可参考[debug启动调试](ide-hmos-debug-arkts-debug.md)。

在启动调试前，点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/TfC1ssglQKm0xvDhHF0ghw/zh-cn_image_0000002810327202.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F71528A776532ED1C23A48A30B9B367482FB3130108266BEEE22E8CA30B97453 "单击放大")按钮，在菜单中点击**Application**并选择相应模块，点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qzeOZb7aRAWqTNiw-Ye5Bw/zh-cn_image_0000002810167220.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0B516641AD5A1C5E3889D0B279C35980220FB7C784E03C906F23496AEC66824)按钮打开配置界面。在**调试器**中选择**调试类型**为Dual (ArkTS/JS + Native) 、Native 或Detect Automatically，设置调试代码类型为C/C++。

**说明** 

Detect Automatically类型会根据当前工程是否为Native工程判断是否启动Native调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/zL6av3UbTfaF5rZcPpfb5w/zh-cn_image_0000002810327204.png?HW-CC-KV=V1&HW-CC-Date=20261217T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C5D6BBE868734A8BAFB54D6C2C4CFE3D156BF37A76556F5A000CE25AC877402)

**调试器**中还支持自定义以下配置：

* **查看静态/全局变量：**勾选**在变量面板中显示静态/全局变量**，调试过程中变量列表会展示静态/全局变量。
* **符号表路径：**在**符号目录**页签，点击**+**，可以添加符号表路径，即带有调试信息的so库。例如，您可以先编译带有调试信息的so库，然后将其调试信息裁剪掉，在设备侧运行无调试信息的so库，调试时将带有调试信息的so库路径添加在这里，可以实现对该so库的调试。
* **预设调试器命令：**在**LLDB启动命令**页签和**LLDB附加命令**页签中预设lldb命令。在**LLDB启动命令**页签中的命令会在LLDB调试器启动之后立即执行，在**LLDB附加命令**页签中的命令会在LLDB调试器成功attach到进程之后执行。
* **日志通道**：在**日志目标通道**中设置LLDB日志输出格式，以冒号分隔的条目列表，每个条目都以一个通道开头，后跟一个以空格分隔的类别列表。
