---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-emulator-more-features
title: 更多的扩展能力
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 使用模拟器运行应用 > 使用模拟器 > 更多的扩展能力
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ff14eb4a28af7417826f690f0f95b84f802a1af515e2744a011b195e5aeb6d21
---

模拟器支持电池、GPS、虚拟传感器等扩展能力，具体使用方式参考以下介绍。点击模拟器菜单栏的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/5CtGx_UVRZiH4cTpoF7nEg/zh-cn_image_0000002821742145.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C8A0B2B07680B4D1381EB629CB6EBCB8C4935371A9A8490E4F0F7F7A74D87B9)，打开扩展菜单栏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/P3avnffgQq6a_vpX-ctd3Q/zh-cn_image_0000002821742219.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B888C3C88D687A46B841AC63597961B45ECBC076B466FD685AC7EB390799056 "点击放大")

## 电池

模拟器可以模拟不同电池状态。在扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/GQFSgjXGRDGm4T7u5S3i4A/zh-cn_image_0000002792862238.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=D896F616E8AA7F12FA7DC4BD56B45A7687C4CAFE9CDD19F9896AFBFC0BC31692)打开电池模拟界面。在该界面，可以手动输入或拖动滑块来改变电量百分比，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/vsHifpO5RluwYewxuvW6rg/zh-cn_image_0000002821822243.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7C6B52902D86EA23BEBF6C4DC6A19436C778E383FA1ABB5A334837E9BA8174)切换电池的充电/放电状态。电池具有以下三种充电状态：

* ENABLE：开启充电按钮，此时正在充电且电量未充满。
* NONE：关闭充电按钮，此时停止充电。
* FULL：开启充电按钮，且电量为100%，电量已充满。

在应用中，可以通过[@ohos.batteryInfo](../harmonyos-references/js-apis-battery-info.md)模块查询模拟器的剩余电量以及充电状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/pmIaSQL_R16oZ7tUcW6sEA/zh-cn_image_0000002821742193.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=D853E764A645B4543101E37395AC9F45A16CD212960E744357361A83D92B8539 "点击放大")

## GPS定位

模拟器可以模拟设备所处的位置。您可以打开扩展菜单，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/9YQmaEBBSHWHuaGzjoH08g/zh-cn_image_0000002792862290.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9E4BB86AF7A9E1ECEDEBCA428CFE41BD289082925938EE383FF931BF0A238ED)进行位置信息的设置。模拟器提供以下方式的GPS位置模拟：

* 手动设置：在该界面，可以手动输入所处位置的经度、纬度、海拔以及方位角，也可以通过点击城市下拉框，快速定位到所选城市。
* 导入：在导入界面可以注入一段时间内的连续位置信息。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/-0fOtAqSQLm3JTRJaXlW5w/zh-cn_image_0000002793022262.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A2A189DF383008D7EF100D104DFDF091397E126832FCCA42EF0730AE6D41C4)导入本地的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/L3Xl9xyVTBiCCJed0R88zQ/zh-cn_image_0000002793022276.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=053EEFA25128C3E9D98CB5214913978C87C2C0C93C1231C34A3CB6AB1353EE5D)即可开始模拟GPX文件中的轨迹。此外，还可以选择不同回放速率来改变移动的速度。
* 场景模拟：如果没有本地的GPX文件，可以在场景模拟界面使用预置的GPX文件。模拟器预置了户外跑步、户外骑行、驾驶导航三种场景的GPX文件，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/XgJfV-AsRV6seUtt52YB8Q/zh-cn_image_0000002821822193.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A648E6B61BF2C45E7B95D35C534CA14983BFACDC823B05756B8C56AE534237B)即可开始轨迹模拟。

  **说明** 

  场景模拟功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

在应用中，您可以通过[@ohos.geoLocationManager](../harmonyos-references/js-apis-geolocationmanager.md)模块获取模拟器的位置信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/Zhkw1oABTmipVQqOUutJ1Q/zh-cn_image_0000002793022224.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CF0B5444B6E21915E35DD2436C7A857B79826E24E8CF33319531A1B90E85BE9 "点击放大")

## 虚拟传感器

