---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-more-features
title: 更多的扩展能力
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 使用模拟器 > 更多的扩展能力
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:47+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2be6e86c870fa79b84ffb3fb879028b2261e7a3123c436b38568a9b45fffb401
---

模拟器支持电池、GPS、虚拟传感器等扩展能力，具体使用方式参考以下介绍。点击模拟器菜单栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ECGVWkgCRxWpznIgTpApRw/zh-cn_image_0000002821742145.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E08AB0D745461B34730F3D67DA192441E326771CD51990041C710CA98A19D2D)，打开扩展菜单栏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/k0K3R96YTI-eZpe5mk_oRQ/zh-cn_image_0000002821742219.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA8409574B66DA102B93A130B4ED6C6E1B2F02BEFAF7F31D9AA4C2FE7896A8A5 "单击放大")

## 电池

模拟器可以模拟不同电池状态。在扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/kTmrD83GRC29jn9zlqFgrw/zh-cn_image_0000002792862238.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=79142973A09D30F7CC3B42C78AEF2DC42211F466E162F8F6567F0ECF048F7B04)打开电池模拟界面。在该界面，可以手动输入或拖动滑块来改变电量百分比，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/YNakes_AQfC_bz2TSTw2fQ/zh-cn_image_0000002821822243.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=68D2C308D1C93F602B7F1C54EEDDC0E86BC2954BE0558219D1C0B965D0B5D9E9)切换电池的充电/放电状态。电池具有以下三种充电状态：

* ENABLE：开启充电按钮，此时正在充电且电量未充满。
* NONE：关闭充电按钮，此时停止充电。
* FULL：开启充电按钮，且电量为100%，电量已充满。

在应用中，可以通过[@ohos.batteryInfo](../harmonyos-references/js-apis-battery-info.md)模块查询模拟器的剩余电量以及充电状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/lJbKaHClSc2p7wj3QKp-WA/zh-cn_image_0000002821742193.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F9098B9724A14F945A55FA80C56FCA0B3F1B05EF654E26B1E88C6F76BEE6E89 "单击放大")

## GPS定位

模拟器可以模拟设备所处的位置。您可以打开扩展菜单，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/PSUeqr-mQJK7AN3UdAjy-g/zh-cn_image_0000002792862290.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D95943BD35EF970E9C4297A1A7642D8140BC76AD29473C4E505495D3AC566C6)进行位置信息的设置。模拟器提供以下方式的GPS位置模拟：

* 手动设置：在该界面，可以手动输入所处位置的经度、纬度、海拔以及方位角，也可以通过点击城市下拉框，快速定位到所选城市。
* 导入：在导入界面可以注入一段时间内的连续位置信息。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/n-I-vgmGQr6lj9Kdeg7k6A/zh-cn_image_0000002793022262.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B06644E4A2DF9B6E8831D1CB3B95913887E5349FDF564B37A0FF0C35E5EA6EB)导入本地的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/7xU1riE3T1itwNHO8BnVFA/zh-cn_image_0000002793022276.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=56043AFE55555BB06B88207206059F262C0C3D38B015F8BD719BE4AFE7C06328)即可开始模拟GPX文件中的轨迹。此外，还可以选择不同回放速率来改变移动的速度。
* 场景模拟：如果没有本地的GPX文件，可以在场景模拟界面使用预置的GPX文件。模拟器预置了户外跑步、户外骑行、驾驶导航三种场景的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/5kT2SBhzQZm7KqyySQ9xlQ/zh-cn_image_0000002821822193.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=36F9426FA390248AB9AEE7B3B8F8D5543945B0F1D80B454FE692D2AB6E9F5AB0)即可开始轨迹模拟。

  **说明** 

  场景模拟功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

在应用中，您可以通过[@ohos.geoLocationManager](../harmonyos-references/js-apis-geolocationmanager.md)模块获取模拟器的位置信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/4bDj42o-Qf-WQIXNkEQUeA/zh-cn_image_0000002793022224.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED84A9FF332E24EFB797E5752FC79EF4D23FFFE270851EF520C10ABB02CBB5D1 "单击放大")

## 虚拟传感器

