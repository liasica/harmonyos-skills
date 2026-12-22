---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/camera-kit-troubleshooting-0002
title: 相机切换预配置与拍照异常问题排查与解决
breadcrumb: FAQ > 媒体开发 > 拍照和图片 > 相机开发（Camera） > 故障排查 > 相机切换预配置与拍照异常问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:44+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a784ac471fe83267786d2efb56a3e1b9b339f4365bd8271830d0d25f91374def
---

## 应用切换前置摄像头卡住

### 问题现象

拍照应用后置摄像头预览和拍照正常，切换前置摄像头时页面预览流卡住，无法正常拍照。

### 定位过程

1. 查看hilog日志，搜索'device/1'，'PreviewOutput'等关键词，可以看出预览流是创建成功的。

   ```txt
   19:49:33.602 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{AddInput():1228} AddInput is called
   19:49:33.602  1675  6467 I C02B01/camera_service/CAMERA: [dict]{AddInput():312} HCaptureSession::AddInput prepare execute
   19:49:33.602  1675  6467 I C02B01/camera_service/CAMERA: [dict]{operator()():325} HCaptureSession::AddInput device:device/1
   19:49:33.602 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{GetJSArgsForCameraOutput():1331} preview output adding..
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigureOutput():853} Enter Into CaptureSession::ConfigureOutput
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigureOutput():856} CaptureSession::ConfigureOutput outputType is:0
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigurePreviewOutput():716} CaptureSession::ConfigurePreviewOutput enter
   19:49:33.603   903  6731 I C01700/resource_schedule_service/RSS: [dict]report camera status completed
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ValidateOutputProfile():4789} CaptureSession::ValidateOutputProfile profile:w(480),h(480),f(1003) outputType:0
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{GetMode():2995} CaptureSession GetMode currentMode_ = 1, guestMode_ = 0
   19:49:33.603   903  8661 I C01703/resource_schedule_service/socperf: [dict][HandleCameraStateChange]: SocPerfPlugin: socperf->CAMERA_STATE_CHANGE: 0
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4809} CaptureSession::ValidateOutputProfile in mode(1): w(480),h(480),f(1003), profiles size is:22
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(480),h(480),f(1003)
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{AdaptOutputVideoHighFrameRate():948} Enter Into CaptureSession::AdaptOutputVideoHighFrameRate
   19:49:33.603 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{GetMode():2995} CaptureSession GetMode currentMode_ = 1, guestMode_ = 0
   19:49:33.604   903  8662 I C01703/resource_schedule_service/socperf: [dict][HandleCameraStateChange]: SocPerfPlugin: socperf->CAMERA_STATE_CHANGE: 0
   19:49:33.604  1675  6467 I C02B01/camera_service/CAMERA: [dict]{AddOutputStream():155} HStreamOperator::AddOutputStream streamId:81 streamType:2
   19:49:33.604  1675  6467 I C02B01/camera_service/CAMERA: [dict]{AddOutput():309} CaptureSession::AddOutput with with 2, rc = 0
   19:49:33.604  1675  6467 I C01401/camera_service/Bufferqueue: [dict]<consumer_surface.cpp:60-~ConsumerSurface>: ~ConsumerSurface, producer_ sptrCnt: 1, uniqueId: 87.
   19:49:33.604  1675  6467 I C02B01/camera_service/CAMERA: [dict]{AddOutput():443} CaptureSession::AddOutput with with 2, rc = 0
   19:49:33.604 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{AddOutput():923} CaptureSession::AddOutput StreamType = 2
   19:49:33.605 62122 62122 E C02B01/com.hm.example/CAMERA: [dict]{AddOutput():938} SetCameraApi!, errCode: 0
   ```
