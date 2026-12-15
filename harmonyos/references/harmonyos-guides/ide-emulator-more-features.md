---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-more-features
title: 更多的扩展能力
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 使用模拟器 > 更多的扩展能力
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:0ec30d5cae0fcb40a42f590fa6654b23a524f42b0c4233bbf456e45d2a5bd661
---

模拟器支持电池、GPS、虚拟传感器等扩展能力，具体使用方式参考以下介绍。点击模拟器菜单栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/2-Iwx1mxTCyfkLreOpxBqQ/zh-cn_image_0000002821742145.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=1303FCB3CB424B15D726E051F88D4B59761BCC37A96AEB272FAB3C6E20C141C8)，打开扩展菜单栏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/8j6gBcJQQh2DbBNSmuxCDw/zh-cn_image_0000002821742219.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3C731A7E9EBD9CB9EB0B9A0A6E6D9DF70ABBA29C19B60665A8A9984E705C2E9 "单击放大")

## 电池

模拟器可以模拟不同电池状态。在扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/InYtXFzUS4i27gx0XyPTRg/zh-cn_image_0000002792862238.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF56435346B5C41EF4FB89E4F571F1629C6E2DA8386630E937AEEE8A3F8F8419)打开电池模拟界面。在该界面，可以手动输入或拖动滑块来改变电量百分比，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/iEB2uwPaSAi2anFdCXZPKQ/zh-cn_image_0000002821822243.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=328AB6FE92DEEB425252C70586250BA5ED54D327956DF3BB32721063204D37FA)切换电池的充电/放电状态。电池具有以下三种充电状态：

* ENABLE：开启充电按钮，此时正在充电且电量未充满。
* NONE：关闭充电按钮，此时停止充电。
* FULL：开启充电按钮，且电量为100%，电量已充满。

在应用中，可以通过[@ohos.batteryInfo](../harmonyos-references/js-apis-battery-info.md)模块查询模拟器的剩余电量以及充电状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/d7BFOQwSTqecgtKi0_wx7w/zh-cn_image_0000002821742193.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=267FF2FCF225663EAE1B86CD335571EE1A1EE0CB08C2F52FF886FCD1BEE9AE3C "单击放大")

## GPS定位

模拟器可以模拟设备所处的位置。您可以打开扩展菜单，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/JekGuMI_TWCclYM2ym-_9A/zh-cn_image_0000002792862290.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21D37CBE91F4D9B7F44D55273717C724FDF11039E9412753F8E3542F996E196)进行位置信息的设置。模拟器提供以下方式的GPS位置模拟：

* 手动设置：在该界面，可以手动输入所处位置的经度、纬度、海拔以及方位角，也可以通过点击城市下拉框，快速定位到所选城市。
* 导入：在导入界面可以注入一段时间内的连续位置信息。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/fx4tTS1sQdWJGKt2muTxoA/zh-cn_image_0000002793022262.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C95FECE0A768DD41153A9A93D40B6058ED173C2DB87EACF3E89BA29F3DE87F1E)导入本地的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/imvjXx2URzaIuUSN9110-Q/zh-cn_image_0000002793022276.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB90AA06FB961D6FCDA724C6E20DD2E1C65946A863D9A2A0F3E75B21E82D43C5)即可开始模拟GPX文件中的轨迹。此外，还可以选择不同回放速率来改变移动的速度。
* 场景模拟：如果没有本地的GPX文件，可以在场景模拟界面使用预置的GPX文件。模拟器预置了户外跑步、户外骑行、驾驶导航三种场景的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/MVo_YtsHQAWZ6YSUgl14xA/zh-cn_image_0000002821822193.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=54EC1101953BD4F5D7F96F6F1862CA88DDB85918AB84D62395D1AACF82197AAB)即可开始轨迹模拟。

  **说明** 

  场景模拟功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

在应用中，您可以通过[@ohos.geoLocationManager](../harmonyos-references/js-apis-geolocationmanager.md)模块获取模拟器的位置信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/QWi8DbIjSEq252BPKOmAig/zh-cn_image_0000002793022224.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=7516D9621C961136A72125D5A1199D56EB8C9C66835C7329B91D486617145D72 "单击放大")

## 虚拟传感器