模拟器提供了虚拟传感器来模拟硬件传感器的能力。在扩展菜单上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/OCMSxVW7R_C44pPwMdwFhw/zh-cn_image_0000002821742095.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=71B4C9FC408B3B54992C74C55349EFEAA512188B26266E5B92CFB7C140B8EC64)打开虚拟传感器界面。在该界面，可以调节不同的传感器来测试应用，使用[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听传感器值的变化。模拟器提供以下虚拟传感器：

* 计步传感器：用于测量步数，对应的SensorId为PEDOMETER。
* 环境光传感器：用于测量光照强度，对应的SensorId为AMBIENT\_LIGHT。
* 心率传感器：用于测量心率，对应的SensorId为HEART\_RATE。从DevEco Studio 6.1.0 Beta1版本开始，Wearable设备支持心率传感器。

可以拖动滑动条或者直接在文本框输入来改变不同传感器的值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/qj3qkCCoRJG6Hiu5BmczrQ/zh-cn_image_0000002821822219.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4FE8A1C97C659B39937206707C844227F78589308C12725C66818322E1A1BC "点击放大")

## 网络

模拟器的网络功能支持配置代理服务器和DNS地址，打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/So_bP_u5TBuTM7a1gm26Sw/zh-cn_image_0000002793022180.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D2BA71A6ED1C7D675271F276981E5DFB49B48134DA9A4A22FA7F10472297303)打开网络界面。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/X3_m77w5Qj2PqCBeOPpM6w/zh-cn_image_0000002792862328.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=486D8C590049B652FD9519358A256EBB46764E11F5CE0EC687FC0BBB32BF13C9 "点击放大")

## 摇一摇

模拟器可以模拟用户对设备的摇一摇操作。点击工具栏上的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/iG3vcvEeS7Sdfz6zoDkAGw/zh-cn_image_0000002821742119.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D57ECF03E5A2B63257017368BCDD9B21668A8FA5ECF5A5F5CC642CFBFDBA3A6)，可以模拟时长为1s的摇一摇操作。应用可以通过[@ohos.sensor](../harmonyos-references/js-apis-sensor.md)模块监听加速度传感器变化，当加速度传感器的变化量达到设定阈值时，触发摇一摇对应的业务逻辑。

**说明** 

仅phone和tablet类型的设备支持摇一摇。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/A75ue03TSLi0acsUoFRQRQ/zh-cn_image_0000002793022192.gif?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E1F5BC7E1F3B8E49811118B8370055490BDADB48CE73A781244935141643126 "点击放大")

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

1. 在模拟器扩展菜单栏上点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/36cIVBNVQAKnP_JSF8EQ7A/zh-cn_image_0000002793022184.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=797A647430646A957587B369092B7B7D0BF8FDB338CA875D0CEE4F791E711F3D)打开虚拟相机页面，上传一张符合规格要求的图片作为预置图片，上传后图片会被裁剪至720p。上传图片的规格要求请参考界面提示。
2. 在应用中正常调用相机拍照接口，拉起摄像头时，相机预览界面会显示预置的图片。执行拍照操作，应用获取到的即为预置图片，并保存到应用指定的输出路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/HG-nowf5T8mCszX3z4cF-Q/zh-cn_image_0000002821742175.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B058FA12268E9D815A5DD3EFD0758AE7D5E57B9251139532C73CD3884B9AB3C)

## 表冠

穿戴模拟器可以模拟表冠功能。

* 鼠标单击表冠：根据当前所在页面，单击后跳转到表盘或桌面。
* 鼠标双击表冠：进入多任务管理界面。
* 在屏幕上使用鼠标滚轮：模拟表冠旋转。从26.0.0版本开始，在表冠区域使用鼠标滚轮，也可模拟表冠旋转功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/f8BQfaSdRcSdMNVcOMRc7A/zh-cn_image_0000002793022140.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ADF1D9EF29231934607C804CD83E0F1BED52BFB4FD69CFBB5EDCF249F96086A "点击放大")

## 设置

模拟器支持设置主题、语言和截屏保存路径。打开扩展菜单栏，并点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/bQw7K7LsR7irk92NEW-FhA/zh-cn_image_0000002821742231.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC40695DD8B11512521B2F0F9E6008CCB623EFB348C1B08ADD494640F19B5FDB)打开设置面板。

* **主题****：**支持Light和Dark两种主题。
* **语言：**
  + **界面语言：**设置模拟器工具栏的语言。从DevEco Studio 6.1.0 Beta2版本开始，设置界面语言后，对所有模拟器都生效。
  + **OS语言：**从DevEco Studio 6.1.0 Beta2版本开始，支持设置模拟器镜像中的语言。此处的OS语言设置和模拟器的**设置 > 系统**中的语言设置效果相同。

  首次启动模拟器时，会根据当前计算机的系统语言，对模拟器的界面语言和OS语言进行初始化。如果计算机的系统语言不在模拟器的支持范围内，则模拟器语言默认使用英文。

  如需重置OS语言，可通过**Wipe User Data**进行清除重置。界面语言不支持重置，只能再次修改。
