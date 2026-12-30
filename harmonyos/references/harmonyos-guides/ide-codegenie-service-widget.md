---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codegenie-service-widget
title: 万能卡片生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 万能卡片生成
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:45+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4f84cfbebed9bc561f779b7874d2c749a325624061f9967dc0de9b8d67aa0ec9
---

基于AI大模型理解开发者的卡片需求信息，通过对话式的交互智能生成HarmonyOS万能卡片工程。

## 使用约束

1. 建议从以下维度描述卡片需求：

   |  |  |  |  |
   | --- | --- | --- | --- |
   | **序号** | **建议描述维度** | **说明** | **举例** |
   | 1 | 卡片用途 | 卡片的用途/业务场景，比如电商购物、娱乐、生活服务类等。 | 例如“电商购物卡片”、“娱乐类卡片”。 |
   | 2 | 卡片功能 | 卡片包含的组件，如图标、标题、按钮等。  组件的状态信息，如图标主题、标题内容、按钮显示的文字等。 | 例如“新品上市主标题”、“商品搜索按钮”、“热门电影子板块入口”等。 |
   | 3 | 卡片尺寸 | HarmonyOS官网提供的四种卡片尺寸：1\*2（微卡片）、2\*2（小卡片）、2\*4（中卡片）、4\*4（大卡片）。  卡片尺寸为非必选项，AI会根据前两个维度描述的信息，智能选择效果最佳的尺寸。 | 例如“2\*2尺寸的卡片”、“中卡片”等。 |
2. 当前不支持在生成卡片预览图后，继续描述需求进行增量修改。

## 万能卡片生成

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式进入卡片生成窗口。在窗口输入万能卡片的需求，并点击发送，根据模型提示进行多轮交互，不断完善需求。

   * 在对话区域输入"/"调出命令，选择**Service Widget**。从DevEco Studio 6.1.0 Beta2版本开始不支持。
   * 在输入框左下角的下拉框选择**Service Widget**。DevEco Studio 6.0.1 Beta1版本新增。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/hUbfDQAASuySWC1tC-w_VQ/zh-cn_image_0000002792862918.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5A1BC05802287D75D6838E24A662E54C352B2429979DF13F832B5ADAF618126)
2. 需求描述完成后，可以根据提示信息进一步细化卡片尺寸、用途、展示元素等，以及预览卡片效果图。生成效果示例**：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/owMD_VvVSBC_sAeQSlP0Dg/zh-cn_image_0000002821742823.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9C6B6528AF4D368EF53B40D566DA6B4657AF75F719AE957454B47D4B66C3A89 "单击放大")

## 万能卡片保存

1. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/nVS5YZT4Q3--eU-YevLkxQ/zh-cn_image_0000002793022878.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABDA55AEA7305EE660856FAFDECFF7E73AB77667B1DF891EE8E1740BA5F9942B)，可查看生成卡片的UI代码、配置信息和下载静态资源文件。
2. 保存卡片工程有两种方式：

   方式一：使用代码/配置查看窗口的“复制”、“插入”或“创建文件”等按钮，手动保存卡片代码和配置信息。

   方式二：点击“保存工程”按钮，自动保存卡片工程，卡片代码、配置、静态资源文件等会自动保存到工程对应目录中。默认勾选保存逻辑代码，逻辑代码用于配置卡片事件及卡片数据等信息，具体请参考[自定义配置逻辑代码](ide-codegenie-service-widget.md#section17840955102711)。

   **流程示例：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/Qh8FX2m6QjyG5o5dQM22Tw/zh-cn_image_0000002821742815.gif?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA5BECFC876EA6FF3BB9B468D034A49E1B1DED80DF430884CA155C1B9DCC9AF4 "单击放大")

   工程保存完成后，工程中会新增如下卡片相关文件：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/pLahR2B5RU6WeIe3GGjB-A/zh-cn_image_0000002792862908.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C905E859EA17F2040647537CACDB4BADD220BCBA91EFF22AA604B6C59760C3C "单击放大")

## 自定义配置逻辑代码

逻辑代码包含实现卡片数据交互和卡片事件两类。

* 卡片数据交互：触发卡片页面刷新。应用工程生成的卡片数据交互，可通过数据库或网络请求两种方式来触发卡片页面刷新；对于元服务工程生成的卡片，数据交互为通过网络请求方式触发卡片页面刷新。
* 卡片事件：使用router事件跳转到指定的UIAbility、使用call事件拉起UIAbility到后台、使用message事件刷新卡片内容。

### 目录结构

在module > src > main > ets 路径下， formcommon目录用于存放生成卡片的逻辑代码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Z5ljiILjRUiL3WaotyOXGQ/zh-cn_image_0000002821822823.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC44E05B08C0A75EB06C0DDEF850860D0C0AA8FD9F2D14E18C2F12A2A92DA19 "单击放大")

* formsetting：存放用户可配置的文件。
  + formsetting > formdbsetting：自定义配置以数据库方式进行卡片刷新的相关参数。
    - formdbsetting > formdbinfo：存放包含卡片信息的Info.ets文件，可在Info.ets文件中，添加卡片刷新所需要的具体的数据，后续会读取该文件并将数据存入数据库中。
    - UserSettings.ets：可以自定义卡片刷新时从数据库获取数据的规则、数据解析规则、message内容刷新规则。
  + formsetting > formhttpsetting：自定义配置以网络请求方式进行卡片刷新的相关参数。
    - formhttpsetting > formhttpinfo：存放包含卡片信息的Info.ets文件，可在Info.ets文件中添加获取卡片刷新数据的URL。
    - UserSettings.ets：可以自定义卡片刷新时从URL获取数据的规则、数据解析规则、message内容刷新规则。

    **说明** 

    如需使用网络请求方式刷新卡片页面，需在EntryFormAbility.ets文件中将FormDbUpdate的接口注释掉，并将启用FormHttpUpdate接口。
  + formsetting > FormAction.ets：配置卡片事件。
* utils：存放工具类的目录，用户不可修改，如果修改再次生成逻辑代码时utils目录会被刷新。

### 自定义配置卡片事件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/sPf_uXYqTeueQHhpfKVHYg/zh-cn_image_0000002793022884.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4AF263D23704E1DE60E752D1B99AEC378892ACA223B4292374A89C12C8A8F15)

1. 在FormAction.ets文件中，配置触发卡片router事件时具体的页面分发规则。

2. 在EntryAbility.ets文件的onWindowStageCreate方法中，会插入页面分发接口的调用，示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/NJu3-X4kSi6CmANyAIpX1A/zh-cn_image_0000002793022880.png?HW-CC-KV=V1&HW-CC-Date=20261230T011644Z&HW-CC-Expire=31536000000&HW-CC-Sign=9386CB456E27FC1B73FCFDCC6C0E66086DA3117491DBF8DFB3DE3AD6EA8C0361)

此接口默认插入到方法开头，开发者可根据当前工程onWindowStageCreate逻辑来将此接口移动至合适的位置，保证页面能正常跳转。
