---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-arkts-js
title: 查看ArkTS/JS预览效果
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > 查看ArkTS/JS预览效果
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:15+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1d6e4716d431bf38c3785650022e8662e345a638621ac29b0513e219ae8a3ed5
---

预览器支持ArkTS/JS应用/元服务“实时预览”和“动态预览”。

**说明** 

* 预览支持Phone、Tablet、2in1、Car、Wearable、TV设备的ArkTS工程，支持Lite Wearable和Wearable设备的JS工程。
* 预览器功能依赖于电脑显卡的OpenGL版本，OpenGL版本要求为3.2及以上。
* 预览时将不会运行Ability生命周期。
* 从DevEco Studio 6.0.0 Beta3版本开始，HAP/HSP引用HSP时支持预览，HAR模块引用HSP不支持预览，请直接在HSP内预览或为该HSP[设置Mock实现](ide-previewer-mock.md)。
* 预览场景下，不支持通过相对路径及绝对路径的方式访问resources目录下的文件。
* 预览不支持组件拖拽。
* 部分API不支持预览，如Ability、App、MultiMedia等模块。
* Richtext、Web、Video、XComponent组件不支持预览。
* 不支持调用C++库的预览。
* HAR在被应用/元服务使用时真机效果有区别，真机上实际效果应用不显示menubar，元服务显示menubar，但预览器都以不显示menubar为准。若开发HAR模块，请注意被元服务使用时预览器效果与真机效果的不同。

* **实时预览**：在开发界面UI代码过程中，如果添加或删除了UI组件，您只需**Ctrl+S**进行保存，然后预览器就会立即刷新预览结果。如果修改了组件的属性，则预览器会实时（亚秒级）刷新预览结果，达到极速预览的效果（当前版本极速预览仅支持ArkTS组件。支持部分数据绑定场景，如@State装饰的变量）。实时预览默认开启，如果不需要实时预览，请单击预览器右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/OSwTtSAYTGG0ciPshUGH0A/zh-cn_image_0000002821742751.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A9DA0CC6CAA5583DDAB19C651A39A0ECAB8FFBFAFC24AB6C2C27B390B1B1CB7)按钮，关闭实时预览功能。

  **说明** 

  开发者修改resources/base/profile目录下的配置文件（如main\_pages.json/form\_config.json），不支持触发实时预览，开发者需要点击重新加载![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/hsac3uPvRuqDGh_lZksaFQ/zh-cn_image_0000002821822751.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2CA8D09FF67C195A7A9C4A7673ED57B567C7C743B1F2C176D7BBD796015142)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/wZLujApKQ_yHJf8lVM3-4g/zh-cn_image_0000002821742747.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=107D37BFE80093A6443FA284C9DF9365345AE6595B43CF5C1DAA8A71FD53CA30 "点击放大")
* **动态预览**：在预览器界面，可以在预览器中操作应用/元服务的界面交互动作，如单击、跳转、滑动等，与应用/元服务运行在真机设备上的界面交互体验一致。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/0ojCgv3VS5-a29OPELz-sg/zh-cn_image_0000002792862850.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=57D874B26E37FCA8E7DD49B7720276754099059253993327AF890E773A764CCA "点击放大")

以ArkTS为例，使用预览器的方法如下：

1. 创建或打开一个ArkTS应用/元服务工程。本示例以打开一个本地ArkTS Demo工程为例。
2. 在工程目录下，打开任意一个.ets文件（JS工程请打开.hml/.css/.js页面）。
3. 可以通过如下任意一种方式打开预览器，启动预览。
   * 通过菜单栏，单击**View > Tool Windows > Previewer**打开预览器。
   * 在编辑窗口右上角的侧边工具栏，单击**Previewer**，打开预览器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/MxxsTaUvQMSZFai92Hyp9w/zh-cn_image_0000002793022808.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCEBB3E0A2A926B209001844B8FF9F58C95DE3F3D5E70E3D2CA054F1DC211D10 "点击放大")
4. 点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/5aAsiBYiQ4qaK8x-WbxB5A/zh-cn_image_0000002821822757.png?HW-CC-KV=V1&HW-CC-Date=20261201T092115Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FBC041183A0C83B4E90B728D9E2D552DF6B916898AB173E460BE0E424B50AA3)，停止预览。