* **截屏保存路径：**设置模拟器工具栏的截屏功能对应的图片保存路径。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/41ytWnV4Sw-LsmbXGyR4nA/zh-cn_image_0000002821742255.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EA561DE00274D6C1BD76F8615BC33744705D7EBE1A63D34FCEBD9B5D4D828B2)

## 多屏

从DevEco Studio 6.0.0 Beta1版本开始，模拟器支持使用多屏能力，基于同一个镜像创建不同分辨率、DPI的多屏幕模拟器，满足开发者快速测试不同分辨率、DPI场景下的UI布局等需求。

### 使用约束

* 模拟器旋转功能和多屏功能互斥，不能同时使用。
* 多屏状态下扩展屏不支持使用画中画功能、不支持鼠标滚轮操作。
* Phone类型的模拟器支持多屏能力。
* 从DevEco Studio 6.0.1 Beta1版本开始，新增Tablet类型的模拟器支持多屏能力。
* 从26.0.0版本开始，新增Car类型的模拟器支持多屏能力，具体请参考[Car设备多屏能力](ide-emulator-more-features.md#section5710121118389)。

### 添加屏幕

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/GT4FbDV4ThCDMLxY_O9Xlg/zh-cn_image_0000002821822233.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=A517E3562C87257A467A754048C2199CB1D4CC5BB50917CD57B769CF70F949BD)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Q6D_C-RwRiS28KdKP6XYBw/zh-cn_image_0000002821742181.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AF7EB347E82EBE6EFA195015F44AC59D6E4057D5A08F8C5BAB73F870FAD77C4 "点击放大")
2. 点击**添加**，可以选择Mate系列、Pura系列、Nova系列等产品型号，点击**应用**即可添加对应的屏幕。

   默认情况下，所有的屏幕是整体拖动和缩放的，如需单独拖动和缩放单个屏幕，请勾选界面上的**每个副屏在独立窗口中显示**，并点击**应用**按钮。从DevEco Studio 6.0.1 Beta1版本开始支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/G7SRNx6ZQo-Ecfaz83msjg/zh-cn_image_0000002792862276.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BA7E3906A51B534AE8AE9987CA79F569642409CDB3EF9DAE461A058BF68BCBD "点击放大")
3. 如需在多个屏幕上同时启动应用，请按界面提示，将module.json5中的launchType字段配置为multiton，具体请参考[UIAbility组件启动模式](uiability-launch-type.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/w_Jpxli2SAehkJgjdw7wIw/zh-cn_image_0000002792862302.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=0451D872727BBF861128369CEBAE458572AFAC0DD775CE00A6A278609906A575 "点击放大")

### 修改屏幕参数

如需自定义屏幕分辨率、DPI或尺寸，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

* **Width**：宽度，单位为px。
* **Height**：高度，单位为px。
* **DPI**：像素密度，DPI 越高，UI组件占用的像素点越多，从而提供更精细的显示效果。
* **Size：**屏幕的对角线长度，单位为inch。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/eEgesgeHQh2GH750Lax2JQ/zh-cn_image_0000002821822151.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD4639A48F0114B70742CF82B9B06C46C061D072E9A20C76554911B14B17AF52 "点击放大")

### 使用扩展屏

* 点击扩展屏，再点击模拟器工具栏返回按键![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/up7M6SF9Ta63aTNO-RqeHA/zh-cn_image_0000002821822181.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A47B77F32F1C0CA18BBD15EA40449592A8DF8E104D5789278F54A43C5CD99AB)，即可返回上一级目录。按键主屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/WyvvYdHyQfC4Vv67Jb0eJA/zh-cn_image_0000002821822099.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF5742534D120F238186E6784F59F8E4295C435327FED378F0AAB3343924762E)和最近![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Mt17ppcTTiuurF199A2jtg/zh-cn_image_0000002793022240.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=D788DDE9665876242CE12DE4FD89A2B29952A8461781C391D844F457705342B1)暂不支持在扩展屏上使用。
* 从扩展屏底部上滑，可直接清除应用。

### 删除屏幕