模拟器提供了虚拟传感器来模拟硬件传感器的能力。在扩展菜单上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/HrX0X6kzSTSmMQe9hdKO7A/zh-cn_image_0000002821742095.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=B614680DB688A3FE2FFF8DF7DA440FD126D6B7210372C61A5A5BED2365B24241)打开虚拟传感器界面。在该界面，可以调节不同的传感器来测试应用，使用[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听传感器值的变化。模拟器提供以下虚拟传感器：

* 计步传感器：用于测量步数，对应的SensorId为PEDOMETER。
* 环境光传感器：用于测量光照强度，对应的SensorId为AMBIENT\_LIGHT。
* 心率传感器：用于测量心率，对应的SensorId为HEART\_RATE。从DevEco Studio 6.1.0 Beta1版本开始，Wearable设备支持心率传感器。

可以拖动滑动条或者直接在文本框输入来改变不同传感器的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/qeq8Y9JBTSajsMoX70pQSw/zh-cn_image_0000002821822219.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=1667E9A5EBBB8ECEE6348C3EC82C383E119A0ADC6BF991654BADDEB61E3594FC "单击放大")

## 网络

模拟器的网络功能支持配置代理服务器和DNS地址，打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Osudg7Q0S5qUUqguYdYzuA/zh-cn_image_0000002793022180.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E81E6C9C6D3DEFB6FACE6A5ED8660D5A1DEA9F6ECB4C7F7052CEF102204F4D9)打开网络界面。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/h5WS2jewT7qhZBr0vuyIBg/zh-cn_image_0000002792862328.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD560F58B5307D2522D0A6D6A85F802614958B3535239C5364FF6049FD9184E8 "单击放大")

## 摇一摇

模拟器可以模拟用户对设备的摇一摇操作。点击工具栏上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/wYXyiFGTTWqwUDq_746FDw/zh-cn_image_0000002821742119.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F1767AE68A1CC44FA19B1EBBD7157FBCD47B8A2ED8C566B38C4C87E362C74C)，可以模拟时长为1s的摇一摇操作。应用可以通过[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听加速度传感器变化，当加速度传感器的变化量达到设定阈值时，触发摇一摇对应的业务逻辑。

**说明** 

仅phone和tablet类型的设备支持摇一摇。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/rSbiMeiPRCiZRhDdxFDYKA/zh-cn_image_0000002793022192.gif?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=327C25BE1B51597A9FE5B17A9BE6C774551AADDC8DC4E3758AFC6AB7C0A828BF "单击放大")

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

1. 在模拟器扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ceJqtMH_TTe4MyaR4VncMg/zh-cn_image_0000002793022184.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCEBFFD0100D2DC92B79752BA3F31351971531B16249E7D0041F5FFC4BA6245E)打开虚拟相机页面，上传一张符合规格要求的图片作为预置图片，上传后图片会被裁剪至720p。上传图片的规格要求请参考界面提示。
2. 在应用中正常调用相机拍照接口，拉起摄像头时，相机预览界面会显示预置的图片。执行拍照操作，应用获取到的即为预置图片，并保存到应用指定的输出路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/L_jW-kcqRZm_sM_z8b4vbg/zh-cn_image_0000002821742175.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF9CE3260825F08C17803869F871EA8EB7E3972D84F328640C311DF44F5FB91)

## 表冠

穿戴模拟器可以模拟表冠功能。

* 鼠标单击表冠：根据当前所在页面，单击后跳转到表盘或桌面。
* 鼠标双击表冠：进入多任务管理界面。
* 在屏幕上使用鼠标滚轮：模拟表冠旋转。从26.0.0版本开始，在表冠区域使用鼠标滚轮，也可模拟表冠旋转功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/9W9duAWmSYCEpvhuSfQqRA/zh-cn_image_0000002793022140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBD6986060A22A4F578926ECC581CB615839C88A5D560D7F3DC4BF214B1597FA "单击放大")

## 设置

模拟器支持设置主题、语言和截屏保存路径。打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/oBvuG6mUQrCcjVjida0TLw/zh-cn_image_0000002821742231.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAF51D1CC2D9973FC9E9CE656E4584076FFBEC236AEE801706EAB952FDC37260)打开设置面板。

* **主题****：**支持Light和Dark两种主题。
* **语言：**
  + **界面语言：**设置模拟器工具栏的语言。从DevEco Studio 6.1.0 Beta2版本开始，设置界面语言后，对所有模拟器都生效。
  + **OS语言：**从DevEco Studio 6.1.0 Beta2版本开始，支持设置模拟器镜像中的语言。此处的OS语言设置和模拟器的**设置 > 系统**中的语言设置效果相同。

  首次启动模拟器时，会根据当前计算机的系统语言，对模拟器的界面语言和OS语言进行初始化。如果计算机的系统语言不在模拟器的支持范围内，则模拟器语言默认使用英文。

  如需重置OS语言，可通过**Wipe User Data**进行清除重置。界面语言不支持重置，只能再次修改。