模拟器提供了虚拟传感器来模拟硬件传感器的能力。在扩展菜单上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/wQHR9uBjT_W4rRbArsDCZg/zh-cn_image_0000002821742095.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=C90CDDFEF54B5A468373ADA94EC56312492FAE2324CC738CD47EDDB16D702F71)打开虚拟传感器界面。在该界面，可以调节不同的传感器来测试应用，使用[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听传感器值的变化。模拟器提供以下虚拟传感器：

* 计步传感器：用于测量步数，对应的SensorId为PEDOMETER。
* 环境光传感器：用于测量光照强度，对应的SensorId为AMBIENT\_LIGHT。
* 心率传感器：用于测量心率，对应的SensorId为HEART\_RATE。从DevEco Studio 6.1.0 Beta1版本开始，Wearable设备支持心率传感器。

可以拖动滑动条或者直接在文本框输入来改变不同传感器的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/l3j22Z-gTSKKLAzjWUzUSQ/zh-cn_image_0000002821822219.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FE39B68423846871AFE1E8E162E4C765A9DF7EFB566A9C31C55875BD4DC31CB "单击放大")

## 网络

模拟器的网络功能支持配置代理服务器和DNS地址，打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/lg4qWmQbQK2bPLe98jgR5w/zh-cn_image_0000002793022180.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8511AAF204E18810C5F14FE0ADDE730E9EEA60C285D35F584C222E1A3860DCAB)打开网络界面。

**说明** 

代理和DNS设置不可同时使用。

**代理设置**

模拟器可以将网络请求代理到代理服务器，利用代理服务器请求目标服务器。从而满足以下开发场景：

* 开发者处于内网环境，希望通过设置代理的方式访问外网；
* 开发者已经在DevEco Studio上配置了网络代理，不希望在模拟器上重复配置代理；
* 开发者需要将网络请求代理到三方抓包工具，方便查看请求信息。

模拟器提供以下三种代理模式：

* **使用DevEco Studio代理：**读取并应用[DevEco Studio上的网络代理配置](ide-environment-config.md#section10369436568)。

  **说明** 

  使用DevEco Studio代理时，模拟器不支持以下能力：

  + 不支持**自动检测代理（Auto-detect proxy settings）和SOCKS代理**，会自动切换到无代理模式；
  + 不支持**HTTP代理**下的**No proxy for**功能。
* **无代理：**不使用代理，即发送网络请求时会直接请求目标服务器。
* **手工配置代理：**配置代理服务器的信息，将网络请求代理到代理服务器上。

配置代理后，可以点击**Check Connection**对当前的代理配置进行校验，并点击**Apply**按钮进行保存。在发起https请求时，需要安装网站的数字证书，请参考[使用模拟器发起HTTPS请求时如何安装数字证书](../harmonyos-faqs/network-kit-faq-0005.md)。

**DNS设置**

从DevEco Studio 6.1.0 Beta2版本开始，新增DNS设置功能，开发者可以手动设置DNS服务器用于域名解析，设置后点击**Apply**提交。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/M5Thg3n0SfOfT4-S8mcggA/zh-cn_image_0000002792862328.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=25633A8D3B0CD64468EBA521D0AFDDEDFC3922C2C53D340DCFB23F9DA4AD8A96 "单击放大")

## 摇一摇

模拟器可以模拟用户对设备的摇一摇操作。点击工具栏上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/F0jxjwT5QyOCjNtGcf6etQ/zh-cn_image_0000002821742119.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8326B54539B9578CF202A98D3A32DC0E30473953D4E55849EEEEF7436D30FCF5)，可以模拟时长为1s的摇一摇操作。应用可以通过[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听加速度传感器变化，当加速度传感器的变化量达到设定阈值时，触发摇一摇对应的业务逻辑。

**说明** 

仅phone和tablet类型的设备支持摇一摇。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/XMZL_4ObTwOlghVzS9Fncg/zh-cn_image_0000002793022192.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF3726C01669BF376AA0E9F205BF740936F2B46B6861F376DF74924A121CB92E "单击放大")

## 音频输入

模拟器支持Audio Kit（音频服务）提供的音频输入能力，可以使用本地计算机上的麦克风设备向模拟器中传输音频数据。使用步骤如下：

1. 首先，请确保本地计算机已连接上麦克风设备。
2. 应用调用Audio Kit提供的API接口（如AudioCapturer、OHAudio）开始接收音频数据。
3. 使用本地麦克风进行语音输入。

