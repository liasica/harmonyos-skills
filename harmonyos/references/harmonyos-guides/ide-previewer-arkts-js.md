---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-arkts-js
title: 查看ArkTS/JS预览效果
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 界面预览 > 查看ArkTS/JS预览效果
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c9713e2e52478f1935fb847a0514e451ddb96d1c3d0851f617adaa884715b9a9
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

* **实时预览**：在开发界面UI代码过程中，如果添加或删除了UI组件，您只需**Ctrl+S**进行保存，然后预览器就会立即刷新预览结果。如果修改了组件的属性，则预览器会实时（亚秒级）刷新预览结果，达到极速预览的效果（当前版本极速预览仅支持ArkTS组件。支持部分数据绑定场景，如@State装饰的变量）。实时预览默认开启，如果不需要实时预览，请单击预览器右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/PbN9fWJ-S3-zhqK0pYXeaw/zh-cn_image_0000002821742751.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C21018466E9BBDE2457C35F66B23B0EBEF7E9A53BE8C9654C82F0C0AF88EE9D)按钮，关闭实时预览功能。

  **说明** 

  开发者修改resources/base/profile目录下的配置文件（如main\_pages.json/form\_config.json），不支持触发实时预览，开发者需要点击重新加载![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/_7u3RYs_R_ihVS6xuJY9ig/zh-cn_image_0000002821822751.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C96867D54E1815408A0465717975977E8216883A4FEC723D996CB1C0BA9D4D)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/XT864s-6TFG4LpfssDfeng/zh-cn_image_0000002821742747.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC2449A497015B1FB632F8B8C22999F2CD36545B581C40140F8CD330F049D78E "单击放大")
* **动态预览**：在预览器界面，可以在预览器中操作应用/元服务的界面交互动作，如单击、跳转、滑动等，与应用/元服务运行在真机设备上的界面交互体验一致。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/7JY12ns0TUy7pcso3d9FYw/zh-cn_image_0000002792862850.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=2591A317A5401A8D1540D8B6502072AAFC8814954671CC78A9700DBF4EA1713F "单击放大")

以ArkTS为例，使用预览器的方法如下：

1. 创建或打开一个ArkTS应用/元服务工程。本示例以打开一个本地ArkTS Demo工程为例。
2. 在工程目录下，打开任意一个.ets文件（JS工程请打开.hml/.css/.js页面）。
3. 可以通过如下任意一种方式打开预览器，启动预览。
   * 通过菜单栏，单击**View > Tool Windows > Previewer**打开预览器。
   * 在编辑窗口右上角的侧边工具栏，单击**Previewer**，打开预览器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/9JktTViVS72sp7Y8Ps-1Bw/zh-cn_image_0000002793022808.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB897AF65207D8688F147CAB374514FA539681DF0FFF81F137ECED544354803D "单击放大")
4. 点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/7Mvl_dDQSsCdDmsUA8dj1Q/zh-cn_image_0000002821822757.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6DB5CAC965652AB4FAE4C05F62BE78C37D69C4E28FB10AF60E33446A1F03CF1)，停止预览。