* **截屏保存路径：**设置模拟器工具栏的截屏功能对应的图片保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/exRNXZ34QiuMLWmMdrxh-w/zh-cn_image_0000002821742255.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C351CA3F072DA49BEAA13482F5723ECF916D12ECE4259086CEFA9F8A78320F40)

## 多屏

从DevEco Studio 6.0.0 Beta1版本开始，模拟器支持使用多屏能力，基于同一个镜像创建不同分辨率、DPI的多屏幕模拟器，满足开发者快速测试不同分辨率、DPI场景下的UI布局等需求。

### 使用约束

* 模拟器旋转功能和多屏功能互斥，不能同时使用。
* 多屏状态下扩展屏不支持使用画中画功能、不支持鼠标滚轮操作。
* Phone类型的模拟器支持多屏能力。
* 从DevEco Studio 6.0.1 Beta1版本开始，新增Tablet类型的模拟器支持多屏能力。
* 从26.0.0版本开始，新增Car类型的模拟器支持多屏能力，具体请参考[Car设备多屏能力](ide-emulator-more-features.md#section5710121118389)。

### 添加屏幕

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/t7dghr7fSY6CeBpYzWqCUQ/zh-cn_image_0000002821822233.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5A04A6957F515A2D120C5712F05D509DDD4A38C9B801CC2C4366442F6C97373)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/xGvP1pdDRim9ehZ4xTNkuw/zh-cn_image_0000002821742181.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7B57B4660901D1AB1862747F99259CD861E43CF627D7FD7B8F47416776F2326 "单击放大")
2. 点击**添加**，可以选择Mate系列、Pura系列、Nova系列等产品型号，点击**应用**即可添加对应的屏幕。

   默认情况下，所有的屏幕是整体拖动和缩放的，如需单独拖动和缩放单个屏幕，请勾选界面上的**每个副屏在独立窗口中显示**，并点击**应用**按钮。从DevEco Studio 6.0.1 Beta1版本开始支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/-w0g66XFT8aE3w4hXnyZHg/zh-cn_image_0000002792862276.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE1A4072BE41953397A037561BE0D9A5A63DBEE405C1634AE8DAE5CEDF1C127 "单击放大")
3. 如需在多个屏幕上同时启动应用，请按界面提示，将module.json5中的launchType字段配置为multiton，具体请参考[UIAbility组件启动模式](uiability-launch-type.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/W__4Xxg_SFmIZhVw-f2yEQ/zh-cn_image_0000002792862302.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=055D7CBEBE73A19807CE61F045A82C8A94E289535E1E9B56AD6C683A28B2681D "单击放大")

### 修改屏幕参数

如需自定义屏幕分辨率、DPI或尺寸，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

* **Width**：宽度，单位为px。
* **Height**：高度，单位为px。
* **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。
* **Size：**屏幕的对角线长度，单位为inch。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/wAArIbW0TaWPVGnHa8zVhg/zh-cn_image_0000002821822151.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9417EF1A74DCBC9C0CAC699B17264C3EDD660E5CB6EEE66BCCE9F9E218DBB932 "单击放大")

### 使用扩展屏

* 点击扩展屏，再点击模拟器工具栏返回按键![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/QuB4lNxORTSUqMTV_j53_w/zh-cn_image_0000002821822181.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF15D53E87F90FC854B00CDBEC125F9C95EB3293861A02B3311C618716F8B81)，即可返回上一级目录。按键主屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/Y-IHU8oKTsuehj3SEdHvhA/zh-cn_image_0000002821822099.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AFEC67251E6E579CD067D7AE5FCFFF48548DB3394FFEF7016D58ED08B966DA)和最近![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/jXnaKy_5SjKijLusXkq0EQ/zh-cn_image_0000002793022240.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BF45BEA18144784C2A93187249133D48D254DCBB2B252733CB3570E2E53575)暂不支持在扩展屏上使用。
* 从扩展屏底部上滑，可直接清除应用。

### 删除屏幕