模拟器上的应用在调用相关API时，推荐使用如下格式的音频流信息格式，以保证清晰流畅的音质。

| 音频流信息 | 推荐值 |
| --- | --- |
| samplingRate（采样率） | 48000Hz |
| channels（通道数） | 2 |
| sampleFormat（采样格式） | 带符号的16位整数 |
| encodingType（编码格式） | PCM编码 |

## 摄像头

从DevEco Studio 5.1.0 Release版本开始，模拟器支持调用本地计算机摄像头。例如，通过调用Camera Kit（相机服务）提供的接口，可以在模拟器上实现拍照和预览功能；通过Scan Kit（统一扫码服务），在API 20及以上版本的模拟器上实现扫码功能，等等。其他依赖摄像头能力的Kit，请参考对应Kit简介中的模拟器支持情况。

模拟器调用摄像头的开发步骤如下：

1. 请确保本地计算机上存在可用的摄像头。从26.0.0版本开始，支持通过USB外接摄像头，仅支持720p规格的摄像头设备。
2. 应用调用对应Kit提供的API接口，通过电脑摄像头实现预览、拍照、扫码等功能。

**说明** 

* 使用模拟器开发相机时，[相机配置信息](../harmonyos-references/arkts-apis-camera-i.md#profile)请使用：RGBA\_8888格式、1280 \* 720分辨率。
* 使用USB外接摄像头时，如使用过程中插拔了USB，需要在模拟器中清理应用重新启动才可重新识别USB摄像头。

对于缺少摄像头的场景，从26.0.0版本开始，模拟器提供虚拟相机功能。通过加载预置图片作为相机输入源，开发者可在无摄像头的环境中完整模拟相机拍照流程，完成相机相关的应用开发与调试。

1. 在模拟器扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/3XFyDcbcRs-pcJ-HaXDzEw/zh-cn_image_0000002793022184.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B7059E3D3CAA02A9B05CBB701840AFCE867A311F7487D28F909F2F1401F55EC)打开虚拟相机页面，上传一张符合规格要求的图片作为预置图片，上传后图片会被裁剪至720p。上传图片的规格要求请参考界面提示。
2. 在应用中正常调用相机拍照接口，拉起摄像头时，相机预览界面会显示预置的图片。执行拍照操作，应用获取到的即为预置图片，并保存到应用指定的输出路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/k4nIbKyaTrOM7OOW_ybt_g/zh-cn_image_0000002821742175.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FDC990EC6787EA49B64DC04DFFB8D2FBC17942BB6FAE23441408F4CAA48CD9A)

## 表冠

穿戴模拟器可以模拟表冠功能。

* 鼠标单击表冠：根据当前所在页面，单击后跳转到表盘或桌面。
* 鼠标双击表冠：进入多任务管理界面。
* 在屏幕上使用鼠标滚轮：模拟表冠旋转。从26.0.0版本开始，在表冠区域使用鼠标滚轮，也可模拟表冠旋转功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/yNPDANcGS1Kb1zCVV2DxaA/zh-cn_image_0000002793022140.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E108CF20FC0D5AAC064CC43B434770C95E3F9993B88CB8371CEEDC764A95A7E "单击放大")

## 设置

模拟器支持设置主题、语言和截屏保存路径。打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/-U1pL-9DRDGEu1qq7dHpyw/zh-cn_image_0000002821742231.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FD552FFA054DA7950562D3E8C312D75F2939370CB007A4B5A9EA521FFD012DD)打开设置面板。

* **主题****：**支持Light和Dark两种主题。
* **语言：**
  + **界面语言：**设置模拟器工具栏的语言。从DevEco Studio 6.1.0 Beta2版本开始，设置界面语言后，对所有模拟器都生效。
  + **OS语言：**从DevEco Studio 6.1.0 Beta2版本开始，支持设置模拟器镜像中的语言。此处的OS语言设置和模拟器的**设置 > 系统**中的语言设置效果相同。

  首次启动模拟器时，会根据当前计算机的系统语言，对模拟器的界面语言和OS语言进行初始化。如果计算机的系统语言不在模拟器的支持范围内，则模拟器语言默认使用英文。

  如需重置OS语言，可通过**Wipe User Data**进行清除重置。界面语言不支持重置，只能再次修改。