点击多屏界面上的删除按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/cwCD3k8nTmWcbyio4LllCw/zh-cn_image_0000002793022302.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=11820CCBCD3B4B2D5CE10D9AC928284401640A0D028181F0F7B2E1DDA5719A8A)，再点击**应用**，即可删除一块屏幕。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/VBNI_J64RlmBcrNUgMlvBA/zh-cn_image_0000002792862196.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C3AF79FE776F22EB76EC4DA06603EABA1BFE6EA940A7C4085F4D67B64DDE282 "点击放大")

### 使用HiCar能力

从26.0.1版本开始，Phone模拟器支持HiCar投屏能力，通过多屏界面，可模拟手机接入车机后的开发场景，支撑应用适配HiCar模式。

**使用约束**

* 仅直板机品类可使用HiCar能力，且不可与添加副屏功能共用。
* 仅支持一块HiCar屏幕，随主屏整体拖动和缩放。
* HiCar状态下不可使用旋转功能，扩展屏不支持画中画功能、不支持鼠标滚轮操作。
* 仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**添加HiCar屏幕**

1. 启动模拟器，点击工具栏的多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/_Qz61aI5RVe34DMjljMNIw/zh-cn_image_0000002821822255.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8F9D17125DA1E009BB4A94D64E117267A8688197C843E311306549B6ED909BE)，打开多屏界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wyXv7yu8RJiUFu-kvB2bMw/zh-cn_image_0000002793022162.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E54FB30BB1BA82F46535F41880E7B0A3015FD15FEC36872DFC94A558C1FA261 "点击放大")
2. 选择HiCar模式，点击**添加**，可选择添加默认HiCar屏幕或自定义屏幕参数，可以在多屏界面上直接修改屏幕参数，取值范围参考界面提示，修改后点击**应用**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/D7bKL4rPQ7GCnFx7fF3gRQ/zh-cn_image_0000002793022248.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=59102CEA95BB743CBBE5678070589663E183533156120CEEB475FE72A756D194)
3. HiCar屏创建成功后，即可进行应用调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/GVL_SPR1RruF5sv7v7qtYQ/zh-cn_image_0000002821822133.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EF9916B4B284A2CDC994B935D492FC6F5C276CFAE7EBBA5020FB414B03A49CE "点击放大")

### Car设备多屏能力

从26.0.0版本开始，Car模拟器支持多屏能力，通过添加副屏，可模拟驾驶舱主屏幕和副驾驶屏幕的场景。

在创建Car模拟器时，支持新增或删除屏幕，具体操作方式请参考[创建模拟器](ide-emulator-create.md)。新增屏幕后，启动模拟器会自动展示副屏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/xHsM_D00SzingB9u2AeMUw/zh-cn_image_0000002821742169.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FEC36DCA9DA8D98C65AD3DABA425BC6CFB882FB1493652C476D7D2DD2EF1BC4)

Car模拟器的每个屏幕对应一个独立用户，主屏与副屏的操作相互独立。例如安装、调试、卸载应用，主屏和副屏都需要独立操作。

* 安装应用：可以通过拖拽安装的方式同时安装主屏和副屏，或使用[hdc命令](hdc.md#安装应用文件)分别安装，通过-u参数指定用户，主屏是100，副屏是101。
* 调试应用：调试时默认对主屏进行调试，如需调试副屏，需要单独进行[attach调试](ide-debug-arkts-attach.md)。

新增屏幕后，如果使用时不需要展示副屏，可点击模拟器工具栏多屏按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/vl1f31nCRmuyEGSw0tb_tQ/zh-cn_image_0000002821742141.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0B6407DBC9E556840529A9AA807C125F1049043BB840EC44611F86DA8133DBB)，将对应屏幕去勾选并点击**应用**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/NymAtXr6TCqDql2_7xUNPw/zh-cn_image_0000002821742203.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=8582DED01348A32F85D842A07D480464B0A89FDD2BF8E86696FC3D2C68DDA17D)

Car模拟器支持两种布局方式，书页式层叠布局和平铺式布局，可通过工具栏多屏按钮进行切换，切换后点击**应用**。

书页式层叠布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/OD2K-CTuS_OlLUC233Nhdg/zh-cn_image_0000002821742105.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=209BAC1FA86EB4533F3A6B20ED853355C286CFDA3304B8DF73E5E58FB1C6BC67)

平铺式布局：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/SNCR4byDQrKQROxSABVQaA/zh-cn_image_0000002821742243.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=634B747589C846A798A31E3C9B314A3A605D2D4D48F26D5DB9EC52DF0B856A2E)
