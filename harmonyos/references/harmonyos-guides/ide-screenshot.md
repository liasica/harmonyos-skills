---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-screenshot
title: 截屏
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 截屏
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:7f474c0010d92b054467fe10c212fa501c975e6ff2ad01363dd8600b16ba8e72
---

在调试过程中，可以通过多种方式截取屏幕截图。

## 通过DevEco Studio截屏

1. 连接真机设备或模拟器。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/a_VFMyUrTua-eDKFX10rPw/zh-cn_image_0000002793023534.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8535DBEF59E79A6AEC3AE3BCD92075AEC0A8A309619F8FEF7497CC541A58BD05)，即可截取屏幕截图。

   截图的图片将直接显示在DevEco Studio中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/UuXWa8QjQ6SA5TmisXWurA/zh-cn_image_0000002821823475.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=66745F7B23445955BFB5AE79AD9C99A78616E64093B0DC7D86A6D44C93988D3E)
4. （可选）在图片显示区域右击，选择**Copy Path/Reference...**可以查看截屏的本地存储路径或者在菜单栏下方查看本地存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/uKQI7LebQYa0caHuOpwPYw/zh-cn_image_0000002792863566.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=066EFD3C5B1C4042DCC2B547762B2EFC6DA1D7D56DAAAF2C4FD542E3A4F3F080)

## 通过命令行方式截屏

hdc是可以用于调试的命令行工具，通过该工具可以实现截屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

```bash
hdc shell snapshot_display -f /data/local/tmp/0.jpeg  // -f参数指定图片在设备上的存储路径，如不指定，会在命令执行完成后显示图片默认存储路径。
hdc file recv /data/local/tmp/0.jpeg  // 将图片从设备发送到本地目录，本示例将图片发送到当前执行hdc命令的目录。
```