* **截屏保存路径：**设置模拟器工具栏的截屏功能对应的图片保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/6DDJmAK7Qke5Yq8jQmstdg/zh-cn_image_0000002821742255.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F9CB24EE03C78A00E1234C77EB99E62388BA15F7A7BB1A66FA2EC83DE4180D2)

## 多屏

从DevEco Studio 6.0.0 Beta1版本开始，模拟器支持使用多屏能力，基于同一个镜像创建不同分辨率、DPI的多屏幕模拟器，满足开发者快速测试不同分辨率、DPI场景下的UI布局等需求。

### 使用约束

* 模拟器旋转功能和多屏功能互斥，不能同时使用。
* 多屏状态下扩展屏不支持使用画中画功能、不支持鼠标滚轮操作。
* Phone类型的模拟器支持多屏能力。
* 从DevEco Studio 6.0.1 Beta1版本开始，新增Tablet类型的模拟器支持多屏能力。
* 从26.0.0版本开始，新增Car类型的模拟器支持多屏能力，具体请参考[Car设备多屏能力](ide-emulator-more-features.md#section5710121118389)。

### 添加屏幕

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/bsldhXn8QiCoNISO70LEbQ/zh-cn_image_0000002821822233.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=878CCD49ED6A019919B2DEA32B65AEE266CFDD2386D7C1FC968537CB4970EDEC)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/Op3xQe2MR4e0IwHcgTUz8A/zh-cn_image_0000002821742181.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B481462FCB3D43CB3B7A0EEA02F2531F6B3C99ADB74744F36BB27F8175E3C7A "单击放大")
2. 点击**添加**，可以选择Mate系列、Pura系列、Nova系列等产品型号，点击**应用**即可添加对应的屏幕。

   默认情况下，所有的屏幕是整体拖动和缩放的，如需单独拖动和缩放单个屏幕，请勾选界面上的**每个副屏在独立窗口中显示**，并点击**应用**按钮。从DevEco Studio 6.0.1 Beta1版本开始支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/AgUm-lLlT1-ADTVz2aS5ow/zh-cn_image_0000002792862276.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B7BA6062A8FBAA7039BA4EA2D2D1FB504768903FED62D641A10D53F72E83471 "单击放大")
3. 如需在多个屏幕上同时启动应用，请按界面提示，将module.json5中的launchType字段配置为multiton，具体请参考[UIAbility组件启动模式](uiability-launch-type.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/08YB13P1Rm-SD6UYypIBJw/zh-cn_image_0000002792862302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0372E683D01448155E41E951D00F504DEF1490F29DE5E05C962AD2A33400D8 "单击放大")

### 修改屏幕参数

如需自定义屏幕分辨率、DPI或尺寸，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

* **Width**：宽度，单位为px。
* **Height**：高度，单位为px。
* **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。
* **Size：**屏幕的对角线长度，单位为inch。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/tGgefTp2SFKBaS-Jq1LSBA/zh-cn_image_0000002821822151.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=644ABCB82848FCFCA067387E81739AB983D3C9C8A6C779881BB032B798362844 "单击放大")

### 使用扩展屏

* 点击扩展屏，再点击模拟器工具栏返回按键![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/gvECKC_eS1KRDHzR2ddDPw/zh-cn_image_0000002821822181.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB40EED6A0D0BCABB2A9997F01353D19175C7E432A85F27C8C5CAD1EE23A56DF)，即可返回上一级目录。按键主屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/_O2G9fu1TfyFDjjhyFQZyQ/zh-cn_image_0000002821822099.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C93B9E36E1D8E88903C277A48142908BCD6FD639A753C1F4A6B2956C9974A51)和最近![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/nHD1229BQ8GfR1TFHPBsnA/zh-cn_image_0000002793022240.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=746AA1A128E7159EC4883A5FF5EC33A151217BD9E54AC25C18FB3FAA90BE9CE4)暂不支持在扩展屏上使用。
* 从扩展屏底部上滑，可直接清除应用。

### 删除屏幕