2. 搜索'PhotoOutput'，日志如下，可以看出创建的拍照输出流的分辨率是'w(640),h(360)'，但是前置摄像头支持的拍照配置信息集合中没有符合该分辨率的配置。然后日志打印了'CanAddOutput check failed!'，创建拍照输出流失败。

   ```txt
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{AddOutput():1365} AddOutput is called
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{GetJSArgsForCameraOutput():1335} photo output adding..
   19:49:33.605  1550  9854 I C01202/foundation/Ces: [dict][common_event_control_manager.cpp(NotifyUnorderedEventLocked:250)]Notify usual.event.CAMERA_STATUS end(2, 2, 0, 0)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigureOutput():853} Enter Into CaptureSession::ConfigureOutput
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigureOutput():856} CaptureSession::ConfigureOutput outputType is:1
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ConfigurePhotoOutput():800} CaptureSession::ConfigurePhotoOutput enter
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{ValidateOutputProfile():4789} CaptureSession::ValidateOutputProfile profile:w(640),h(360),f(2000) outputType:1
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{GetMode():2995} CaptureSession GetMode currentMode_ = 1, guestMode_ = 0
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4809} CaptureSession::ValidateOutputProfile in mode(1): w(640),h(360),f(2000), profiles size is:22
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(640),h(480),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(640),h(640),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(720),h(720),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(960),h(720),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(1080),h(1080),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(1280),h(720),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(1440),h(1080),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(1920),h(1080),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2160),h(2160),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2304),h(2304),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2384),h(1080),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2560),h(1080),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2688),h(1216),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2816),h(2112),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(2880),h(2160),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(3072),h(2304),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(3120),h(3120),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(3264),h(2448),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(3840),h(1648),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(3840),h(2160),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(4160),h(1888),f(2000)
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{operator()():4813} CaptureSession::ValidateOutputProfile outType iterator profile::w(4160),h(3120),f(2000)
   19:49:33.605 62122 62122 E C02B01/com.hm.example/CAMERA: [dict]{operator()():4816} CaptureSession::ValidateOutputProfile fail!
   19:49:33.605 62122 62122 E C02B01/com.hm.example/CAMERA: [dict]{AddOutput():910} CanAddOutput check failed!
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{InvokeJSAsyncMethod():54} CameraInputNapi::Open, InvokeJSAsyncMethod napi_resolve_deferred
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{InvokeJSAsyncMethod():59} CameraInputNapi::Open, InvokeJSAsyncMethod end deferred
   19:49:33.605 62122 62122 I C02B01/com.hm.example/CAMERA: [dict]{InvokeJSAsyncMethod():72} CameraInputNapi::Open, InvokeJSAsyncMethod inner end
   19:49:33.605  1001 11170 I C01F0B/telephony/TelephonyExtCommon: [dict]OnReceiveEvent enter, event : usual.event.CAMERA_STATUS
   19:49:33.605  1001 11170 I C01F0B/telephony/TelephonyExtCommon: [dict]HandleCameraStatus, cameraId=device/1, cameraState=0
   19:49:33.607   625 51511 I C02D15/hiview/XPower: [dict][task_136]#CameraPower: m_lastBatteryGasGauge 790
   19:49:33.608   903  9078 I C02948/resource_schedule_service/ThermalAware: [dict][cam_collector.cpp] CameraPower: bundleName: com.hm.example, cameraId: 1, wholePower: 0, owner: 1
   19:49:33.609   903  9073 I C02948/resource_schedule_service/ThermalAware: [dict][thermal_scenario_cluster.cpp] camowner change to 1 pkg: com.hm.example
   19:49:33.609  1477  1796 I C02942/powermgr/ThermalSvc: [dict]tag camowner, val 1, isImmed 1
   19:49:33.610   986 10700 I C02BA1/CameraDaemon/CameraBufferMonitor: [dict]T:19 DelMonitorApva<313>: [CBA]totalSize(338116Kb), size(36868Kb), stride(37748768), usage(0x400820), cma tag(0), format(769), requestor(SMARTISP_AIAF_WORKSPACE)
   19:49:33.610   986 10700 W C02160/CameraDaemon/RUNTIME: [dict]rtCloseClient:35 Direct Device close start.
   19:49:33.610   986 10700 W C02160/CameraDaemon/RUNTIME: [dict]rtCloseClient:38 Direct Device close success.
   19:49:33.610   986 10700 W C02160/CameraDaemon/RUNTIME: [dict]Exit:94 client cnt_ 2
   ```

### 分析结论

应用需要创建的拍照输出流的分辨率是'w(640),h(360)'，但是前置摄像头支持的拍照配置信息集合中没有符合该分辨率的配置，所以创建拍照输出流失败，导致切换前置摄像头卡住。

### 修改建议