点击多屏界面上的删除按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/5bcT1mmYQCiWYKcP1e8sQQ/zh-cn_image_0000002793022302.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=68FA59964E927FDA6BB90843CED21C8026617ABC263BB24C5B098DDF1892399E)，再点击**应用**，即可删除一块屏幕。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/W-8Mgc_KR1CumfY7nEcbrg/zh-cn_image_0000002792862196.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=97603A011C68C8413F6FBEC95C56783A8DE584A0FB36D4EAC59D66DA11173023 "单击放大")

### 使用HiCar能力

从26.0.1版本开始，Phone模拟器支持HiCar投屏能力，通过多屏界面，可模拟手机接入车机后的开发场景，支撑应用适配HiCar模式。

**使用约束**

* 仅直板机品类可使用HiCar能力，且不可与添加副屏功能共用。
* 仅支持一块HiCar屏幕，随主屏整体拖动和缩放。
* HiCar状态下不可使用旋转功能，扩展屏不支持画中画功能、不支持鼠标滚轮操作。
* 仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**添加HiCar屏幕**

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/zc18luhiSO281i1TXEcEmQ/zh-cn_image_0000002821822255.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=21751E6592E71F7812B3DDAEC2198F1285E0612C5097EAD2BF30320DA92280A7)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/rt_MVdU7Q0afSg7hTvQY_A/zh-cn_image_0000002793022162.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=C01146DDB0A2EEE28A9DFAA486E79E929733825FF9F1992EA7DDD2A864FC1B82 "单击放大")
2. 选择HiCar模式，点击**添加**，可选择添加默认HiCar屏幕或自定义屏幕参数，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/nYxLstphScCH02GbMLLNDg/zh-cn_image_0000002793022248.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D0CBF745CA7913C51DE4358B18B1A7146F165D8F1E0F7767A938E633BAD7C68)
3. HiCar屏创建成功后，即可进行应用调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/nyl4bPv_QE6KCVcv3w5jvA/zh-cn_image_0000002821822133.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=8790581F42A892385538BD87F94B274B18CAEAF8F62254CD322CCF171A950982 "单击放大")

### Car设备多屏能力

从26.0.0版本开始，Car模拟器支持多屏能力，通过添加副屏，可模拟驾驶舱主屏幕和副驾驶屏幕的场景。

在创建Car模拟器时，支持新增或删除屏幕，具体操作方式请参考[创建模拟器](ide-emulator-create.md)。新增屏幕后，启动模拟器会自动展示副屏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/Bo8XSfklRly0OFAJJ777tA/zh-cn_image_0000002821742169.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=93B801C99075D8264CC7DB93A0823A9F028E13F6219DB0DD3B2F83177F86C0D4)

Car模拟器的每个屏幕对应一个独立用户，主屏与副屏的操作相互独立。例如安装、调试、卸载应用，主屏和副屏都需要独立操作。

* 安装应用：可以通过拖拽安装的方式同时安装主屏和副屏，或使用[hdc命令](hdc.md#安装应用文件)分别安装，通过-u参数指定用户，主屏是100，副屏是101。
* 调试应用：调试时默认对主屏进行调试，如需调试副屏，需要单独进行[attach调试](ide-debug-arkts-attach.md)。

新增屏幕后，如果使用时不需要展示副屏，可点击模拟器工具栏多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/6saKibOlRf6feW7KGoqNMQ/zh-cn_image_0000002821742141.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA93D0F094D14EA5B3713A1C0F45508671234DD7834F5061362C409655836C26)，将对应屏幕去勾选并点击**应用**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/fqjk7Z4-SYi36GkmGMRFXw/zh-cn_image_0000002821742203.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=939EBCA95891FA1C9EE9C828A0D405B3AB02DE5B778D21CBE8CA7AFEFD1AA894)

Car模拟器支持两种布局方式，书页式层叠布局和平铺式布局，可通过工具栏多屏按钮进行切换，切换后点击**应用**。

书页式层叠布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/-cZ4ny15S0qCM9Rdnrhc1A/zh-cn_image_0000002821742105.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AAC3F5A1BF9FCD64FA53EA83DF39DB81D1CFD67052FDC9A6F5058B4EB4054EE)

平铺式布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/sCAEkNeJQci2iImxbjmD8g/zh-cn_image_0000002821742243.png?HW-CC-KV=V1&HW-CC-Date=20261210T084746Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3783268E1DF2241204D1C31C461EF9D5EA94A35CFEC79CD8C3D03AE9B186FE6)