点击多屏界面上的删除按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/KDhaEEmhS2Kov2WPHelZow/zh-cn_image_0000002793022302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAC8027BC5C75B34970CD919F1A7F81B4878A834D300610B330DF1527ACECDC6)，再点击**应用**，即可删除一块屏幕。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/8xc2hkBKQTevH-OuN6StTQ/zh-cn_image_0000002792862196.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=A217008DDD03B03D9E272F02ABCE7AAF0D27F1F7A86EE23E85608BFFA127F90A "单击放大")

### 使用HiCar能力

从26.0.1版本开始，Phone模拟器支持HiCar投屏能力，通过多屏界面，可模拟手机接入车机后的开发场景，支撑应用适配HiCar模式。

**使用约束**

* 仅直板机品类可使用HiCar能力，且不可与添加副屏功能共用。
* 仅支持一块HiCar屏幕，随主屏整体拖动和缩放。
* HiCar状态下不可使用旋转功能，扩展屏不支持画中画功能、不支持鼠标滚轮操作。
* 仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**添加HiCar屏幕**

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/xs_ie39TTzOJi9PkA27E6A/zh-cn_image_0000002821822255.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA6D312FB190876F21368DE6B7B3CD4B081AA7596C315BAC9FC6CC06A5D4BC6)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/wAgMCcFmSEaoLxgAZ4gz3A/zh-cn_image_0000002793022162.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E10B9ED242B5C1C83FC16106F291931DC537847A65B62A8622681F6E266551B "单击放大")
2. 选择HiCar模式，点击**添加**，可选择添加默认HiCar屏幕或自定义屏幕参数，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/xEGekhQfQCis9FnJ7q-d0Q/zh-cn_image_0000002793022248.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBE1FFA3657EFE643E002B5A5B9E286C28F8459D273E38A4EF706278A401D4A1)
3. HiCar屏创建成功后，即可进行应用调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/5uEAhNmpQdCJMT0x5si3hg/zh-cn_image_0000002821822133.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=454FC9C5CEDED5D0858E5C7E6F9AD26B64D9106F7DAB59410E72E40523B16667 "单击放大")

### Car设备多屏能力

从26.0.0版本开始，Car模拟器支持多屏能力，通过添加副屏，可模拟驾驶舱主屏幕和副驾驶屏幕的场景。

在创建Car模拟器时，支持新增或删除屏幕，具体操作方式请参考[创建模拟器](ide-emulator-create.md)。新增屏幕后，启动模拟器会自动展示副屏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/-Ni3qaIlRrWvxiS58K5DUw/zh-cn_image_0000002821742169.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEB0106B380E379F8E9EB20E70D762AD9DAB04C5977A5D33141EB3C9364BABB1)

Car模拟器的每个屏幕对应一个独立用户，主屏与副屏的操作相互独立。例如安装、调试、卸载应用，主屏和副屏都需要独立操作。

* 安装应用：可以通过拖拽安装的方式同时安装主屏和副屏，或使用[hdc命令](hdc.md#安装应用文件)分别安装，通过-u参数指定用户，主屏是100，副屏是101。
* 调试应用：调试时默认对主屏进行调试，如需调试副屏，需要单独进行[attach调试](ide-debug-arkts-attach.md)。

新增屏幕后，如果使用时不需要展示副屏，可点击模拟器工具栏多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/2TNCDR9WSQWf3HO-lgTRUg/zh-cn_image_0000002821742141.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=00AE6C77CB21FC4CBB2F5F79719466A38EE0997FD193A11C2A31A3B334CD954C)，将对应屏幕去勾选并点击**应用**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/KHAuNSoJS0uMvqpKPl3Y5g/zh-cn_image_0000002821742203.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5329AF23237A5A3C0D42B7E495948FAC304552DA1BCCF462CE8497E907D931D4)

Car模拟器支持两种布局方式，书页式层叠布局和平铺式布局，可通过工具栏多屏按钮进行切换，切换后点击**应用**。

书页式层叠布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/be-CH2FFQH2Klz2sPKD65g/zh-cn_image_0000002821742105.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FA15C105E43430D7C29CC18514D00D1145F59E0A42BC740E7327E6F94EA5B66)

平铺式布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/71WXdaYeS4edgFNDck2Bwg/zh-cn_image_0000002821742243.png?HW-CC-KV=V1&HW-CC-Date=20261215T145845Z&HW-CC-Expire=31536000000&HW-CC-Sign=13B6D2EB958008E0718086C7C53AC5A64AB6A3CCE5FBDBED2567F305424E528A)