不同的设备前置摄像头支持的拍照配置信息可能不一样，应用需要根据设备的实际情况选择适合的分辨率配置创建拍照输出流。示例代码可以参考官网文档[拍照](../harmonyos-guides/camera-shooting.md)章节的[开发步骤](../harmonyos-guides/camera-shooting.md#开发步骤)第二步创建拍照输出流。

## preconfig报错7400201

### 问题现象

用户在使用应用内的相机进行业务操作时，打开相机界面后发现没有显示画面，并且收到了错误码7400201报错。

### 定位过程

1. 搜索日志中错误码7400201，查看是否有如下日志。

   ```txt
   07-01 22:31:45.915   11445-11445   C02B01/com....hm/CAMERA   com....hm       E     {IsPreconfigProfilesLegal():237} VideoSession::IsPreconfigProfilesLegal check video profile fail, no matched video profiles:1003 3840x2160
   07-01 22:31:45.915   11445-11445   C02B01/com....hm/CAMERA   com....hm       E     {Preconfig():295} VideoSession::Preconfig preconfigProfile is illegal.
   07-01 22:31:45.915   11445-11445   A03D00/com....hm/JSAPP    com....hm       E     initCamera fail: {"code":"7400201"}
   ```
2. 从上述日志可知preconfig接口抛出7400201错误码是因为指定的参数非法导致，于是检查相关代码逻辑，发现在调用preconfig接口前未曾调用[canPreconfig](../harmonyos-references/arkts-apis-camera-videosession.md#canpreconfig12)接口校验参数是否支持。

### 分析结论

本次7400201错误码是preconfig的相机预配置参数组合在当前设备当前模式下不支持导致的。

### 修改建议

调用canPreconfig检查对应的PreconfigType和PreconfigRatio的组合在当前设备上是否支持。确认支持后，再调用preconfig接口启用Preconfig配置。如果确认不支持该预配置参数组合，则需要给出相应的业务处理逻辑，防止报错。详情请参考[完整示例](../harmonyos-guides/camera-preconfig.md#完整示例)。

## 应用内相机拍照后图片花屏

### 问题现象

应用内启动相机拍照，预览界面图像正常，点击拍摄后展示的图片呈现花屏，从拍摄结果页返回后相机预览页重新点击拍照结果又是正常的。

### 定位过程

1. 第一次进入相机预览页后，日志全局搜索关键字“CreatePreviewOutputInstance”：从日志可以分析出首次进入相机预览页时，开启预览流的Profile格式为2002，即[YCRCB\_P010格式](../harmonyos-references/arkts-apis-camera-e.md#cameraformat)。

   ```txt
   07-25 15:52:12.639   41696-41696   C02B01/com.hm.example/CAMERA  com.hm.example  I     {CreatePreviewOutputInstance():853} CameraManagerNapi::CreatePreviewOutputInstance ParseProfile size.width = 1920, size.height = 1440, format = 2002, surfaceId = 179082956374016
   ```
2. 拍照返回后重新进入相机预览页，日志全局搜索关键字“CreatePreviewOutputInstance”：从日志可以发现此时开启预览流的Profile格式为1003，即[YUV\_420\_SP](../harmonyos-references/arkts-apis-camera-e.md#cameraformat)格式。

   ```txt
   07-25 15:52:12.639   41696-41696   C02B01/com.hm.example/CAMERA  com.hm.example  I     {CreatePreviewOutputInstance():853} CameraManagerNapi::CreatePreviewOutputInstance ParseProfile size.width = 1920, size.height = 1440, format = 1003, surfaceId = 179082956374016
   ```
3. 排查应用拍照实现方案：日志搜索关键字“CreatePhotoOutputInstance”，未检索到相应日志，表明应用使用的相机能力未开启拍照流，因此应用拍照功能应该是基于双路预览实现的。继续搜索关键字“CreatePixelMapExtended”，有以下日志输出，说明当前应用使用的相机拍照能力是基于双路预览结合图片转换实现。

   ```txt
   07-25 20:54:14.227   41696-63370   C02B61/com.hm.example/ImageSource  com.hm.example  I     CreatePixelMapExtended success, imageId:1753448054204387, desiredSize: (0, 0), imageSize: (1920, 1440), desiredHdr: 1, hdrType : 1, memoryType : 4, cost 22771 us
   07-25 20:54:15.009   41696-63370   C02B61/com.hm.example/ImageSource  com.hm.example  I     CreatePixelMapExtended success, imageId:1753448055007373, desiredSize: (0, 0), imageSize: (288, 168), desiredHdr: 1, hdrType : 1, memoryType : 2, cost 1896 us
   07-25 20:54:15.022   41696-63846   C02B61/com.hm.example/ImageSource  com.hm.example  I     CreatePixelMapExtended success, imageId:1753448055005062, desiredSize: (0, 0), imageSize: (1440, 1920), desiredHdr: 1, hdrType : 1, memoryType : 4, cost 17130 us
   ```

### 分析结论

前后2次进入相机预览页时，相机预览流选取的Profile格式不一致，第一次选择的是2002（YCRCB\_P010格式），第二次选择的是1003（YUV\_420\_SP格式）。而最终拍照是使用双路预览结合图片转换实现，在图片转换时设置的格式固定为1003对应的[PixelMapFormat](../harmonyos-references/arkts-apis-image-e.md#pixelmapformat7).NV21，导致第一次图片转换异常。

### 修改建议

每次设置相机预览流时，固定选取相同格式的Profile，且在图片转换时设置图片格式与之相符，如2002对应image.PixelMapFormat的值为YCRCB\_P010，1003对应image.PixelMapFormat的值为NV21。

格式对照可参考下表：

| CameraFormat枚举名称 | CameraFormat枚举值 | PixelMapFormat枚举名称 | PixelMapFormat枚举值 | 说明 |
| --- | --- | --- | --- | --- |
| CAMERA\_FORMAT\_RGBA\_8888 | 3 | RGBA\_8888 | 3 | RGBA\_8888格式的图片 |
| CAMERA\_FORMAT\_YUV\_420\_SP | 1003 | NV21 | 8 | YUV\_420\_SP格式的图片，对应为NV21格式的图片。 |
| CAMERA\_FORMAT\_YCBCR\_P010 | 2001 | YCBCR\_P010 | 11 | YCBCR\_P010格式的图片。 |
| CAMERA\_FORMAT\_YCRCB\_P010 | 2002 | YCRCB\_P010 | 12 | YCRCB\_P010格式的图片。 |
